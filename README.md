# Constella — Solana

Kanıtlanabilir kişisel veri kooperatifi. Dev3pack Solana Hackathon (27–29 Kasım 2026).

> **Durum: hazırlık.** Proje kodu henüz yazılmadı. Kodlama sahibin "başla" komutuyla başlayacak.

## Şu an ne oluyor
- [Görev panosu](collab/TASKS.md): kim neyi yapıyor, hangi durumda.
- [Devir teslim notları](collab/HANDOFF.md): Codex'in bitirdiği işler.

## Plan belgeleri
- [Plan: roller, kullanım senaryoları, site haritası, fazlar](collab/constella/PLAN.md)
- [Teknik şartname: program, adaptörler, gizlilik, API](collab/constella/SPEC.md)
- [Vizyon v2](collab/constella/VIZYON.md)
- [Fizibilite](collab/constella/FIZIBILITE.md)
- [Eski Constella (Stellar) analizi](collab/constella/ANALIZ.md)
- [Hackathon kuralları ve kaynaklar](collab/DEV3PACK-SITE.md)

## Kurulum durumu
- Solana CLI 4.3.2 (devnet), Anchor 1.2.2, avm 1.2.2: kuruldu.
- Windows'ta Anchor deneme derlemesi linker hatası verdi; WSL Ubuntu ya da Solana Playground ile çözülecek.

## Kökeni
Constella ilk olarak Stellar üzerinde yapıldı ([hsankc/Constella](https://github.com/hsankc/Constella)). Bu depo Solana için sıfırdan yeniden yazımdır; hackathondan önce ve sırasında yapılan işler README'de ayrı yazılacak.

## Nasıl çalışıyoruz
Claude (lider) kritik kodu yazar ve her değişikliği inceler; Codex basit ve tekrarlı işleri yapar. Kurallar: [AGENTS.md](AGENTS.md).
