# VISUAL GUIDE — TOKO YANG HANYA BUKA JAM 12 MALAM

Panduan gaya visual proyek. Semua gambar konsep, storyboard, dan hasil build harus mematuhi panduan ini. Bila ada konflik dengan `CONCEPT.md`, `CONCEPT.md` yang menang.

## 1. Palet

| Warna | Peran | Catatan |
| --- | --- | --- |
| Biru malam gelap (`#16283F` kisaran) | Dasar: langit, gang, dinding luar | Warna dominan di luar toko; dingin dan tenang |
| Biru malam sedang (`#2A4A6B` kisaran) | Lapisan tengah: dinding, jalan basah | Memberi kedalaman di antara gelap dan terang |
| Kuning lampion hangat (`#F5B942` kisaran) | Cahaya dan fokus: lampion, etalase, sorot benda ajaib | Satu-satunya warna hangat yang kuat; selalu punya sumber cahaya yang jelas |
| Krem kertas (`#F3EAD2` kisaran) | Kulit tokoh, kertas, benda terang | Warna kertas dasar; dipakai untuk wajah dan benda yang disinari |
| Cokelat kayu (`#7A5230` kisaran) | Rak, meja, pintu, etalase | Hangat tetapi redup — tidak menyaingi kuning lampion |
| Merah bata (aksen) | Aksen kecil: papan nama, detail pakaian | Dipakai hemat; tidak pernah menjadi warna dominan |

**Aturan palet:** di luar toko, biru mendominasi dan kuning hanya muncul sebagai titik cahaya. Di dalam toko, kuning mendominasi dan biru hanya muncul sebagai bayangan. Kontras luar–dalam ini adalah identitas visual proyek.

## 2. Lapisan kertas

- **Minimal 3 lapisan** per shot: background, middle-ground, foreground. Tokoh dan efek (hujan) adalah lapisan tambahan.
- **Serat kertas terlihat** di semua lapisan — tidak ada permukaan yang licin seperti plastik.
- **Tepi potongan halus dan buatan tangan** — sedikit tidak rapi, tetapi disengaja dan konsisten.
- **Bayangan kertas lembut** di antara lapisan: tiap lapisan memberi bayangan tipis ke lapisan di belakangnya. Inilah yang menciptakan kesan diorama.
- **Shading dari tumpukan kertas** — gelap dan terang dibuat dengan menumpuk potongan kertas yang lebih gelap atau lebih terang, bukan dengan gradien digital.

## 3. Pencahayaan

- **Setiap cahaya punya sumber yang jelas:** lampion, etalase, bulan, atau sorot benda ajaib. Tidak ada cahaya tanpa sumber.
- **Cahaya hangat = penting.** Apa pun yang disinari kuning hangat adalah fokus shot itu (lampu toko, benda ajaib, wajah di momen emosional).
- **Cahaya dingin = suasana.** Biru malam dipakai untuk latar dan kesunyian, bukan untuk tokoh utama.
- **Elegan, bukan kartun.** Pencahayaan sinematik dengan bayangan lembut; hindari warna mencolok dan kontras kasar.

## 4. Komposisi vertikal

- **Komposisi dibuat untuk 1080 × 1920 sejak awal.** Jangan pernah membuat komposisi landscape lalu memotongnya.
- **Sumbu vertikal dimanfaatkan:** gang memanjang ke atas-bawah (Adegan 1), rak tinggi mengisi kiri-kanan (Adegan 2), dua tokoh ditumpuk dalam satu frame (Adegan 4).
- **Subjek utama di tengah frame** dan di dalam safe-frame (margin 120 px; margin subtitle 160 px dari bawah; margin antarmuka 100 px dari atas — lihat `CONCEPT.md` bagian 3).
- **Dialog memakai medium shot, close-up, dan over-the-shoulder.** Wide shot hanya bila semua tokoh tetap terbaca jelas di layar ponsel.
- **Headroom wajar** di medium shot dan close-up: kepala tidak menempel ke tepi atas frame.
- **Kamera:** slow push-in, gerakan terkontrol, parallax 2.5D yang halus. Tidak ada zoom berlebih, guncangan, atau perubahan framing tiba-tiba.

## 5. Karakter

- **Siluet dan wajah konsisten** di semua adegan. Satu tokoh selalu bisa dikenali dari siluetnya saja.
- **Arman kini (penjaga toko):** sosok tenang di belakang meja; gerakannya pelan dan hemat; rompi cokelat tua, buku besar selalu di dekatnya.
- **Arman muda:** versi akhir 40-an yang lelah — jaket gelap basah, selalu menggenggam surat kusut; tanpa rompi penjaga.
- **Pemilik Lama:** lebih tua, lebih pendek, sedikit bungkuk, jas gelap rapi; hanya di Prolog dan flashback 027. Jangan sampai tertukar dengan Arman kini.
- **Lima pelanggan** (Fajar, Maya, Bimo, Damar, Rani): masing-masing satu episode; gerakannya lebih cepat dan ragu-ragu dibanding penjaga toko; masing-masing punya benda bawaan tetap (lihat bible).
- **Laras:** mantel merah bata + foto lama; tampil bersama Arman di ending; komposisi dua karakter dalam satu frame vertikal, cahaya hangat di belakang.
- **Emosi lewat bahasa tubuh:** menunduk, menoleh, mengulurkan tangan — bukan lewat ekspresi yang dilebih-lebihkan.
- **Detail penampilan lengkap** (pakaian, warna, ciri khas, suara) ditetapkan di `docs/CHARACTER-BIBLE.md` — gambar lineup: `docs/img/lineup.jpg`.

## 6. Hal yang dilarang

Sesuai negative constraints master prompt:

- Video landscape atau komposisi 16:9.
- Karakter terpotong: kepala, kaki, atau tangan yang terpotong frame.
- Tangan hilang atau objek tersembunyi sebagian.
- Wajah yang di-zoom berlebihan.
- Framing yang salah dan proporsi yang terdistorsi.
- Desain karakter yang tidak konsisten antar adegan.
- Teks yang tidak terbaca, subtitle acak, watermark.
- Gaya kartun kekanak-kanakan.
- Cahaya tanpa sumber dan warna mencolok tanpa fungsi.
