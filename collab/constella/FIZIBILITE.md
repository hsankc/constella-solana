# Constella fizibilite raporu (27 Kasım 2026)

**Soru:** Constella gerçekten yapılabilir mi? Hangi parçası çalışır, hangisi çalışmaz?
**Yöntem:** Kritik her parça için web araştırması. Kaynaklar en sonda.

## 1. Bulgular: hangi parça yapılabilir

| Parça | Sonuç | Neden |
|---|---|---|
| **Tarayıcı eklentisinin alışveriş verisini toplayıp satması** | ❌ **Gerçek hayatta mümkün değil** | Chrome Web Store'un "Limited Use" politikası kullanıcı verisini veri brokerlarına ya da bilgi satıcılarına **satmayı ve aktarmayı açıkça yasaklıyor.** Temmuz 2026'da kurallar sıkılaştı: eklenti tek bir amaca yönelik olmalı, uygulama 1 Ağustos 2026'da başladı. Benzer bir eklenti olan Swash (veri birliği) sadece Firefox'ta kalmış ve listede yaklaşık 585 kullanıcısı görünüyor. Demo için paketlenmemiş eklenti çalışır, ama ürün olarak dağıtılamaz. |
| **Kullanıcı verisinin sahte ya da bot olması** | ⚠️ v1'in en büyük mantık açığı | İstatistiksel model sadece "sinyal" verir. Kullanıcı script ile sahte gezinti üretebilir ya da çok sayıda cüzdan açabilir (sybil saldırısı). Solana'da canlı bir "tek insan" kanıtı da yok: Civic Pass'in Temmuz 2025'te kapandığı bildiriliyor, Humanship ID ise kapalı beta. |
| **Solana Confidential Compute (TEE)** | ⚠️ Var ama erken | 13 Kasım 2026'da devnet beta olarak çıktı ve denetlenmedi. Intel TDX ve AMD SEV-SNP destekliyor. Rust ve TS SDK'sı, onchain doğrulama programı ve Docker imajı var. **Ancak çalıştırmak için TDX ya da SEV-SNP destekli bir bulut sunucusu gerekiyor.** Bu, kurulum ve ücret demek. 40 saatte gerçek TEE riskli. |
| **KVKK** | ✅ Doğru kurulursa mümkün | Gerçekten anonimleştirilmiş veri KVKK kapsamı dışında sayılır (genel hukuk yorumu). Kişisel veri işlenirken açık rıza gerekir. Kurul'un 2026/347 sayılı ilke kararına göre **aydınlatma metni ile açık rıza metni ayrı ayrı** hazırlanmalı. Kohort ve diferansiyel gizlilik çıktıları anonim veri sayılmaya en uygun çıktılar. |
| **Pazar (alıcı var mı)** | ✅ Kanıtlanmış | **Fetch Rewards** fiş taraması karşılığında kullanıcılara ödül veriyor. Mart 2025'te aylık 12,5 milyon aktif kullanıcısı vardı ve satın alma içgörülerini markalara satıyor. Eylül 2025'te markaların harcama verisine yapay zekâyla soru sorduğu **FAST** platformunu çıkardı; bizim "Sorgu Ajanı" fikrinin aynısı. NielsenIQ 2022'de Fetch'e yatırım yaptı. **Alışveriş sinyali satmak değil, fiş ya da satın alma verisi satmak gerçek bir iş.** |
| **Merkle ile ödeme dağıtımı, USDC escrow, Ed25519 doğrulama** | ✅ Standart | Solana'da yaygın olarak kullanılan desenler. |
| **Diferansiyel gizlilik (DP) ve k-anonimlik** | ✅ Kolay | Birkaç fonksiyonluk iş. |

## 2. Asıl öneri: veri kaynağını değiştir, **doğrulanmış e-Arşiv faturaları**

Türkiye'de internetten yapılan satışlarda e-Arşiv fatura kesiliyor. Bu faturaların özellikleri:
- **UBL-TR XML** formatında oluyorlar.
- Satıcının **mali mührü** (tüzel kişi) ya da **e-imzası** (şahıs firması) ile imzalanıyorlar. Alıcı imzayı doğrulayabiliyor ("Mali Mühür Doğrulandı").
- Her faturanın benzersiz bir **ETTN** numarası var. GİB'in e-Arşiv sorgulama ekranı **şifresiz ve herkese açık**; fatura no, ETTN ve tutarla sorgulanıyor.

**Bu değişiklik v1'in temel sorunlarını çözüyor:**

| v1 sorunu | e-Arşiv ile çözüm |
|---|---|
| Chrome mağaza politikası | Eklentiye gerek kalmıyor. Kullanıcı kendi faturasını kendisi yüklüyor. |
| Sahte veri | Satıcının mali mührü doğrulanıyor. **Sahte fatura üretmek kriptografik olarak mümkün değil.** |
| Aynı veriyi iki kez satma | ETTN'nin hash'i onchain'de nullifier olarak tutuluyor. Aynı fatura ikinci kez gönderilemiyor. |
| Sybil saldırısı | Ödeme fatura başına yapılıyor. Sahte katkı için gerçek alışveriş yapmak gerekiyor, bu da saldırıyı ekonomik olarak anlamsız kılıyor. |
| Verinin değeri düşük | Gerçek satın alma verisi (ürün, tutar, mağaza, tarih) markalar için çok değerli. Fetch'in modeli bunu gösteriyor. |
| "Neden Türkiye" sorusu | e-Arşiv Türkiye'ye özgü bir sistem. Kurucu-pazar uyumu ve Türkiye track'i için güçlü bir cevap. |

