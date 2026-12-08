# Panduan Build APK Android — DesaKasa Warga v8.0.9

Proyek ini adalah aplikasi Android Native (Kotlin + WebView) resmi untuk **DesaKasa Warga**, sudah dilengkapi:
- Splash Screen & Ikon Resmi DesaKasa (semua resolusi Android `mdpi` s/d `xxxhdpi`)
- Deteksi mode native otomatis (`DesaKasaAndroidApp/8.0.9`) sehingga halaman `/warga/login` tampil bersih penuh layar tanpa header/footer web
- Upload file (Scan KK, Foto Profil, Lampiran Surat) langsung dari kamera/galeri HP
- Unduh surat PDF & dokumen langsung ke folder Downloads HP
- Membuka WhatsApp, Telegram, Maps, dan media sosial di aplikasi native HP
- Tarik ke bawah untuk memuat ulang (*Swipe-to-Refresh*) & layar offline

## Mengganti URL Khusus 1 Domain Desa (Opsional)
Buka file `app/build.gradle`, ubah baris `BASE_URL` dan `app_name` di `app/src/main/res/values/strings.xml`:
```groovy
buildConfigField "String", "BASE_URL", "\"https://domaindesaanda.id/warga/login?app=android\""
```
Default sudah mengarah ke `https://desakasa.cloud/warga/login?app=android`.

---

## Cara 1 — Build APK Otomatis di GitHub (Paling Mudah, Tanpa Install Android Studio)
1. Buat repository baru di GitHub (bisa Private), lalu unggah seluruh isi folder `DesaKasaWargaAPK/` ke repository tersebut.
2. Buka tab **Actions** → pilih workflow **Build APK DesaKasa Warga** → klik **Run workflow** (atau otomatis jalan saat push).
3. Tunggu ±2–3 menit sampai status centang hijau, lalu unduh file **`DesaKasa-Warga-v8.0.9.apk`** pada bagian **Artifacts** di halaman hasil build.

## Cara 2 — Build APK di Android Studio (PC / Laptop)
1. Ekstrak `DesaKasaWargaAPK/`, buka **Android Studio** → **Open** → pilih folder `DesaKasaWargaAPK`.
2. Tunggu Gradle Sync selesai.
3. Klik menu **Build → Build Bundle(s) / APK(s) → Build APK(s)** (atau **Generate Signed Bundle / APK** untuk upload ke Google Play Store).
4. File `.APK` jadi berada di `app/build/outputs/apk/release/app-release.apk`.

## Cara 3 — Instan via PWABuilder (Tanpa Kode)
Karena `manifest-warga.json` pada patch v8.0.9 sudah berstandar TWA/PWA penuh:
1. Buka `https://www.pwabuilder.com`, masukkan URL `https://desakasa.cloud/warga/login`.
2. Pilih **Package for Stores → Android → Download Package** untuk langsung mendapatkan `.APK` & `.AAB` Play Store.

---

## Upload APK ke Server DesaKasa
Setelah file `DesaKasa-Warga-v8.0.9.apk` selesai diunduh:
1. Login ke Panel Admin / Programmer → buka menu **`Aplikasi Android`** (`/portal-admin/aplikasi-android`).
2. Unggah file `.APK` tersebut lalu klik **Simpan**.
3. Tombol **`🤖 Unduh APK Android`** pada halaman `/warga/login` otomatis langsung mengunduhkan APK ke HP warga!
