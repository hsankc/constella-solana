# Constella: ana plan (roller, kullanım senaryoları, site haritası, iş planı)

> **Ürün:** Kanıtlanabilir kişisel veri kooperatifi, Solana üzerinde.
> **Slogan:** TR: "Kanıtlı veri, adil pay." EN: "Provable data. Fair share."
> **İlgili dokümanlar:**
> - Vizyon: `VIZYON.md`
> - Fizibilite: `FIZIBILITE.md`
> - Teknik şartname: `SPEC.md`
> - Eski Stellar sürümünün analizi: `ANALIZ.md`

## 1. Roller

| Rol | Kim | Ne ister | Solana'da ne yapar |
|---|---|---|---|
| **Katkıcı** | Veri sahibi, sıradan kullanıcı | Verisinden adil pay almak, gizliliğinin korunması | Kayıt olur, rıza imzalar, payını `claim` eder, davet kabul eder |
| **Analist alıcı** | Marka, perakende, enerji, sigorta, pazar araştırması | Kanıtlı kohort içgörüsü | Sorgu açar ve USDC'yi escrow'a yatırır |
| **Araştırmacı** | İlaç firması, klinik araştırma şirketi (CRO), üniversite, panel firması | Kriterlere uyan kişilere izinli olarak ulaşmak | Kampanya açar; kabul eden kişi başına ödeme yapılır |
| **Ajan alıcı** | Başka bir yapay zekâ ajanı ya da yazılım | API üzerinden istek başına içgörü almak | HTTP 402 ile ödeme yapar ve sonucu alır |
| **Doğrulayıcı operatör** | Worker ya da TEE çalıştıran kişi | Doğrulama ve hesaplama ücreti almak | Kayıtları ve sonuçları imzalar (`worker` imzacısı) |
| **Kooperatif yöneticisi** | Kurucu ekip (ileride multisig) | Kuralları yönetmek | Config, worker onayı, kategori politikaları, acil durdurma |
| **Denetçi / herkes** | Jüri, basın, kullanıcı | Sistemin dürüst çalıştığını görmek | Proof Center'da hash'leri ve işlemleri doğrular |

## 2. Kullanım senaryoları (UC)

### Katkıcı
- **UC-K1 Kayıt:**
  1. Cüzdan bağlanır.
  2. Kullanıcı yaş aralığını ve ilini beyan eder.
  3. **Aydınlatma metnini okur ve açık rıza metnini ayrı olarak imzalar** (2026/347 ilke kararı). İmza offchain mesaj imzalamayla atılır, hash'i onchain'e yazılır (`register_contributor`).
- **UC-K2 e-Fatura ekleme:**
  1. Kullanıcı XML dosyasını yükler.
  2. Worker mali mührü (XAdES) doğrular.
  3. Faturadaki TCKN'den kişi anahtarı (HMAC) üretilir ve hesaba bağlanır (`bind_person`).
  4. ETTN nullifier'ı onchain'e yazılır.
  5. Ürün satırları kategorize edilir.
  6. Kullanıcı şu özeti görür: "3 fatura, 11 ürün, kategoriler: …".
- **UC-K3 zkTLS ile bağlama:** Reclaim akışı başlar (QR ya da link). Kanıt doğrulanır, alanlar çıkarılır ve kayıt oluşturulur (seviye A/B).
- **UC-K4 e-Devlet belgesi:** Kullanıcı barkodlu PDF'i yükler, barkodu kendisi doğrular ve "doğrulandı" diye işaretler. Bu kayıt seviye B sayılır. Otomatik doğrulama sadece CAPTCHA yoksa yapılır; CAPTCHA aşılmaz.
- **UC-K5 Beyan:** Kısa bir anket doldurulur (seviye D).
- **UC-K6 Rıza merkezi:** Kategori, amaç (pazar araştırması, bilimsel araştırma, ürün geliştirme), alıcı tipi ve süre bazında aç/kapa. Sağlık verisi için ayrı açık rıza alınır. Geri alınan rıza onchain'e yazılır (`update_consent`).
- **UC-K7 Davetler:** Eşleşilen kampanyalar listelenir. Kabul edilirse (`accept_invite`) kampanyanın kişi başı ödemesi anında yapılır ve araştırmacıya seçilen iletişim kanalı açılır. Reddedilirse araştırmacı hiçbir şey öğrenmez.
- **UC-K8 Kazançlar:** Bekleyen ve çekilmiş tutarlar görünür. `claim` (Merkle kanıtıyla) yapılır. Ek hedef: Pollar ile TL'ye çevirme.
- **UC-K9 KVKK hakları:** "Verimi indir" ve "her şeyi sil". Silme işlemi şifreli verinin anahtarını yok eder ve kişi bundan sonraki sorgulara katılmaz (`revoke`).

