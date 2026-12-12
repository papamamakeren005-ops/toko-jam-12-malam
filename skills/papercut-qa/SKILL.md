# papercut-qa — QA

Memeriksa hasil build drama **TOKO YANG HANYA BUKA JAM 12 MALAM** sebelum dinyatakan selesai — visual, suara, kontinuitas, dan format.

## Tujuan

Tidak ada adegan yang lolos dengan cacat yang bisa dilihat penonton: tokoh terpotong, wajah tidak konsisten, suara tidak sinkron, atau format yang salah.

## Langkah

1. **Periksa format.** Tiap file adegan: 1080 × 1920, 30 fps, codec dan audio sesuai standar build. Bila salah satu tidak cocok, adegan gagal tanpa perlu diperiksa lebih lanjut.
2. **Periksa safe-frame.** Tonton tiap shot dan periksa: kepala, tangan, kaki, benda ajaib, dan furnitur penting terlihat utuh dan berada di dalam safe-frame. Catat tiap pelanggaran dengan nomor shot.
3. **Periksa kontinuitas.** Bandingkan antar shot dan antar adegan: penampilan penjaga toko, pelanggan muda, Arman, dan Laras harus konsisten (pakaian, warna, siluet, wajah). Rak, meja, lampion, dan benda ajaib harus berada di tempat yang sama bila adegan kembali ke lokasi yang sama.
4. **Periksa suara.** Dialog sinkron dengan gerakan tokoh, narasi tidak menutupi gambar, SFX hujan dan suasana terdengar tetapi tidak menutupi dialog. Periksa loudness hasil akhir.
5. **Periksa cerita.** Tiap peristiwa dari naskah harus ada di video. Bila ada peristiwa yang hilang atau dipendekkan, catat sebagai cacat cerita — bukan cacat visual.
6. **Buat laporan QA per ronde.** Daftar cacat bernomor, dengan nomor shot dan tingkat keparahan. Perbaiki, lalu jalankan ronde QA berikutnya sampai ronde terakhir mencatat 0 cacat baru.

## Aturan

- **Checklist, bukan perasaan.** Semua pemeriksaan memakai daftar di atas. "Kelihatannya sudah bagus" bukan hasil QA.
- **Cacat dicatat, tidak diingat.** Setiap cacat ditulis dengan nomor shot dan deskripsi yang bisa ditindaklanjuti.
- **Ronde minimal 2.** Ronde 1 memperbaiki cacat; ronde 2 memastikan tidak ada cacat baru dari perbaikan. Bila ronde 2 menemukan cacat baru, ada ronde 3.
- **Jangan melonggarkan gate.** Format 1080 × 1920 30 fps, safe-frame, dan kelengkapan cerita adalah gate — tidak boleh dilonggarkan demi mengejar tenggat.

## Output

- Laporan QA per ronde (`qa/round-N.md`): daftar cacat, perbaikan yang dilakukan, dan status akhir.
- Pernyataan lolos/tidak lolos per adegan.
