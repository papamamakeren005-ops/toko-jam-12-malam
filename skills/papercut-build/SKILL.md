# papercut-build — Build

Membangun dan merender adegan drama **TOKO YANG HANYA BUKA JAM 12 MALAM** dari storyboard dan shot list menjadi video portrait 9:16.

## Tujuan

Setiap adegan ter-render sebagai video 1080 × 1920, 30 fps, dengan lapisan paper-cut, gerakan kamera, dan suara yang sinkron — siap masuk QA.

## Langkah

1. **Siapkan satu adegan.** Ambil shot list dari `papercut-storyboard` dan audio dari `papercut-voice`. Jangan memulai build bila salah satunya belum selesai.
2. **Susun lapisan kertas.** Tiap shot dibangun dari lapisan terpisah: background, middle-ground, foreground, tokoh, dan efek (misalnya lapisan hujan di Adegan 1). Lapisan diberi bayangan kertas yang lembut dan tepi potongan yang terlihat.
3. **Terapkan gerakan kamera dari katalog** (`library/papercut/CATALOG.md`): slow push-in, parallax 2.5D, dan gerakan lain sesuai shot list. Gerakan harus halus dan terkontrol — tidak ada zoom mendadak atau guncangan.
4. **Sinkronkan suara.** Dialog dan narasi ditempel mengikuti timing per baris; gerakan tokoh (anggukan, menoleh, melangkah) mengikuti irama dialog.
5. **Render per shot, lalu gabung per adegan.** Render satu shot dalam satu waktu (hemat RAM), verifikasi shot itu, baru lanjut ke shot berikutnya. Gabungkan shot menjadi adegan utuh hanya setelah semua shot lolos pemeriksaan sendiri.

## Aturan

- **Format tidak bisa dinego.** 1080 × 1920, 30 fps, portrait 9:16. Bila hasil render keluar dari format ini, build gagal — perbaiki dan render ulang.
- **Safe-frame diperiksa di build, bukan hanya di storyboard.** Bila di hasil render ada kepala, tangan, kaki, atau benda yang terpotong, perbaiki komposisinya dan render ulang shot itu.
- **Jangan mengubah naskah saat build.** Bila ada dialog atau peristiwa yang tidak bisa divisualkan, kembalikan ke `papercut-script` — jangan memotongnya diam-diam.
- **Satu adegan selesai = satu file.** Beri nama `scene-NN-nama-adegan.mp4` dan catat durasi serta hash-nya di log build.

## Output

- File video per adegan (1080 × 1920, 30 fps) + log build berisi durasi dan hash.
- Daftar shot yang di-render ulang beserta alasannya.
