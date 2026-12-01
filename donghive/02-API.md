# 02 — API: Domain, Base URL, Endpoint, Auth & API Key — Donghive 6.0

> Analisis statis (REA 7.0.0 + JADX 0.8.0 + strings DEX + smali apktool).
> APK tidak pernah dijalankan; tidak ada traffic jaringan yang diamati.
> Sesuai permintaan user, **nilai API key yang ditemukan dicantumkan apa
> adanya di §2.6** — bukan placeholder.

## 2.1 Temuan utama — baca dulu

**Base URL API TIDAK ditemukan sebagai string literal di DEX.** Yang
ditemukan justru sebaliknya: **208 path endpoint** (`api/v1/` s.d. `api/v4/`)
tersebar di **28 interface Retrofit** — jadi kontrak API-nya terbuka, hanya
host-nya yang disembunyikan. Host disembunyikan lewat dua jalur:

1. **Native** — `NativeAES.getFallbackConfigUrls()` mengembalikan daftar URL
   config cadangan (dipisah `\n`), dipakai `bj3.smali`. **Deep research
   Ghidra 1 Des 2026 (lihat §2.9): nilainya berhasil di-decode — satu URL:
   `https://fallingku.com/fallback/`** (31 karakter). URL ini adalah
   *fallback config*, bukan base URL API itu sendiri: base URL API
   kemungkinan diambil dari JSON config yang diunduh dari URL tersebut
   (dan/atau dari Remote Config terenkripsi), jadi host API tetap tidak
   hardcode di binary.
2. **Remote config terenkripsi di DataStore** — `mj8.smali` membaca nilai
   DataStore dengan kunci `EKILYBuMq3R63Gdyi8jQ2Dxsm`, lalu
   `NativeAES.decrypt(ciphertext, key)` → parse JSON (kemungkinan berisi base
   URL + masa berlaku).

Berbeda dari Wibuku (0 endpoint terpetakan, tanpa Retrofit, konten diambil
sebagai HTML lalu diparse), Donghive memakai **REST API Retrofit + OkHttp**
yang rapi dan berversi — ini aplikasi yang jauh lebih "API-first".

## 2.2 Inventaris endpoint (dari string pool DEX, 208 path unik)

Kelompok utama (daftar lengkap path ada di `analysis/strings-all.txt`):

| Modul | Contoh path |
|---|---|
| Home | `api/v3/home/banner`, `api/v3/home/slider`, `api/v3/home/more-latest`, `api/v4/home/content`, `api/v4/home/recommended` |
| Detail | `api/v2/detail/series-single/{seriesId}`, `api/v3/detail/episode-single/{episodeId}` |
| Daftar/search | `api/v1/list/search`, `api/v1/list/search-meta`, `api/v1/list/search-advanced`, `api/v2/list/a-z`, `api/v2/list/airedon`, `api/v1/explore/covers`, `api/v1/explore/random` |
| Video resolve | `api/v1/episode/sign-url`, `api/v1/episode/sign-urls` (POST) |
| Auth | `api/v2/auth/nonce`, `api/v2/auth/login/google-account`, `api/v2/auth/preview/google-account`, `api/v2/auth/login/tester`, `api/v2/auth/refresh-token`, `api/v2/auth/block-status`, `api/v1/auth/logout` |
| Favorit/history | `api/v2/favorite/*`, `api/v3/favorite/*`, `api/v2/history/*` (add, add-batch, sync-delta, sync-delta-linked) |
| Komentar | `api/v1/comment/*`, `api/v2/comments/*`, `api/v2/episodes/{episodeId}/comments` |
| Chat/DM | `api/v1/chat/direct/*` (conversations, typing, upload, pin, …), `api/v1/chat/global/*` (airdrop, commands, …) |
| Nobar (watch party) | `api/v1/nobar/rooms`, `api/v1/nobar/rooms/{code}`, `api/v1/nobar/rooms/stream`, `api/v1/nobar/ws/` (WebSocket) |
| Realtime | `api/v1/realtime/stream` (kemungkinan SSE) |
| Klan/quest/giveaway | `api/v1/clans/*`, `api/v1/quest/*` (daily, weekly-chest, achievements, boosts, coins), `api/v1/giveaway/*` |
| Store/premium | `api/v1/store/*`, `api/v1/store/payment/{transactionId}`, `api/v1/premium/*`, `api/v1/premium/vouchers` |
| CDN/speed test | `api/v1/cdn/speed-test-config`, `api/v1/cdn/speed-test-report` |
| Download | `api/v1/downloads/batch`, `api/v1/downloads/resolve` |
| SDUI | `api/v1/sdui/bootstrap`, `api/v1/sdui/layout` |
| Akses via iklan | `api/v1/access/*` (claim-ads, claim-timer, start-timer) |
| Lainnya | `api/v1/action/episode-like`, `api/v1/action/episode-views`, `api/v1/gif/*`, `api/v1/sticker/*`, `api/v1/notification/*`, `api/v1/report/*`, `api/v1/user/*`, `api/v3/decoration/list` |

