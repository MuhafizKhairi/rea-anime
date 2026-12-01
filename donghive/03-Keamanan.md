# 03 — Keamanan — Donghive 6.0

> Analisis statis (REA 7.0.0 + JADX 0.8.0 + apktool + strings DEX + strings
> native `.so`). APK tidak pernah dijalankan. Temuan adalah observasi statis,
> bukan hasil pengujian runtime — tidak ada yang diuji dengan eksploitasi.
> Nilai Google/Firebase API key diredact dari laporan public ini (1 Des 2026,
> setelah GitHub Secret Scanning menandainya); nilai aslinya tersimpan di arsip
> Drive `rea-anime-asli/donghive/` (lihat juga `02-API.md` §2.6).

## 3.1 Ringkasan penilaian

| Aspek | Status |
|---|---|
| Obfuscation kode aplikasi | **Ya, berat (R8 full-mode 9.2.14)** — 16.499 dari 17.722 kelas bernama 1–3 huruf; hanya 24 kelas app tidak diobfuscate |
| Certificate pinning | **Tidak terbukti aktif** (statis) — kode diagnostik pinning OkHttp ada, tapi tidak ada nilai pin hardcode |
| Root / emulator detection | **ADA, berlapis** — cek Java (`os1`) + native `getEnvironmentStatus()` (kode 0–4 terpetakan, §3.4) + Sentry; gate Play Store + tidak root + bukan emulator |
| Enkripsi kustom | **ADA — AES-256-CBC + AES-256-GCM native** (`libaes_native.so`); keenam secret native berhasil di-recover lewat Ghidra (§3.5/§3.15), nilai tidak ditulis di laporan |
| Cleartext traffic | **Diblokir** (tidak ada `usesCleartextTraffic` → default `false` target SDK 36) |
| Backup aplikasi | **Diizinkan** (`allowBackup=true`) tapi dengan pengecualian ketat — dengan satu celah device-transfer (lihat §3.2) |
| Signing | v2 + v3, 1 signer, source stamp Play Store ada; verifikasi kriptografis tidak dilakukan REA |
| Proteksi lisensi | **Dua lapis: PairIP license check + Play Integrity token** |
| Exported component berisiko | Rendah — 6 exported, hanya MainActivity milik aplikasi; sisanya komponen Google/WorkManager ber-permission sistem |
| Iklan / pelacak | AdMob + Firebase Analytics + Sentry self-hosted + Play Install Referrer |

Dibanding Wibuku (keamanan "biasa saja": tanpa pinning, tanpa deteksi root,
tanpa enkripsi kustom, cleartext diizinkan), Donghive jauh lebih dijaga:
license check di `attachBaseContext`, Play Integrity, gate lingkungan native,
dan brankas kunci native. Membajak/meng-clone aplikasi ini tidak cukup
dengan patch smali — license + integrity + native environment saling mengunci.

## 3.2 Obfuscation

- **R8 full-mode 9.2.14** (`min-api: 28`, `pg-map-id: 7248a190…` dari string
  R8 di DEX). 16.499 file smali root bernama pendek (1–3 huruf).
- Hanya 24 kelas app lolos obfuscation (`com/anichin/donghub/*` +
  `com/anichin/security/*`) — kemungkinan karena direferensikan dari
  manifest atau di-keep oleh aturan ProGuard.
- **Dampak:** inventaris fitur/model tidak bisa disusun dari nama kelas.
  Analisis ini bersandar pada string pool DEX, `strings.xml`, layout XML,
  manifest, dan path endpoint Retrofit yang masih literal.
- **Tidak ada `BuildConfig`** — tidak bisa memastikan apakah build ini
  `debuggable` dari sisi kode (manifest hasil decode apktool tidak
  mencantumkan `debuggable`, yang berarti nilai default `false`).

## 3.3 Certificate pinning & keamanan transport

- `smali_classes2/yy1.smali` (~baris 1394) membangun pesan kegagalan pinning
  ala OkHttp: SHA-256 public key sertifikat (`"sha256/"` + base64), DN, dan
  subjectAltNames — kode ini hanya dieksekusi saat pin terkonfigurasi dan
  tidak cocok.
