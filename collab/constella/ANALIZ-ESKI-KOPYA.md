# Constella analizi (Stellar sürümü) ve Solana için yeniden tasarım

**İncelenen kopya:** `Masaüstü/Bussiness/blockchain/constella`. Bu, Supabase entegrasyonu olan ve daha çok dosya içeren güncel kopya.
- Git reposu var ama hiç commit yok ve uzak repo (remote) tanımlı değil, o yüzden GitHub linki bulamadım.
- Kodun büyüklüğü dokümanlarla birlikte yaklaşık 5.100 satır: Express API, React web, Abacus, crypto paketleri, 3 Soroban sözleşmesi ve 9 doküman.

## 1. Ne yapıyor
Veri sahibi veri yükler (örnek veri, CSV ya da JSON). Ardından:
1. Abacus veriyi analiz eder: kategori, kişisel bilgi (PII) taraması, istatistik, kalite puanı ve fiyat önerisi.
2. Veri AES-256-GCM ile şifrelenip Supabase'e konur.
3. Commitment ve nullifier Soroban'a kaydedilir.
4. Veri sahibi bir ilan açar.
5. Alıcı satın alır.
6. Sunucu veriyi çözüp toplu bir rapor üretir ve alıcıya sadece raporu gösterir.
7. Veri sahibinin bakiyesine alacak yazılır.

## 2. Ne gerçek, ne değil

| İddia (dokümanda) | Koddaki gerçek durum |
|---|---|
| Kayıtlar Soroban'da tutuluyor | `.env` dosyasında 3 sözleşme ID'si dolu, yani testnet'e deploy edilmiş olabilir. Ama API zincirde hata alırsa sessizce **simüle makbuza** düşüyor (`createSimulatedReceipt`). |
| Poseidon ve BN254 ile ZK commitment | Kodda **SHA-256** kullanılıyor, Poseidon "ileride" olarak işaretli. **Hiç ZK kanıtı yok**, sadece hash var. |
| Ödeme onchain | `marketplace.purchase_listing` ödenen tutarı kontrol ediyor ama **token transferi yapmıyor**. `revenue_split`'te alacağı admin (yani sunucu) yazıyor. Para akışı onchain değil, sunucuya güvene dayanıyor. |
| Cüzdan imzası | `freighter_mock_signature_...`: imza **taklit**. |
| Abacus bir "AI agent" | Abacus aslında kurallar, regex ve istatistikten oluşuyor. LLM yok; OpenAI ile açıklama üretme kısmı "sonra yapılacaklar" listesinde. |
| "Ham veri kimseye görünmez" | **Sunucu anahtarları tutuyor, veriyi çözüyor ve raporu kendisi üretiyor.** Yani platform işletmecisi herkesin ham verisini görebiliyor. |
| Sahte veriye karşı koruma | Sadece istatistiksel bir "gerçeklik puanı" var, garanti yok. Tehdit modeli dokümanı da bunu kabul ediyor. |
| Passkey, x402 | x402 "hazır, yerel yedekte çalışıyor" durumunda, yani yazılmış ama devrede değil. |

## 3. Güçlü yanlar
- Problem tanımı net ve vizyon güçlü: kullanıcı verisinden kullanıcı da para kazansın.
- "Ham veri satılmaz, sadece toplu rapor satılır" kuralı doğru bir tasarım kararı.
- Tehdit modeli düşünülmüş ve dürüst; artık riskler (residual risk) yazılmış.
- Nullifier ile aynı verinin iki kez satılmasını engelleme fikri iyi.
- Arayüz akışı ve demo senaryosu hazır.

