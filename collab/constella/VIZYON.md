# Constella v2: kanıtlanabilir kişisel veri kooperatifi

> **Tek cümle:** İnsanlar kanıtlanabilir verilerini (fatura, tahlil, resmi belge, cihaz ölçümü) izin vererek kooperatife koyar. Veriyi kimse görmez. İşletmeler toplu içgörü ya da izinli katılım satın alır. Solana herkese otomatik olarak öder.

## 1. Temel fikir: "kanıtı olmayan veri girmez"
v1'in çöküş noktası verinin doğrulanamamasıydı. v2'de her kayıt bir **kanıt adaptöründen** geçmek zorunda. Kayıt şu bilgilerle birlikte saklanıyor:
- **Kanıt seviyesi:** A, B, C ya da D.
- **Nullifier:** kaydın benzersiz kimliğinin hash'i. Aynı kayıt ikinci kez giremez.
- **Kişi anahtarı:** TCKN gibi bir kimlikten, TEE içinde gizli bir anahtarla üretilir (HMAC). Bir kişi birden fazla hesap açamaz, ama kim olduğu da hiçbir yerde açığa çıkmaz.
- **Rıza kapsamı:** hangi amaç için, hangi alıcı tipine, ne kadar süreyle.

## 2. Kanıt adaptörleri

| Adaptör | Nasıl kanıtlanıyor | Seviye | Durum |
|---|---|---|---|
| **İmzalı belge** | e-Fatura ve e-Arşiv **UBL-TR XML**, satıcının **mali mührü** ya da e-imzası (XAdES). Çevrimdışı doğrulanabilir. | **A** | ✅ Hemen yapılabilir |
| **e-Devlet barkodlu belge** | SGK hizmet dökümü, YÖK belgeleri, öğrenci belgesi ve benzerleri. e-Devlet'in **girişsiz** belge doğrulama hizmeti, barkod ve ek bilgiyle çalışır. | A | ⚠️ Doğrulama sayfasında CAPTCHA varsa otomatik yapılamaz, kullanıcı kendisi doğrular |
| **zkTLS (web kanıtı)** | Kullanıcı kendi hesabına giriş yapar ve sayfadaki veri kriptografik olarak kanıtlanır. **Reclaim Protocol'ün Solana verifier'ı devnet ve mainnet'te canlı.** zkPass ve Opacity de Solana'da. | A/B | ✅ Teknik olarak var. ⚠️ Kullanılan sitenin kullanım şartlarına (ToS) bağlı. |
| **Cihaz imzası** | Solana Mobile Seeker'da donanım anahtarıyla imzalanan sensör verisi: adım, koşu, konum. | B | ✅ Ama Android uygulaması gerekir (Solana Mobile track'i) |
| **Beyan** | Anket ve kişinin kendi beyanı | D | ✅ En düşük fiyat |

**Gözden kaçırılmaması gereken nokta:** e-Fatura ve e-Arşiv sadece internet alışverişi değil. Elektrik, doğalgaz, telefon, internet, akaryakıt, sigorta poliçesi ve birçok hizmet de e-fatura ile kesiliyor. Yani **tek bir adaptör** (A seviyesi) birçok sektörü kapsıyor.

## 3. Veri kataloğu: hangi veri, kime, hangi kısıtla

| # | Veri | Kaynak ve kanıt | Kim satın alır | Hassasiyet | Kısıt ya da risk |
|---|---|---|---|---|---|
| 1 | **Satın alma** (ürün, marka, tutar, mağaza) | e-Arşiv XML, A | Markalar, perakende, pazar araştırması (Fetch modeli) | Düşük | Yok, ✅ |
| 2 | **Enerji tüketimi** (kWh, m³, tutar) | Elektrik ve gaz e-faturası, A | Enerji şirketleri, ESG, sigorta, belediye | Düşük | ✅ |
| 3 | **Telekom ve abonelikler** | e-fatura, A | Operatörler, medya, fintech | Düşük | ✅ |
| 4 | **Akaryakıt ve mobilite harcaması** | Akaryakıt e-arşiv faturası, A | Otomotiv, sigorta, şehir planlama | Orta | ✅ |
| 5 | **Tahlil sonuçları** (HbA1c, kolesterol ve benzerleri) | e-Nabız ya da hastane e-sonuç sistemi, zkTLS ile | İlaç firmaları, klinik araştırma şirketleri (CRO), üniversiteler | **Özel nitelikli** | KVKK'da ayrı açık rıza. **Sadece araştırma amaçlı.** Etik kurul. Apple da sağlık verisinin brokerlara satışını yasaklıyor, rızayla tıbbi araştırmaya paylaşımı ise serbest bırakıyor. Biz de bu modeli kullanırız. |
| 6 | **Reçete ve ilaç kullanımı** | e-Nabız, zkTLS ile | İlaç firmaları (ilaca uyum çalışmaları) | Özel nitelikli | 5 ile aynı |
| 7 | **Koşu ve aktivite** | Seeker cihaz imzası; Garmin FIT dosyası (imzasız, C seviyesi) | Sigorta (aktiviteye göre prim), spor markaları, belediyeler | Orta (konum) | **Strava API'si kullanılamaz:** 2024 ve 2026 şartları analitik ve yapay zekâ kullanımını yasaklıyor. |
| 8 | **İstihdam ve gelir aralığı** | SGK dökümü (barkod), banka (zkTLS) | Kredi, kira, insan kaynakları, gelir araştırması | Yüksek | Toplu ya da kanıt paylaşımı modunda |
| 9 | **Eğitim** | YÖK belgeleri (barkod) | İşverenler | Düşük | Kanıt paylaşımı modunda |
| 10 | **Ulaşım** (İstanbulkart, taksi) | zkTLS | Belediye, perakende lokasyon analizi | Orta | ⚠️ ToS |
| 11 | **Medya tüketimi** | zkTLS (Spotify, YouTube) | Medya ajansları | Düşük | ⚠️ ToS |
| 12 | **Konut ve kira** | e-Devlet tapu (barkod), kira ödemesi (zkTLS) | Emlak endeksleri (önceki Endeks fikriyle bağlantılı) | Orta | Sonraki aşama |