- Namun: **tidak ada** kelas `okhttp3/CertificatePinner` bernama asli (nama
  sudah di-R8; direktori `okhttp3/` hanya tersisa `internal/`), **tidak ada**
  nilai pin (`sha256/…`) hardcode di string pool DEX (hanya 1 kemunculan
  string literal `"sha256/"` itu sendiri), dan **tidak ada** `<pin-set>` di
  `networkSecurityConfig` (file tidak ada).
- **Kesimpulan:** OkHttp hadir dan kode pinning-nya ikut ter-bundle, tapi
  **tidak terbukti dari statis** bahwa pin dikonfigurasi untuk host API
  Donghive — pin bisa saja dimuat dari konfigurasi server/native. Perlu
  konfirmasi dinamis (mis. intercept TLS) untuk menyatakan pinning aktif.
- **Cleartext:** manifest **tidak** mendeklarasikan `usesCleartextTraffic` →
  default `false` untuk targetSdk 36 (cleartext diblokir sistem). **Tidak
  ada** `networkSecurityConfig` di `res/xml/` (dan tidak dirujuk manifest).
  Tidak ada URL `http://` API di string pool DEX (yang ada hanya `http://`
  generik: `g.co/dev/packagevisibility`, `schemas.android.com`, dsb.).
  Semua host layanan yang terlihat memakai `https://`.

## 3.4 Deteksi root / emulator / debug — ADA, berlapis

Tidak ada library RootBeer / Magisk / Frida / Xposed (0 hit `RootBeer`,
`magisk`, `frida`, `xposed` di smali + strings). Deteksi yang ada adalah
buatan sendiri + Sentry + native:

- **`Los1;->D()` (root check, smali):** `B()` + `Build.TAGS` mengandung
  `test-keys` + file `/system/app/Superuser.apk` ada + file
  `/system/xbin/su` ada.
- **`Los1;->B()` (emulator check, smali):** `Build.PRODUCT` mengandung
  `sdk`, atau `Build.HARDWARE` mengandung `goldfish`/`ranchu`.
- **Pemakai:** `Li62` memanggil `D()` (2×) dan `B()` (2×) lalu menyimpan
  hasilnya sebagai `isRooted` ke objek info perangkat (`Lug0`, `Llf0.d`) —
  jadi status root/emulator dikumpulkan sebagai telemetri/fingerprint
  perangkat, bukan sekadar gate lokal. `Ls72` juga memanggil `B()`.
- **Sentry** (`smali_classes2/io/sentry/android/core/internal/util/i.smali`):
  daftar path su klasik — `/su/bin`, `/system/xbin/daemonsu`, `/sbin/su`,
  `/data/local/xbin/su`, `/system/bin/su`, `/system/xbin/su`,
  `/data/local/bin/su`, `/system/app/Superuser.apk` (deteksi root bawaan
  Sentry untuk tagging event).
- **Native (utama):** `MainActivity` memanggil
  `NativeAES.getEnvironmentStatus()` 2× (saat start + saat global error
  handler), hasilnya int 0–4 dipetakan ke enum `Lue3` (0 → `a`, 1/2 → `c`,
  3/4 → `d`, default `b` saat native tidak tersedia) lalu diteruskan ke
  `Lwr1;->p(...)`. **Arti tiap kode berhasil dipetakan lewat Ghidra
  1 Des 2026** (`FUN_00132270`, dipanggil dari `getEnvironmentStatus`):
  - `0` = lolos semua cek (lingkungan bersih).
  - `1` = **debugger terdeteksi** — `TracerPid != 0` di
    `/proc/self/status` (`FUN_001309b0`).
  - `2` = **hooking framework terdeteksi** — string `frida`, `xposed`,
    `substrate`, atau `lsposed` ditemukan di `/proc/self/maps`
    (`FUN_00130c1c`); cek ini di-cache dan hanya diulang tiap ±8,3 jam.
  - `3` = **nama package tidak cocok** — `Context.getPackageName() !=
    "com.anichin.donghub"` (`FUN_00130f88`; anti-repack/clone).
  - `4` = **sertifikat signing tidak cocok** — SHA-256 sertifikat
    signing (`FUN_00131248`, via PackageManager) tidak sama dengan salah
    satu dari dua fingerprint yang diterima native (`FUN_0013211c`).
    Fingerprint pertama = fingerprint APK ini sendiri
    (`b7b323c32ba9a85cf2032ee023572c22fc158dfe496019237764af2de2930332`,
    terverifikasi via `apksigner verify --print-certs`); fingerprint
    kedua =
    `0496f884eb08c5451b95f950b1f6b9c3d5d21361dbb1576d0a762cb2b12623d5`
    (sertifikat mana, belum teridentifikasi — bukan source-stamp cert).
  Gate yang sama (`FUN_00132350`, lolos ⟺ status 0) menjaga hampir semua
  method `NativeAES`: bila gate gagal, getter mengembalikan string kosong.