Catatan versi: API berevolusi v1 → v4; home sudah di v4, detail di v2/v3,
auth di v2 — pola khas backend yang dimigrasikan bertahap.

### 2.2.1 Interface Retrofit contoh: `s11` (16 method)

`apktool-out/smali/s11.smali` — interface Retrofit (R8-renamed), Evidence REA:
parent `ev_34425dc76f72672f11dcf2907a42c46cc97eb3adc6c87c7ad3bedc9a85308bf1`
(`analysis/evidence-api-s11.json`, 16 method, 0 field).

| Method (obfuscated) | HTTP | Path | Param penting |
|---|---|---|---|
| `a` | GET | `api/v3/home/more-latest` | — |
| `b` | GET | `api/v1/list/search-advanced` | `type, order, genre, year, status, studio, season, page, limit` |
| `c` | GET | `api/v1/explore/random` | — |
| `d` | POST | `api/v1/episode/sign-urls` | body `Loda` |
| `e` | GET | `api/v2/list/airedon` | — |
| `f` | GET | `api/v1/explore/covers` | — |
| `g` | GET | `api/v3/home/slider` | — |
| `h` | GET | `api/v3/detail/episode-single/{episodeId}` | path `episodeId` |
| `i` | GET | `api/v4/home/recommended` | — |
| `j` | GET | `api/v4/home/content` | — |
| `k` | POST | `api/v1/episode/sign-url` | body `Lyca` + 2 String |
| `l` | GET | `api/v2/list/a-z` | `alfa, type, order, page, limit` |
| `m` | GET | `api/v1/list/search-meta` | — |
| `n` | GET | `api/v1/list/search` | — |
| `o` | GET | `api/v2/detail/series-single/{seriesId}` | path `seriesId` |
| `p` | GET | `api/v3/home/banner` | — |

Anotasi Retrofit teridentifikasi (file di `smali_classes2/`): `Lij4` = `@GET`,
`Lfx7` = `@POST`, `Lqw8`/`Lg18` = `@Query`, `Lfz4` = `@Header`,
`Lrr0` = anotasi tanpa member (kemungkinan `@Streaming`/`@FormUrlEncoded` —
belum dipastikan). Total: 28 file mereferensikan path `api/v1..v4/`; 19 file
memakai anotasi GET, 18 file memakai anotasi POST. 27 interface lain belum
dibedah method-per-method — daftar path lengkapnya sudah ada (208 path).

## 2.3 HTTP client & interceptor

- **Retrofit** — `smali_classes2/msd.smali:1908,1951` berisi string validasi
  `Retrofit.Builder` persis: `"baseUrl == null"` dan
  `"baseUrl must end in /: "`. Kelas `retrofit2` sendiri sudah di-rename R8
  (0 referensi string `Lretrofit2`).
- **OkHttp** — hampir seluruh paket `okhttp3` di-rename R8: direktori
  `smali_classes2/okhttp3/` hanya menyisakan
  `internal/platform/PlatformInitializer.smali`; hanya 4 referensi string
  `okhttp3` di DEX. Perilakunya terbukti OkHttp: interceptor `smali/dv2.smali`
  memakai builder header/request hasil rename (`Lli1`, `Lyd9`).
- **Interceptor auth + retry (`smali/dv2.smali`, method `s`)**:
  - Menyuntik header `Authorization: Bearer <token>` — token diambil dari
    `Lgub;->K()` (token store).
  - Menyuntik header `X-Retry-Count` (angka retry sebagai String).
  - Logika refresh: membaca `Ls68;->g()` → `Le68` berisi (String, long) —
    kemungkinan token + expiry epoch; bila selisih
    `currentTimeMillis() - expiry > 0x1b7740` (1.800.000 ms = 30 menit) dan
    token tidak kosong, dijadwalkan refresh lewat `Lrud;->T(...)` dengan
    `Ln68` (coroutine refresh token). Pesan gagal:
    `"Gagal memperbarui sesi. Periksa koneksi internet."`
