# Sistem Utang dan Pembayaran Supplier

Sistem berbasis web untuk mencatat utang supplier dan pembayaran serta memantau status pelunasannya di PT Fatma Furniture.

🌐 **Demo website:** [Sistem Utang & Pembayaran Supplier](https://fatmaak29.github.io/sistem-utang-dan-pembayaran-supplier)

## Fitur

- Ringkasan data utang dan pembayaran pada dashboard.
- Pencatatan dan pengelolaan data supplier.
- Supplier dapat dinonaktifkan/diaktifkan kembali oleh Admin tanpa menghapus transaksi lama.
- Pencatatan utang dengan nomor invoice, tanggal, jatuh tempo, dan keterangan.
- Pencatatan pembayaran sebagian maupun pelunasan.
- Pencatatan referensi, keterangan, serta bukti pembayaran privat (JPG/JPEG/PNG/PDF, maksimal 5 MB).
- Pembaruan status utang otomatis: `Belum Lunas`, `Sebagian`, atau `Lunas`.
- Validasi agar jumlah pembayaran tidak melebihi sisa utang.
- Laporan utang dan pembayaran dengan filter; dapat diekspor sebagai CSV atau dicetak.
- Aging Schedule dan Kartu Utang Supplier dengan tanggal posisi, koreksi pembatalan, serta ekspor CSV.
- Pengingat utang terlambat dan yang jatuh tempo dalam 7 hari.
- Hak akses admin/staf dan log perubahan data khusus admin.
- Pemulihan password melalui email Supabase Auth.
- Halaman login tetap muncul di setiap sesi; aplikasi tidak mengingat email atau menyimpan password.

## Teknologi

- Frontend: HTML, CSS, JavaScript.
- Database: PostgreSQL di Supabase.
- Akses database: Supabase JavaScript client v2 melalui CDN.

## Struktur Proyek

```text
backend/
  config.js                 Konfigurasi koneksi Supabase

database/
  database.sql              Tabel, indeks, RLS, dan fungsi database

docs/
  skema-database-erd.md     Dokumentasi kamus data dan ERD

frontend/
  css/
    style.css               Gaya antarmuka
  html/
    index.html              Halaman utama aplikasi
  js/
    script.js               Interaksi UI dan akses data
```

## Persiapan Supabase

1. Buat proyek di Supabase dan siapkan database PostgreSQL.
2. Buka **SQL Editor** pada proyek Supabase, lalu jalankan isi [`database/database.sql`](database/database.sql).
3. Buka [`backend/config.js`](backend/config.js) dan sesuaikan `SUPABASE_URL` serta `SUPABASE_KEY` dengan URL proyek dan publishable/anon key yang sesuai.
4. Di **Authentication → Settings**, nonaktifkan pendaftaran pengguna baru. Buat akun yang diizinkan masuk melalui **Authentication → Users**. Aplikasi ini tidak menyediakan pendaftaran publik.
5. Semua akun yang dibuat di Supabase Auth otomatis mendapat akses **Pengelola** saat login; tidak perlu menambahkan role untuk setiap akun. Pengelola dapat melihat dan mencatat transaksi. Untuk akun pemilik yang perlu fitur **Admin** (membatalkan transaksi, mengelola status supplier, dan melihat log aktivitas), tetapkan role admin sekali melalui SQL Editor. Ganti email contoh dengan email akun pemilik yang sudah terdaftar:

   ```sql
   INSERT INTO public.user_roles (user_id, role)
   SELECT id, 'admin'
   FROM auth.users
   WHERE lower(email) = lower('email-admin@contoh.com')
   ON CONFLICT (user_id)
   DO UPDATE SET role = EXCLUDED.role;
   ```

   Pastikan akun ditemukan dengan memeriksa `Authentication → Users` atau menjalankan `SELECT id, email FROM auth.users WHERE lower(email) = lower('email-admin@contoh.com');` terlebih dahulu. Akun lain tetap dapat login sebagai Pengelola tanpa baris di `user_roles`. Jangan memberikan role admin lewat `user_metadata` atau dari browser.
6. Di **Authentication → URL Configuration → Redirect URLs**, izinkan alamat halaman aplikasi lokal dan produksi yang digunakan, misalnya:
   - `http://localhost:8000/frontend/html/index.html`
   - `https://fatmaak29.github.io/sistem-utang-dan-pembayaran-supplier/frontend/html/index.html`

   Sesuaikan URL produksi dengan alamat deployment aktual. Pengaturan ini diperlukan untuk tautan reset password.
7. Akun Auth tanpa baris di `user_roles` otomatis memakai akses Pengelola (role teknis `staff`), jadi tidak perlu menambahkan role per akun. Jika database sudah memakai skema role versi sebelumnya, perbarui fungsi role di SQL Editor dengan migrasi berikut agar RLS juga memberi akses Pengelola secara default:

   ```sql
   CREATE OR REPLACE FUNCTION public.current_user_role()
   RETURNS TEXT
   LANGUAGE SQL
   STABLE
   SECURITY DEFINER
   SET search_path = ''
   AS $$
       SELECT COALESCE(
           (
               SELECT role
               FROM public.user_roles
               WHERE user_id = auth.uid()
           ),
           'staff'
       );
   $$;
   ```

   Jika database belum pernah menerima skema role, jalankan `database/database.sql` versi terbaru setelah membuat cadangan. Skrip tersebut mengganti policy RLS pada empat tabel inti dan dua tabel pendukung.
8. Untuk instalasi baru, jalankan migration dengan urutan: `database/database.sql` → `database/migrasi-akses-pengelola.sql` → [`database/migrasi-final-debugging.sql`](database/migrasi-final-debugging.sql) → [`database/migrasi-otomatisasi-referensi-pembayaran.sql`](database/migrasi-otomatisasi-referensi-pembayaran.sql). Migration otomatisasi referensi dijalankan setelah migration final karena memperbarui RPC pencatatan pembayaran yang disediakan migration tersebut.
9. Pastikan seluruh SQL berhasil sebelum membuka aplikasi. Untuk database lama, buat cadangan lebih dahulu dan terapkan hanya migration yang belum dijalankan sesuai versi skema. Jangan menjalankan migration pada database aktif tanpa persetujuan pemilik.

Jika muncul error terkait izin atau schema cache, periksa proyek Supabase yang digunakan, pastikan migration final berhasil dijalankan, lalu muat ulang aplikasi. `migrasi-akses-pengelola.sql` hanya menyelaraskan policy RLS; migration final diperlukan untuk RPC transaksi dan skema void terbaru.

Jangan masukkan `service_role` key ke frontend atau repository. Key yang digunakan browser memang bersifat publik; keamanan akses harus ditegakkan melalui kebijakan RLS yang membatasi pengguna.

> **Hak akses:** akun tanpa penetapan khusus memakai role **Pengelola**; dapat melihat dan mencatat transaksi, tetapi tidak dapat membatalkan transaksi atau mengubah status supplier. **Admin** dapat membatalkan utang/pembayaran dengan alasan, mengaktifkan/nonaktifkan supplier, dan membaca log aktivitas. Penghapusan permanen transaksi tidak diberikan ke role aplikasi. RLS, privilege tabel, trigger, dan pemeriksaan RPC menegakkan batasan di database.

## Menjalankan Aplikasi

Karena halaman memuat library Supabase melalui CDN, jalankan aplikasi melalui web server lokal, bukan dengan membuka file HTML menggunakan protokol `file://`.

Dari direktori root proyek, jalankan:

```powershell
python -m http.server 8000
```

Lalu buka alamat berikut pada browser:

```text
http://localhost:8000/frontend/html/index.html
```

Alternatifnya, gunakan ekstensi VS Code seperti Live Server dan buka `frontend/html/index.html` melalui server tersebut. Koneksi internet diperlukan untuk memuat Supabase JS dari CDN dan mengakses proyek Supabase.

## Alur Data Pembayaran dan Pembatalan

Frontend memanggil fungsi database berikut melalui Supabase RPC:

- `catat_pembayaran`: membuat transaksi pembayaran dan detail alokasinya, memvalidasi sisa utang, lalu memperbarui status utang.
- `catat_utang`: memvalidasi supplier aktif, invoice unik, tanggal, dan nominal utang.
- `batal_pembayaran`: khusus Admin; menandai pembayaran batal beserta alasan, mempertahankan jejak audit, dan menghitung ulang status.
- `batal_utang`: khusus Admin; menolak pembatalan bila masih ada pembayaran aktif.
- `ubah_status_supplier`: khusus Admin; menonaktifkan/mengaktifkan supplier tanpa menghilangkan transaksi historis.
- `perbarui_utang`: mengizinkan pembaruan keterangan/invoice yang sesuai; supplier, tanggal, jatuh tempo, dan nominal tetap tidak dapat diubah setelah pencatatan agar saldo historis stabil.

Semua mutasi buku utang/pembayaran dilakukan melalui RPC. Kunci baris utang menyerialkan pencatatan/pembatalan pembayaran untuk mencegah pembayaran berlebih. Koreksi supplier/tanggal/jatuh tempo/nominal dilakukan dengan pembatalan oleh Admin dan pencatatan transaksi pengganti, bukan mengubah transaksi yang sudah diposting. Laporan historis menghitung transaksi sampai tanggal efektif pembatalan dalam zona waktu `Asia/Jakarta`. Perubahan transaksi dan status supplier dicatat pada `audit_logs`; hanya Admin yang dapat membacanya.

## Dokumentasi Database

Lihat [Dokumentasi Skema dan ERD](docs/skema-database-erd.md) untuk diagram relasi, kamus data, constraint, indeks, aturan bisnis, serta batasan skema.

## Penyempurnaan SIA

Migration final tersedia di [`database/migrasi-final-debugging.sql`](database/migrasi-final-debugging.sql). Migration ini menjadi sumber terkini untuk aturan transaksi, pembatalan, supplier aktif/nonaktif, dan bucket privat `bukti-pembayaran`. File [`database/migrasi-penyempurnaan-sia.sql`](database/migrasi-penyempurnaan-sia.sql) adalah migration terdahulu; migration final sudah mencakup penambahan kolomnya.

Migration [`database/migrasi-otomatisasi-referensi-pembayaran.sql`](database/migrasi-otomatisasi-referensi-pembayaran.sql) membuat nomor referensi pembayaran secara atomik berdasarkan tanggal pembayaran. Jalankan setelah migration final melalui Supabase **SQL Editor**. Referensi lama tetap dipertahankan; index unik hanya mencakup referensi yang dibuat otomatis sehingga data lama kosong atau duplikat tidak dihapus atau menghalangi migration. Buat cadangan dan minta persetujuan sebelum menerapkannya pada database aktif.