- **Pesan user-facing** (`smali/lf1.smali:1901`, string DEX): *"Aplikasi harus
  diunduh dari Google Play Store dan dijalankan di perangkat resmi. Pastikan
  perangkat tidak di-root, bukan emulator, dan Google Play Services
  tersedia."* — ditampilkan sebagai layar/pesan error (Compose),
  mengonfirmasi gate lingkungan: installer Play Store + tidak root + bukan
  emulator + Play Services tersedia.
- String DEX lain: `Test-keys aren't accepted on this build.`,
  `isEmulator=`, `isRooted=`,
  `Error checking whether application is running in an emulator.`
- **Debuggable:** tidak ada `android:debuggable` di manifest (default
  `false` untuk build release). String DEX `debuggable release cert app
  rejected` menunjukkan ada penolakan sertifikat debug di level
  aplikasi/native. Build R8 release (`compilation-mode: release`,
  `has-checksums: false`).

## 3.5 Enkripsi — AES-GCM native, semua kunci di `.so`

- `com/anichin/security/NativeAES.smali` — semua method `native` (tanpa
  implementasi Java): `decrypt(String, String)`,
  `decryptGCM(byte[], byte[], byte[])`, `encryptGCM(byte[], byte[], byte[])`,
  `encryptDeviceHash(String)`, `signRequest(String ×6)`,
  `getEnvironmentStatus()`, `getFallbackConfigUrls()`, `getSecretKeyHex()`,
  `getReleaseKeyHex()`, `getReleaseKeyAltHex()`, `getGCMSecretKeyHex()`,
  `getHmacSecretHex()`, `getIntegritySecretHex()`,
  `getStringObfuscatorKey()`, `getKeystoreAlias()`,
  `isKnownInstaller(String)`.
- `NativeBridge.loadLibrary()` me-load `libaes_native.so`
  (`System.loadLibrary("aes_native")`, flag `isAvailable()`).
- Pemakaian: `getSecretKeyHex` 2×, `getReleaseKeyHex` /
  `getReleaseKeyAltHex` / `getGCMSecretKeyHex` masing-masing 1×,
  `getIntegritySecretHex` 2×, `decrypt` 2×, `encryptGCM` / `decryptGCM`
  masing-masing 2×, `getFallbackConfigUrls` 1× (di `bj3`, hasilnya di-split
  per newline `\n` → daftar URL konfigurasi fallback), `getKeystoreAlias`
  1×, `getStringObfuscatorKey` 1×, `encryptDeviceHash` 1×,
  `isKnownInstaller` 1×, `signRequest` dideklarasikan (pemanggil tidak
  teridentifikasi dari nama obfuscated).
- `libaes_native.so`: stripped, satu-satunya simbol ekspor `JNI_OnLoad`
  (registrasi JNI dinamis — 16 method, tabel lengkap di `02-API.md`
  §2.9), toolchain Clang 17.0.2 (NDK r487747d). Dari 1.300 string `.so`:
  **tidak ada** URL/host/key plaintext; string aplikasi yang terlihat
  hanyalah nama-nama method JNI dan beberapa fragmen JSON
  (`"ni":"`, `"sg":"`, `"np":true/false`). Kunci AES/HMAC/Integrity
  dirakit runtime dari blob `.rodata` lewat decoder XOR — **deep
  research Ghidra 1 Des 2026 berhasil me-recover keenam secret native
  (string hex 64 karakter = 32 byte) + kunci obfuscator 16 byte + URL
  fallback config; nilai secret tidak ditulis di laporan ini** (detail
  di `02-API.md` §2.9). Koreksi penting: `decrypt()` adalah
  **AES-256-CBC**; `getSecretKeyHex()` dan `getKeystoreAlias()`
  mengembalikan nilai yang sama; literal 16-byte yang dulu dicatat
  sebagai alias keystore ternyata adalah kunci obfuscator string; kunci
  AES device-hash di-hardcode di native (titik lemah).