- **Signing request** — string `HmacSHA256` ada di DEX; `NativeAES.signRequest`
  (6 param String) kemungkinan dipakai untuk menandatangani request API (HMAC).
- **Tidak ada** Volley atau Ktor sebagai client utama (hanya 6 referensi
  string `ktor`, kemungkinan transitif).

## 2.4 Domain / host

| Host | Peran (kesimpulan) | Bukti |
|---|---|---|
| *(base URL API — tidak hardcode)* | API utama app (`api/v1..v4`) | Hanya path relatif di DEX; base URL diambil dari config server (lihat §2.9) |
| `fallingku.com` | **Fallback config** — `https://fallingku.com/fallback/` (satu-satunya URL dari `getFallbackConfigUrls()`, di-decode dari native 1 Des 2026, §2.9) | `.so` `libaes_native.so`, decoder `FUN_001326bc` |
| `img.malasmikir.com` | CDN gambar (cover/poster) | `strings-urls.txt`; dipakai di smali sebagai base image |
| `cdn.malasmikir.com` | CDN (kemungkinan gambar/video) | String DEX |
| `cdn.bucketku.com` | CDN (peran belum pasti) | String DEX |
| `asurafic.com` | Situs terkait (privacy/TOS): `https://asurafic.com/privacy.html`, `.../tos.html` — kemungkinan situs asal/afiliasi konten | `strings-urls.txt` |
| `aomedia.org` | Hanya muncul sebagai `https://aomedia.org/emsg/ID3` (string ID3, kemungkinan konstanta library media, bukan endpoint app) | `strings-urls.txt` |
| `sentry.donghubdev.com` | Sentry self-hosted (lihat §2.6) | Manifest DSN |
| Google/Firebase/AdMob | FCM, Crashlytics, Remote Config, AdMob, Play Games | `fcmregistrations.googleapis.com`, `firebaseinstallations.googleapis.com`, `firebaseremoteconfig.googleapis.com`, `googleads.g.doubleclick.net`, `pagead2.googlesyndication.com` |
| `1.1.1.1/dns-query`, `8.8.8.8/resolve` | DNS-over-HTTPS (kemungkinan dari Cronet/OkHttp DNS atau library network) | `strings-urls.txt` |
| `/cdn-cgi/trace` | Path Cloudflare trace (kemungkinan dipakai untuk deteksi IP/colo pada speed-test CDN) | `strings-all.txt:4393` |

Kesimpulan: dari sisi statis, app hanya menampakkan segelintir host
non-Google. Host API dan host video (CDN streaming) **keduanya
disembunyikan** — video URL didapat runtime lewat `sign-url`.

## 2.5 Auth

- **Google Sign-In** — ada di manifest (GoogleSignIn API) + string DEX:
  `GoogleSignInAccount`, `GoogleSignInOptions`, `idTokenRequested`,
  `serverClientId`, `offlineAccessRequested`, `forceCodeForRefreshToken`.
- **Alur login (nonce-based, anti-replay):**
  1. `GET api/v2/auth/nonce` → `NonceResponse` — string UI gagal:
     `"Gagal mendapatkan nonce. Silakan coba lagi."` / `"Failed to get nonce"`.
  2. Google Sign-In dengan nonce tersebut.
  3. `POST api/v2/auth/login/google-account` (idToken) — juga ada
     `api/v2/auth/preview/google-account` (mode preview?) dan
     `api/v2/auth/login/tester` (akun tester).
  4. `api/v2/auth/block-status` (cek blokir akun), `api/v1/auth/logout`,
     `api/v2/user/delete-account`.
- **Token:** header `Authorization: Bearer <accessToken>` di setiap request
  API (interceptor `dv2`); refresh via `api/v2/auth/refresh-token`
  (otomatis bila token berumur > 30 menit); field `accessToken=` /
  `AccessTokenData(token=…)` di model.
- **Device:** `encryptDeviceHash` (NativeAES) + field `devicesId=` — perangkat
  ikut diidentifikasi/diikat.
- **Tidak ditemukan** pola `api-key`/`x-api-key` sebagai header di DEX
  (grep `api-key|apikey|x-api` kosong) — autentikasi mengandalkan Bearer +
  request signing (HMAC), bukan API key statis.

