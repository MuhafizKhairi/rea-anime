# 01 — Sistem: Identitas, Build, Teknologi & Arsitektur — Donghive 6.0

> Analisis statis (REA 7.0.0 + JADX 0.8.0 + apktool 3.0.3 + strings DEX).
> APK tidak pernah diinstal atau dijalankan.
> Bahasa: Indonesia. Ringkasan — tidak ada kode decompile utuh di file ini.

## 1.1 Identitas aplikasi

| Item | Nilai |
|---|---|
| Nama aplikasi | Donghive (nama paket lama: Donghub) |
| Package | `com.anichin.donghub` |
| Version name | 6.0 |
| Version code | 85 |
| Rilis (APKPure) | 14 November 2026 |
| Sumber file | APKPure, format XAPK (split APK) |
| Min SDK | 32 (Android 12L) |
| Target SDK | 36 (Android 16) |
| Compile SDK | 37 (Android 17) |
| Application class | `com.pairip.application.Application` (membungkus `com.anichin.donghub.DonghubApplication` — proteksi PairIP, lihat `03-Keamanan.md` §3.8) |
| Tema | `@style/Theme.Donghub` (Material 3, terang + gelap) |
| Split APK | base + `config.arm64_v8a` + `config.en` + `config.mdpi` |

Catatan nama: kode, database (`DongHub_db_v1`), dan deep link internal
(`donghub-internal://`) masih memakai nama lama **Donghub**, sementara nama
tampil dan string UI sudah memakai **Donghive**. Ini konsisten dengan
rebranding Donghub → Donghive yang belum selesai di semua tempat.

## 1.2 Hash & ukuran file

| File | Ukuran (byte) | SHA-256 |
|---|---|---|
| `Donghive-6.0.xapk` | 23.636.858 | `08942eb4ce70684655d443968ef74a5114b26093850c75e54b2268c3b08aa8fc` |
| `com.anichin.donghub.apk` (base) | 21.995.248 | `114992cd64008d4358b1e9a2f43a5f771a93145993f71efb3c78c6b9494c1d36` |

MD5 XAPK: `7805ee32d2a92be0c5a5e44aaa9bbf24`.
MD5 APK base: `0689be46ff7b5fc779aa9bef7c19f945`.
Isi XAPK: `com.anichin.donghub.apk`, `config.arm64_v8a.apk` (1.307.180 byte),
`config.en.apk` (123.090 byte), `config.mdpi.apk` (172.778 byte), `icon.png`,
`manifest.json` (XAPK v2, `total_size` 23.598.296 — selisih 38.562 byte dari
ukuran file XAPK, kemungkinan metadata/kompresi zip).
Manifest XAPK mencantumkan 16 permission — sama dengan manifest APK base,
tidak ada permission tambahan dari metadata APKPure.

## 1.3 Tanda tangan (signing)

- Skema: **v2 + v3** (v1 tidak ada, v3.1 tidak ada). Satu signer untuk v2 dan v3.
- Sertifikat signer SHA-256:
  `b7b323c32ba9a85cf2032ee023572c22fc158dfe496019237764af2de2930332`
  (subjek standar Google Play: `C=US, ST=California, L=Mountain View,
  O=Google Inc., OU=Android, CN=Android`; RSA; serial
  `E22F54E601C22E4B751CFA026EF6FEE14720837F`; berlaku 18 Des 2023 – 18 Des 2053).
- Source stamp: ada (sertifikat `3257d599a49d2c961a471ca9843f59d341a405884583fc087df4237b733bbd6d`
  — sertifikat stamp Play Store yang sama dengan yang terlihat di Wibuku 1.4.9).
  Manifest juga mencantumkan `com.android.stamp.source =
  https://play.google.com/store`, `STAMP_TYPE_DISTRIBUTION_APK`.
- Tidak ada rotation lineage (tidak ada pergantian signer yang dideklarasikan).
- Self-consistent: ya (digest yang dideklarasikan cocok dengan isi saat ini).
- **Batasan:** REA tidak memverifikasi tanda tangan secara kriptografis —
  identitas signer di atas adalah apa yang dideklarasikan APK, bukan bukti
  keaslian. Keaslian terhadap kunci developer asli tidak dapat dipastikan
  dari analisis statis ini.

## 1.4 Teknologi — kesimpulan