- Konsekuensi: URL basis API juga tidak ada di DEX — hanya path
  `/api/v1/…` (puluhan endpoint) dan `/api/v2/auth/refresh-token`. Basis URL
  berasal dari native (`getFallbackConfigUrls`) dan/atau Remote Config.

## 3.6 Backup — `allowBackup=true` tapi aturan pengecualian ketat (dengan satu celah)

- `android:allowBackup="true"`, `fullBackupContent=@xml/backup_rules`,
  `dataExtractionRules=@xml/data_extraction_rules`.
- **Cloud backup** mengecualikan: file `signing.enc`, direktori `datastore/`,
  database `DongHub_db_v1` (+ `-wal`, `-shm`), **seluruh** `sharedpref`.
- **Device transfer** mengecualikan: `signing.enc`, `datastore/`, seluruh
  `sharedpref` — **tapi TIDAK mengecualikan database**. Artinya database
  Room `DongHub_db_v1` (riwayat, favorit, dsb.) ikut pindah saat transfer
  perangkat, walau tidak ikut cloud backup. Ini inkonsisten dan patut dicatat.
- `signing.enc` (file yang dikecualikan di kedua aturan) dirujuk juga sebagai
  string di DEX — kemungkinan file penanda/kunci request-signing lokal.

## 3.7 Play Integrity + PairIP license check — dua lapis proteksi lisensi

**PairIP (proteksi aplikasi, berjalan pertama):**
- Manifest `application android:name=com.pairip.application.Application`;
  kelas itu `extends DonghubApplication` dan di `attachBaseContext`
  memanggil `LicenseClient.checkLicense(context)` **sebelum**
  `super.attachBaseContext` — license check jalan paling awal saat app launch.
- `LicenseClient` (2.737 baris smali, LVL v2): `checkLicense`,
  `bindToLicensingService`, `checkLicenseInternal`, `processResponse`,
  `populateInputDataForLicenseCheckV2`, `getLicensePubKey` (kunci publik RSA
  hardcode — lihat §3.9), `isLocalCheckPassed`,
  `performLocalInstallerCheck`, `checkTrialStatus`,
  `scheduleRepeatedLicenseCheck` (cek berulang), `retryOrThrow`,
  `handleError` → `createCloseAppIntentOrExitIfAppInBackground` (gagal
  lisensi → tutup app). `LicenseActivity` (`exported=false`) +
  `LicenseContentProvider` + permission `CHECK_LICENSE` (manifest).
- Ada juga `isKnownInstaller` (native) — kemungkinan memeriksa installer =
  Play Store.

**Play Integrity (Google):**
- 115 kelas `com.google.android.play.core.integrity`; pemakaian:
  `IntegrityManagerFactory.createStandard(context)` →
  `StandardIntegrityManager.requestIntegrityToken(...)` (pemanggil di smali
  obfuscated: `p68`, `q3a`, `s68`, `yy6`).
- String DEX: `integrityToken`, `integrityTokenExpiry`,
  `integrityTokenGeneratedAt`, `integrityResult`, error
  `DeviceIntegrityFailed`, `InvalidIntegrityToken`, `IntegrityRateLimit` —
  token Integrity dipakai sebagai bukti perangkat ke server (kemungkinan
  diserahkan bersama request API / saat login).

## 3.8 Sentry — self-hosted, auto-init mati

- DSN self-hosted (manifest `io.sentry.dsn`):
  `https://e56e75f8627f248e5df4d611e2251e0f@sentry.donghubdev.com/2`
- `io.sentry.auto-init=false`, `traces.sample-rate=0.2`,
  `ignored-exceptions-for-type` = `CancellationException` (Java + Kotlin
  coroutines).
- Provider: `SentryInitProvider`, `SentryPerformanceProvider` (initOrder
  200), `SentryNdkPreloadProvider` (initOrder 2000000000); `libsentry.so` +
  `libsentry-android.so` native; session replay + screenshot ikut ter-bundle.
- Pertimbangan: siapa pun yang punya DSN bisa mengirim event palsu /
  membanjiri Sentry project 2 — pertimbangkan rate-limit / allowlist di sisi
  server Sentry.

## 3.9 API key & kredensial (key diredact; lengkap di `02-API.md` §2.6)

