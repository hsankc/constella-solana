# Constella analizi (asıl proje) ve Solana için yeniden tasarım

**Kaynak:** `OneDrive/Belgeler/CANİ`, GitHub'da `hsankc/Constella`.
- Yerel `main` dalı GitHub'la aynı: 2 commit, 2–3 Haziran 2026.
- Yerelde fazladan olanlar: pitch materyalleri ve `package.json` değişikliği. Henüz commit edilmedi.

**Boyut:** yaklaşık 19 bin satır.
- Arayüz: `App.tsx` 2.200 satır, CSS 7.000 satır.
- Diğer parçalar: backend, Chrome eklentisi, Soroban sözleşmesi, ML betikleri, testler ve 30 doküman.

(`ANALIZ-ESKI-KOPYA.md`, masaüstündeki Mayıs tarihli eski kopyanın analizidir; bu projeyle karıştırılmamalı.)

## 1. Ne yapıyor
Constella izinli bir veri kooperatifi. Akış şöyle:
1. Chrome eklentisi, kontrollü demo mağazasındaki ürünlerin `data-*` meta verisini (kategori, aksiyon, fiyat aralığı) yerelde toplar.
2. Kullanıcı aktarma tuşuna basınca veriler tek kullanımlık bir kodla backend'e gider.
3. Backend geçici bir profil çıkarır, gizlilik incelemesini yapar ve random forest modeliyle gerçeklik puanı verir.
4. Bu çıktılardan bir "içgörü kapsülü" oluşturulur ve **Stellar testnet'teki canlı Soroban kaydına** yazılır. Sözleşme 3 Haziran'da deploy edilmiş ve explorer'da işlemleri görünüyor.
5. Alıcı Freighter ile XLM öder.
6. Ödeme Horizon üzerinden doğrulanır ve HTTP 402 kapısı açılır.
7. Alıcı toplu raporu ve dosyayı (dossier) görür.
8. Ödeme payı sözleşmede `PayoutRecorded` olayı olarak kaydedilir.

## 2. Ne gerçek, ne değil
README'deki "iddia edilmeyenler" bölümü dürüst; aşağıdaki tablo bunu kodla karşılaştırıyor.

| Konu | Durum |
|---|---|
| Soroban kaydı | **Gerçek ve canlı (testnet).** Kapsül, erişim ve ödeme payı kayıtları var. `soroban_poseidon` ile gerçek Poseidon commitment ve doğrulama fonksiyonu var. Testler yazılmış. |
| Kapsülü zincire kim yazıyor | Çoğu zaman **backend operatörü** (`anchor_capsule`, operatörün yetkisiyle). Katkıcının kendisinin imzaladığı yol (`register_capsule`) da var. |
| Erişim izni | `grant_access` operatörün yetkisiyle çalışıyor. Ödeme hash'ini sözleşmeye operatör veriyor, yani ödemenin gerçekten yapıldığını sözleşme değil operatör onaylıyor. |
| Ödeme | Freighter ile gerçek XLM testnet ödemesi yapılıyor ve Horizon ile doğrulanıyor. |
| Katkıcıya ödeme | **Gerçek transfer yok.** Sadece kayıt ve "hazırlanmış ödeme partisi" var. README de bunu kabul ediyor. |
| Ajanlar | **Kurala dayalı, LLM yok.** İzinli aksiyon listesi ve limitler gibi korumalar iyi tasarlanmış ama "yapay zekâ" kısmı zayıf. |
| Gerçeklik modeli | Gerçek bir random forest; Kaggle verisi ve bozulmuş örneklerle eğitilmiş. "Kanıt değil, sinyal" olarak sunuluyor. |
| Veri kaynağı | **Sadece kendi demo mağazası.** Eklenti gerçek sitelerden veri almıyor; bu bilinçli bir güvenlik kararı. Ama bu yüzden gerçek dünyada veri arzı şimdilik varsayım. |
| Ham veriyi kim görüyor | **Backend görüyor:** normalize edilmiş olayları alıp işliyor. Yani operatöre güven gerekiyor. |
| ZK | ZK iddia edilmiyor. Sadece commitment ve seçici ifşa (selective disclosure) var. Dürüst. |

## 3. Güçlü yanlar
- Stellar sürümüne göre olgun bir ürün: canlı sözleşme, testler, gerçek ödeme, eklenti, ML modeli, Türkçe arayüz, jüri rehberi ve pitch materyalleri.
- Gizlilik sınırları net ve dürüst anlatılmış. Jüri dürüstlüğü sever.
- "Ham veri değil, lisanslı içgörü" mesajı güçlü.

