# WAJA Chat

Starter project aplikasi pesan realtime bergaya WhatsApp. Dibangun dengan React + TypeScript + Vite dan Supabase (Auth, PostgreSQL, Realtime, Storage). Proyek ini dapat diunggah ke GitHub dan dikembangkan lebih lanjut.

## Fitur yang sudah disiapkan

- Daftar dan masuk menggunakan email + password.
- Profil pengguna dan username.
- Membuat chat pribadi berdasarkan username WAJA.
- Mengirim dan menerima pesan teks secara realtime.
- Riwayat pesan tersimpan di database.
- Mengirim lampiran gambar/dokumen (maks. 8 MB).
- Tampilan responsif untuk HP dan desktop.
- Mode gelap.
- PWA dasar (dapat dipasang dari browser yang mendukung).

## 1. Siapkan Supabase

1. Buat project baru di [Supabase](https://supabase.com/).
2. Buka **SQL Editor** pada dashboard Supabase.
3. Salin seluruh isi `supabase/schema.sql`, tempel, lalu tekan **Run**.
4. Buka **Project Settings → API**.
5. Salin **Project URL** dan **anon/public key**. Jangan gunakan `service_role` key.

## 2. Atur variabel aplikasi

Salin `.env.example` menjadi file `.env`, lalu isi:

```env
VITE_SUPABASE_URL=https://PROJECT_ID.supabase.co
VITE_SUPABASE_ANON_KEY=ANON_PUBLIC_KEY
```

Jangan unggah file `.env` ke GitHub. File ini sudah masuk `.gitignore`.

## 3. Jalankan di komputer

Pastikan Node.js versi 20 atau lebih baru terpasang.

```bash
npm install
npm run dev
```

Buka alamat lokal yang ditampilkan Vite, biasanya `http://localhost:5173`.

Untuk menguji hasil produksi:

```bash
npm run build
npm run preview
```

## 4. Upload ke GitHub

1. Ekstrak ZIP ini.
2. Buat repository baru di GitHub, misalnya `waja-chat`.
3. Upload seluruh isi folder proyek (jangan upload `node_modules` atau `.env`).
4. Commit perubahan.

Bisa juga melalui terminal:

```bash
git init
git add .
git commit -m "Initial WAJA Chat app"
git branch -M main
git remote add origin https://github.com/USERNAME/waja-chat.git
git push -u origin main
```

## 5. Deploy agar bisa dibuka dari HP lain

Contoh menggunakan Vercel:
1. Hubungkan repository GitHub ke Vercel.
2. Framework preset: **Vite**.
3. Tambahkan Environment Variables `VITE_SUPABASE_URL` dan `VITE_SUPABASE_ANON_KEY`.
4. Deploy. Setiap push ke GitHub dapat memicu deploy baru.

Tambahkan domain deploy ke Supabase **Authentication → URL Configuration → Site URL / Redirect URLs**.

## 6. Cara mulai chat

1. Daftarkan dua akun WAJA menggunakan dua alamat email berbeda.
2. Username yang dipakai untuk pencarian dibuat saat pendaftaran.
3. Login dengan akun pertama, tekan tombol `+`, masukkan username akun kedua.
4. Kirim pesan. Login akun kedua di browser/perangkat lain untuk menguji realtime.

## Catatan penting dan batasan versi awal

- Ini adalah **starter MVP**, bukan salinan penuh WhatsApp.
- Panggilan suara/video, grup, status, indikator mengetik, online presence, read receipts, pesan terenkripsi end-to-end, push notification, moderasi, dan pemulihan akun belum diimplementasikan.
- Pesan tersimpan di database Supabase. Lampiran menggunakan bucket publik agar tautan file dapat ditampilkan; jangan mengirim dokumen rahasia. Untuk aplikasi publik, ubah bucket menjadi private dan gunakan signed URLs serta kebijakan akses per anggota percakapan.
- Kebijakan awal mengizinkan akun login mencari profil/username. Pertimbangkan perlindungan spam, rate limiting, pelaporan/blokir pengguna, dan pembatasan pencarian sebelum aplikasi dibuka untuk umum.
- Untuk keamanan produksi, tinjau seluruh RLS policies dan alur penambahan anggota grup. Jangan pernah memasukkan Supabase `service_role` key ke frontend atau repository.
- Trigger membuat username unik otomatis dengan akhiran acak; username yang tampil di aplikasi adalah username yang tersimpan di tabel `profiles`. Pastikan username hasil pembuatan akun terlihat di profil.

## Struktur folder

```text
waja-chat/
├── public/
│   └── manifest.webmanifest
├── src/
│   ├── App.tsx
│   ├── main.tsx
│   ├── style.css
│   ├── supabase.ts
│   └── types.ts
├── supabase/
│   └── schema.sql
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── README.md
├── tsconfig*.json
└── vite.config.ts
```
