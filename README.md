# Aturs. — Starter Website

Website pengelola keuangan pribadi dengan HTML, CSS, JavaScript, Firebase Authentication, Firestore, dan PWA.

## Sebelum digunakan
Project ini adalah starter yang perlu dikonfigurasi. Jangan masukkan data keuangan asli sebelum Firebase dan aturan keamanan diuji.

## 1. Buat proyek Firebase
1. Buka https://console.firebase.google.com/
2. Buat project baru.
3. Tambahkan aplikasi Web (ikon `</>`).
4. Salin konfigurasi Firebase ke `firebase-config.js`.
5. Pada Authentication → Sign-in method, aktifkan Email/Password.
6. Pada Firestore Database, buat database.
7. Buka Rules dan pasang isi file `firestore.rules`, lalu klik Publish.

## 2. Isi konfigurasi
Edit `firebase-config.js` dan ganti semua teks `ISI_...` dengan konfigurasi dari Firebase Console.
Konfigurasi web Firebase bukan password rahasia. Keamanan data bergantung pada Authentication dan Firestore Rules. Jangan pernah menghapus aturan keamanan atau memakai `allow read, write: if true`.

## 3. Jalankan / publish
- Untuk pengujian lokal, gunakan server lokal (contoh VS Code Live Server). Modul JavaScript Firebase tidak berjalan baik jika file dibuka langsung dengan `file://`.
- Untuk GitHub Pages, upload seluruh isi folder ke repository dan aktifkan Settings → Pages.
- Setelah dipublish, tambahkan domain GitHub Pages ke Firebase Authentication → Settings → Authorized domains jika diperlukan.

## 4. PWA
Website bisa ditambahkan ke layar utama dari browser yang mendukung instalasi PWA. Service worker dan manifest disertakan. Aplikasi tetap memerlukan koneksi internet untuk autentikasi dan sinkronisasi Firestore.

## Fitur starter
- Daftar dan masuk menggunakan email/password.
- Data dipisahkan per UID pengguna.
- Dashboard saldo, pemasukan, pengeluaran.
- Tambah, edit, hapus transaksi.
- Dompet, anggaran, target tabungan.
- Ringkasan kategori dan ekspor CSV.
- Sembunyikan nominal saldo.
- PWA dasar.

## Batasan yang perlu diketahui
- Belum ada reset password, verifikasi email, login Google, transfer antar-dompet, lampiran struk, sinkronisasi offline penuh, PDF/Excel, notifikasi tagihan, atau AI.
- Saldo dompet dihitung dari saldo awal dan transaksi yang terhubung.
- Hapus dompet ditolak jika masih memiliki transaksi.
- Ini bukan aplikasi bank, bukan layanan pembayaran, dan tidak terhubung otomatis ke rekening bank.
- Untuk produksi, tambahkan validasi data, pembatasan ukuran/jenis input, App Check, pengujian Rules, kebijakan privasi, dan prosedur backup.
