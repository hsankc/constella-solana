# Constella: teknik şartname (SPEC)

## 1. Repo yapısı (monorepo, `dev3pack/` kökünde)
```
programs/constella/        Anchor programı (Rust)        — Claude
packages/shared/           tipler, zod şemaları, kategori ağacı, sabitler
packages/sdk/              Codama ile üretilen TS istemci + yardımcılar
packages/adapters/         efatura-xml, reclaim-zktls, edevlet-barcode, self-report
packages/privacy/          k-anon, Laplace DP, ε defteri, örtüşme denetimi, Merkle
apps/api/                  Fastify API + ajanlar + Supabase katmanı
apps/worker/               doğrulayıcı/hesaplama worker'ı (imzalı worker; TEE'ye hazır arayüz)
apps/web/                  React + Vite + @solana/kit + @solana/react
data/                      seed üreticileri, test sertifikaları, örnek faturalar (DEMO)
collab/                    ajan koordinasyonu (public repoya dahil; ideation klasörü .gitignore)
```
- **Teknoloji tercihi** solana-dev skill'inin önerilerine dayanıyor:
  - `@solana/kit` 8 ve `@solana/react`
  - Anchor v1
  - Testler için LiteSVM ya da Surfpool
  - TS istemcisi için Codama
- **Paket yöneticisi:** npm workspaces. **Node:** 22.

## 2. Solana programı (`constella`)

### 2.1 Hesaplar (PDA)
| Hesap | Seed'ler | Alanlar |
|---|---|---|
| `Config` | `["config"]` | admin, usdc_mint, treasury, fee_bps_protocol (1500), fee_bps_worker (1500), k_min_default (10), k_min_sensitive (25), paused, bump |
| `Worker` | `["worker", authority]` | authority, attestation_hash ([u8;32], TEE yoksa 0), mode (Signed=0 / Tee=1), active, jobs_done |
| `Contributor` | `["contributor", wallet]` | wallet, consent_hash, consent_version, consent_scopes (u64 bitmask), person_bound (bool), status (Active/Revoked), records, total_claimed, created_at |
| `Person` | `["person", person_hmac]` | contributor (aynı kişiden ikinci hesap açılmasını engeller) |
| `Nullifier` | `["null", nullifier_hash]` | contributor, adapter (u8), tier (u8), category (u16), epoch (u32) |
| `Query` | `["query", buyer, nonce]` | buyer, spec_hash, kind (Insight/Agent), price, k_min, deadline, status (Open/Fulfilled/Refunded), result_hash, payout_root, payout_total, worker, claimed_count |
| `Campaign` | `["campaign", researcher, nonce]` | researcher, spec_hash, per_accept, quota, accepted, deadline, eligibility_root, status, ethics_ref_hash |
| `Claim` | `["claim", query_or_campaign, contributor]` | işaret hesabı, çift ödemeyi engeller |
| Escrow ATA | sahibi Query/Campaign PDA'sı | USDC |

### 2.2 Talimatlar
| Talimat | İmzalayan | Kurallar |
|---|---|---|
| `init_config` / `update_config` / `set_paused` | admin | |
| `register_worker` / `set_worker_active` | admin | ileride: TEE kanıtı Confidential Compute verifier'ına CPI ile doğrulanır |
| `register_contributor(consent_hash, version, scopes)` | wallet | |
| `update_consent(consent_hash, version, scopes)` | wallet | scopes=0 ise geri alma anlamına gelir |
| `revoke` | wallet | status=Revoked; sonraki sorgulara giremez |
| `bind_person(person_hmac)` | worker + payer | Person PDA ilk kez oluşturulur; aynı HMAC ikinci kez gelirse `PersonAlreadyBound` |
| `submit_record(nullifier_hash, adapter, tier, category, epoch)` | worker | Nullifier PDA ilk kez oluşturulur; aynı nullifier tekrar gelirse hata. Contributor.records += 1 |
| `open_query(nonce, spec_hash, price, k_min, deadline)` | buyer | USDC escrow'a gider; k_min ≥ config'deki değer |
| `fulfill_query(result_hash, payout_root, payout_total, n_contributors)` | aktif worker | n ≥ k_min, süre dolmamış olmalı. Protokol ücreti hazineye, worker ücreti worker'a, kalan tutar payout_total'e ayrılır |
| `claim(amount, proof[])` | contributor | Merkle yaprağı = sha256(query, contributor, amount). Claim PDA ilk kez oluşturulur; USDC escrow'dan katkıcıya gider |
| `refund_query` | buyer | süre dolmuş ve status=Open olmalı |
| `open_campaign(nonce, spec_hash, per_accept, quota, deadline, ethics_ref_hash)` | researcher | per_accept×quota escrow'a gider |
| `set_campaign_eligibility(root)` | worker | yaprak = sha256(campaign, contributor) |
| `accept_invite(proof[])` | contributor | accepted < quota olmalı. Claim PDA oluşturulur, per_accept (eksi ücretler) anında katkıcıya gider |
| `close_campaign` | researcher | süre dolduktan ya da kota dolduktan sonra kalan bütçe iade edilir |