## 2.6 API key & secret yang ditemukan (key diredact — nilai asli di arsip Drive)

> Nilai key di bawah ini **diredact dari laporan public ini** (1 Des 2026,
> setelah GitHub Secret Scanning menandainya). Nilai aslinya tersimpan di
> arsip Drive `rea-anime-asli/donghive/`. Satu-satunya key AKTIF yang
> ketemu adalah **Google/Firebase API key**. Secret aplikasi sesungguhnya
> (AES/HMAC/Integrity + URL basis API) hidup di native
> `libaes_native.so` — **deep research Ghidra 1 Des 2026 berhasil
> me-recover keenam secret native + URL fallback config (§2.9)**. Nilai
> secret native tersebut **tidak ditulis di laporan ini** (hanya
> bentuk/format dan cara kerjanya yang didokumentasikan).

### 2.6.1 Google / Firebase API key — AKTIF

| Item | Nilai |
|---|---|
| Jenis | Google API key (Firebase web API key, format `AIzaSy…`, 39 karakter) |
| Lokasi | `apktool-out/res/values/strings.xml:263` `google_api_key` dan `:265` `google_crash_reporting_api_key` — **nilai IDENTIK** |
| Nilai mentah | `[REDACTED — nilai asli tersimpan di arsip Drive rea-anime-asli]` |
| SHA-256 (verifikasi) | `6aefd57c4583acaa09065461c6b9c132bd6eec4be2f5a16deede53588fe7896e` |
| Proyek | Firebase `donghub-1ad1f` (project number 1013843930515) |

Penilaian: key seperti ini memang public-by-design untuk Firebase
client-side (wajib ada di aplikasi), TAPI tetap bisa disalahgunakan untuk
memanggil Google API yang key-nya diizinkan (kuota/billing proyek) bila
tanpa pembatasan API + pembatasan aplikasi (Android package + SHA-1) di
Google Cloud Console. Cek pembatasannya. Key ini TIDAK muncul di string
pool DEX (0 hit `AIza` di `strings-all.txt`) — hanya di `resources.arsc`.

### 2.6.2 Pengenal proyek Firebase / Google (bukan secret)

| Item | Lokasi | Nilai |
|---|---|---|
| `google_app_id` | `strings.xml:264` | `1:1013843930515:android:5c1f7e183e0bc497fe8c66` |
| `google_storage_bucket` | `strings.xml:266` | `donghub-1ad1f.firebasestorage.app` |
| `default_web_client_id` (OAuth 2.0 client ID) | `strings.xml:181` | `1013843930515-48tdd2r1a8c5cdgjlgpptq8onecr4gej.apps.googleusercontent.com` |
| `com.google.firebase.crashlytics.mapping_file_id` | `strings.xml:130` | `c285ca018b8e43579b59fafebc6797df` |

Pengenal publik proyek Firebase `donghub-1ad1f`. Client ID OAuth bukan
secret (client secret = 0 hit di seluruh DEX). `google-services.json`
TIDAK ADA di dalam APK.

### 2.6.3 AdMob Application ID

| Item | Nilai |
|---|---|
| Lokasi | `strings.xml:30` `admob_id_app`, dirujuk manifest meta-data `com.google.android.gms.ads.APPLICATION_ID` |
| Nilai mentah | `ca-app-pub-7464040146689005~2360855288` |

Pengenal publik (wajib di manifest untuk AdMob). Bukan secret. Ad unit ID
(`ca-app-pub-…/…`) **tidak ditemukan** di DEX — kemungkinan dimuat dari
konfigurasi server.

### 2.6.4 Sentry DSN (self-hosted)

| Item | Nilai |
|---|---|
| Lokasi | `AndroidManifest.xml:78` meta-data `io.sentry.dsn` |
| Nilai mentah | `https://e56e75f8627f248e5df4d611e2251e0f@sentry.donghubdev.com/2` |

Kunci DSN (`e56e75f8627f248e5df4d611e2251e0f`) adalah kunci publik DSN —
public-by-design (aplikasi harus bisa mengirim event tanpa login), tapi
siapa pun yang punya DSN bisa mengirim event palsu / membanjiri Sentry
`sentry.donghubdev.com` (project 2). `io.sentry.auto-init=false`,
`traces.sample-rate=0.2`.

### 2.6.5 Kunci publik lisensi PairIP (RSA 2048) + artefak lain

