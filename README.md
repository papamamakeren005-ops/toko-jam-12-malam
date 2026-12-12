# toko-jam-12-malam

Drama fantasi paper-cut sinematik vertikal — **TOKO YANG HANYA BUKA JAM 12 MALAM**.

Sebuah toko misterius yang hanya buka di tengah malam. Lima pelanggan
datang, masing-masing kehilangan sesuatu yang bukan benda — keberanian,
kata maaf, mimpi, suara orang yang dicinta, dan nama sendiri. Di balik
meja kasir, penjaga toko ternyata **Arman**, ayah Laras, yang dulu
menyerahkan ingatannya tentang putrinya sendiri. Serial mini 6 episode,
**29:54**, divisualkan sebagai diorama paper-cut berlapis yang sinematik,
khusus untuk layar ponsel.

<img src="docs/img/hero.jpg" width="360" alt="Toko yang hanya buka jam 12 malam — gambar konsep">

<img src="docs/img/demo.gif" width="270" alt="Cuplikan demo: slow push-in ke toko di tengah malam">

*Cuplikan demo 6 detik: slow push-in ke toko, lampion berkedip, hujan sebagai lapisan terpisah.*

## Format

| Item | Nilai |
| --- | --- |
| Orientasi | Portrait native 9:16 |
| Resolusi | 1080 × 1920 px |
| Frame rate | 30 fps |
| Durasi | 29:54 (estimasi naskah: Prolog 01:53, Ep 1–5 ±3–4 menit, Ep 6 08:19, Epilog 02:49) |
| Gaya visual | Vertical Cinematic Paper-Cut Fantasy Drama |
| Teknik | Digital Layered Cut-Paper Collage, 2D Cut-Out Animation |
| Suara | Dialog multi-karakter Bahasa Indonesia (edge-tts: ArdiNeural + GadisNeural dengan variasi rate/pitch per tokoh; V.O. hanya di Epilog) |
| Naskah | **Diterima 12 Des 2026** — 32 adegan, 6 episode (lihat `CONCEPT.md` bagian 6) |

## What is in the box

| Bagian | Isi |
| --- | --- |
| `CONCEPT.md` | Master prompt visual lengkap, konsep 4 adegan, sistem safe-frame, prinsip adaptasi, struktur naskah + keputusan produksi |
| `docs/CHARACTER-BIBLE.md` | Bible karakter: 9 tokoh utama + pendukung, warna tetap, ciri khas, dan casting suara edge-tts |
| `docs/img/lineup.jpg` | Gambar lineup 9 tokoh utama (portrait 9:16) |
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
5. **Naskah sudah diterima.** Struktur, tokoh, dan benda ajaib tercatat di `CONCEPT.md` bagian 6 dan bible karakter di `docs/CHARACTER-BIBLE.md`. Jangan mengarang plot, dialog, atau backstory di luar naskah. Perhatian: papan nama toko di visual tertulis "TOKO YANG HANYA BUKA JAM 12 MALAM" (koreksi atas "TOKO YANG HILANG" di naskah), dan pelanggan Prolog adalah Arman muda.

## Prinsip yang tidak boleh dilanggar

- **Portrait native 9:16.** Jangan pernah membuat komposisi landscape lalu memotongnya (crop) menjadi vertikal.
- **Tokoh utuh.** Kepala, tangan, kaki, dan benda cerita harus terlihat penuh di dalam safe-frame.
- **Drama, bukan explainer.** Ambil sistem visualnya (paper-cut berlapis), bukan gaya penceritaan explainer 25–30 detik. Ini drama 29:54 (estimasi naskah): tempo lambat, shot bervariasi, emosi lewat bahasa tubuh.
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
│   ├── CHARACTER-BIBLE.md
│   └── img/
│       ├── hero.jpg
│       ├── demo.gif
│       ├── backdrops.jpg
│       └── lineup.jpg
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
- [x] Naskah lengkap (diterima 12 Des 2026 — 32 adegan, 6 episode, 29:54)
- [x] Bible karakter (9 tokoh utama + pendukung, casting suara)
- [ ] Uji dengar suara tiap tokoh (3 baris pertama sebelum produksi penuh)
- [ ] Storyboard per adegan
- [ ] Desain suara dan narasi (casting ditetapkan; uji dengar menyusul)
- [ ] Library Remotion (menyusul bila dibutuhkan untuk produksi)
- [ ] Produksi per adegan + QA
- [ ] Finalisasi dan verifikasi

## Lisensi

MIT — lihat `LICENSE`. © 2026 Deva.