**Olaylar:** RecordSubmitted, QueryOpened, QueryFulfilled, Claimed, CampaignOpened, InviteAccepted, Refunded.

**Hata kodları:** Paused, Unauthorized, WorkerInactive, PersonAlreadyBound, NullifierUsed, BelowKMin, DeadlinePassed, NotExpired, InvalidProof, QuotaFull, AlreadyClaimed, ContributorRevoked.

**Ölçek notu:** Üretimde Nullifier hesapları sıkıştırılmış hesaplara (ZK compression) taşınabilir. MVP'de normal PDA kullanılıyor.

## 3. Adaptörler (`packages/adapters`)
Hepsi aynı arayüzü uygular: `verify(input) → { ok, tier, nullifier, personKey?, facts[], category[], issuedAt }`

### 3.1 `efatura-xml` (seviye A)
1. UBL-TR XML ayrıştırılır. Şu alanlar okunur: `cbc:UUID` (ETTN), `cbc:IssueDate`, satıcı VKN ve unvanı, alıcı TCKN/VKN ve il, `cac:InvoiceLine` (ad, miktar, tutar), `cac:LegalMonetaryTotal`.
2. **XAdES-BES doğrulaması:**
   - `ds:Signature` bulunur, C14N kanonikleştirmesi uygulanır.
   - `ds:SignedInfo` digest'leri kontrol edilir ve `SignatureValue` sertifikanın açık anahtarıyla doğrulanır.
   - Sertifika zinciri Kamu SM / TÜBİTAK BİLGEM köklerine kadar takip edilir. Kök sertifikalar `data/certs/` altında tutulur.
   - Demo modunda: `data/certs/demo-root` ile imzalanmış faturalar kabul edilir ve kayıt **DEMO** diye etiketlenir.
3. Nullifier = `sha256("efatura" | ETTN)`.
4. Kişi anahtarı = `HMAC(worker_secret, TCKN)`. TCKN 11111111111 (anonim alıcı) ise kişi anahtarı yok ve kayıt seviye B olur.
5. PII atılır: ad, adres ve TCKN; sadece **il** kalır. Fatura satırları kategorizasyona (§5.4) gider.
6. Faturanın türü (alışveriş, enerji, telekom, akaryakıt) satıcının unvanından ve satır adlarından belirlenir.

### 3.2 `reclaim-zktls` (seviye A/B)
- `@reclaimprotocol/js-sdk` ile bir kanıt isteği oluşturulur, kullanıcı QR ya da link ile tamamlar.
- Kanıt worker'da doğrulanır (`verifyProof`). İleride onchain: `reclaim-solana` verifier programına CPI.
- Nullifier = `sha256("reclaim" | provider | claim identifier)`. Kişi anahtarı = hesap kimliği verilmişse onun HMAC'i.
- İlk sağlayıcı P2'de Reclaim'in sağlayıcı listesinden seçilecek. Kriter: ToS riski düşük olması.

### 3.3 `edevlet-barcode` (seviye B)
PDF'ten barkod ve belge türü okunur. Kullanıcı e-Devlet'te kendisi doğrular ve onay kutusunu işaretler. Nullifier = `sha256("edevlet" | barkod)`.

### 3.4 `self-report` (seviye D)
Anket cevapları. Nullifier = `sha256("survey" | survey_id | contributor)`.

## 4. Gizlilik motoru (`packages/privacy`)
- **Kohort:** `QuerySpec.filters` ile eşleşen, rızası uygun ve durumu Active olan katkıcılar.
- **k-anonimlik:** n < k_min ise sorgu reddedilir. Hassas kategoride k = 25.
- **DP:** Her sayım ya da toplama Laplace(Δ/ε) gürültüsü eklenir. Bir katkıcının katkısı en fazla 1 sayım ve kırpılmış tutarla sınırlıdır.
  - Sorgu başına ε: normal 1,0, hassas 0,5.
  - Katkıcı başı haftalık bütçe: 4,0. Bütçesi biten katkıcı o hafta sorgulara katılmaz.
- **Örtüşme denetimi:** Yeni kohort ile son 30 günde çalışmış her kohortun simetrik farkı k'den küçükse sorgu reddedilir (fark saldırısına karşı).
- **Hassas kategoriler:** health, medication, religion, politics, sexuality, biometrics. Bu kategoriler sadece `purpose=research` ve ayrı rıza kapsamıyla kullanılabilir.
- **Merkle:** sha256, sıralı çift (sorted pair), yapraklar §2.2'deki gibi.

## 5. Ajanlar (Claude API, `apps/api/agents`)
**Modeller:** Sorgu, Rapor ve Bekçi açıklaması için `claude-sonnet-5-5`; kategorizasyon için `claude-haiku-5-5`. Çıktılar yapılandırılmış (JSON şema ya da tool use). Kodu yazmadan önce `claude-api` skill'i okunacak.