| Item | Lokasi | Nilai |
|---|---|---|
| Kunci publik RSA lisensi PairIP (SPKI DER base64, 392 karakter) | `smali/com/pairip/licensecheck/LicenseClient.smali:83` field `licensePubKey` (getter baris 843); SHA-256 `7ef18bb1b9df9ff5f2f10387b373232f17756154e77a5163966fe43fd618d249` | `MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAl0ptFWbVSrH+g6i895GSBmRgo4+LnZJtgBfriZDb5qP2bCxt4UVPSR06Le9h7ShdWM7EMiaGwcS0qFH1sf9a1NOie07RJibsIk/MuTQf268fQteEW+quvyqXDDIctHWFJt4gKWgGXQ7VG1YQPO5xSaoh0OFfGe5b1k0NVeQ2o5kBSgUwyCLRBZr3Paielqb2NfRj5fBtyHYrpyzwQoMC/hoRmttMNNNOIZ+oeAjy+f4XWgIDq5viAR7u7HKIBJLdegTrqr6NZT1IcWH9bIHPN0v9enAvElNDvrI4+5i+/VOS5OWRJZbvvU3ga6Gzj96TLNyctDJTZfM9KJL5TmeMewIDAQAB` |
| Kunci obfuscator string (native) | `getStringObfuscatorKey()` → 16 byte ASCII (lihat §2.9) | (nilai tidak ditulis di laporan ini) |
| Alias keystore (native) | `getKeystoreAlias()` | string hex 64 karakter — **identik** dengan nilai `getSecretKeyHex()` (nilai tidak ditulis di laporan ini; lihat §2.9) |
| Sentry Proguard UUID | `assets/sentry-debug-meta.properties` | `e8443955-05c8-332d-b3d4-772fe8b53e5f` |
| Git revision build | `strings.xml:131` + `META-INF/version-control-info.textproto` | `3528496056a2884fa6cea5d40bcfd5a3bd0a2a3d` |
| Kunci publik Tink ECDSA (library Google, bukan milik app) | `strings-all.txt:71455–71456` | 2 keyset JSON base64 berisi `google.crypto.tink.EcdsaPublicKey`, primaryKeyId 3082780888 & 3315199819 (kunci PUBLIK milik library — tidak direproduksi lengkap) |

Kunci publik RSA di atas aman by-design (hanya untuk verifikasi respons
lisensi Play Store). Ini satu-satunya kunci kriptografi yang hardcode di smali.

### 2.6.6 Secret native — berhasil di-recover lewat Ghidra (1 Des 2026)

`lib/arm64-v8a/libaes_native.so` (408.608 byte, stripped, hanya `JNI_OnLoad`
yang diekspor; JNI method didaftarkan dinamis) mengekspos via
`com/anichin/security/NativeAES`: `getSecretKeyHex()`,
`getReleaseKeyHex()`, `getReleaseKeyAltHex()`, `getGCMSecretKeyHex()`,
`getHmacSecretHex()`, `getIntegritySecretHex()`, `getStringObfuscatorKey()`,
`getKeystoreAlias()`, `getFallbackConfigUrls()`, `signRequest(…)`,
`encryptGCM/decryptGCM`, `encryptDeviceHash()`, `getEnvironmentStatus()`.
Tidak ada satu pun nilai key plaintext / hex panjang di `strings` .so
(1.300 string diperiksa) — key dirakit runtime dari blob `.rodata` lewat
decoder XOR native. **Deep research Ghidra 1 Des 2026 berhasil
me-recover keenam secret native (masing-masing string hex 64 karakter =
32 byte) + kunci obfuscator 16 byte + URL fallback config — detail
metode, format, dan cara kerja tiap fungsi ada di §2.9; nilai secret
tidak ditulis di laporan ini.** URL basis API tetap tidak ada di DEX
strings — hanya path `/api/v1/…` dan `/api/v2/auth/refresh-token`; basis
URL diambil dari config (fallback `https://fallingku.com/fallback/`)
dan/atau Remote Config.

### 2.6.7 Tempat yang sudah digeledah dan hasilnya nihil

