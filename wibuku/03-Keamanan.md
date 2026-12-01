# 03 — Keamanan — Wibuku 1.4.9

> Analisis statis (REA 7.0.0 + JADX 0.8.0 + apktool + strings DEX).
> APK tidak pernah dijalankan. Temuan adalah observasi statis, bukan hasil
> pengujian runtime — tidak ada yang diuji dengan eksploitasi.

## 3.1 Ringkasan penilaian

| Aspek | Status |
|---|---|
| Obfuscation kode aplikasi (model/UI) | **Tidak** — nama kelas `wibuku.*` terbaca utuh |
| Obfuscation lapisan inti (network/logika) | **Ya (R8)** — ±10.241 kelas root bernama 1–3 huruf |
| Certificate pinning | **Tidak ditemukan** (statis — termasuk setelah 35 string terobfuscasi di-decode, tidak ada pin di antaranya) |
| String obfuscation | **Ya** — `tu3.b` (Vigenère 5 ronde + SHA-256) + Base64 `cd2.i`, 35 string (host, kunci, payload JS) |
| Native library | **Trivial (Ghidra)** — kedua `.so` library AndroidX standar, tanpa secret |
| Pembayaran | Saweria + WebView JS injection (autofill + capture QR) + auto-klik DANA/GoPay; Midtrans hanya host |
| Root / debug detection | **Tidak ditemukan** di kode aplikasi |
| Enkripsi kustom | **Tidak ditemukan** (hanya crypto milik library) |
| Cleartext traffic | **Diizinkan** (`usesCleartextTraffic=true`) |
| Backup aplikasi | **Diizinkan** (`allowBackup=true`, tanpa pengecualian) |
| Signing | v2 + v3, 1 signer, source stamp ada; verifikasi kriptografis tidak dilakukan REA |
| Exported component berisiko | Rendah — hanya 2 activity aplikasi yang exported, keduanya wajar |
| Iklan / pelacak | AdMob + Firebase Analytics + Play Install Referrer |

## 3.2 Obfuscation

- **Dua lapis.** Model dan UI (`wibuku.app.wibuku.model.*`, `ui.*`) tidak
  diobfuscate — nama kelas, field, dan method terbaca. Sebaliknya, lapisan
  logika/network berada di kelas root DEX bernama pendek (`a`, `dp4`, `ew5`,
  `hh5`, `ad2`, … — 10.241 file smali). Ini pola R8 dengan `mapping.txt`
  yang tidak disertakan di APK.
- **Dampak:** inventaris fitur/model bisa disusun lengkap, tapi alur network,
  pembangunan URL API, dan logika resolve video hanya bisa dibaca sebagai
  smali mentah tanpa nama bermakna.
- **Deep research (1 Des 2026):** sebagian lapisan ini berhasil dibuka —
  string obfuscator `tu3.b` di-reverse dan 35 string di-decode dengan
  menjalankan kode DEX asli di JVM; interface Retrofit `y04` (114 endpoint)
  dan base URL `https://panel.wibuku.app/` terpetakan. Detail di
  `02-API.md` §2.4. Logika tiap kelas obfuscate tetap smali.
- **Tidak ada `BuildConfig` yang ditemukan** — tidak bisa memastikan apakah
  build ini `debuggable` dari sisi kode (manifest hasil decode apktool tidak
  mencantumkan `debuggable`, yang berarti nilai default `false`).

## 3.3 Certificate pinning & keamanan transport

- Pencarian `CertificatePinner` / `pinning` di semua smali: **0 hasil**.
- Pencarian pola pinning lain (SHA-256 pin, `CertificatePinner.Builder`) di DEX:
  tidak ada.
- `android:usesCleartextTraffic="true"` di `<application>` — aplikasi secara
  eksplisit mengizinkan HTTP tanpa TLS.
- Tidak ada file `network-security-config` di `res/xml/`.
- **Catatan hati-hati:** tidak ditemukannya pinning secara statis bukan bukti
  tidak ada pinning — pinning bisa dibangun dinamis di kelas obfuscate
  (misalnya `CertificatePinner` dari OkHttp yang diinisialisasi lewat builder
  di kelas 1 huruf). Yang bisa dinyatakan: tidak ada pinning yang terlihat
  dari string/kelas yang bernama jelas.
- Firebase App Check + Firebase Installations dipakai — ini memberi sinyal
  keaslian client ke backend Firebase, tapi bukan pengganti pinning.
- Play Integrity: string protokol `integrity` milik Play Core ada di DEX
  (library), tapi pemanggilan oleh kode aplikasi tidak terkonfirmasi.

## 3.4 Deteksi root / debug / tamper

