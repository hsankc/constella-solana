# SETUP1 — Solana araçlarını Windows'a kur (Codex)

Sadece kurulum. Proje koduna dokunma. Yönetici (UAC) isteyen adımı atla ve raporla. Sırrı (anahtar dosyası içeriği) asla yazdırma.

1. Mevcut durumu yaz: `rustc --version`, `cargo --version`, `node --version`, `solana --version`, `anchor --version`.
2. Solana CLI (resmi Anza): `https://release.anza.xyz/stable/agave-install-init-x86_64-pc-windows-msvc.exe` dosyasını `%TEMP%\agave-setup\` içine indir ve `... stable` ile çalıştır. Kurulum yolunu kullanıcı PATH'ine ekle (`%USERPROFILE%\.local\share\solana\install\active_release\bin`) ve yeni oturumda `solana --version` ile doğrula.
3. Anchor (resmi): `cargo install --git https://github.com/solana-foundation/anchor avm --force`, sonra `avm install latest` ve `avm use latest`. `anchor --version` ile doğrula.
4. `solana config set --url devnet`.
5. Deneme derlemesi (repo DIŞINDA): `%TEMP%\anchor-smoke` içinde `anchor init smoke --no-git` ve `anchor build`. Başarılı mı, hata ne? (Windows'ta `cargo build-sbf` sorun çıkarabilir; sorunu kısa raporla, düzeltmek için en fazla 2 deneme.)
6. `collab/HANDOFF.md`'ye 8 satırı geçmeyen not: kurulan sürümler, PATH, deneme derlemesi sonucu, kalan sorunlar.
