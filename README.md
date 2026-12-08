# KOPO SIAGA

KOPO SIAGA (Kopo Sistem Informasi dan Antisipasi Gangguan Jalan) adalah aplikasi pemantauan kondisi jalan untuk koridor Bandung Kiwari–Kopo–Katapang, Kabupaten Bandung.

## Status pengembangan

KOPO SIAGA menyediakan dashboard publik tanpa login, peta OpenStreetMap dengan penanda kategori laporan dan cuaca BMKG, fokus wilayah, filter kategori dan keparahan, pencarian lokasi berbasis Nominatim, kontrol lokasi GPS berbasis izin browser, riwayat laporan 24 jam, pencarian estimasi rute, halaman prakiraan cuaca BMKG, dan panduan penggunaan.

Warga dapat mengirim laporan tanpa akun. Tanpa konfigurasi backend, laporan disimpan di browser dan otomatis kedaluwarsa setelah 24 jam; pengguna dapat menghapusnya dari riwayat lebih awal. Dengan Supabase, laporan dibagikan secara realtime dan laporan yang berusia lebih dari 24 jam dihapus oleh tugas terjadwal. Penghapusan manual laporan bersama hanya menyembunyikannya pada perangkat tersebut agar pengunjung publik tidak dapat menghapus laporan milik orang lain. Status koneksi di header menunjukkan apakah realtime aktif atau masih dalam mode lokal. Laporan baru muncul sebagai pemberitahuan di situs dan di Pusat Notifikasi. Badge menghitung laporan yang belum dibaca; membukanya akan menghapus badge dan menyimpan status baca pada browser tersebut. Notifikasi sistem browser bersifat opsional dan memerlukan izin pengunjung. Laporan tampil langsung dan tidak menunggu atau memerlukan pemeriksaan admin. Informasi laporan berasal dari warga dan tidak diverifikasi petugas. Foto yang dipilih di formulir belum tersambung ke penyimpanan dan tidak disimpan. Notifikasi push saat aplikasi tertutup belum disediakan.

Pencarian alamat laporan menggunakan layanan publik Nominatim di area Kabupaten Bandung. Untuk rute, lokasi awal dapat dicari dari seluruh Indonesia atau memakai koordinat GPS perangkat; lokasi tujuan dibatasi ke area pantauan Bandung Selatan, Kopo, hingga Katapang agar rute tetap berakhir di wilayah layanan. Pencarian menerima alamat jalan dan nama tempat usaha. Estimasi jarak dan waktu rute menggunakan OSRM. Pengunjung dapat membuka rute di Google Maps atau Apple Maps setelah pencarian. Estimasi tidak memakai data lalu lintas waktu nyata dan tidak menjamin jalan bebas gangguan.

## Persyaratan

- Node.js 18 atau lebih baru
- npm
- Koneksi internet untuk memuat peta OpenStreetMap, pencarian Nominatim, dan font
- Koneksi internet untuk mengambil prakiraan cuaca resmi BMKG

## Menjalankan aplikasi

```bash
npm install
npm run dev
```

Vite akan menampilkan URL lokal (biasanya `http://localhost:5173`). Untuk memeriksa build produksi:

```bash
npm run build
npm run preview
```

## Peta dan privasi

Basemap menggunakan tile OpenStreetMap. Pencarian menggunakan layanan geocoding publik Nominatim dan dibatasi ke area Kabupaten Bandung di sekitar koridor pemantauan; layanan eksternal ini memiliki kebijakan penggunaan dan dapat tidak tersedia. Lokasi perangkat hanya diminta setelah pengguna menekan tombol lokasi, melalui izin geolocation browser. Posisi pengguna tidak dikirim atau disimpan oleh aplikasi.

### Mengaktifkan sinkronisasi Supabase (opsional)

1. Buat proyek Supabase, lalu jalankan isi [`supabase/schema.sql`](./supabase/schema.sql) melalui SQL Editor. Skema memberi akses publik untuk membaca dan mengirim laporan, tanpa izin perubahan status oleh admin. Skema juga mengaktifkan `pg_cron` dan menjadwalkan penghapusan laporan lebih lama dari 24 jam setiap 10 menit.
2. Salin `.env.example` menjadi `.env.local`, lalu isi `VITE_SUPABASE_URL` dan `VITE_SUPABASE_ANON_KEY` dari pengaturan proyek Supabase.
3. Jalankan ulang aplikasi dan pastikan header menunjukkan **Realtime aktif**. Laporan dan notifikasi dibagikan ke perangkat lain selama pengunjung membuka aplikasi. Gunakan hanya anon/publishable key di frontend; jangan pernah menaruh service-role key di kode sumber.

### Prakiraan cuaca BMKG

Halaman **Cuaca** mengambil prakiraan publik BMKG untuk wilayah Kopo/Margahayu, Margaasih, Katapang, atau Bojongsoang. Karena API BMKG tidak mengizinkan permintaan langsung dari browser, middleware Vite meneruskan permintaan same-origin yang hanya menerima kode wilayah yang diizinkan. Ini tersedia melalui `npm run dev` dan `npm run preview`; deployment di luar Vite perlu menyediakan proxy same-origin yang setara ke `https://api.bmkg.go.id/publik/prakiraan-cuaca`. Data suhu, kelembapan, angin, hujan, dan waktu prakiraan ditampilkan terpisah dari laporan warga; animasi siang/malam dan hujan mengikuti waktu Bandung serta kondisi prakiraan. Sumber dan analisis prakiraan dicantumkan di halaman.

Halaman CCTV menampilkan baris `public.cctv_cameras` yang `is_public = true`. Ganti nilai contoh berikut dengan URL kamera dan portal resmi yang telah diverifikasi:

```sql
insert into public.cctv_cameras (name, area, official_url, embed_url, status, is_public)
values ('Nama kamera resmi', 'Nama wilayah', 'https://portal-resmi.example/cctv', 'https://portal-resmi.example/embed/kamera', 'aktif', true);
```

`embed_url` harus berupa URL HTTPS yang memang menyediakan tampilan embed; jika kamera hanya menyediakan halaman portal, isi `official_url` dan biarkan `embed_url` kosong. Aplikasi tidak mengarang atau mengisi sumber kamera yang belum dikonfirmasi.