- Pola di `analysis/strings-all.txt` (79.870 string): `AKIA` 0, `ghp_` 0,
  `AIza` 0, `xox-` 0, `supabase` 0, `tmdb` 0, `anilist` 0, `jikan` 0,
  `myanimelist` 0, `midtrans` 0, `xendit` 0, `tripay` 0, `saweria` 0,
  `trakteer` 0, `firebaseio` 0, `client_secret` 0. `sk-` 7 hit = false
  positive (`mask-all-…`, `read-from-disk-…`); `eyJ` 3 hit = kunci Tink
  (§2.6.5); `graphql` 2 hit = nama paket, bukan endpoint.
- `res/values/*.xml` + `res/raw/` + `assets/`: tidak ada key selain §2.6.1–
  §2.6.5; `res/raw/` hanya `firebase_common_keep.xml` +
  `firebase_crashlytics_keep.xml`.
- Header HTTP di DEX hanya nama header (`X-API-KEY`, `X-Goog-Api-Key`,
  `Authorization`, `Bearer `) tanpa nilai.
- `BuildConfig`: **tidak ada** file `BuildConfig.smali` di smali mana pun
  (R8 full-mode).

## 2.7 Evidence ID REA

| Pemeriksaan | Evidence ID |
|---|---|
| `inspect-android-package` (parent) | `ev_cb412062fe1af81bec697f2a7e81061544414d4198dc8a9e99e3bfc36f0bc51b` |
| `inspect-android-class` `NativeAES` (parent) | `ev_a973e17b96ac24f6e8ed8ed8af12e2578a563c04bbd21aa002a111d42127e602` |
| `inspect-android-class` `NativeAES` (view) | `ev_98f33583b9f90129bf07f551982b206099f476e559353d8b9e6010fd94ff6371` |
| `inspect-android-class` `s11` (parent) | `ev_34425dc76f72672f11dcf2907a42c46cc97eb3adc6c87c7ad3bedc9a85308bf1` |
| `inspect-android-class` `DownloadForegroundService` (parent) | `ev_16bce1821142abb4360f98e9b9cda02b3c948df15c4913db65b667a23f1c7a92` |
| `rea analyze` `libaes_native.so` (Ghidra 12.2) | `ev_afc09d5ae0d458158d770c72f11e098e054aeddf04c1439a4b46af9aa140e176` |
| `rea decompile` `getSecretKeyHex` (Ghidra) | `ev_fd2cb913dc605874b25af93c03ee8a8914162b28f77d7233718bc92174a70f72` |
| `rea decompile` `getFallbackConfigUrls` (Ghidra) | `ev_b5a10c53c2d8e1e4a078136950146140c397abab4f20e04896de4587052fcb73` |
| `rea decompile` `signRequest` (Ghidra) | `ev_3b2e59d2bcfb5b643da0492f5025a61ff014e2859df18d142d7fa4e1fef69f06` |
| `rea decompile` `encryptDeviceHash` (Ghidra) | `ev_30c049cd71432e1b61632457ea1e0084360b4458ac6509742cd590db69ff22c5` |
| `rea decompile` `decrypt` (Ghidra) | `ev_9ae537c5520b1ada668fa072b2bd7c8442ccc82c56acd00b7b92dc5f617d88a1` |

## 2.8 Yang belum terjawab

- Base URL API definitif — URL fallback config ketemu
  (`https://fallingku.com/fallback/`, §2.9); base URL API itu sendiri
  diambil dari JSON config di URL tersebut / Remote Config, jadi masih
  perlu observasi runtime (isi respons config) atau intercept traffic.
- Host video/CDN streaming — URL video hanya ada runtime hasil `sign-url`.
- 27 interface Retrofit lain belum dibedah method-per-method (baru `s11`).
- Bentuk body `sign-url` (`Lyca`/`Loda`) dan responsnya belum dibedah.
  Yang baru diketahui: `signRequest` native menandatangani request dengan
  HMAC-SHA256 atas pesan kanonis `a:b:c:d:e` (§2.9).
- Nilai kunci native (AES/HMAC/Integrity) — berhasil di-recover lewat
  Ghidra (§2.9); nilai tidak ditulis di laporan ini.
- Versi OkHttp/Retrofit tidak bisa dipastikan karena rename R8.

## 2.9 Deep research native (Ghidra 12.2) — 1 Desember 2026

### Metode

- Ghidra **12.2** (`Ghidra_12.2_build`, 20261016) diinstal di
  `~/workspace/rea-tools/ghidra-12.2/` dengan Temurin JDK 25.0.5.1+2;
  `rea doctor --provider ghidra` sehat (configured + available, Ghidra
  12.2, Java 25.0.5.1).