### Analist alıcı
- **UC-A1 Kayıt:** Kurum adı, amaç beyanı ve kullanım şartları imzası. Kurum ilk etapta beyana dayalı, KYC sonraki aşamada.
- **UC-A2 Katalog:** Kategori başına yaklaşık katkıcı sayısı (DP'li), kanıt seviyesi dağılımı ve örnek sorgular.
- **UC-A3 Soru sorma:** Analist düz cümle yazar.
  1. **Sorgu Ajanı** cümleyi `QuerySpec`'e çevirir.
  2. **Gizlilik Bekçisi** kontrol eder ve onaylar, reddeder ya da daha geniş bir sorgu önerir.
  3. Fiyat teklifi çıkar.
- **UC-A4 Ödeme ve rapor:**
  1. Analist USDC'yi escrow'a yatırır (`open_query`).
  2. Worker hesaplar ve sonucu gönderir (`fulfill_query`).
  3. **Rapor Ajanı** okunur raporu yazar. Raporda kanıt seviyeleri, örneklem büyüklüğü (n) ve DP gürültü payı yer alır.
- **UC-A5 Rapor geçmişi:** Toplu CSV indirme, kanıt linki, ve aynı sorguyu yeniden çalıştırma (yeni ödeme).
- **UC-A6 İade:** Süre dolar ve sorgu yerine getirilmemişse para geri alınır (`refund_query`).

### Araştırmacı
- **UC-R1 Kampanya oluşturma:** `RecruitSpec` hazırlanır: kriterler, kişi başı ödeme, kota, son tarih, etik kurul ya da onay numarası, iletişim yöntemi. Kriterler düz cümleyle de yazılabilir, ajan çevirir.
- **UC-R2 Uygunluk tahmini:** "Yaklaşık 340 kişi uygun" gibi DP'li bir sayı gösterilir. Kişi başı ödeme × kota escrow'a yatırılır (`open_campaign`).
- **UC-R3 Davet:** Worker eşleşmeyi gizli olarak yapar ve uygun kişilerin Merkle kökünü yazar (`set_campaign_eligibility`). Eşleşen kişiler daveti görür; kabul edenler araştırmacının panelinde takma adla ve iletişim bilgisiyle görünür.
- **UC-R4 Kapanış:** Kalan bütçe iade edilir (`close_campaign`).

### Ajan alıcı
- **UC-G1:** `POST /v1/insights` isteği önce `402` ve bir ödeme bilgisi döner. Ajan USDC öder (sorgu escrow'u), aynı isteği ödeme kanıtıyla tekrar gönderir ve sonucu JSON olarak alır.

### Operatör ve yönetici
- **UC-O1:** Worker'ın anahtarı kaydedilir ve yönetici onaylar (`register_worker`). İleride TEE kanıtı ile otomatik kayıt.
- **UC-O2:** Worker iş kuyruğunu işler: belge doğrulama, kayıt yazma, sorgu hesaplama, imzalı sonuç ve kendi ücretini alma.
- **UC-Y1:** Yönetici; ücret oranları, USDC mint'i, k ve ε varsayılanları, izinli adaptörler, hassas kategoriler ve acil durdurma (`pause`) ayarlarını yönetir.

### Denetçi
- **UC-D1 Proof Center:** Tüm sorgular ve kampanyalar listelenir: spec hash, sonuç hash'i, Merkle kökü, ödemeler, worker kimliği ve explorer linkleri. Elindeki raporu yükleyen kişi hash eşleşmesini kontrol edebilir.

## 3. Site haritası

| Sayfa | Yol | İçerik |
|---|---|---|
| Ana sayfa | `/` | Değer önerisi; üç rol için ayrı giriş (Katkıcı, Alıcı, Araştırmacı); canlı istatistikler (kayıt, katkıcı, ödenen USDC); nasıl çalışır |
| Bağlan | `/connect` | Cüzdan (Phantom ya da Wallet Standard), rol seçimi |
| **Katkıcı** | `/me` | Panel: kayıtlar, kazanç, rıza durumu, davetler |
| | `/me/add` | Adaptör seçimi: e-Fatura XML, zkTLS bağla, e-Devlet belgesi, beyan |
| | `/me/records` | Kayıtlar: seviye, kategori, nullifier, işlem linki |
| | `/me/consent` | Rıza merkezi; aydınlatma ve açık rıza metinleri ayrı |
| | `/me/invites` | Davetler: kabul ya da ret |
| | `/me/earnings` | Kazançlar, `claim`, ek hedef olarak TL'ye çevirme |
| | `/me/privacy` | Verimi indir, sil |
| **Alıcı** | `/buyer` | Panel: sorgular, raporlar, harcama |
| | `/buyer/catalog` | Kategori kataloğu ve kohort büyüklükleri |
| | `/buyer/ask` | Sorgu Ajanı sohbeti, QuerySpec önizlemesi, Gizlilik Bekçisi kararı, fiyat teklifi, öde |
| | `/buyer/reports/:id` | Rapor, kanıt, CSV |
| **Araştırmacı** | `/research` | Kampanyalar |
| | `/research/new` | RecruitSpec sihirbazı (ajan destekli), uygunluk tahmini, bütçe |
| | `/research/:id` | Kabul edenler ve kota durumu |
| **Proof Center** | `/proof` | Herkese açık denetim listesi ve hash doğrulama |
| **Yönetici** | `/admin` | Config, worker'lar, adaptörler, kategori politikaları, durdurma |
| **Geliştirici** | `/developers` | Ajan alıcılar için API, 402 akışı, örnek kod |
| Yasal | `/legal/*` | Aydınlatma metni, açık rıza metni, kullanım şartları |

## 4. İş planı: fazlar ve sahipler

| Faz | İş | Sahip |
|---|---|---|
| **P0 Hazırlık** | WSL Ubuntu, Rust, Solana CLI, Anchor; Solana becerileri ✅; monorepo iskeleti; `.env.example`; hesap ve anahtar listesi | Claude (kurulum), Codex (iskelet), Sahip (hesaplar) |
| **P1 Program** | Anchor programı: tüm hesaplar ve talimatlar (SPEC §2), LiteSVM ya da anchor testleri, devnet deploy, Codama ile TS istemci | **Claude** |
| **P2 Adaptörler** | e-Fatura XML ayrıştırma ve XAdES doğrulama (Claude); Reclaim entegrasyonu (Claude); e-Devlet ve beyan formları (Codex); demo için test sertifikasıyla imzalanmış örnek faturalar (Codex) | Claude + Codex |
| **P3 Gizlilik ve worker** | k-anonimlik, Laplace DP, ε defteri, örtüşme denetimi; worker kuyruğu; imzalı sonuçlar; Merkle ağacı | **Claude** |
| **P4 Ajanlar** | Sorgu Ajanı, Gizlilik Bekçisi açıklaması, Rapor Ajanı, kategorizasyon (Firecrawl ve Claude) | **Claude** (çekirdek), Codex (prompt testleri) |
| **P5 API** | Fastify: kayıt, sorgu, kampanya, 402 endpoint'i, Supabase katmanı | Claude (kritik kısımlar), Codex (CRUD) |
| **P6 Web** | Site haritasındaki tüm sayfalar, cüzdan, durum ekranları, Türkçe ve İngilizce | **Codex**, kontrolü Claude |
| **P7 Demo ve teslim** | Seed verisi (12 katkıcı ve sahibinin gerçek faturaları), uçtan uca test, README (hackathon öncesi ve sonrası ayrımı), 3 dakikanın altında video senaryosu, Dev3pack formu | Codex (README taslağı), Claude (kontrol), Sahip (video ve form) |

**Takvim:**
- **Bu gece:** P0, P1 ve P2'nin başı.
- **Cumartesi:** P2–P6. 16:00'daki geri bildirim oturumuna çalışan bir demo ile girilir.
- **Pazar sabah:** P7 ve teslim (08:00'den önce).

## 5. Codex'i token yemeden kullanma kuralları
- Görev tanımı 40 satırı geçmez ve sadece dosya yollarını ve kabul kriterini içerir.
- Varsayılan model `gpt-6.2-sol` (medium). `astra`'yı sadece zor işlerde kullan. Web araması kapalı, gerekmedikçe açılmaz.
- Claude sadece `.last.md` özetini ve `git diff --stat` çıktısını okur. Gerekirse ilgili dosyanın ilgili kısmına bakar.
- Bağımsız işler aynı anda Codex'te çalıştırılır (arka planda), Claude bu sırada kritik kodu yazar.

## 6. Sahibinin açması gereken hesaplar ve anahtarlar
Anahtarları kendin oluşturup sadece `.env` dosyasına yazacaksın. Sohbete yapıştırma.
1. **Anthropic API anahtarı:** `ANTHROPIC_API_KEY` (sende var).
2. **Firecrawl:** perks sayfasından eğitim e-postasıyla 20 bin kredi → `FIRECRAWL_API_KEY`.
3. **Supabase:** ücretsiz proje → `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`.
4. **Reclaim Protocol:** dev.reclaimprotocol.org'da uygulama → `RECLAIM_APP_ID`, `RECLAIM_APP_SECRET`, ayrıca sağlayıcı ID'si.
5. **Phantom cüzdanı:** devnet'e geçir. Dashboard'daki Devnet sekmesinden ya da faucet.solana.com'dan test SOL al.
6. **GitHub:** hackathon için yeni ve herkese açık bir repo (`constella-solana`).
7. *(Opsiyonel)* QuickNode (perk) ile RPC, Pollar.