## 4. Zayıf yanlar (Solana sürümünde düzeltilecekler)
1. **Operatöre güven.** Backend olayları görüyor, kapsülü zincire yazıyor, erişimi açıyor ve ödeme hash'ini veriyor. Zincir sadece "kayıt defteri" olarak kullanılıyor.
2. **Katkıcıya para gitmiyor.** Kooperatif vaadinin en önemli parçası eksik.
3. **Veri arzı sadece demo mağazası.** "Gerçek hayatta veri nereden gelecek?" sorusunun cevabı yok.
4. **Ajanlarda LLM yok.** Dev3pack'in Agentic track'i "yapay zekâ ve Solana ikisi de gerçek iş yapsın" diyor.
5. **Tek kapsül satışı.** Bir kişinin alışveriş ilgisinin değeri düşük. Kooperatifin gücü, birçok kişinin verisini birlikte satabilmesi.
6. **Kural riski.** Proje bir Stellar hackathonu için yapıldı. Dev3pack sadece "kendi Solana projeni" önceden yazılmış kod olarak kabul ediyor. Bu yüzden **Solana sürümü sıfırdan yazılmalı.** README'de "fikir ve tasarım önceki Stellar projemden geliyor, kodun tamamı hackathonda yazıldı" diye açıkça belirtilmeli.

## 5. Solana için yeni mantık

| Konu | Stellar sürümü | Solana sürümü |
|---|---|---|
| Ham veriyi kim görüyor | Backend | **Hiç kimse.** Eklenti olayları TEE'nin açık anahtarıyla şifreler. Profil çıkarma, gizlilik incelemesi ve model puanı Solana Confidential Compute'un içinde çalışır; çıkan kanıt onchain'de doğrulanır. |
| Satılan şey | Tek kapsül | **Kohort içgörüsü:** "Bu hafta elektroniğe ilgi duyan 25–35 yaş grubunda fiyat aralığı dağılımı" gibi. En az k katkıcı şartı (k-anonimlik) aranır. |
| Para akışı | XLM operatöre gidiyor, ödeme payı sadece kayıt | Alıcının USDC'si **emanet hesabına (PDA escrow)** girer. Kanıtlı rapor gelince program **katkıcılara oransal olarak otomatik öder**, protokol ve ajan ücretlerini de onchain keser. |
| Kapsülü zincire kim yazıyor | Operatör | Katkıcı kendi cüzdanıyla imzalar. Ücreti sponsorlanan işlem sayesinde katkıcının SOL'ü olması gerekmez (Pollar ya da fee payer). |
| Rıza | Lisans hash'i | Rıza metni offchain mesaj imzalamayla imzalanır, geri alma (revoke) onchain yapılır ve sonraki sorgulara katılım engellenir. |
| Ajanlar | Kurala dayalı | **Claude ajanları**, ham veriyi görmeden çalışır: (1) Alıcının düz cümlesini izinli bir sorgu tanımına çevirir. (2) Gizlilik bekçisi kişiyi ele verecek kadar dar sorguları reddeder. (3) Ajan alıcılar: başka yapay zekâ ajanları x402 ile istek başına içgörü satın alabilir. |
| Veri arzı | Sadece demo mağazası | Eklenti sadece ürün sayfasının adresini ve aksiyonu alır, sayfa içeriğine dokunmaz. Kategori ve fiyat aralığı, **Firecrawl ile o ürünün herkese açık sayfasından** çıkarılır. Böylece gerçek sitelerde de çalışır. URL'ler sadece TEE içinde işlenir. |

**Yeni Solana sürümünün girdiği ödüller:** Best App Overall, Agentic, Firecrawl, Pollar (ödeme ya da giriş için kullanırsak), Supabase (kullanırsak), Türkiye track'i.

## 6. 40 saatlik MVP
1. **Anchor programı (Claude yazar):** katkıcı kapsülü (PDA), rıza ve geri alma, kohort sorgusu açma (USDC emaneti), kanıtlı sonuç teslimi, oransal ödeme, talep etme (claim). Ayrıca testler.
2. **Hesaplama worker'ı:** TEE SDK'sı çalışırsa enclave içinde. Çalışmazsa önce imzalı worker, TEE "sırada" olarak gösterilir.
3. **Claude ajanları:** sorgu çevirici ve gizlilik bekçisi.
4. **Eklenti:** sıfırdan yazılır, adres ve aksiyon toplar. Firecrawl ile zenginleştirme yapılır.
5. **Web (Codex yapar):** katkıcı, alıcı ve kanıt ekranları.
6. **Demo:** 10 katkıcı, bir alıcı sorusu, kanıtlı rapor ve 10 cüzdana dağıtılan USDC.

**Kapsam dışı:** ana ağ, ZK kanıtları, gerçek mağaza ortaklıkları.

## 7. Sahibine açık sorular
- İsim Constella olarak kalsın mı?
- Eski arayüzün görsel dili korunsun mu? Kod kopyalanmaz, sadece tasarım fikri alınır.
- İlk veri kategorisi yine alışveriş ilgisi mi olsun?
