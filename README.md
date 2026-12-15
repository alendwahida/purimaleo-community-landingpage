# Puri Maleo — Interactive 3D Landing Page

Landing page interaktif Puri Maleo dengan latar perjalanan 3D melalui jalan rindang, pergantian suasana berdasarkan waktu, cuaca interaktif, dan mode pantai yang aktif otomatis.

https://www.purimaleo.my.id

**Konsep:** idea by alendwahida  
**File utama:** `index.html`

## Fitur

- **Lingkungan 3D:** jalan dengan pepohonan tropis heterogen, dedaunan, ranting, jembatan kayu, dan aliran air.
- **Siklus waktu:** nuansa pagi, siang, sore, dan malam mengikuti jam lokal perangkat pengunjung; matahari, bulan, bintang, dan pencahayaan ikut menyesuaikan.
- **Angin dan cuaca:** pohon serta dedaunan bergerak mengikuti angin. Klik atau tap area 3D untuk memicu perubahan cuaca dan hujan sementara.
- **Efek hujan:** tetesan hujan, cipratan pada layar, dan genangan di jalan yang berangsur menghilang.
- **Lampu jalan:** lampu bernuansa warm yellow menyala menjelang malam.
- **Efek malam khusus:** bintang jatuh, Saturnus, dan lampu hias gantung warna-warni pada rentang waktu yang telah ditentukan di dalam kode.
- **Mode pantai:** setiap hari pukul **09.00–10.00 waktu lokal perangkat**, perjalanan berhenti dan kamera beralih menghadap laut. Mode ini mencakup pasir, kerikil, kerang, satu pohon kelapa, ombak, pasir tertiup angin, dan burung laut yang sesekali melintas.
- **Peta lokasi:** halaman peta citra satelit Esri yang berpusat di Puri Maleo.
- **Navigasi:** tautan Login Warga menuju portal `https://warga.purimaleo.my.id`.
- **Responsif:** kualitas render disesuaikan untuk perangkat mobile; target optimasi mobile menggunakan pembatasan frame rate dan resolusi dinamis.


## Dependensi eksternal

Library dan layanan berikut dimuat saat halaman dibuka:

- [Three.js 0.160.0](https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js) — rendering 3D.
- [Leaflet 1.9.4](https://cdn.jsdelivr.net/npm/leaflet@1.9.4/+esm) — peta interaktif.
- [Esri World Imagery](https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer) — tile citra satelit.
- Amazon S3 — favicon Puri Maleo.

Koneksi internet diperlukan agar library, tile peta, dan aset eksternal dapat dimuat. Ketersediaan layanan pihak ketiga mengikuti layanan masing-masing.

## Catatan performa

- Pada perangkat mobile, frame rate dibatasi dan resolusi render disesuaikan berdasarkan kemampuan perangkat.
- Antialiasing dan shadow rendering mobile dioptimalkan untuk mengurangi beban GPU.
- Objek lingkungan yang jauh diperbarui lebih jarang agar beban CPU lebih rendah.
- Pengaturan ini merupakan optimasi kode, bukan hasil benchmark pada seluruh tipe perangkat. Performa aktual dipengaruhi browser, GPU, suhu perangkat, dan kondisi jaringan.
- Browser modern dengan dukungan WebGL dan JavaScript ES Modules direkomendasikan.

## Deployment

1. Unggah file HTML ke web server atau hosting statis yang mendukung HTTPS.
2. Sajikan file dengan MIME type `text/html`.
3. Pastikan akses ke CDN, Esri, dan S3 tidak diblokir oleh kebijakan jaringan atau CSP.
4. Uji tampilan desktop dan mobile, navigasi portal warga, serta peta lokasi setelah deployment.

Tidak diperlukan proses build atau bundling untuk file HTML tunggal ini.

## Navigasi yang tersedia

- **ALAMAT** — membuka tampilan peta satelit Puri Maleo.
- **TENTANG KAMI** — elemen navigasi placeholder pada versi ini.
- **LOGIN WARGA** — membuka portal warga Puri Maleo.

## Lisensi dan atribusi

Kode halaman ini memuat atribusi konsep `idea by alendwahida`. Perhatikan ketentuan penggunaan library dan layanan eksternal yang tercantum pada masing-masing proyek/penyedia.
