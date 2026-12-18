# FORM CHECKLIS MAPING — Aplikasi Android Offline Pemetaan Drone

Aplikasi Android untuk pencatatan **Pre-Flight & Post-Flight Mapping Drone** di lapangan (100% offline), dilengkapi:
- **GPS Real-Time Native Android** (WGS84, DMS, UTM, Multi-Point GCP/Base RTK/AOI, Plot Peta Sketsa Offline, Ekspor CSV & KML).
- **Foto Real-Time** (Kamera Live & Kamera Bawaan HP) dengan stempel otomatis Waktu & GPS untuk **Fisik Drone**, **Info Cell Baterai & Tampilan Layar Remote**, **Rencana Panjang Lintasan**, dan **Kondisi Pasca Terbang**.
- **Laporan Panjang Lintasan (Pre-Flight)** + kalkulasi otomatis dari titik GPS & estimasi baterai.
- **Tanda Tangan Digital**, **Cetak / Simpan PDF A4 Native Android**, **Bagikan WhatsApp**, dan **Sinkronisasi Riwayat Antar Perangkat** (Firebase / Google Drive).

## Cara Build APK Otomatis di GitHub (Tanpa Android Studio)

1. Buat repository baru di https://github.com/new (misalnya `form-checklis-maping`).
2. Upload seluruh isi folder proyek ini ke repository tersebut (pastikan folder `.github/workflows/build-apk.yml` ikut terunggah).
3. Buka tab **Actions** di repository GitHub Anda → tunggu workflow **Build APK - FORM CHECKLIS MAPING** selesai (centang hijau ±2 menit).
4. Klik run yang selesai → gulir ke **Artifacts** → unduh **`FORM-CHECKLIS-MAPING-APK`** → ekstrak file ZIP untuk mendapatkan **`FORM-CHECKLIS-MAPING.apk`**.
5. Pindahkan file `.apk` ke HP Android lalu ketuk untuk menginstal.