### 5.1 Sorgu Ajanı
- **Girdi:** düz cümle, katalog şeması (kategoriler, filtreler, metrikler).
- **Çıktı:** `QuerySpec`.
```json
{ "category": "energy.electricity", "metric": "avg|sum|count|share|distribution",
  "field": "kwh|amount|brand|price_band", "filters": { "age_band": ["25-34"], "province": ["34"], "period": "2026-10..2026-11" },
  "group_by": ["brand"], "purpose": "market_research", "sensitive": false }
```

### 5.2 Gizlilik Bekçisi
- **Karar deterministik:** `packages/privacy.check(spec)` fonksiyonu verir.
- **Claude'un işi:** sadece reddedilen sorgu için açıklama yazmak ve 1–2 alternatif `QuerySpec` önermek.

### 5.3 Rapor Ajanı
- **Girdi:** gürültü eklenmiş toplu sonuç, n, ε, kanıt seviyesi dağılımı.
- **Çıktı:** TR/EN rapor, temel bulgular ve sınırlamalar.

### 5.4 Kategorizasyon
- **Girdi:** sadece ürün adı ve satıcı sektörü; kişi bilgisi yok.
- Kategori belirsizse Firecrawl `search` ile ürün sayfası aranıp breadcrumb'ı alınır.
- **Çıktı:** kategori kodu.
- Sonuç ürün adının hash'iyle önbelleğe alınır.

### 5.5 Kampanya Ajanı
Düz cümleyle yazılmış kriterleri `RecruitSpec`'e çevirir.

## 6. API (`apps/api`, Fastify)
| Endpoint | Açıklama |
|---|---|
| `POST /records/efatura` | multipart XML. Worker kuyruğuna girer, işin durumu döner |
| `POST /records/reclaim/session` · `POST /records/reclaim/proof` | zkTLS akışı |
| `POST /records/edevlet` · `POST /records/survey` | |
| `GET /me/:wallet` | kayıtlar, rıza, kazançlar, davetler |
| `GET /catalog` | kategori bazında yaklaşık sayılar (DP'li) |
| `POST /queries/draft` | düz cümle → QuerySpec, bekçi kararı, fiyat |
| `POST /queries/:id/opened` | open_query işlemi doğrulanır ve hesaplama işi kuyruğa girer |
| `GET /queries/:id` | durum, rapor, kanıt |
| `POST /campaigns/draft` · `POST /campaigns/:id/opened` · `GET /campaigns/:id` | |
| `POST /v1/insights` | ajan alıcılar için: ödeme yoksa `402` ve ödeme bilgisi döner, ödeme varsa sonuç |
| `GET /proof` | denetim listesi |

## 7. Veri modeli (Supabase / Postgres; Supabase yoksa yerel SQLite)
- `contributors`: wallet, age_band, province, consent_json, created_at
- `records`: id, wallet, adapter, tier, nullifier, category, facts_enc (bytea, worker anahtarıyla şifreli), issued_at, tx_sig
- `facts_plain_agg`: sadece worker'ın erişebildiği tablo. Kategori bazında türetilmiş özellikler (tutar, kWh), kişi bilgisi yok, katkıcı ID'si ile.
- `queries`, `campaigns`, `invites`, `payout_leaves`, `epsilon_ledger`, `audit_log`
- **Supabase RLS:** worker'a ait tablolara sadece service role erişebilir.

## 8. Ortam değişkenleri (`.env.example`)
```
SOLANA_RPC_URL=https://api.devnet.solana.com
PROGRAM_ID=
USDC_MINT=
ADMIN_KEYPAIR_PATH=          # yerel dosya, repoya girmez
WORKER_KEYPAIR_PATH=
WORKER_HMAC_SECRET=
ANTHROPIC_API_KEY=
FIRECRAWL_API_KEY=
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
RECLAIM_APP_ID=
RECLAIM_APP_SECRET=
RECLAIM_PROVIDER_ID=
VITE_API_URL=http://localhost:8790
VITE_SOLANA_RPC_URL=https://api.devnet.solana.com
VITE_PROGRAM_ID=
```

## 9. Fiyatlandırma (MVP)
- **Fiyat:** `price = base[category] × (1 + log10(n)) × tier_factor`.
  - base: alışveriş 5, enerji 8, sağlık 40 USDC.
  - tier_factor: A 1,0; B 0,7; D 0,3.
- **Paylaşım:** katkıcılara %70, protokole %15, worker'a %15.
- **Katkıcı payı:** kohorttaki katkıcılar arasında eşit dağıtılır (ağırlık: kayıt sayısı, üst sınır 5).

## 10. Demo verisi
- **Sahibinin gerçek faturaları:** 2–5 adet e-Arşiv XML.
- **12 sentetik katkıcı:** `data/certs/demo-root` ile imzalanmış örnek faturalarla, DEMO etiketli. İçinde bir de geçersiz imzalı fatura var; reddedildiği gösterilir.
- **Sağlık kampanyası demosu:** sentetik tahlil kayıtları (seviye D, DEMO) ve bir araştırma kampanyası.