- Pencarian di kode aplikasi (`smali/wibuku`) untuk `isRooted`, `RootBeer`,
  `magisk`, `/system/bin/su`, `test-keys`, `SafetyNet`, `PlayIntegrity`:
  **0 hasil**.
- Tidak ada pengecekan emulator/debugger yang terlihat di kelas bernama jelas.
- Satu-satunya hal terkait: Play Core Integrity/App Update/Review ada sebagai
  library (kemungkinan dipakai untuk update paksa — cocok dengan field
  `force_update_version` di remote config).
- **Kesimpulan:** dari sisi statis, aplikasi tidak tampak melakukan deteksi
  root/debug. Pengujian runtime tetap diperlukan untuk memastikan (deteksi
  bisa ada di kelas obfuscate).
- **Deep research:** setelah 35 string terobfuscasi di-decode, tetap tidak ada
  string/pin/root-check yang muncul — tapi kelas obfuscate lain belum
  di-decompile satu per satu, jadi kesimpulan di atas tidak berubah.

## 3.5 Enkripsi & penyimpanan kredensial

- Pencarian `javax/crypto/Cipher`, `MessageDigest`, `SecretKeySpec` di kode
  aplikasi: hanya 1 kelas yang cocok (`model/user/History.smali`) — bukan
  modul enkripsi umum.
- Tidak ada modul enkripsi/obfuscation string kustom yang terlihat.
- Crypto yang ada berasal dari library: Google Tink (dipakai Firebase App
  Check / Play), Conscrypt (TLS), dan `androidx.security` tidak terdeteksi.
- **Kunci API Firebase** (`google_api_key`, `google_crash_reporting_api_key`)
  tersimpan plaintext di `res/values/strings.xml` — ini umum untuk Firebase
  Android (kunci tersebut memang dirancang disematkan di client), tapi nilainya
  sengaja tidak ditulis di laporan ini.
- **Konstanta token-like dari string obfuscator (deep research):** 8 nilai
  pendek di lazy field `pu4` (dipakai: header `per`, decode link mirror
  `StreamSource`, helper payment/crypto `bla`/`fj8`/`qu1`,
  `PremiumNewFragment`, `xv0`, `q5`) + 1 Google OAuth client ID (proyek
  `1010948816147`). Semua nilai diganti `[REDACTED]` di laporan ini
  (versi lengkap hanya di salinan asli/Drive).
- Tidak ditemukan token/password lain dalam bentuk plaintext di string
  resource / DEX (selain kunci Firebase dan konstanta obfuscator di atas).
  Tidak ada Sentry DSN (yang ketemu hanya substring palsu di `NewsEntry`),
  tidak ada Midtrans client key, tidak ada `google-services.json`.
- Penyimpanan lokal: Room + DataStore — tidak terlihat enkripsi database
  (tidak ada SQLCipher) maupun EncryptedSharedPreferences.

## 3.6 String obfuscator & helper crypto (deep research, 1 Des 2026)

- **`tu3.b()`** — deobfuscator string: 5 ronde Vigenère, kunci SHA-256 dari
  marker `"442312"` (Base64 `"NDQyMzEy"` via `cd2.i`). 35 string terobfuscasi
  (host layanan, kunci crypto, 2 payload JavaScript pembayaran) berhasil
  di-decode dengan menjalankan kode DEX asli di JVM (dex2jar + shadow class;
  reimplementasi Python gagal — ada detail algoritma yang belum dipahami).
  Dispatcher: `o74` (29 case) dan `ou4` (25 case); 34 lazy field `pu4`.
- **`cd2.g` / `cd2.j`** — pasangan encode/decode, bukan enkripsi (permutasi
  indeks acak, kunci string). `g` dipakai untuk header `per`
  (`cd2.g(pu4.a, pu4.r, 1)`); `j` dipakai untuk decode link mirror di
  `StreamSource.getDirectLink()` (loop retry, lalu Base64 `cd2.i`).
- **`cd2.i`** — decode Base64 standar (lapis kedua di beberapa case).
- **Penilaian:** obfuscation string ini efektif menyembunyikan host/kunci
  dari pencarian string biasa (inilah kenapa laporan awal menemukan 0
  endpoint), tapi bukan enkripsi — kuncinya ada di dalam APK sendiri dan
  algoritmanya bisa di-reverse penuh dari smali.

## 3.7 Analisis native — Ghidra 12.2 (deep research, 1 Des 2026)

APK base tidak punya `.so` milik aplikasi — hanya 2 `.so` AndroidX kecil di
split `config.arm64_v8a.apk`. Keduanya dianalisis dengan Ghidra 12.2 via REA
(checkpoint + decompile di folder kerja `deep-research/ghidra/`):