| Jenis | Lokasi | Nilai |
|---|---|---|
| Google / Firebase API key (**AKTIF**) | `res/values/strings.xml:263` `google_api_key` dan `:265` `google_crash_reporting_api_key` (nilai identik) | `[REDACTED — nilai asli tersimpan di arsip Drive rea-anime-asli]` |
| Firebase App ID | `strings.xml:264` | `1:1013843930515:android:5c1f7e183e0bc497fe8c66` |
| Firebase Storage bucket | `strings.xml:266` | `donghub-1ad1f.firebasestorage.app` |
| OAuth 2.0 client ID | `strings.xml:181` `default_web_client_id` | `1013843930515-48tdd2r1a8c5cdgjlgpptq8onecr4gej.apps.googleusercontent.com` |
| AdMob Application ID | `strings.xml:30` `admob_id_app` | `ca-app-pub-7464040146689005~2360855288` |
| Sentry DSN | `AndroidManifest.xml:78` | `https://e56e75f8627f248e5df4d611e2251e0f@sentry.donghubdev.com/2` |
| Kunci publik RSA lisensi PairIP (2048-bit, base64 SPKI, 392 karakter; SHA-256 `7ef18bb1b9df9ff5f2f10387b373232f17756154e77a5163966fe43fd618d249`) | `smali/com/pairip/licensecheck/LicenseClient.smali:83` | `MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAl0ptFWbVSrH+g6i895GSBmRgo4+LnZJtgBfriZDb5qP2bCxt4UVPSR06Le9h7ShdWM7EMiaGwcS0qFH1sf9a1NOie07RJibsIk/MuTQf268fQteEW+quvyqXDDIctHWFJt4gKWgGXQ7VG1YQPO5xSaoh0OFfGe5b1k0NVeQ2o5kBSgUwyCLRBZr3Paielqb2NfRj5fBtyHYrpyzwQoMC/hoRmttMNNNOIZ+oeAjy+f4XWgIDq5viAR7u7HKIBJLdegTrqr6NZT1IcWH9bIHPN0v9enAvElNDvrI4+5i+/VOS5OWRJZbvvU3ga6Gzj96TLNyctDJTZfM9KJL5TmeMewIDAQAB` |
| Crashlytics mapping ID | `strings.xml:130` | `c285ca018b8e43579b59fafebc6797df` |
| Kunci obfuscator string (native, 16 byte ASCII) | `getStringObfuscatorKey()` | (nilai tidak ditulis di laporan ini) |
| Alias keystore (native) | `getKeystoreAlias()` | string hex 64 karakter, identik dengan `getSecretKeyHex()` (nilai tidak ditulis di laporan ini) |

**Penilaian:** satu-satunya key AKTIF yang bocor statis adalah Firebase API
key — normal untuk aplikasi Firebase, tapi pastikan di Cloud Console key
itu dibatasi ke API yang dipakai dan ke package `com.anichin.donghub` +
SHA-1 penanda tangan. Kunci publik RSA PairIP dan kunci publik Tink ECDSA
(2 keyset di DEX, primaryKeyId 3082780888 & 3315199819) aman by-design.
Secret aplikasi sesungguhnya (AES/HMAC/Integrity) berhasil di-recover lewat
Ghidra (§3.5, `02-API.md` §2.9); nilainya tidak ditulis di laporan ini. Tempat yang digeledah dan nihil: `AKIA`, `ghp_`,
`xox-`, `supabase`, `tmdb`, `anilist`, `jikan`, `myanimelist`, `midtrans`,
`xendit`, `tripay`, `saweria`, `trakteer`, `firebaseio`, `client_secret`
(semua 0 hit di 79.870 string DEX).

## 3.10 Permission — analisis risiko

16 permission di manifest APK base:

