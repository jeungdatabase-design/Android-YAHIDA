YAHIDA - pembungkus Android (WebView) dengan FLAG_SECURE

Cara bangun APK:
1. Buka Android Studio -> Open -> pilih folder ini.
2. Tunggu Gradle sync selesai.
3. Build > Build App Bundle(s) / APK(s) > Build APK(s).
   APK ada di app/build/outputs/apk/debug/app-debug.apk
   (untuk dibagikan ke siswa, pakai Build > Generate Signed Bundle / APK).

Memperbarui isi LMS: ganti app/src/main/assets/index.html dengan index.html versi terbaru,
lalu naikkan versionCode di app/build.gradle dan bangun ulang.

CARA TANPA ANDROID STUDIO (GitHub, gratis):
1. Buat akun di github.com, lalu buat repository baru (Private).
2. Klik "uploading an existing file", seret SEMUA isi folder ini
   (termasuk folder .github) lalu Commit.
3. Buka tab Actions, tunggu "Build APK" selesai (sekitar 3-5 menit).
4. Buka hasil build, unduh artifact "YAHIDA-apk", ekstrak, dan pasang app-debug.apk di HP.
