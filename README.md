# INSIDE THE DRIVE — Cinematic Interactive Presentation v6

Website presentasi interaktif 15 slide tentang fenomena elektromagnetik pada Hard Disk Drive.

## Isi paket
- `index.html` — seluruh aplikasi dalam satu file; tidak membutuhkan build step.
- Navigasi slide, daftar slide, fullscreen, keyboard navigation.
- Adegan visual 3D berbasis CSS perspective transforms (platter berlapis, spindle, actuator arm) dengan gerakan dan versi diam.
- Visualisasi 2D berbasis Canvas yang dianimasikan untuk diagram ilmiah.
- Diagram 2D statis/bergerak, animasi transisi, partikel, dan visual berlapis.
- Laboratorium interaktif: write field, thermal stability, HAMR, sensor, Wallace spacing loss, dan VCM.
- Quiz dengan feedback dan XP.

## Cara menjalankan
1. Ekstrak ZIP.
2. Buka folder `inside_the_drive_v6`.
3. Klik dua kali `index.html`, lalu buka dengan Chrome atau Edge.
4. Untuk pengalaman terbaik gunakan layar laptop/desktop dan fullscreen.

Tidak memerlukan Node.js, npm, server, library CDN, atau koneksi internet. Semua kode berada di `index.html`.

## Kontrol
- `←` / `→` atau tombol BACK / NEXT: berpindah slide.
- `Home` / `End`: slide pertama / terakhir.
- `Space`: slide berikutnya.
- Tombol Slides: membuka navigator.
- Tombol fullscreen: masuk/keluar layar penuh.
- Drag pada visual kanvas: memutar sudut pandang sesuai dukungan adegan.
- Gunakan slider dan tombol eksperimen untuk mengubah parameter.

## Catatan visual dan akademik
- Lapisan 3D CSS menggunakan perspektif dan transformasi sumbu X/Y/Z; objek platter, spindle, dan actuator memiliki kedalaman visual dan animasi rotasi.
- Canvas ilmiah 2D menggambar model perspektif dan gerakan yang disederhanakan. Diagram statis digunakan untuk merangkum relasi konsep.
- Model eksperimen bersifat edukatif, bukan simulasi FEM, micromagnetic solver, atau prediksi performa produk nyata.
- Angka, asumsi, dan terminologi materi mengikuti isi prototipe sumber sebelumnya. Cocokkan kembali dengan artikel IEEE asli sebelum penggunaan akademik final.

## Deploy ke GitHub Pages
1. Ekstrak ZIP.
2. Upload `index.html` ke root repository.
3. Buka Settings → Pages.
4. Pilih Deploy from a branch → `main` → `/ (root)` → Save.


## Perubahan v7
- Rotasi berbasis waktu dengan inersia saat drag dilepas, tanpa lonjakan sudut.
- Actuator arm bergerak dengan model pegas teredam (percepat, overshoot kecil, settle, jeda).
- Platter bershading logam + bayangan; blok sensor dan SMR punya sisi atas, sisi samping, dan bayangan.
- Parameter lab (fly height, HAMR, grain) berubah halus, tidak melompat.
- Perbaikan bug: adegan SMR sebelumnya tidak pernah tergambar.

- v8: semua adegan canvas ditulis ulang mengikuti foto drive asli (platter, hub 6 baut, actuator arm, VCM, flex cable) dengan alur kerja komponen: spindle → VCM (Lorentz) → air bearing → read/write; Ampère write head, LMR/PMR, stabilitas termal, HAMR, sensor MR, spacing loss, VCM seek, SMR/TDMR.

- v9: perbaikan tombol komponen di slide Anatomy (nama fungsi bentrok dengan properti Element.part); animasi slide 5,6,8,9,10,11,13 memakai pegas teredam (bit berputar dengan overshoot), bit 3D, bayangan, dan jejak partikel; perbaikan logika HAMR agar bit benar-benar ditulis saat panas.

- v10: perbaikan canvas kosong di slide pembuka (dt negatif pada frame pertama mematikan loop animasi).

- v11: logika HAMR dipadukan: suhu (25/250/430/25 °C), Hc(T) ≈ sqrt(1−T/Tc) dengan Tc ≈ 450°C, medan tulis 15 kOe; angka suhu di panel mengikuti suhu di bawah write pole.
