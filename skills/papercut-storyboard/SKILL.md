# papercut-storyboard — Storyboard

Mengubah naskah menjadi storyboard dan shot list per adegan untuk drama **TOKO YANG HANYA BUKA JAM 12 MALAM**.

## Tujuan

Setiap adegan punya daftar shot yang lengkap: apa yang terlihat, ukuran shot, gerakan kamera, dan durasi — sehingga `papercut-build` tinggal mengeksekusi.

## Langkah

1. **Pecah naskah per adegan menjadi shot.** Satu shot = satu komposisi kamera yang tidak berubah. Bila kamera bergerak atau subjek berganti, itu shot baru.
2. **Pilih ukuran shot mengikuti aturan adegan:**
   - Adegan 1 (gang): wide vertikal dan slow push-in ke toko; lampu kuning selalu jadi fokus.
   - Adegan 2 (interior): rak kiri-kanan sebagai bingkai; penjaga toko di belakang meja; benda ajaib dengan pencahayaan khusus.
   - Adegan 3 (dialog): medium shot, close-up, dan over-the-shoulder bergantian mengikuti giliran bicara. Wide shot hanya sesekali dan hanya bila kedua tokoh tetap terbaca jelas.
   - Adegan 4 (ending): satu frame vertikal dua karakter, cahaya hangat di belakang, kamera perlahan mendekat sepanjang adegan.
3. **Gambar atau deskripsikan tiap shot.** Sketsa sederhana atau deskripsi teks yang menyebut: lapisan foreground / middle-ground / background, posisi tokoh dalam safe-frame, dan arah cahaya.
4. **Tulis gerakan kamera dari katalog** (`library/papercut/CATALOG.md`): slow push-in, parallax 2.5D, crane, dan sebagainya — dengan alasan kenapa gerakan itu dipakai di shot tersebut.
5. **Periksa safe-frame tiap shot.** Kepala, tangan, kaki, benda ajaib, dan furnitur penting harus berada di dalam safe-frame (lihat `CONCEPT.md` bagian 3). Shot yang melanggar diperbaiki di storyboard, bukan saat build.

## Aturan

- **Portrait dulu.** Setiap shot dikomposisikan untuk 1080 × 1920. Bila sebuah shot hanya bagus dalam landscape, shot itu salah — cari komposisi vertikalnya.
- **Dua karakter, satu frame.** Untuk Adegan 4 dan shot dua tokoh lainnya, kedua tokoh harus muat utuh dalam satu frame vertikal — jangan mengandalkan potongan.
- **Wajah harus terbaca.** Di layar ponsel, wajah dalam wide shot menjadi terlalu kecil. Untuk dialog, wajah harus sebesar mungkin tanpa melanggar safe-frame.
- **Hujan adalah lapisan.** Di Adegan 1, hujan digambar sebagai lapisan terpisah dengan kecepatan dan arah sendiri, bukan ditempel di latar.

## Output

- Storyboard per adegan (sketsa/deskripsi + shot list) di `storyboard/scene-NN/`.
- Shot list per adegan: nomor shot, ukuran, gerakan kamera, durasi, dan catatan safe-frame.