| Aspek | Temuan |
|---|---|
| Framework UI | **Native Android, Kotlin + Jetpack Compose (Material 3) + Navigation3**. Bukan Flutter (cek `identify-flutter-build`: `flutter_detected: false`, tidak ada `libapp.so`). |
| Bahasa | Kotlin (coroutine, Hilt/Dagger untuk DI) |
| Arsitektur UI | Single-Activity (`MainActivity`) + Navigation3 + 4 activity pendukung (Crash, NetworkValidation, Action, DatabaseError); sebagian layar dirender server-driven (SDUI, lihat 1.8) |
| Networking | **Retrofit + OkHttp** — keduanya di-rename total oleh R8 (hanya sisa string validasi `Retrofit.Builder` dan `PlatformInitializer` OkHttp). Berbeda dari Wibuku yang memakai OkHttp mentah tanpa Retrofit. |
| Parsing konten | JSON via kotlinx.serialization (model `Lg36` dkk.); konten dari REST API (`api/v1`–`api/v4`), bukan scraping HTML. |
| Gambar | Coil 3 (`coil3`, bukan Glide) |
| Video | Media3 ExoPlayer — HLS + DASH (lihat `07-Jaringan-dan-Player.md`) |
| Database lokal | Room (`AnimeDatabase`, v17, 11 tabel) |
| Preferensi | DataStore (blob proto: sesi, pengaturan player, mini player, keamanan perangkat) + SharedPreferences `prefs` / `donghub_app_prefs` |
| Background | WorkManager (5 worker sinkronisasi + worker download/notifikasi) |
| Iklan | Google AdMob (App ID ada di `02-API.md` §2.6) |
| Pembayaran | **Bukan Play Billing** — gateway lokal (QRIS, DANA, OVO, GoPay, Virtual Account) lewat `api/v1/store/payment/*` + SDUI (lihat `05-Fitur.md`) |
| Backend cloud | Firebase project `donghub-1ad1f` (Messaging, Crashlytics, Remote Config, Installations, Analytics, App Check) |
| Proteksi aplikasi | PairIP (license check + Application wrapper) + Play Integrity + enkripsi native `libaes_native.so` |
| Cast | Google Cast (`CastOptionsProvider`, receiver default `CC1AD845`) |
| Login | Google Sign-In saja (tidak ada registrasi akun sendiri) |
| Crash/error reporting | Sentry self-hosted (`sentry.donghubdev.com`) + Firebase Crashlytics |
| Font | Montserrat + `ps_*` (6 varian) + Roboto numbers |
| Build | AGP 9.2.1, R8 full-mode 9.2.14, git revision `3528496056a2884fa6cea5d40bcfd5a3bd0a2a3d` |

## 1.5 Struktur DEX & resource

| Item | Jumlah / nilai |
|---|---|
| Total kelas (header DEX) | **17.722** |
| Kelas menurut REA (`inspect-android-package`) | 16.816 (selisih 906 — definisi kelas berbeda; angka header DEX yang dipakai di laporan ini) |
| Kelas milik aplikasi (tidak obfuscate, `com/anichin/*`) | **24** |
| File DEX | 2 — `classes.dex` 12.450.268 byte (10.399 kelas), `classes2.dex` 7.260.564 byte (7.323 kelas) |
| String pool DEX | 79.870 string |
| Resource (REA) | 1.359 |
| File dalam APK base | 1.359 entri |
| File smali hasil decode (apktool) | 17.722 (sama persis dengan jumlah kelas DEX) |
| File di `res/` (apktool) | 1.218 file, 55 direktori: drawable 495, color 233, layout 171, anim 46, animator 40 |
| Native library di APK base | **tidak ada** (0 file `.so`) |

### Native library (split `config.arm64_v8a.apk`)

| Library | Ukuran | Fungsi |
|---|---|---|
| `lib/arm64-v8a/libaes_native.so` | 408.608 byte | **Brankas kunci + anti-tamper milik aplikasi**: AES-GCM, HMAC, request signing, URL config fallback, cek lingkungan/installer (lihat `02-API.md` §2.5 dan `03-Keamanan.md` §3.7) |
| `lib/arm64-v8a/libsentry.so` | 798.808 byte | Sentry native (crash reporting) |
| `lib/arm64-v8a/libsentry-android.so` | 19.824 byte | Sentry Android NDK |
| `lib/arm64-v8a/libandroidx.graphics.path.so` | 10.096 byte | Path grafis Compose |
| `lib/arm64-v8a/libdatastore_shared_counter.so` | 7.784 byte | Counter DataStore |

