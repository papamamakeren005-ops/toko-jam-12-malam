# toko-jam-12-malam

Drama fantasi paper-cut sinematik vertikal — **TOKO YANG HANYA BUKA JAM 12 MALAM**.

Sebuah toko misterius yang hanya buka di tengah malam. Penjaga toko tua, pelanggan muda, dan dua karakter — Arman dan Laras — dalam sebuah drama fantasi berdurasi sekitar **35 menit**, divisualkan sebagai diorama paper-cut berlapis yang sinematik, khusus untuk layar ponsel.

<img src="docs/img/hero.jpg" width="360" alt="Toko yang hanya buka jam 12 malam — gambar konsep">

<img src="docs/img/demo.gif" width="270" alt="Cuplikan demo: slow push-in ke toko di tengah malam">

*Cuplikan demo 6 detik: slow push-in ke toko, lampion berkedip, hujan sebagai lapisan terpisah.*

## Format

| Item | Nilai |
| --- | --- |
| Orientasi | Portrait native 9:16 |
| Resolusi | 1080 × 1920 px |
| Frame rate | 30 fps |
| Durasi | ± 35 menit (drama, bukan explainer) |
| Gaya visual | Vertical Cinematic Paper-Cut Fantasy Drama |
| Teknik | Digital Layered Cut-Paper Collage, 2D Cut-Out Animation |
| Suara | Narasi + dialog Bahasa Indonesia (TBD) |
| Naskah | **TBD — belum diterima** |

## What is in the box

| Bagian | Isi |
| --- | --- |
| `CONCEPT.md` | Master prompt visual lengkap, konsep 4 adegan, sistem safe-frame, prinsip adaptasi |
| `docs/VISUAL-GUIDE.md` | Panduan gaya visual: palet, lapisan kertas, pencahayaan, komposisi vertikal |
| `skills/` | 9 skill kerja drama paper-cut (router, setup, strategy, hook, script, storyboard, voice, build, qa) |
| `library/papercut/CATALOG.md` | Katalog gerakan kamera, transisi, backdrop, props, dan film-look |
| `examples/prompts.md` | Contoh prompt untuk membangkitkan adegan dan gambar konsep |
| `examples/scene-01-gang-tengah-malam.md` | Shot list adegan pembuka (Adegan 1) |
| `LICENSE` | MIT (2026, Deva) |

![Delapan backdrop cerita](docs/img/backdrops.jpg)

*Delapan backdrop: gang tengah malam, interior toko, meja penjaga, rak benda ajaib, pintu lampion, jalan hujan, ruang belakang, fajar.*

## Cara memakai

Repo ini adalah **kerangka konsep dan produksi**, bukan kode. Alur kerjanya:

1. **Baca `CONCEPT.md`** — pahami master prompt visual dan konsep 4 adegan.
2. **Baca `docs/VISUAL-GUIDE.md`** — patuhi palet, lapisan, dan aturan komposisi.
3. **Ikuti skill di `skills/`** secara berurutan: `papercut-drama` (router) → `papercut-strategy` → `papercut-hook` → `papercut-script` → `papercut-storyboard` → `papercut-voice` → `papercut-build` → `papercut-qa`.
4. **Cek katalog** di `library/papercut/CATALOG.md` setiap kali memilih gerakan kamera, backdrop, atau props — katalog ini yang menjaga konsistensi visual antar adegan.
5. **Naskah lengkap masih TBD.** Sampai naskah diterima, jangan mengarang plot, dialog, atau backstory di luar 4 konsep adegan yang tercatat di `CONCEPT.md`.

## Prinsip yang tidak boleh dilanggar

- **Portrait native 9:16.** Jangan pernah membuat komposisi landscape lalu memotongnya (crop) menjadi vertikal.
- **Tokoh utuh.** Kepala, tangan, kaki, dan benda cerita harus terlihat penuh di dalam safe-frame.
- **Drama, bukan explainer.** Ambil sistem visualnya (paper-cut berlapis), bukan gaya penceritaan explainer 25–30 detik. Ini drama 35 menit: tempo lambat, shot bervariasi, emosi lewat bahasa tubuh.
- **Satu frame vertikal untuk dialog.** Adegan dialog memakai medium shot, close-up, dan over-the-shoulder — bukan wide shot terus-menerus, karena wajah akan terlalu kecil di layar ponsel.

## Struktur folder

```
toko-jam-12-malam/
├── README.md
├── CONCEPT.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── VISUAL-GUIDE.md
│   └── img/
│       ├── hero.jpg
│       ├── demo.gif
│       └── backdrops.jpg
├── skills/
│   ├── papercut-drama/SKILL.md      # router — skill mana yang dipakai
│   ├── papercut-setup/SKILL.md
│   ├── papercut-strategy/SKILL.md
│   ├── papercut-hook/SKILL.md
│   ├── papercut-script/SKILL.md
│   ├── papercut-storyboard/SKILL.md
│   ├── papercut-voice/SKILL.md
│   ├── papercut-build/SKILL.md
│   └── papercut-qa/SKILL.md
├── library/
│   └── papercut/
│       └── CATALOG.md
└── examples/
    ├── prompts.md
    └── scene-01-gang-tengah-malam.md
```

## Roadmap

- [x] Kerangka repo: konsep, skill, katalog, panduan visual
- [ ] Naskah lengkap (TBD — menunggu Deva)
- [ ] Bible karakter (penjaga toko, pelanggan muda, Arman, Laras)
- [ ] Storyboard per adegan
- [ ] Desain suara dan narasi
- [ ] Library Remotion (menyusul bila dibutuhkan untuk produksi)
- [ ] Produksi per adegan + QA
- [ ] Finalisasi dan verifikasi

## Lisensi

MIT — lihat `LICENSE`. © 2026 Deva.
