# EDUQUEST — Next.js + Tailwind + Firebase starter

Tema fantasy/hybrid untuk simulasi belajar Bahasa Indonesia kelas V. Terdapat tiga wilayah bab, sembilan misi (lima pertanyaan per misi), progres XP, gerbang UAS yang terkunci sampai 9/9 misi tuntas, 25 pilihan ganda, 10 isian singkat, 5 uraian, pengacakan urutan soal, timer 90 menit, dan penilaian otomatis PG/isian.

## Menjalankan
1. Gunakan Node.js 20.9+.
2. Jalankan `npm install`.
3. Jalankan `npm run dev`, lalu buka `http://localhost:3000`.
4. Periksa build produksi dengan `npm run build`.

## Firebase dan Vercel
Salin `.env.example` menjadi `.env.local`, isi konfigurasi Firebase Web App, aktifkan Authentication dan Firestore, lalu publikasikan `firestore.rules`. Push ke GitHub, import repository ke Vercel, masukkan environment variables, lalu deploy.

**Batas versi ini:** Firebase SDK dan rules disiapkan sebagai fondasi, tetapi autentikasi, penyimpanan lintas perangkat, leaderboard, dan validasi server belum dihubungkan. Progres demo disimpan di localStorage. Untuk penggunaan 80 siswa, perlu Firebase Auth, validasi misi dan pembukaan UAS di server, serta kunci jawaban yang hanya berada di server. Jangan gunakan localStorage sebagai pengaman ujian resmi. Uraian perlu diperiksa guru.
