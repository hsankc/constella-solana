# Constella on Solana: tasarım (v2, sıfırdan)

> Bu sürüm sıfırdan yazılıyor. Fikir sahibinin Stellar projesi `hsankc/Constella`'dan geliyor, ama hiçbir kod kopyalanmıyor. README'de bu açıkça belirtilecek.

## 1. Tek cümle
**Constella: kişisel veri değil, kanıtlı kohort içgörüsü.**
1. İnsanlar alışveriş ilgisi sinyallerini izin vererek paylaşır.
2. Veriyi kimse görmez, çünkü veri donanım korumalı bir ortamda (TEE) işlenir.
3. Şirketler ve yapay zekâ ajanları kohortlar hakkında soru sorar.
4. Solana, katkı veren herkese otomatik olarak USDC öder.

## 2. Hangi veriler toplanacak

### 2.1 Tarayıcı eklentisinin topladığı olaylar
Sadece izin verilen alışveriş sitelerinde çalışır: Trendyol, Hepsiburada, Amazon.com.tr, n11. Demo için ayrıca kendi demo mağazamız.

| Alan | Örnek | Not |
|---|---|---|
| `ts_hour` | 2026-11-27T15:00 | Saate yuvarlanır, tam saniye tutulmaz |
| `domain` | trendyol.com | Sadece izinli listedeki siteler |
| `action` | `view` / `add_to_cart` / `wishlist` | Satın alma MVP'de yok |
| `product_url` | Temizlenmiş kanonik adres | Sorgu parametreleri silinir. **Sadece TEE içinde** işlenir ve zenginleştirmeden sonra atılır. |
| `dwell_bucket` | `<10s` / `10-60s` / `>60s` | Sayfada kalma süresi aralığı |

### 2.2 Zenginleştirme (Firecrawl, TEE içinde)
- `product_url` için ürünün **herkese açık** sayfası Firecrawl ile JSON şemasıyla çekilir: başlık, kategori breadcrumb'ı, fiyat, marka.
- Bu bilgiler bizim kategori ağacımıza eşlenir: `kategori_l1`, `kategori_l2`, `fiyat_bandı` (TL aralıkları), `marka_segmenti` (ekonomik / orta / premium).
- Kullanıcının oturumuna, çerezlerine ya da sayfa metnine **hiç dokunulmaz.** Sadece herkese açık ürün sayfası çekilir.

### 2.3 Katkıcının kendi beyanı (kaba ve isteğe bağlı)
- Yaş aralığı: 18–24, 25–34, 35–44, 45+.
- İl. Cinsiyet ise opsiyonel.
- Bu bilgiler kohort oluşturmak için gerekiyor ve sadece şifreli halde TEE'ye gider.

### 2.4 Asla toplanmayanlar
Şifre, çerez, form içeriği, arama sorgusu, sayfa metni, ekran görüntüsü, ad, e-posta, tam adres.
- **Hassas kategoriler hiç işlenmez:** sağlık ve ilaç, din, siyaset, cinsellik. Bunlar KVKK'daki özel nitelikli kişisel veriler.

### 2.5 Saklama süresi
- Ham olaylar haftalık "kapsül"e dönüşünce silinir.
- Geriye sadece şifreli özellik özeti ve commitment kalır.

## 3. Modeller

### 3.1 Gerçeklik modeli (bot ve sahte veri tespiti), yeniden eğitilecek
- **Girdi (kapsül başına özellikler):**
  - saat başına olay sayısı, olaylar arası sürenin ortalaması ve değişkenlik katsayısı,
  - kategori entropisi, aynı ürüne tekrar oranı,
  - sayfada kalma süresi aralıklarının dağılımı, gece etkinliği oranı,
  - sepete ekleme / görüntüleme oranı, fiyat bandı çeşitliliği.
- **Eğitim verisi:**
  - "İnsan" etiketi: Kaggle'daki herkese açık **REES46 "eCommerce behavior data from multi category store"** veri setinin oturumları. Bu veri setinde view, cart ve purchase olayları, kategori, marka ve fiyat var.
  - "Bot" etiketi: bizim ürettiğimiz örnekler (sabit aralıklı, aşırı hızlı, rastgele kategorili oturumlar) ve bozulmuş gerçek oturumlar.