| Library | Ukuran | Hasil Ghidra |
|---|---|---|
| `libandroidx.graphics.path.so` | 10.096 byte | Satu-satunya export `JNI_OnLoad` (448 byte); 35 entri prosedur (13 fungsi lokal + 15 thunk/PLT + 7 import) + 7 implementasi JNI via tabel `RegisterNatives` = 20 fungsi nyata. Isi: iterator verb SkPath + subdivisi konik→kuadratik. Strings 67 baris: hanya nama JNI + `ro.build.version.sdk`. |
| `libdatastore_shared_counter.so` | 10.376 byte | Tanpa `JNI_OnLoad` (registrasi statis `Java_…`); 69 entri prosedur (28 lokal + 30 thunk/PLT + 11 import), 11 export. Isi: counter antar-proses via mmap 4 byte + atomic fetch-add; workaround Exynos 9810 (matikan LSE, pakai LL/SC). Strings 59 baris: hanya simbol + `ro.arch`/`exynos9810`. |

- **Kesimpulan: keduanya trivial, library AndroidX standar.** Tidak ada URL,
  host, API key, secret, network, enkripsi, atau obfuscation di keduanya.
- Satu-satunya detail tak terduga: 5 signature RegisterNatives di
  `graphics.path` berawalan `!` pada SDK ≤ 25 — korelasi eksak dengan 5
  method DEX beranotasi `@FastNative`; `!` adalah marker registrasi ART
  untuk @FastNative di API ≤ 25 (batas 25/26 = Android 8.0). Fungsinya
  sendiri JNI biasa, bukan perilaku tersembunyi.
- Hardening keduanya: RELRO penuh + BIND_NOW, stack NX.
- Binding DEX: `PathIteratorPreApi34Impl.<clinit>` → `loadLibrary(
  "androidx.graphics.path")`; `loadLibrary("datastore_shared_counter")` di
  `nz4.smali` dan `tu1.smali` (internal DataStore).

## 3.8 Permission — analisis risiko

18 permission di manifest APK base (manifest XAPK menambahkan
`READ_EXTERNAL_STORAGE` sebagai metadata):

| Permission | Risiko | Keterangan |
|---|---|---|
| `INTERNET` | Wajar | Aplikasi streaming |
| `ACCESS_NETWORK_STATE` | Wajar | Cek koneksi |
| `POST_NOTIFICATIONS` | Wajar | Notifikasi anime baru, chat, DM |
| `FOREGROUND_SERVICE` | Wajar | Pemutaran latar / PiP |
| `WAKE_LOCK` | Wajar | Menahan layar saat menonton |
| `RECORD_AUDIO` | **Perlu perhatian** | Biasanya untuk Cast / voice — pemakaian pastinya tidak terkonfirmasi dari statis |
| `MODIFY_AUDIO_SETTINGS` | Wajar | Kontrol audio player/Cast |
| `WRITE_EXTERNAL_STORAGE` | Wajar (legacy) | Download batch (Android 12L ke bawah relevan; min SDK 32) |
| `USE_BIOMETRIC` / `USE_FINGERPRINT` | Wajar | Kunci aplikasi / login biometrik |
| `com.android.vending.BILLING` | Wajar | Pembelian Premium via Play Billing |
| `BIND_GET_INSTALL_REFERRER_SERVICE` | Wajar | Atribusi instalasi Play |
| `com.google.android.c2dm.permission.RECEIVE` | Wajar | FCM push |
| `AD_ID` + `ACCESS_ADSERVICES_*` (3) | Privasi | Iklan AdMob (ID iklan, attribution, topics) |
| `wibuku.app.wibuku.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` (signature) | Wajar | Permission internal aplikasi sendiri |

Tidak ada permission lokasi, kontak, SMS, kamera, atau mikrofon untuk rekaman
(RECORD_AUDIO ada tapi tanpa kamera — kemungkinan untuk Cast).

## 3.9 Exported component

Dari 50 komponen, yang `exported=true` secara eksplisit hanya 7; sisanya milik
library AndroidX/Google. Milik aplikasi:

| Komponen | Exported | Penilaian |
|---|---|---|
| `ui.main.MainActivity` | true (LAUNCHER) | Wajar — pintu masuk aplikasi |
| `ui.wibufish.WibuFishLinkActivity` | true (deep link, `autoVerify=true`) | Wajar — menangani `https://fish.wibuku.app/*`, `wibuku://wibufish`, `wibuku://minigame/wibufish`. Deep link memakai `taskAffinity=""`, `noHistory=true`, tema `NoDisplay` — dirancang sebagai penerus link |
| `notification.DmReplyReceiver` | false | Aman |
| `singleton.MessagingService` | false | Aman |
| `FileProvider` (`wibuku.app.wibuku.fileprovider`) | false, `grantUriPermissions=true` | Aman — file hanya dibagikan via URI sementara |

