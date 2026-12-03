# AR Organ Manusia

Aplikasi augmented reality (AR) berbasis marker. Arahkan kamera ponsel ke marker, lalu model 3D organ
(otak, paru-paru, jantung, hati, ginjal, lambung, usus) muncul di atas marker lengkap dengan penjelasannya.

## Fitur
- **AR Marker**: organ menempel pada marker dan mengikuti gerakan marker. Mendukung marker buatan sendiri (`marker/penanda.png`) dan marker standar AR.js **Hiro**.
- **Mode Bebas**: organ melayang di depan kamera tanpa marker (cadangan bila marker belum tersedia atau kamera tidak diizinkan).
- Panel penjelasan 4 tab (Ringkasan, Fungsi, Bagian, Kesehatan) untuk 7 organ.
- Putar dengan geser jari, zoom dengan cubit, tombol ukuran, putar otomatis, tembus pandang, simpan foto, dan tampilkan marker.
- Quiz 10 soal acak dari 18 soal, dengan skor terbaik tersimpan di perangkat.

## Isi folder
- `index.html` : aplikasi (A-Frame + AR.js + three.js, dimuat dari CDN)
- `marker/penanda.png` dan `marker/penanda.patt` : marker dan data polanya (keduanya wajib ada)

## Menayangkan di GitHub Pages
1. Buka repositori, klik **Add file > Upload files**, seret `index.html` dan folder `marker`, lalu **Commit changes**.
   Timpa `index.html` lama bila ada. `index.html` harus berada di tingkat paling atas.
2. **Settings > Pages**: Source **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. Tunggu 1 sampai 3 menit lalu muat ulang halaman (Ctrl+F5 atau hapus cache bila masih tampil versi lama).

## Memakai
1. Buka tautan di Chrome atau Safari dan izinkan kamera (wajib HTTPS).
2. Cetak marker (bagian hitam minimal 5 x 5 cm) atau tampilkan di layar lain lewat tombol 🔳.
3. Arahkan kamera ke marker. Bila tidak ada marker, pilih **Mode Bebas**.

## Jika bermasalah
- Kamera tidak muncul: cek izin kamera dan pastikan alamat memakai `https://`. Hindari browser di dalam aplikasi lain.
- Organ tidak muncul di marker: marker harus datar, tidak silau, seluruh bingkai hitam terlihat, pencahayaan cukup.
- Layar kosong: periksa internet karena pustaka dimuat dari CDN.

## Catatan
Ikuti ketentuan mata kuliah mengenai penggunaan alat bantu (termasuk AI) dan cantumkan sesuai aturan yang berlaku.