| Permission | Risiko | Keterangan |
|---|---|---|
| `INTERNET` | Wajar | Aplikasi streaming |
| `ACCESS_NETWORK_STATE` | Wajar | Cek koneksi |
| `WRITE_EXTERNAL_STORAGE` (maxSdk 29) | Wajar (legacy) | Download file (Android 10 ke bawah relevan; min SDK 32) |
| `READ_EXTERNAL_STORAGE` (maxSdk 32) | Wajar | Pulihkan unduhan dari folder publik |
| `POST_NOTIFICATIONS` | Wajar | Notifikasi episode baru, chat, DM, giveaway |
| `FOREGROUND_SERVICE` + `FOREGROUND_SERVICE_DATA_SYNC` | Wajar | Download foreground service |
| `WAKE_LOCK` | Wajar | Menahan layar saat menonton |
| `AD_ID` + `ACCESS_ADSERVICES_*` (3) | Privasi | Iklan AdMob (ID iklan, attribution, topics) |
| `com.google.android.c2dm.permission.RECEIVE` | Wajar | FCM push |
| `com.google.android.finsky.permission.BIND_GET_INSTALL_REFERRER_SERVICE` | Wajar | Atribusi instalasi Play |
| `com.android.vending.CHECK_LICENSE` | Wajar | Lisensi PairIP / Play LVL |
| `com.anichin.donghub.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` (signature) | Wajar | Permission internal aplikasi sendiri |

Tidak ada permission lokasi, kontak, SMS, kamera, atau mikrofon.
`requestLegacyExternalStorage=true`, `largeHeap=true`.

## 3.11 Exported component

Dari 46 komponen, yang `exported=true` hanya 6; sisanya milik library
AndroidX/Google atau milik aplikasi yang tertutup:

| Komponen | Exported | Penilaian |
|---|---|---|
| `com.anichin.donghub.MainActivity` | true (LAUNCHER) | Wajar — pintu masuk aplikasi |
| `com.google.android.gms.auth.api.signin.RevocationBoundService` | true | Google; dilindungi permission `…auth.api.signin.permission.REVOCATION_NOTIFICATION` |
| `com.google.firebase.iid.FirebaseInstanceIdReceiver` | true | Dilindungi permission `com.google.android.c2dm.permission.SEND` |
| `androidx.work.impl.background.systemjob.SystemJobService` | true | WorkManager; dilindungi `android.permission.BIND_JOB_SERVICE` |
| `androidx.work.impl.diagnostics.DiagnosticsReceiver` | true | Dilindungi permission `android.permission.DUMP` |
| `androidx.profileinstaller.ProfileInstallReceiver` | true | Dilindungi permission `android.permission.DUMP` |

Semua komponen milik aplikasi lainnya (`CrashActivity`,
`NetworkValidationActivity`, `ActionActivity`, `DatabaseErrorActivity`,
`DownloadForegroundService`, `FirebaseMessagingService`, kedua receiver
notifikasi, `FileProvider`, `LicenseActivity`) `exported=false`.
`com.yalantis.ucrop.UCropActivity` tanpa atribut `exported` dan tanpa
intent-filter → default `false` di targetSdk 36.

### FileProvider — `root-path` terlalu luas

- `androidx.core.content.FileProvider`, `exported=false`,
  `grantUriPermissions=true`, `provider_paths.xml` berisi `external-path`,
  `external-files-path` (Download/, Movies/), `files-path`, `cache-path`,
  `external-cache-path`, dan **`root-path` path="."** — FileProvider bisa
  melayani file apa pun di bawah root internal. Risiko terbatas karena
  provider tidak exported dan URI hanya dibagikan via grant ke penerima
  intent tertentu; tetap layak dipersempit ke direktori yang dibutuhkan saja.

## 3.12 Iklan, pelacak & privasi

- **AdMob App ID** (dari `strings.xml:30`):
  `ca-app-pub-7464040146689005~2360855288`. Jenis iklan: banner,
  interstitial + timer, rewarded, native, app-open, offline-ads — dan iklan
  dipakai sebagai "mata uang akses" (`api/v1/access/claim-ads|claim-timer|
  start-timer`).
- **Firebase Analytics / Measurement** aktif (AppMeasurementService/Receiver).
- **Ad ID & Topics API** — permission `AD_ID` dan `ACCESS_ADSERVICES_*`.
- **Install Referrer** — atribusi instalasi.
- **Sentry self-hosted** (`sentry.donghubdev.com`) — crash + performance +
  session replay.
- **Adblock dideteksi server:** `AdblockConfig`, `AdGuardCheckItem`; string
  `config_unreachable_step_adblock = 2. Jeda aplikasi pemblokir iklan
  seperti AdGuard atau Blokada`.
- **Anti-spam sosial:** report episode/member (`api/v1/report/*`), ban
  (`BanStatusRequest`, `AdminUserActionRequest`), `force_logout` via FCM.