Tidak ada library native untuk video (FFmpeg) atau DRM. Player dan semua
logika berjalan murni di JVM/ART + satu `.so` keamanan milik aplikasi.

### Assets

| Asset | Keterangan |
|---|---|
| `assets/PublicSuffixDatabase.list` | Daftar suffix publik untuk OkHttp |
| `assets/dexopt/baseline.prof` + `.profm` | Baseline Profile (optimasi startup ART) |
| `assets/sentry-debug-meta.properties` | Metadata debug Sentry (Proguard UUID) |
| `assets/sentry-external-modules.txt` | Daftar modul eksternal Sentry |

`google-services.json` **tidak ada** di dalam APK — konfigurasi Firebase
berasal dari string resource (`google_api_key`, `google_app_id`, dsb. di
`res/values/strings.xml`; nilainya tercantum di `02-API.md` §2.6).

## 1.6 Struktur package aplikasi (24 kelas tidak obfuscate)

Hampir seluruh kode aplikasi berada di **16.499 file smali root** bernama
1–3 huruf (R8 full-mode) — nama package dan kelas aslinya hilang. Yang
tersisa dengan nama asli hanya 24 kelas:

| Package | Kelas | Isi |
|---|---|---|
| `com.anichin.donghub` | 2 | `DonghubApplication`, `MainActivity` |
| `com.anichin.donghub.core.download` | 2 | `DownloadForegroundService`, `DownloadAutoDeleteWorker` |
| `com.anichin.donghub.core.notification` | 3 | `FirebaseMessagingService`, `DeviceTokenWorker`, `NotificationWorker` |
| `com.anichin.donghub.core.notification.receiver` | 2 | `DmNotificationReceiver`, `MarkAllCommentsReadReceiver` |
| `com.anichin.donghub.core.sync` | 5 | `UserSyncDataWorker`, `HistoryDeltaSyncWorker`, `LinkedFavoriteSyncWorker`, `FavoriteMetaRefreshWorker`, `SyncActionWorker` |
| `com.anichin.donghub.core.cast` | 1 | `CastOptionsProvider` |
| `com.anichin.donghub.data.local` | 2 | `AnimeDatabase`, `AnimeDatabase_Impl` |
| `com.anichin.donghub.presentation.activities` | 4 | `ActionActivity`, `CrashActivity`, `DatabaseErrorActivity`, `NetworkValidationActivity` |
| `com.anichin.donghub.presentation.components.badge` | 1 | `AchievementBadgeKt` (komponen render ikon badge) |
| `com.anichin.security` | 2 | `NativeAES`, `NativeBridge` |

### Obfuscation: satu lapis tebal

- Berbeda dari Wibuku (model/UI tidak diobfuscate), di Donghive **hampir
  semua kode aplikasi diobfuscate R8 full-mode**: 16.499 dari 17.722 kelas
  (93%) berada di root DEX dengan nama 1–3 huruf. Hanya 24 kelas di atas
  yang lolos — kemungkinan karena direferensikan dari manifest atau
  di-keep oleh aturan ProGuard (Application, Activity, Service, Worker,
  Room, Cast provider, dan kelas keamanan native).
- Dampak: inventaris fitur/model tidak bisa disusun dari nama kelas seperti
  di Wibuku. Sebagai gantinya, analisis ini bersandar pada string pool DEX
  (79.870 string — teks UI di-hardcode di composable), `strings.xml`,
  layout XML, manifest, dan path endpoint Retrofit yang masih literal.
- **Tidak ada `BuildConfig`** — tidak ditemukan file `BuildConfig.smali`
  di smali mana pun (R8 full-mode menghapusnya).

## 1.7 Manifest — ringkas (detail di `04-UI.md`, keamanan di `03-Keamanan.md`)

- 46 komponen: 14 activity, 15 service, 10 receiver, 7 provider.
- Application: `allowBackup=true`, `largeHeap=true`,
  `requestLegacyExternalStorage=true`, `extractNativeLibs=false`,
  `hardwareAccelerated=true`, `supportsRtl=true`.
- **Tidak ada** `usesCleartextTraffic` (default `false` untuk target SDK 36
  — cleartext diblokir sistem) dan **tidak ada** `networkSecurityConfig`
  di `res/xml/`.