## 4. Zayıf yanlar (jüri bunları sorar)
1. **Gizlilik iddiası ile mimari çelişiyor.** Sunucu her şeyi görüyor, yani "bize güvenin" modeli. En büyük açık bu.
2. **Tek bir kapsül satmak hem az değerli hem riskli.** Tek bir kişinin uyku verisinin ticari değeri düşük. Üstelik "nadir bir desen" kişiyi ele verebilir; tehdit modelindeki T1 maddesi de bunu söylüyor.
3. **Para ve imza akışı onchain değil.** Blokzincir şu an sadece bir kayıt defteri gibi kullanılıyor.
4. **Talep tarafı belirsiz.** "Sağlık şirketleri alır" deniyor ama hangi soruya, kaça cevap aldıkları tanımlı değil.
5. **Abacus'a "AI agent" demek zor.** Agentic track jürisi buna takılır.
6. **Yasal çerçeve eksik.** KVKK ve GDPR açısından açık rıza ve veri sorumlusu kim, belli değil.
7. **Rakipler** (bilgim dahilinde, doğrulanmadı): Vana (kullanıcının sahip olduğu veri, veri DAO'ları, TEE ile katkı kanıtı); Solana'da Grass.

## 5. Solana için yeni mantık (kopya değil, yeniden tasarım)

**Ana fikir değişikliği:** "Tek kapsül satmak" yerine **"soruya cevap satmak"**. Alıcı veri satın almaz, bir soru satın alır: "İstanbul'da 25–35 yaş arası kişilerin ortalama uyku süresi kaç?" Bu soru en az N kişinin verisi üzerinde, donanım korumalı ortamın (TEE) içinde hesaplanır. Katkı veren herkese otomatik olarak pay ödenir.

| Konu | Eski (Stellar) | Yeni (Solana) |
|---|---|---|
| Kim veriyi görüyor | Sunucu | **Hiç kimse.** Veri TEE'nin açık anahtarıyla şifrelenir ve sadece TEE içinde çözülür (Solana Confidential Compute, devnet beta). |
| Kanıt | SHA-256 hash | TEE kanıtı onchain'de doğrulanır: bu rapor bu koddan çıktı, girdileri şu kapsüllerdi. |
| Satılan şey | Tek kapsül | Toplu sorgu, en az N kişilik (k-anonimlik) |
| Ödeme | Sunucu bakiyeye alacak yazıyor | Anchor programında **USDC emanet hesabı (escrow PDA)**. Para, kanıtlı rapor gelince katkı verenlere oransal dağıtılır ve platform ücreti onchain kesilir. |
| Aynı verinin tekrar satılması | Nullifier haritası | PDA'nın seed'i veri hash'inden türetilir, aynı veri iki kez kaydedilemez. |
| Rıza | Hash | Veri sahibi rıza metnini offchain mesaj imzalamayla imzalar. Rıza hash'i onchain'e yazılır, geri alma (revoke) da onchain. |
| Yapay zekâ | Kurallar ve regex | **Claude ile iki ajan.** (1) Sorgu ajanı alıcının düz cümlesini izin verilen bir sorgu tanımına çevirir. (2) Gizlilik ajanı sorgu çok dar mı diye kontrol eder ve kişiyi ele verebilecek sorguları reddeder. **Claude ham veriyi hiç görmez**, sadece şemayı ve toplu sonuçları görür. |
| Giriş ve ödeme deneyimi | Freighter (taklit imza) | Pollar SDK (sosyal giriş, ücreti sponsorlanan işlem) ya da Phantom. Pollar track'ine girer. |

**Solana'ya neden uygun:** TEE kanıtını onchain'de ucuza doğrulayan araç yeni çıktı. Mikro ödemeler kuruşlar tutuyor. Bir sorguda çok kişiye aynı anda pay dağıtmak (fan-out) da hızlı ve ucuz.

## 6. 40 saatlik MVP kapsamı
**Yapılacaklar:**
1. Anchor programı: kapsül kaydı (PDA), rıza ve geri alma, sorgu açma (USDC emaneti), TEE kanıtlı sonuç teslimi, oransal ödeme, talep etme (claim).
2. Hesaplama servisi: aggregate fonksiyonları. TEE SDK'sı çalışırsa enclave içinde, çalışmazsa önce imzalı worker olarak, TEE'si sonra eklenecek şekilde.
3. Claude ajanları: sorgu çevirici ve gizlilik bekçisi.
4. Web: veri sahibi ve alıcı ekranları, kanıt merkezi.
5. Demo: 12 örnek veri sahibi, bir alıcı sorusu, kanıtlı rapor, 12 cüzdana dağıtılan ödeme.

**Kapsam dışı:** gerçek cihaz entegrasyonları, ZK kanıtları, ana ağ.

## 7. Açık sorular (sahibine)
- Eski Stellar kodundan hiçbir şey kopyalanmayacak mı, yoksa arayüz tasarım dili korunabilir mi?
- İlk veri kategorisi ne olsun? Bence wellness: uyku, adım ve nabız.
- İsim Constella olarak kalsın mı?