- **WebView / browser internal:** `WebViewRoute` + Custom Tabs query di
  manifest — ada browser dalam aplikasi.

## 3.13 Evidence ID REA

| Pemeriksaan | Evidence ID |
|---|---|
| `inspect-android-package` (parent) | `ev_cb412062fe1af81bec697f2a7e81061544414d4198dc8a9e99e3bfc36f0bc51b` |
| `inspect-apk-signature` (parent) | `ev_1414ad46cdb47ca3926fd22be33ff4df46f43637442d19ffded01cd9a2c2b736` |
| `inspect-android-class` `NativeAES` (parent) | `ev_a973e17b96ac24f6e8ed8ed8af12e2578a563c04bbd21aa002a111d42127e602` |

## 3.14 Yang belum terjawab

- Apakah certificate pinning aktif (perlu uji TLS dinamis).
- Apakah token sesi disimpan aman dan bagaimana skema autentikasi per-request
  (Bearer + HMAC signing; bentuk kanonis `a:b:c:d:e` terkonfirmasi di §2.9,
  detail pemanggil di kelas obfuscate).
- Fingerprint SHA-256 kedua yang diterima native sebagai sertifikat signing
  — sertifikat mana, belum teridentifikasi.

## 3.15 Deep research native (Ghidra 12.2) — 1 Desember 2026

Ghidra **12.2** diinstal (`~/workspace/rea-tools/ghidra-12.2/`, JDK 25;
`rea doctor --provider ghidra` sehat) dan dipakai membongkar
`libaes_native.so` sampai level pseudocode + decoder. Detail lengkap
(metode, tabel JNI 16 method, decoder XOR, format tiap fungsi) ada di
`02-API.md` §2.9 — ringkasan dari sisi keamanan:

- **Gate lingkungan** (`FUN_00132350`, lolos ⟺ status 0) menjaga hampir
  semua method native; bila gagal, secret tidak keluar (getter
  mengembalikan string kosong). Lapisan ceknya: debugger (`TracerPid`
  di `/proc/self/status`), hooking framework (`frida`/`xposed`/
  `substrate`/`lsposed` di `/proc/self/maps`, cache ±8,3 jam), nama
  package (`com.anichin.donghub`), dan SHA-256 sertifikat signing
  (dua fingerprint diterima — satu = APK ini, satu belum
  teridentifikasi). Arti kode 0–4 lengkap di §3.4.
- **Enam secret native berhasil di-recover** (masing-masing string hex
  64 karakter = kunci 32 byte): secret key (= alias keystore),
  integrity, GCM, release, release-alt, HMAC. Nilai tidak ditulis di
  laporan ini.
- **Format kripto terkonfirmasi**: `decrypt()` = AES-256-CBC
  (`hex(IV) + hex(ct)`); `encryptGCM/decryptGCM` = AES-256-GCM
  (`ct || tag 16 byte`, IV 12 byte); `signRequest` = HMAC-SHA256 atas
  pesan kanonis `a:b:c:d:e` dengan kunci turunan SHA-256 dari secret
  HMAC; `encryptDeviceHash` = JSON + field `ni` (nama paket installer),
  `np` (installer == Play Store), `sg` (hex SHA-256 sertifikat signing),
  lalu AES-256-CBC.
- **Titik lemah baru**: kunci AES `encryptDeviceHash` di-hardcode di
  native — siapa pun yang membongkar `.so` bisa mendekripsi payload
  device-hash. Selain itu, seluruh skema bertumpu pada secret yang
  kini ter-recover dari `.rodata` — keamanan "brankas native" ini
  bergantung pada tidak adanya analisis disassembly, bukan pada
  kerahasiaan yang kuat.

Evidence Ghidra: `rea analyze` `libaes_native.so`
`ev_afc09d5ae0d458158d770c72f11e098e054aeddf04c1439a4b46af9aa140e176`;
`getEnvironmentStatus`
`ev_bd8df4aaea39dad6d9c5fefcbfa6154c2c533d3711aba57030ca999e30c1a252`;
`getFallbackConfigUrls`
`ev_b5a10c53c2d8e1e4a078136950146140c397abab4f20e04896de4587052fcb73`;
`isKnownInstaller`
`ev_6ebc26d678701e3e8c6b220ffb10e2d10a310cd45c09f44dfb874ac49ce6dea0`.