- **Model:** Python'da scikit-learn ile küçük bir gradient boosting (yaklaşık 50 ağaç, derinlik 3). Ağaçlar JSON olarak dışa aktarılır, çıkarımı yaklaşık 60 satırlık **deterministik bir TypeScript** değerlendirici yapar. Deterministik olması önemli, çünkü TEE kanıtı "bu kod" ile aynı sonucu üretmeli.
- **Çıktı:** `authenticity` puanı (0–1).
  - 0,6'nın altındaki kapsüller sorgulara katılamaz.
  - Puan aralığı onchain yazılır ve ödeme ağırlığını etkiler.

### 3.2 Kalite puanı (kurala dayalı)
Tamlık, tazelik ve olay sayısı → `quality` (0–100).

### 3.3 Yapay zekâ ajanları (Claude API)
Hiçbir ajan ham veriyi görmez.

| Ajan | Ne görür | Ne yapar |
|---|---|---|
| **Sorgu Ajanı** | Alıcının düz cümlesi ve izinli sorgu şeması | Cümleyi kapalı bir `QuerySpec` JSON'una çevirir. Örnek: "İstanbul'da 25–34 yaş, son 30 günde elektronikte fiyat bandı dağılımı". |
| **Gizlilik Bekçisi** | `QuerySpec` ve kohort büyüklüğü | **Kurallar karar verir**: en az k=10 katkıcı, hassas kategori yasağı, DP bütçesi. Claude sorgu reddedilirse nedenini açıklar ve daha geniş bir sorgu önerir. |
| **Rapor Ajanı** | Sadece toplu ve gürültü eklenmiş sayılar | Okunur bir içgörü raporu yazar (TR/EN). |
| *(ek)* **Ajan alıcı** | Fiyat ve sorgu | Başka bir yapay zekâ ajanı x402/pay.sh ile istek başına içgörü satın alır. Bu, makine ödemesi örneğidir. |

### 3.4 Diferansiyel gizlilik
- Her sayıma Laplace gürültüsü eklenir (sorgu başına ε=1).
- Her katkıcının sayıma katkısı en fazla 1'dir.
- Katkıcı başına haftalık ε bütçesi tutulur.

## 4. Solana programı (Anchor, Claude yazar)

**Hesaplar:**
- `Config`: admin, `fee_bps`, USDC mint'i, hazine, izinli TEE ölçümleri (measurement).
- `Enclave` PDA `["enclave", pubkey]`: TEE'nin imza anahtarı ve kanıt (attestation) hash'i, `active`.
- `Contributor` PDA `["contributor", wallet]`: `consent_hash`, `consent_version`, `status`, `total_claimed`.
- `Capsule` PDA `["capsule", contributor, epoch]`: `blob_commitment`, `event_count`, `quality`, `authenticity_bucket`, `enclave`, `revoked`.
- `Query` PDA `["query", buyer, nonce]`: `spec_hash`, `price`, `k_min`, `deadline`, `status` (`Open`, `Fulfilled`, `Settled`, `Refunded`), escrow token hesabı.
- `Payout` (Merkle): `merkle_root`, `total`, `claimed_bitmap`.

**Talimatlar:**
1. `init_config`
2. `register_enclave`: TEE kanıtı doğrulanır ve enclave'in anahtarı kaydedilir. Devnet'te SDK sorun çıkarırsa admin onaylı yol kullanılır, açıkça etiketlenir.
3. `register_contributor` ve `update_consent`: katkıcı imzalar. Rıza metni offchain mesaj imzalamayla imzalanır, hash'i buraya yazılır.
4. `submit_capsule`: katkıcı imzalar. İşlem ücretini fee payer öder.
5. `revoke`: katkıcı imzalar ve sonraki sorgulardan çıkar.
6. `open_query`: alıcının USDC'si escrow PDA'sına transfer edilir.
7. `fulfill_query`: enclave'in ed25519 imzası, aynı işlemdeki Ed25519 doğrulama talimatıyla kontrol edilir. Sonuç hash'i ve ödeme Merkle kökü yazılır, protokol ücreti hazineye gider.
8. `claim`: katkıcı Merkle kanıtıyla payını çeker.
9. `refund`: süre dolar ve sorgu yerine getirilmemişse para alıcıya iade edilir.

**Ödeme payı:** Katkıcıların payı `quality × authenticity` ile ağırlıklandırılır. Merkle dağıtıcı kullanıldığı için tek işlemde 10 bin katkıcıya bile ölçeklenir.