Exported lain (library, standar dan wajar): `SystemJobService` (dengan
`BIND_JOB_SERVICE`), `DiagnosticsReceiver` (WorkManager),
`RevocationBoundService` (Google Sign-In), `FirebaseInstanceIdReceiver`.
Tidak ditemukan activity/service/receiver aplikasi yang exported dan menerima
data sensitif tanpa proteksi.

## 3.10 Iklan, pelacak & privasi

- **AdMob App ID** (dari manifest): `ca-app-pub-4443095923711223~6706218348`.
  Native ad diaktifkan per layar lewat remote config (`native_ad_home`,
  `native_ad_detail`, `native_ad_stream`, `native_ad_profile`,
  `native_ad_setting`, `native_ad_browse`).
- **House ads** (iklan internal): `HouseAdActivity` + `house_ad_*` di remote
  config (durasi, tombol skip, CTA, click URL) — aplikasi menayangkan iklan
  milik sendiri selain AdMob.
- **Firebase Analytics / Measurement** aktif (AppMeasurementService/Receiver).
- **Ad ID & Topics API** — permission `AD_ID` dan `ACCESS_ADSERVICES_*`.
- **Install Referrer** — atribusi instalasi.
- **Kontak admin/DMCA:** `admin@wibuku.app` (tercantum di disclaimer).
- **Disclaimer konten** di `strings.xml`: aplikasi menyatakan diri "Unofficial",
  tidak meng-host konten, hanya mem-posting link yang tersedia di internet,
  dan menerima laporan pelanggaran IP ke email admin. Kutipan disingkat sesuai
  batas — teks lengkap ada di `res/values/strings.xml` hasil decode.

## 3.11 Temuan keamanan lain

- **Single-device login** diberlakukan server-side (string "Kamu hanya bisa
  login 1 device per akun") — mengurangi risiko pembajakan sesi.
- **Anti-spam sosial:** `comment_cooldown_sec`, `max_reports_per_day` di remote
  config; peringatan penipuan di chat ("Hati-hati penipuan. Jangan bagikan info
  pribadi (password, OTP, rekening, alamat)…").
- **Moderasi:** model `BanInfo`, `ReportedComments`, `ReportList` — ada sistem
  report + ban.
- **Backup:** `allowBackup=true` + `full-backup-content` kosong + `data-extraction-rules`
  kosong — secara default data aplikasi (termasuk DataStore/Room) bisa ikut
  dalam backup Android (cloud) tanpa pengecualian yang dideklarasikan. Ini
  catatan, bukan kerentanan yang terbukti dieksploitasi.
- **WebView / browser internal:** `BrowserActivity` + Custom Tabs query di
  manifest — ada browser dalam aplikasi; konten web yang dibuka lewat sana
  mengikuti keamanan WebView standar.
- **Deep link `wibuku://`** tanpa host path yang ketat di dua filter
  (`wibuku://wibufish`, `wibuku://minigame/wibufish`) — skema kustom bisa
  dipanggil aplikasi lain, tapi activity hanya meneruskan ke WibuFish.

## 3.12 Evidence ID REA

| Pemeriksaan | Evidence ID |
|---|---|
| `inspect-android-package` (parent) | `ev_2e2f96f83f3c6787ae1e3a7b0580de0117b6a33fc71a64ee5986669901a951d0` |
| `inspect-apk-signature` (parent) | `ev_0e6dce09fe2327c6de22ddfdeef4d132c9cf37508948baf875fdfdb6fd3d07ba` |
| `inspect-android-class` MyAppConfig (parent) | `ev_22d3905579dd11051cef8823ca1ab3825fb419508a91f9cb31b9c8b8ef658961` |

## 3.13 Yang belum terjawab

- Apakah ada pinning / root detection di kelas obfuscate (perlu runtime).
  Setelah 35 string ter-decode, tidak ada pin yang muncul — tapi kelas
  obfuscate lain belum di-decompile satu per satu.
- Skema autentikasi per-request kini sebagian terpetakan (header `per` /
  `user` / `session` / `device` + `device_hash` via interceptor `uy`,
  lihat `02-API.md` §2.3/§2.8) — tapi penyimpanan token sesi dan siapa yang
  mengisi override base URL (`p74.m0`) belum terpetakan.
- Apakah `RECORD_AUDIO` benar-benar dipakai dan untuk apa.
- Tujuan pasti konstanta `pu4.s`/`pu4.t`/`pu4.b`/`pu4.q` (dipakai helper
  payment/crypto, `q5`, `PremiumNewFragment`).