- Target: `lib/arm64-v8a/libaes_native.so` (408.608 byte, SHA-256
  `418bd1cfe5c375d2be3a1df882d56d5fdcda7235c7c37b37656a7e4b19790b87`,
  ELF 64-bit ARM aarch64, stripped, Clang 17.0.2). `rea analyze` dengan
  provider Ghidra: image base `0x100000`, `.text` `0x12b9a0–0x15e130`,
  **997 procedure, 1.347 string** (Evidence
  `ev_afc09d5ae0d458158d770c72f11e098e054aeddf04c1439a4b46af9aa140e176`).
- Semua 16 method JNI di-decompile satu per satu (pseudocode Ghidra) +
  helper internalnya; nilai secret di-recover dengan memutar ulang
  decoder XOR native di Python terhadap byte `.rodata` mentah. Pseudocode
  adalah output decompiler, bukan source asli; ada peringatan Ghidra
  "Could not recover jumptable" di beberapa fungsi (defect ghidra-10154)
  tapi logika utama tetap terbaca.

### Tabel JNI (rekonstruksi dari `JNI_OnLoad` + `.rela.dyn`)

Satu-satunya ekspor dinamis adalah `JNI_OnLoad` (offset file 0x2ba00) yang
mendaftarkan 16 method ke `com/anichin/security/NativeAES`
(`RegisterNatives`, 16 entri; tabel pointer di `.data.rel.ro`, diisi
relokasi `R_AARCH64_RELATIVE` saat load — direkonstruksi dari addend
`.rela.dyn`):

| # | Alamat Ghidra | Method |
|---|---|---|
| 0 | 0x12bae4 | `getSecretKeyHex()String` |
| 1 | 0x12bbe4 | `getIntegritySecretHex()String` |
| 2 | 0x12bce4 | `decrypt(String,String)String` |
| 3 | 0x12c21c | `encryptGCM(byte[],byte[],byte[])byte[]` |
| 4 | 0x12c590 | `decryptGCM(byte[],byte[],byte[])byte[]` |
| 5 | 0x12c8a4 | `encryptDeviceHash(String)String` |
| 6 | 0x12d0d8 | `getKeystoreAlias()String` |
| 7 | 0x12d1d8 | `getGCMSecretKeyHex()String` |
| 8 | 0x12d2d8 | `getReleaseKeyHex()String` |
| 9 | 0x12d3d8 | `getReleaseKeyAltHex()String` |
| 10 | 0x12d4d8 | `getStringObfuscatorKey()byte[]` |
| 11 | 0x12d5b4 | `getHmacSecretHex()String` |
| 12 | 0x12d6b4 | `signRequest(6×String)String` |
| 13 | 0x12de48 | `isKnownInstaller(String)boolean` |
| 14 | 0x12df04 | `getEnvironmentStatus()int` |
| 15 | 0x12df08 | `getFallbackConfigUrls()String` |

### Gate lingkungan (berlaku untuk hampir semua method)

Setiap method diawali gate `FUN_00132350()`: bila gate gagal, getter
mengembalikan **string kosong `""`** (fallback `DAT_0011a5ca` = byte NUL),
method `byte[]` mengembalikan array nol, `boolean` mengembalikan `false`.
Gate lolos ⟺ `getEnvironmentStatus() == 0` (lihat `03-Keamanan.md` §3.4
untuk arti kode 0–4); hasil cek `/proc/self/maps` di-cache ±8,3 jam
(29.999 detik).

### Decoder secret (cara key di-recover)

- **Decoder utama `FUN_001324bc`**: membangun string 64 karakter dari
  4 chunk 32-byte di `.rodata` — 8 word uint64 little-endian, tiap word =
  `chunkA[i] XOR chunkB[i] XOR K[i]` dengan 8 konstanta uint64 hardcode.
  Tiap producer (`FUN_00132494`, `0x132584`, `0x1325ac`, `0x1325d4`,
  `0x1325fc`, `0x132624`) hanya memanggil decoder ini dengan 4 chunk
  berbeda. Hasil decode keenam secret adalah string hex 64 karakter
  (32 byte) yang bersih — validasi: seluruh karakter `[0-9a-f]`.
- **Decoder kedua `FUN_00130aac`**: `out[i] = ((i × -83 + 59) & 0xff) ^
  P1[i] ^ P2[i]` — dipakai untuk path `/proc/self/status`,
  `/proc/self/maps`, dan needle deteksi hooking (lihat §3.4).
