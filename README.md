# DOLPHIN STUDIO

Aplikasi browser mandiri untuk memperbesar gambar dan mengekspor hasilnya.

## Menjalankan

Buka `index.html` di browser modern. Tidak perlu instalasi atau server. Pemrosesan gambar berlangsung di browser pada perangkat Anda.

## Fitur

- Input PNG, JPG/JPEG, WEBP, dan SVG.
- Pilihan ukuran 1×, 2×, 4×, 6×, 8×, dan 10×.
- Pratinjau gambar asli dan hasil secara berdampingan.
- Zoom bersama dengan roda mouse atau tombol `+` / `−`; tombol `↺` mengatur ulang zoom.
- Geser gambar dengan menahan klik kiri dan menariknya; pratinjau asli dan hasil bergerak bersama.
- Interpolasi tinggi, sedang, atau piksel tajam.
- AI lokal Real-ESRGAN ×4 untuk membangun ulang detail foto, dengan pilihan model detail tinggi atau model ringan.
- Ekspor PNG, JPG, atau SVG.
- Ekspor SVG vektor hasil trace: bidang warna menjadi objek path terpisah yang dapat dipilih, diubah warnanya, dan diatur ulang di CorelDRAW.
- Jika sumber berupa SVG, aplikasi otomatis memilih mesin Standar dan ekspor SVG agar objek vektor dipertahankan.
- Penggeser penajaman untuk meningkatkan ketegasan tepi.
- Hasil dibatasi sampai 16 megapiksel agar penajaman tetap stabil di memori browser.

## Catatan format dan kualitas

Mode AI adalah pilihan bawaan dan gratis. Inferensi berjalan di perangkat Anda, tanpa API berbayar. Model **Detail tinggi** menggunakan Real-ESRGAN x4plus ONNX (~34 MB) melalui WebGPU. Jika perangkat tidak mendukung model tersebut, aplikasi otomatis memakai model ringan (~5 MB). Model ringan juga dapat dipilih langsung untuk ponsel/perangkat dengan memori terbatas. Model dan runtime diunduh saat pertama dipakai dan memerlukan koneksi internet. Model super-resolution dapat membentuk tekstur yang masuk akal dari detail yang hilang; periksa hasilnya untuk memastikan detail tetap sesuai sumber. Untuk SVG yang ingin tetap vektor dan PNG dengan transparansi, pilih mode Standar.

Mode Standar memakai interpolasi browser dan penajaman tepi, bukan model AI. Pratinjau menyesuaikan kedua gambar ke kotak tampilan yang sama; cek angka resolusi di bagian atas pratinjau untuk membandingkan jumlah piksel hasilnya.

SVG sumber tetap berupa vektor saat diekspor sebagai SVG; elemen sumber dipertahankan dan ukuran halaman diperbesar sesuai skala. Buka file hasil `.svg` di CorelDRAW untuk mengedit objek dan gunakan SVG untuk cetak agar bentuk vektor tetap tajam pada berbagai ukuran. Jika sumbernya foto atau raster yang tertanam, bagian tersebut tetap raster dan tidak berubah menjadi kurva vektor yang dapat diedit per titik.

Untuk foto, pilih **SVG vektor · edit garis & warna** dan atur jumlah warna. Ini men-trace gambar menjadi path dan bidang warna yang dapat diedit di CorelDRAW. Hasil terbaik untuk logo, ikon, dan ilustrasi dengan warna terbatas. Foto dapat menghasilkan banyak bentuk berwarna dan tidak akan sama persis dengan foto asli. Jika ingin mempertahankan piksel foto, pilih PNG/JPG atau SVG gambar tertanam.

Ekspor JPG dapat menghilangkan transparansi. Gunakan PNG untuk mempertahankannya.

Model AI: [Real-ESRGAN x4plus ONNX](https://huggingface.co/othytenk/realesrgan-x4plus) (lisensi BSD-3-Clause) dan [Real-ESRGAN general x4v3](https://huggingface.co/vlad-grig/realesr-general-x4v3-onnx). Runtime: [ONNX Runtime Web](https://onnxruntime.ai/docs/tutorials/web/).

