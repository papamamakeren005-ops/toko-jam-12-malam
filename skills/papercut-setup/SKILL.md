# papercut-setup — Setup

Menyiapkan lingkungan kerja proyek **TOKO YANG HANYA BUKA JAM 12 MALAM** agar siap dipakai untuk penulisan, storyboard, suara, dan build.

## Tujuan

Satu lingkungan kerja yang bersih dan terdokumentasi: folder proyek, alat bantu, dan konfigurasi dasar — tanpa script installer otomatis.

## Langkah

1. **Periksa prasyarat.** Pastikan tersedia: Node (untuk build bila library Remotion dipakai nanti), Python 3, ffmpeg, dan git. Catat versi masing-masing di `docs/SETUP-NOTES.md` (buat bila belum ada).
2. **Buat struktur folder kerja** (di luar repo dokumen ini, bila produksi dimulai):
   - `script/` — naskah dan revisinya.
   - `storyboard/` — storyboard dan shot list per adegan.
   - `audio/` — narasi, dialog, dan SFX.
   - `assets/` — gambar konsep dan referensi visual.
   - `out/` — hasil render (tidak di-commit; sudah ada di `.gitignore`).
3. **Tetapkan konvensi penamaan.** Satu adegan = satu folder `scene-NN-nama-adegan/`; satu shot = `shot-NN`. Nama memakai huruf kecil dan tanda hubung.
4. **Tetapkan standar teknis** dan tempel di tempat yang terlihat: 1080 × 1920, 30 fps, portrait 9:16, safe-frame sesuai `CONCEPT.md` bagian 3.
5. **Verifikasi.** Buat satu frame uji (still) Adegan 1 dan periksa: format benar, safe-frame dipatuhi, tokoh utuh. Bila gagal, perbaiki setup sebelum lanjut.

## Aturan

- **Jangan menjalankan installer atau script dari repo lain.** Setup dilakukan dengan perintah sendiri yang terdokumentasi.
- **Jangan menaruh proyek di `/tmp`.** Folder sementara terlalu kecil dan tidak persisten.
- **Tidak ada kredensial di repo.** Kunci, token, dan password tidak pernah ditulis di file proyek.
- **Library Remotion menyusul.** Jangan memasang dependensi build sebelum diputuskan; repo ini saat ini hanya berisi dokumen, skill, dan katalog.

## Output

- Lingkungan kerja siap dengan struktur folder dan standar teknis yang tercatat.
- Satu frame uji Adegan 1 yang lolos pemeriksaan format dan safe-frame.