## 5. Offchain bileşenler

| Bileşen | Teknoloji | Kim yazar |
|---|---|---|
| Eklenti (MV3) | TS. Olayları kuyruğa alır, enclave anahtarına şifreler (X25519 + AES-GCM), Supabase Storage'a yükler ve `submit_capsule` işlemini hazırlar. | İskeleti Codex, şifreleme kısmını Claude |
| TEE worker | Node/TS. Şifreyi çözer, Firecrawl ile zenginleştirir, modelleri çalıştırır, kohort toplamı ve DP hesaplar, imzalar ve `fulfill_query` gönderir. | Claude |
| API | Node/TS ve Supabase. Sorgu alımı, ajanlar, fiyat teklifi. | Claude ve Codex |
| Web | React (Vite) ve wallet adapter. Katkıcı paneli, alıcı paneli, kanıt merkezi. | Codex |
| Veri ve model | Python. REES46'dan sentetik katkıcı üretimi, modeli eğitme ve dışa aktarma. | Codex, kontrolü Claude |

## 6. Demo akışı (3 dakikanın altında)
1. Katkıcı eklentiyi açar, rıza verir ve Trendyol'da birkaç ürüne bakar. Eklenti olayları şifreler ve kapsülü gönderir.
2. Arka planda REES46'dan üretilmiş 12 katkıcı daha var. Biri bot ve gerçeklik modeli onu eler.
3. Alıcı düz cümleyle sorar: "İstanbul'da 25–34 yaş arası kişiler bu ay elektronikte hangi fiyat bandına bakıyor?" Sorgu Ajanı bunu QuerySpec'e çevirir, Gizlilik Bekçisi onaylar ve alıcı fiyat teklifini görür.
4. Alıcı USDC öder ve para escrow'a girer.
5. TEE hesaplar. Rapor Ajanı raporu yazar, `fulfill_query` çağrılır.
6. 11 katkıcı `claim` eder ve cüzdanlarına USDC gelir. Explorer'da işlemler gösterilir.
7. Bonus: çok dar bir sorgu ("İstanbul, 41 yaş, ...") Gizlilik Bekçisi tarafından reddedilir.

## 7. Girilen ödüller
- Best App Overall.
- Türkiye yerel track'i.
- Agentic: yapay zekâ sorgu çevirip gizliliği koruyor, Solana ödeme ve kanıt tarafını üstleniyor.
- Firecrawl: zenginleştirme.
- Supabase: depolama ve veritabanı.
- *(opsiyonel)* Pollar: sosyal giriş ve ücreti sponsorlanan işlem. Pollar'ın videosu en fazla 2 dakika olmalı.

## 8. Takvim (İstanbul saati; teslim Pazar sabahı)
- **Cuma akşam:** Kurulum (Solana skill'leri, Anchor için WSL ya da Solana Playground). Repo iskeleti. Program: config, contributor, capsule, query ve escrow.
- **Cumartesi sabah:** `fulfill_query`, Merkle `claim`, testler, devnet deploy. Worker hattı.
- **Cumartesi öğle:** Ajanlar ve web akışları. 16:00'daki mentor geri bildirim oturumuna demo ile katılmak.
- **Cumartesi gece:** Eklenti ve uçtan uca demo.
- **Pazar sabah:** README (hackathon öncesi ve sonrası ayrımıyla), 3 dakikanın altında video, teslim.

## 9. Riskler ve yedek planlar
| Risk | Yedek |
|---|---|
| Confidential Compute SDK devnet'te çalışmaz | Imzalı worker ve admin onaylı enclave kaydı kullanılır; TEE "sırada" diye etiketlenir. Program arayüzü değişmez. |
| Firecrawl Trendyol sayfasını çekemez | Demo mağazası ve önceden çekilmiş ürün sayfaları |
| Anchor Windows'ta kurulmaz | Solana Playground ya da WSL Ubuntu |
| Süre yetmez | Eklenti yerine "olay yükleme" ekranı; DP ve ajan alıcı ertelenir |

## 10. Sahibinin onayını bekleyen varsayılanlar
- İsim: **Constella**.
- Veri alanı: **alışveriş ilgisi**.
- Cüzdan: **Phantom** (wallet adapter). Pollar sonraya bırakılabilir.
- Para birimi: devnet **USDC**.
- k-anonimlik eşiği: 10. ε: 1.
