# Cara Mendapatkan File `.apk` Otomatis dari GitHub (Tanpa Instal Android Studio)

Ikuti 4 langkah mudah ini. Server GitHub akan merakitkan file `.apk` untuk tim kalian secara otomatis dan gratis:

## Langkah 1: Buat Repositori Baru di GitHub
1. Buka [github.com](https://github.com) dan login (atau daftar akun gratis).
2. Klik tombol **+** di pojok kanan atas → pilih **New repository**.
3. Isi nama repositori, misalnya `perisaicek-ai-apk`, lalu klik **Create repository**.

## Langkah 2: Unggah Seluruh Isi Folder Ini ke GitHub
> **Penting:** Pastikan folder tersembunyi `.github/workflows/build-apk.yml` ikut terunggah karena file itulah yang menyuruh GitHub merakit `.apk`.

* **Cara Termudah (Lewat Terminal / Git Bash di Laptop):**
  Ekstrak file `.zip` ini, buka terminal di dalam folder hasil ekstrak, lalu jalankan:
  ```bash
  git init
  git add .
  git commit -m "Build PerisaiCek AI APK"
  git branch -M main
  git remote add origin https://github.com/USERNAME_ANDA/perisaicek-ai-apk.git
  git push -u origin main
  ```
* **Alternatif Tanpa Git (Lewat Website GitHub):**
  1. Unggah file `package.json`, `capacitor.config.json`, folder `www/`, dan folder `scripts/` lewat menu **uploading an existing file**.
  2. Setelah itu klik **Add file → Create new file**, ketik nama file persis seperti ini:
     `.github/workflows/build-apk.yml`
  3. Salin isi dari file `.github/workflows/build-apk.yml` yang ada di paket ini, tempel ke editor GitHub, lalu klik **Commit changes**.

## Langkah 3: Tunggu ±3 Menit Hingga Proses Perakitan Selesai
1. Di halaman repositori GitHub kalian, klik tab **Actions** di bagian atas.
2. Kalian akan melihat proses bernama **Build Android APK Otomatis** sedang berjalan (ikon kuning berputar).
3. Tunggu sekitar 2–4 menit sampai ikonnya berubah menjadi **centang hijau (✓)**.

## Langkah 4: Unduh File `.apk`
1. Klik judul proses yang sudah centang hijau tersebut.
2. Gulir ke bagian paling bawah pada kotak **Artifacts**.
3. Klik **`PerisaiCek-AI-APK`** untuk mengunduh file `.apk`-nya!
4. Ekstrak file unduhan tersebut untuk mendapatkan `app-debug.apk`, kirim ke HP Android lewat WhatsApp/kabel data, lalu instal.