- **Decoder ketiga `FUN_001326bc`**: loop byte-wise yang sama
  (`out[i] = A[i] ^ ((i × -83 + 59) & 0xff) ^ B[i]`) untuk URL fallback.

### Hasil per fungsi

- **`getFallbackConfigUrls()`** — mengembalikan satu URL (31 karakter):
  **`https://fallingku.com/fallback/`**. Dipakai `bj3` (split per `\n`).
  Ini URL *config fallback*, bukan base URL API. Base URL API
  kemungkinan ada di JSON yang diunduh dari URL ini / Remote Config.
- **`getSecretKeyHex()` dan `getKeystoreAlias()` mengembalikan nilai yang
  SAMA** — keduanya memanggil producer `FUN_00132494` yang sama
  (terverifikasi dari decompile kedua fungsi). Nilainya string hex 64
  karakter (32 byte) — dipakai sebagai kunci AES-256 untuk `decrypt()` dan
  sekaligus sebagai nama alias AndroidKeyStore.
- **`getIntegritySecretHex()`, `getGCMSecretKeyHex()`,
  `getReleaseKeyHex()`, `getReleaseKeyAltHex()`, `getHmacSecretHex()`** —
  masing-masing string hex 64 karakter (32 byte), dari producer
  berbeda. Nilai tidak ditulis di laporan ini.
- **`getStringObfuscatorKey()`** — mengembalikan 16 byte ASCII tetap
  (kunci obfuscator string DEX). **Koreksi terhadap laporan sebelumnya:**
  literal 16-byte di `.rodata` yang dulu dicatat sebagai "alias keystore"
  ternyata adalah kunci ini, bukan alias keystore.
- **`decrypt(ciphertext, key)` — AES-256-CBC.** Format:
  `hex(IV 16 byte) + hex(ciphertext)`; key = 64 hex char (32 byte);
  panjang ciphertext harus kelipatan 16; PKCS#7 unpad + validasi UTF-8;
  bila gagal, input dikembalikan apa adanya.
- **`encryptGCM` / `decryptGCM` — AES-256-GCM**: key 32 byte, IV 12 byte,
  format `ciphertext || tag(16 byte)`; `decryptGCM` mengembalikan null
  bila tag tidak cocok / panjang ≤ 16.
- **`encryptDeviceHash(json)`** — menyisipkan field ke JSON sebelum
  kurung tutup akhir: `"ni":"<nama paket installer>"`,
  `"np":true|false` (apakah installer = Play Store),
  `"sg":"<hex SHA-256 sertifikat signing>"`; lalu AES-256-CBC dengan
  kunci 32 byte yang di-hardcode di native (`FUN_0013264c`), IV acak
  16 byte, PKCS#7; output = `hex(IV || ciphertext)` — format yang sama
  dengan yang dibaca `decrypt()`. Catatan: kunci device-hash ini hardcode
  di native — titik lemah (siapa pun yang membongkar `.so` bisa
  mendekripsi payload device-hash).
- **`signRequest(a,b,c,d,e,f)`** — signature =
  `hex(HMAC-SHA256(kunci = SHA-256(secret HMAC [|| f bila f tidak
  kosong]), pesan = "a:b:c:d:e"))`. Jadi bentuk kanonis request-signing
  adalah 5 field dipisah `:`, di-HMAC dengan kunci turunan SHA-256 dari
  secret HMAC. Buffer intermediate di-wipe setelah dipakai.
- **`isKnownInstaller(pkg)`** — `true` hanya bila
  `pkg == "com.android.vending"` (Play Store saja).
- **`getEnvironmentStatus()`** — kode 0–4, arti lengkap di
  `03-Keamanan.md` §3.4.

### Yang masih belum terjawab setelah deep research ini

- Isi JSON config dari `https://fallingku.com/fallback/` (perlu fetch
  runtime — di luar analisis statis ini) dan base URL API definitif di
  dalamnya.
- Host video/CDN streaming (hanya ada runtime hasil `sign-url`).
- Fingerprint SHA-256 kedua yang diterima native sebagai sertifikat
  signing (selain fingerprint APK ini) — sertifikat mana, belum
  teridentifikasi (bukan source-stamp cert).
- Bentuk body `sign-url` (`Lyca`/`Loda`) dan responsnya.
- Apakah certificate pinning aktif (perlu uji TLS dinamis).