**Seçim kuralı:** Önce **kullanıcının yasal olarak sahip olduğu belgeler** (fatura, resmi belge). Platform API'lerine ve ToS'u tartışmalı sitelere en son gidilir.

## 4. Üç satış modu
1. **Kohort içgörüsü (anonim):** "İzmir'de 35–44 yaş hanelerin kış aylarında ortalama doğalgaz tüketimi". En az k kişi, diferansiyel gizlilik ve sorgu denetimi.
2. **İzinli katılım (işe alım ya da panel):** "HbA1c değeri 6,5'in üstünde olan 40–60 yaş arası 200 kişiyi bir araştırma ön taramasına davet etmek istiyoruz" ya da "Ayda 100 km'den fazla koşan 300 kişiye ürün testi".
   - Eşleştirme TEE içinde yapılır.
   - Davet sadece eşleşen kişilere gider.
   - **Kabul etmeyen kişiyi alıcı hiç öğrenmez.**
   - Ödeme kabul eden kişi başına yapılır.
   - Bu en değerli mod, çünkü klinik araştırma ve panel işe alımı için ciddi para ödeniyor.
3. **Kanıt paylaşımı (bireysel):** Kullanıcı tek bir doğrulanmış iddiayı tek bir işletmeye kendisi gösterir. Örnekler: "son 12 ay SGK'lı çalışıyorum" (ev sahibine), "son 6 ay düzenli koşuyorum" (sigortaya).

## 5. Çözülmesi gereken mantık sorunları ve çözümleri