- Backup rules: `full-backup-content` + `data-extraction-rules` mengecualikan
  `signing.enc`, `datastore/`, database `DongHub_db_v1`, dan seluruh
  `sharedpref` dari cloud backup — tapi device-transfer **tidak**
  mengecualikan database (lihat `03-Keamanan.md` §3.2).
- 16 permission di APK base (lihat `03-Keamanan.md` §3.11).

## 1.8 Remote config & SDUI — `RemoteConfigResponse`

Aplikasi mengambil konfigurasi jarak jauh berbentuk model besar
`RemoteConfigResponse` (kemungkinan dari endpoint config / Firebase Remote
Config). Bagian yang terkonfirmasi dari nama model:

- **Iklan:** `AdsConfig` (delay, counter, list, reward texts, premium button),
  `AdblockConfig`.
- **Fitur & konten:** `FeaturesConfig`, `ExploreTabConfig`,
  `SearchExploreConfig`, `FavoriteConfig`, `HistoryConfig`, `ImagesConfig`,
  `FontConfig`, `SaverConfig` (mode hemat), `MaintenanceConfig`.
- **Jaringan/CDN:** `CdnSpeedTestConfig`, `DohConfig` (DNS-over-HTTPS),
  `RealtimeConfig`, `FcmConfig`, `BlockingConfig`.
- **Lainnya:** `GlobalChatLink`, `BreakReminderDialogConfig`, `InfoConfig`,
  `ApiConfig`, `exp_reward_dialog_default/enabled`.

**SDUI (server-driven UI):** banyak layar dirender dari layout server —
endpoint `api/v1/sdui/bootstrap` + `api/v1/sdui/layout`, route
`SduiSurfaceRoute`, dan puluhan model `Sdui*Data` (rencana premium, pembayaran
QR/VA, voucher, giveaway, toko dekorasi, manajer akun tertaut). Ini menjelaskan
kenapa `strings.xml` miskin teks UI: sebagian teks dan harga datang dari
server, bukan dari APK.

Implikasi: fitur, harga premium, dan isi layar bisa berubah server-side
tanpa update APK.

## 1.9 Evidence ID REA

| Pemeriksaan | Evidence ID |
|---|---|
| `rea doctor --provider jadx` | Sehat — JADX 0.8.0, JDK 17.0.21.1 |
| `inspect-android-package` (view) | `ev_43dd1d6eee0cff0f4fea3ba4828335fc978de5504191994cf8c1af29b9b0003e` |
| `inspect-android-package` (parent) | `ev_cb412062fe1af81bec697f2a7e81061544414d4198dc8a9e99e3bfc36f0bc51b` |
| `inspect-apk-signature` (view) | `ev_c5cc0dc6e96e16b362bf3fe8862dc66ac42b0291fa556f336bb3883e7ff2d1e2` |
| `inspect-apk-signature` (parent) | `ev_1414ad46cdb47ca3926fd22be33ff4df46f43637442d19ffded01cd9a2c2b736` |
| `identify-flutter-build` | `ev_6db65433fba4e4aed66b7020a2cf4fe20dd7f20e955c5c308fee57c859ee5a79` (`flutter_detected: false`) |
| `inspect-android-class` `NativeAES` (parent) | `ev_a973e17b96ac24f6e8ed8ed8af12e2578a563c04bbd21aa002a111d42127e602` |
| `inspect-android-class` `AnimeDatabase` | `ev_c4c2bd8bbffcbacb9a198166c15689d7448c954fcb41b1c6276c13c042ccdbcb` |

Perintah REA: `rea doctor --provider jadx` — sehat (JADX 0.8.0, JDK 17.0.21.1).
File evidence tersimpan di folder kerja (`evidence-*.json`).

## 1.10 Keterbatasan bagian ini

- `mapping.txt` R8 tidak tersedia, jadi 16.499 kelas obfuscate hanya bisa
  dibaca sebagai smali mentah / lewat string yang mereka referensikan.
- Versi library persis (OkHttp, Retrofit, Media3, Compose) tidak dicatat di
  laporan ini karena kelas library di-rename R8 total — hanya keberadaan dan
  perilakunya yang terkonfirmasi.
- Field remote config tidak bisa dihitung persis seperti `MyAppConfig`
  Wibuku (79 field) karena model config Donghive ter-obfuscate; yang
  dicatat di §1.8 adalah nama-nama bagian yang masih terbaca.
