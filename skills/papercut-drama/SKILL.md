# papercut-drama — Router

Skill ini adalah pintu masuk proyek **TOKO YANG HANYA BUKA JAM 12 MALAM**. Tugasnya satu: membaca permintaan dan memutuskan skill mana yang harus dipakai, lalu menyerahkan pekerjaan ke skill itu. Skill ini tidak memproduksi adegan, tidak menulis naskah, dan tidak merender apa pun.

## Kapan dipakai

Setiap kali ada permintaan baru terkait proyek ini — sebelum pekerjaan apa pun dimulai.

## Cara memutuskan

| Permintaan | Skill yang dipakai |
| --- | --- |
| Menyiapkan lingkungan / alat kerja | `papercut-setup` |
| Menentukan struktur cerita, babak, dan pacing 35 menit | `papercut-strategy` |
| Membuat atau memperbaiki hook pembuka | `papercut-hook` |
| Menulis atau merevisi naskah / dialog | `papercut-script` |
| Membuat storyboard dan shot list per adegan | `papercut-storyboard` |
| Memilih suara, narasi, dan dialog | `papercut-voice` |
| Membangun dan merender adegan | `papercut-build` |
| Memeriksa hasil (visual, kontinuitas, safe-frame) | `papercut-qa` |

## Aturan

1. **Satu permintaan, satu skill.** Jangan menjalankan dua skill sekaligus untuk satu permintaan.
2. **Baca `CONCEPT.md` dulu.** Bila permintaan bertentangan dengan master prompt visual atau 4 konsep adegan, tolak bagian yang bertentangan dan jelaskan alasannya.
3. **Naskah masih TBD.** Bila permintaan membutuhkan isi naskah yang belum ada (plot, dialog, backstory), jangan mengarang — kembalikan ke pengguna dan catat sebagai TBD.
4. **Format tidak bisa dinego.** Semua hasil harus portrait 9:16, 1080 × 1920, 30 fps, dengan safe-frame yang dipatuhi.
5. **Drama, bukan explainer.** Bila permintaan mengarah ke gaya explainer cepat (narasi padat, karakter sederhana, satu pesan per adegan), arahkan kembali ke tempo drama: shot bervariasi, emosi lewat bahasa tubuh.

## Output

- Nama skill yang dipilih dan alasan singkatnya (satu atau dua kalimat).
- Serah terima ke skill tersebut, termasuk batasan yang berlaku untuk permintaan itu.