| Sorun | Çözüm |
|---|---|
| **Fark saldırısı** (A sorgusu ile "A eksi bir kişi" sorgusunu karşılaştırıp tek kişiyi bulmak) | Kişi başı DP bütçesi (ε) tutulur. Gizlilik Bekçisi örtüşen sorguları denetler. Hassas kategoride k ve gürültü daha yüksek tutulur. |
| **Başkasının faturasını yüklemek** | Faturadaki alıcı TCKN'sinden TEE içinde HMAC üretilir. İlk yükleyen hesaba bağlanır. Bir kişiye bir hesap düşer ve TCKN hiçbir yerde açığa çıkmaz. Anonim fatura (11111111111) A seviyesinin altında sayılır. |
| **Sybil saldırısı** | Kişi anahtarı (HMAC) ve fatura başına ödeme. Sahte katkı için gerçek harcama gerekir. |
| **Aynı kaydı tekrar satmak** | Nullifier (ETTN, barkod numarası ya da zkTLS kanıt ID'si) onchain PDA seed'i olarak kullanılır. |
| **Rıza** | Kategori, amaç, alıcı tipi ve süre bazında. Özel nitelikli veri için ayrı açık rıza metni (2026/347). Rıza geri alınabilir; geri alınınca veri silinir, şifreli verinin anahtarı yok edilir. |
| **Platform ToS'u** | Strava API'si ve HealthKit'ten veri satışı yapılmaz. zkTLS'yi sadece ToS açısından riski düşük sitelerde kullanırız. |
| **Veri sorumlusu kim** | Kooperatif (şirket) veri sorumlusu olur ve VERBİS kaydı yapar. Yurt dışındaki alıcılar için KVKK m.9 kapsamında aktarım kuralları uygulanır. |
| **TEE'ye güven** | MVP'de "imzalı worker" kullanılır ve açıkça etiketlenir. Sonra Solana Confidential Compute'a (TDX ya da SEV-SNP) geçilir. |
| **Kayıt başına değer düşük** | Pay Merkle ile toplu dağıtılır ve kullanıcı ödemeyi istediği zaman çeker. İzinli katılım modu kişi başına yüksek ödeme getirir. |
| **Alıcının veri kalitesine güvenmesi** | Her raporda kanıt seviyesi dağılımı, örneklem büyüklüğü ve DP gürültü payı gösterilir. |

## 6. Yapay zekâ (Claude) nerede, ne görmez
- **Sorgu Ajanı:** Alıcının cümlesini kapalı bir şemaya, yani `QuerySpec` ya da `RecruitSpec`'e çevirir.
- **Gizlilik Bekçisi:** Kararı kurallar verir (k, ε, örtüşme, hassas kategori). Claude sadece açıklama yapar ve alternatif sorgu önerir.
- **Kategorizasyon:** Fatura satırındaki ürün adını ("Philips Airfryer XL") kategori ağacına eşler. Firecrawl ile ürün araması yapılır. **Kimin aldığı bilgisi gönderilmez.**
- **Rapor Ajanı:** Sadece toplu ve gürültü eklenmiş sayıları görür.
- **Ham belgeyi asla görmez.** XML ayrıştırma ve imza doğrulama deterministik kodla, TEE içinde yapılır.

## 7. Solana'nın rolü (gerçek işler)
- **Onchain kayıtlar:** kanıtlı kayıt PDA'ları, nullifier'lar, rıza ve geri alma.
- **Para akışı:**
  - Alıcının USDC'si escrow'da bekler. Enclave ya da worker imzalı sonucu gönderir, katkıcılar Merkle `claim` ile paylarını çeker.
  - Platform ücreti onchain kesilir, süre dolarsa para iade edilir.
- **İzinli katılım:**
  - Davet kabulü katkıcının imzasıyla onchain yazılır.
  - Ödeme anında yapılır.
  - Alıcının iletişim bilgisi sadece kabulden sonra açılır.
- **Kanıt doğrulama:** Adaptörün kanıtı da onchain'de doğrulanabilir. Reclaim'in verifier programına CPI yapılır, TEE kanıtı da aynı şekilde doğrulanır.

## 8. Hackathon MVP'si (40 saat)
- **Adaptör 1, imzalı belge:** e-Arşiv ve e-Fatura XML ile XAdES doğrulaması. Kategoriler: alışveriş ve enerji. Demo için sahibinin kendi gerçek faturaları.
- **Adaptör 2, zkTLS:** Reclaim ile tek bir sağlayıcı, ek hedef olarak. Bu "her türlü veri" vizyonunu canlı olarak gösterir.
- **Modlar:** Kohort içgörüsü (tamamen) ve izinli katılım (demo senaryosu: sentetik tahlil verisiyle araştırma ön taraması, açıkça "demo veri" diye etiketli).
- **Program:** kayıt, nullifier, rıza, sorgu escrow'u, Merkle claim, davet kabulü.
- **Ödüller:** Best App Overall, Türkiye, Agentic, Firecrawl, Supabase. Pollar ile TL'ye çevirme ek hedef.

## Kaynaklar
- [Reclaim Protocol, Solana](https://solanacompass.com/projects/reclaim-protocol), [reclaim-solana crate](https://docs.rs/crate/reclaim-solana/0.1.0/source/Cargo.toml.orig), [Reclaim JS SDK](https://app.unpkg.com/@reclaimprotocol/js-sdk@5.8.2/files/README.md)
- [Strava API kısıtları (TechRepublic, 2026)](https://www.techrepublic.com/article/news-strava-api-scraping-crackdown/), [road.cc (2024)](https://road.cc/content/news/strava-users-cant-publicly-share-data-third-party-apps-311329)
- [Apple HealthKit gizlilik kuralları](https://developer.apple.com/documentation/healthkit/protecting-user-privacy.md), [MobiHealthNews](https://www.mobihealthnews.com/news/apple-bans-developers-selling-healthkit-data-ad-platforms)
- [e-Nabız kılavuzu](https://enabiz.gov.tr/document/KILAVUZ_.pdf), [e-Nabız tahlil indirme](https://www.e-yasamrehberi.com/e-devlet/e-nabiz-giris-sifre.html)
- [e-Devlet belge doğrulama](https://www.e-yasamrehberi.com/e-devlet/e-devlet-belge-dogrulama.html), [Barkodlu SGK dökümü](https://www.yenibiris.com/blog/sgk-hizmet-dokumu/)
- Fizibilite raporundaki diğer kaynaklar: `FIZIBILITE.md`