**Belirsiz kalan nokta (doğrulanması lazım):** Tüketici her alışverişte faturanın **XML dosyasını** kolayca alabiliyor mu? Bazı siteler sadece PDF ya da görüntüleme linki gönderiyor. Bunun için yedek planlar:
- PDF'ten fatura no, ETTN ve tutarı okuyup GİB'in herkese açık sorgusuyla doğrulamak. Sayfada CAPTCHA varsa bu yol otomatik olarak kullanılamaz; CAPTCHA aşılmaz.
- Demo için sahibinin kendi gerçek faturaları kullanılır.

## 3. Çıkarılacak, değişecek ve eklenecek özellikler

**Çıkarılacak:**
- Alışveriş sinyali toplayan Chrome eklentisi (politika engeli).
- "Poseidon/ZK" iddiaları (gerekli değil).
- v1'deki operatörün kapsül yazması, erişim açması ve ödeme hash'i girmesi. Bunların hepsi artık programın içinde.

**Değişecek:**
- Gerçeklik modeli ana koruma olmaktan çıkıyor, yerini **mali mühür doğrulaması** alıyor. Model sadece anomali kontrolü yapacak: aynı kişiden olağandışı sık fatura gelmesi ya da tutar tuhaflığı gibi.
- Satılan şey: **kohort harcama içgörüsü.** Örnek: "İstanbul'da bu ay küçük ev aletlerinde marka payları ve ortalama sepet tutarı".

**Eklenecek:**
1. Fatura yükleme ekranı (XML ya da PDF).
2. TEE ya da imzalı worker içinde:
   - XAdES imza doğrulaması.
   - Kişisel bilgilerin atılması: ad, TCKN ve adres silinir, sadece il kalır.
   - Ürün satırlarının kategorilendirilmesi: Claude ya da Firecrawl ürün adını görür, kimin aldığını görmez.
3. ETTN nullifier'ı onchain.
4. Sorgu Ajanı (Fetch FAST'in yapay zekâ ve onchain karşılığı), Gizlilik Bekçisi ve Rapor Ajanı.
5. Merkle ile USDC ödemesi. İsteğe bağlı olarak **Pollar** üzerinden TL'ye çevirme: Pollar yerel ödeme kanallarını destekliyor ve kendi ödülü var.

## 4. TEE konusunda dürüst plan
- **Hackathon MVP:** "İmzalı worker" modu. Worker'ın anahtarı programda kayıtlı, sonuçları imzalıyor. Arayüz TEE'ye hazır, ama gerçek TEE kanıtı **sırada** diye açıkça etiketleniyor.
- **Ek hedef:** GitHub Student Pack'teki Azure kredisiyle TDX destekli bir sunucu bulunabilirse Nito'nun Docker imajı denenebilir. Öğrenci aboneliğinde bu sunucuların açık olup olmadığı doğrulanmadı.

## 5. Sonuç
- **Mevcut haliyle** (eklentiyle alışveriş sinyali satmak) ürün olarak **yapılamaz**: Chrome politikası izin vermiyor ve sahte veri sorunu çözülemiyor.
- **e-Arşiv faturasıyla yeniden tasarlanırsa** yapılabilir, pazarı kanıtlanmış ve Türkiye'ye özgü bir ürün olur. Hackathon için 40 saatte bir MVP çıkar; tek eksik gerçek TEE, o da "sırada" olarak gösterilir.

## Kaynaklar
- [Chrome Web Store 2026 politika güncellemesi](https://developer.chrome.com/blog/cws-policy-updates-2026), [Limited Use](https://developer.chrome.com/docs/webstore/program-policies/limited-use/)
- [Swash (Firefox)](https://addons.mozilla.org/firefox/addon/swash/)
- [Solana Confidential Compute (Solana Compass)](https://solanacompass.com/news/solana-foundation-and-nito-launch-solana-confidential-compute-on-devnet-to-verify-private-ai-onchain), [Crypto Briefing](https://cryptobriefing.com/solana-foundation-confidential-compute-trynitoai/), [Analytics Insight](https://www.analyticsinsight.net/news/solana-unveils-private-ai-toolkit-with-intel-and-amd-hardware-support-on-devnet)
- [KVKK 100 soru](https://www.kvkk.gov.tr/Icerik/4239/100-Soruda-Kisisel-Verilerin-Korunmasi-Kanunu), [2026/347 ilke kararı](https://www.alomaliye.com/2026/03/24/kvkkdan-yeni-ilke-karari-acik-riza-metni-ile-aydinlatma-metni-artik-ayri-duzenlenmeli/)
- [Civic Pass durumu (Solana Compass)](https://solanacompass.com/projects/civic), [Humanship ID](https://solanacompass.com/projects/humanship-id)
- [Fetch iş modeli](https://fourweekmba.com/how-does-fetch-rewards-make-money/), [FAST by Fetch](https://business.fetch.com/newsroom/introducing-fast-by-fetch), [NielsenIQ yatırımı](https://www.businesswire.com/news/home/20220407005676/en/NielsenIQ-Announces-Strategic-Investment-in-Fetch-Rewards-the-Nation%E2%80%99s-Leading-Consumer-Rewards-App)
- [e-Arşiv sorgulama (Paraşüt)](https://www.parasut.com/blog/e-fatura-e-arsiv-sorgulama-islemi-nasil-yapilir), [FaturaPort rehberi](https://faturaport.com/blog/e-fatura/fatura-sorgulama-nedir-e-fatura-ve-e-arsiv-sorgulama-rehberi), [e-Fatura/e-Arşiv özeti](https://lookuptax.com/docs/einvoicing/e-fatura-e-arsiv-einvoicing-turkey)
