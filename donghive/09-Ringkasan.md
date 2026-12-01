# 09 — Ringkasan: Index Laporan & Kesimpulan — Donghive 6.0

> Analisis REA statis (tidak install, tidak jalankan APK). Bahasa Indonesia.
> Laporan lengkap dipecah per topik — file ini adalah index + kesimpulan.
> Nilai Google/Firebase API key diredact dari laporan public ini (1 Des 2026);
> nilai aslinya tersimpan di arsip Drive `rea-anime-asli/donghive/` (lihat §9.6).

## 9.1 Identitas aplikasi

| Item | Nilai |
|---|---|
| Aplikasi | Donghive (`com.anichin.donghub`) |
| Versi | 6.0 (versionCode 85), rilis 14 Nov 2026 |
| Sumber | APKPure (XAPK split: base + arm64-v8a + en + mdpi) |
| SHA-256 XAPK | `08942eb4ce70684655d443968ef74a5114b26093850c75e54b2268c3b08aa8fc` |
| SHA-256 APK base | `114992cd64008d4358b1e9a2f43a5f771a93145993f71efb3c78c6b9494c1d36` |
| Min / target SDK | 32 / 36 (compile 37) |
| Metode | REA 7.0.0 + JADX 0.8.0 (static only), apktool 3.0.3, strings DEX; deep research native: Ghidra 12.2 + JDK 25 (1 Des 2026) |
| Tanggal analisis | 1 Desember 2026 |

## 9.2 Index laporan

| File | Topik |
|---|---|
| [01-Sistem.md](01-Sistem.md) | Identitas, hash, versi, teknologi, arsitektur, struktur package/DEX, native libs, build, remote config |
| [02-API.md](02-API.md) | Domain, base URL, endpoint (208 path), request/response, auth, API key (nilai mentah) |
| [03-Keamanan.md](03-Keamanan.md) | Obfuscation, pinning, enkripsi, permission berisiko, exported component, deteksi root/debug, PairIP + Play Integrity |
| [04-UI.md](04-UI.md) | Activities, navigasi Navigation3, route, layout, tema, alur layar |
| [05-Fitur.md](05-Fitur.md) | Home, search, detail, episode, player, download, bookmark, history, notifikasi, chat, Nobar, premium |
| [06-Game-dan-Gacha.md](06-Game-dan-Gacha.md) | Quest, gacha, peti mingguan, achievement, level/EXP/booster, koin, leaderboard, clan, giveaway — ADA |
| [07-Jaringan-dan-Player.md](07-Jaringan-dan-Player.md) | Networking library, video player, streaming/download, subtitle, CDN |
| [08-Data-dan-Penyimpanan.md](08-Data-dan-Penyimpanan.md) | Database Room v17 (11 tabel), SharedPreferences/DataStore, cache, akun/login, sinkronisasi |
| [09-Ringkasan.md](09-Ringkasan.md) | File ini — index + kesimpulan + keterbatasan + API key |

## 9.3 Kesimpulan utama

1. **Aplikasi native Kotlin + Jetpack Compose (Material 3) + Navigation3,
   bukan Flutter.** 17.722 kelas, 2 DEX, 1.359 resource. Single-Activity +
   Navigation3 (40+ route). R8 full-mode: 93% kelas diobfuscate, hanya 24
   kelas app tidak diobfuscate — jauh lebih tertutup dari Wibuku.
2. **Donghive bukan sekadar aplikasi nonton anime.** Di samping streaming
   ada sistem gamifikasi besar (quest, gacha, peti mingguan, achievement,
   level/EXP/booster, koin, leaderboard, clan, giveaway), chat global + DM,
   Nobar (nonton bareng + WebSocket), Asisten AI, speed test CDN, dan
   Style Shop.
3. **API-first, bukan scraping.** **208 path endpoint** (`api/v1`–`api/v4`)
   di 28 interface **Retrofit + OkHttp** — berbanding terbalik dengan
   Wibuku (0 endpoint, konten HTML diparse). **Base URL tidak hardcode**:
   URL fallback config berhasil di-decode dari native —
   `https://fallingku.com/fallback/` — base URL API kemungkinan ada di
   JSON config dari URL tersebut + remote config terenkripsi di DataStore.
4. **Video di-resolve lewat server.** `POST api/v1/episode/sign-url` →
   `videoUrl` bertanda tangan, diputar **Media3 ExoPlayer** (HLS + DASH,
   subtitle WebVTT kustom, PiP + mini player + Cast). Tidak ada scraping
   mirror di client seperti Wibuku. Download **terkonfirmasi lengkap**:
   DownloadManager sistem → `Episode_*.mp4` ke `Download/Donghub`,
   dilacak Room `download_results` (flag `needsSign`).
5. **Keamanan jauh lebih kuat dari Wibuku.** PairIP license check di
   `attachBaseContext` + Play Integrity token + gate lingkungan native
   (`getEnvironmentStatus`, kode 0–4 terpetakan: debugger / Frida-Xposed /
   package / signature) + deteksi root/emulator berlapis + enkripsi
   AES-256-CBC/GCM native (`libaes_native.so`). Cleartext diblokir
   (default target SDK 36). Pinning belum terbukti aktif. Signing v2+v3,
   1 signer.
6. **Monetisasi:** AdMob (termasuk iklan sebagai "mata uang akses" via
   `api/v1/access/*`) + Premium berbasis hari via **gateway lokal
   (QRIS/DANA/OVO/GoPay/VA) — bukan Play Billing**. Harga paket tidak ada
   di statis (dari server via SDUI).
7. **Akun:** Google Sign-In saja (tidak ada registrasi akun sendiri),
   sinkronisasi delta + antrean aksi (5 worker), konsep akun tertaut
   (`linked_*`), database lokal Room v17 dengan 11 tabel.
8. **API key ketemu 1 yang aktif** (Firebase, §9.6) + pengenal publik
   (AdMob, Sentry DSN, OAuth client ID, kunci publik RSA PairIP).
   Secret native (AES/HMAC/Integrity, 6 secret) + URL fallback config
   berhasil di-recover lewat Ghidra (§9.9); nilai secret tidak ditulis
   di laporan ini.

## 9.4 Angka kunci

| Metrik | Jumlah |
|---|---|
| Total kelas DEX (header) | 17.722 (10.399 + 7.323) |
| Kelas menurut REA | 16.816 |
| Kelas milik aplikasi (tidak obfuscate) | 24 |
| Kelas smali root (obfuscate) | 16.499 (93%) |
| Komponen manifest | 46 (14 activity, 15 service, 10 receiver, 7 provider) |
| Permission | 16 |
| Layout XML | 171 (hampir semua milik library) |
| String pool DEX | 79.870 string |
| Tabel Room | 11 (v17, 10 DAO) |
| Path endpoint API terpetakan | **208** (28 interface Retrofit, v1–v4) |
| Base URL API yang berhasil dipetakan | **URL fallback config ketemu** (`https://fallingku.com/fallback/`); base URL API sendiri masih dari JSON config — lihat 9.5/9.9 |
| Domain terkait aplikasi (plaintext) | `img/cdn.malasmikir.com`, `cdn.bucketku.com`, `asurafic.com`, `aomedia.org`, `sentry.donghubdev.com` + Google/Firebase/AdMob |
| File `.so` native | 5 (hanya di split arm64; base APK 0) |
| Route Navigation3 terpetakan | 40+ |
| Worker sinkronisasi | 5 (+ DeviceToken + Notification + DownloadAutoDelete) |

## 9.5 Keterbatasan & hal yang belum terjawab

### Keterbatasan metode

- **Static only.** APK tidak diinstal/dijalankan; tidak ada observasi traffic,
  tidak ada pengujian runtime. Semua alur adalah kesimpulan dari kode statis.
- **R8 full-mode tanpa `mapping.txt`** — 16.499 kelas obfuscate hanya bisa
  dibaca sebagai smali mentah / lewat string yang mereka referensikan.
- **`.so` sudah di-decompile mendalam (Ghidra 12.2, 1 Des 2026)** —
  16 method JNI + helper internal; keenam secret native + URL fallback
  berhasil di-recover (nilai secret tidak ditulis di laporan ini).
  Detail di §9.9 / `02-API.md` §2.9.
- Project graph REA tidak dibuat (seperti di Wibuku, input contract-nya
  tidak terdokumentasi cukup di CLI — tidak dicoba ulang di sini karena
  inventaris sudah lengkap dari apktool + strings + REA per-kelas).

### Hal yang belum terjawab

1. **Base URL API definitif & host video/CDN streaming** — URL fallback
   config ketemu (`https://fallingku.com/fallback/`); base URL API di
   dalam JSON config-nya masih perlu fetch runtime / intercept traffic.
2. Bentuk body `sign-url` (`Lyca`/`Loda`) dan responsnya.
3. 27 interface Retrofit lain belum dibedah method-per-method (baru `s11`).
4. Isi hadiah gacha/peti & peluang pastinya, harga paket premium, harga
   booster — semuanya dari server (SDUI/`premium/layout`).
5. Cara membuat/gabung clan (hanya endpoint katalog + anggota yang terlihat).
6. Apakah koin bisa dibeli dengan uang asli (tidak ada endpoint top-up).
7. Status pinning aktif/tidak (arti kode `getEnvironmentStatus` 0–4
   sudah terpetakan — lihat §9.9).
8. Fingerprint SHA-256 kedua yang diterima native sebagai sertifikat
   signing — sertifikat mana, belum teridentifikasi.
9. Apakah `aomedia.org` / `asurafic.com` / `cdn.bucketku.com` benar-benar
   dipakai sebagai sumber konten atau hanya konstanta/halaman legal.
10. Pemetaan 10 DAO Room (nama ter-obfuscate) ke tabel.

### Perbandingan dengan Wibuku 1.4.9

| Aspek | Wibuku 1.4.9 | Donghive 6.0 |
|---|---|---|
| Framework | Kotlin + Compose, model/UI tidak obfuscate | Kotlin + Compose + Navigation3, 93% obfuscate |
| Kelas | 11.532 (3 DEX) | 17.722 (2 DEX) |
| API | 0 endpoint (HTML diparse, tanpa Retrofit) | 208 path (Retrofit + OkHttp, v1–v4) |
| Base URL | Tidak literal | Tidak hardcode (fallback config `https://fallingku.com/fallback/`) |
| Player | ExoPlayer, resolve via scrape mirror client-side | ExoPlayer HLS+DASH, resolve via `sign-url` server |
| Subtitle | Tidak terkonfirmasi | Terkonfirmasi (WebVTT + gaya kustom) |
| Download | Terindikasi saja | Terkonfirmasi lengkap (DownloadManager) |
| Game | Clan 61 model, gacha clan, Charisma, energi, WibuFish/WibuZoo | Quest, gacha hadiah, peti mingguan, achievement, level/EXP/booster, koin, leaderboard, clan terbatas, giveaway; tanpa energi/mini-game/charisma |
| Keamanan | Biasa saja (tanpa pinning/root/encryption, cleartext true) | Kuat (PairIP + Integrity + gate native + AES native, cleartext false) |
| Login | Akun sendiri + Google | Google saja |
| Premium | Sekali bayar mulai Rp 12.000 (Play Billing + Midtrans + DANA) | Berbasis hari, harga dari server (QRIS/DANA/OVO/GoPay/VA, tanpa Play Billing) |
| Database | Room 4 tabel | Room v17, 11 tabel |

## 9.6 API key & secret (key diredact — nilai asli di arsip Drive)

Nilai Google/Firebase API key di bawah ini **diredact dari laporan public
ini** (1 Des 2026, setelah GitHub Secret Scanning menandainya); nilai
aslinya tersimpan di arsip Drive `rea-anime-asli/donghive/` (detail lengkap
+ lokasi + penilaian di `02-API.md` §2.6 dan `03-Keamanan.md` §3.9).

| Jenis | Nilai |
|---|---|
| **Google / Firebase API key (AKTIF)** — `strings.xml:263` `google_api_key` & `:265` `google_crash_reporting_api_key` (identik); proyek `donghub-1ad1f` | `[REDACTED — nilai asli tersimpan di arsip Drive rea-anime-asli]` |
| Firebase App ID — `strings.xml:264` | `1:1013843930515:android:5c1f7e183e0bc497fe8c66` |
| Firebase Storage bucket — `strings.xml:266` | `donghub-1ad1f.firebasestorage.app` |
| OAuth 2.0 client ID — `strings.xml:181` | `1013843930515-48tdd2r1a8c5cdgjlgpptq8onecr4gej.apps.googleusercontent.com` |
| AdMob Application ID — `strings.xml:30` | `ca-app-pub-7464040146689005~2360855288` |
| Sentry DSN — `AndroidManifest.xml:78` | `https://e56e75f8627f248e5df4d611e2251e0f@sentry.donghubdev.com/2` |
| Kunci publik RSA lisensi PairIP (2048-bit) — `LicenseClient.smali:83` | `MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAl0ptFWbVSrH+g6i895GSBmRgo4+LnZJtgBfriZDb5qP2bCxt4UVPSR06Le9h7ShdWM7EMiaGwcS0qFH1sf9a1NOie07RJibsIk/MuTQf268fQteEW+quvyqXDDIctHWFJt4gKWgGXQ7VG1YQPO5xSaoh0OFfGe5b1k0NVeQ2o5kBSgUwyCLRBZr3Paielqb2NfRj5fBtyHYrpyzwQoMC/hoRmttMNNNOIZ+oeAjy+f4XWgIDq5viAR7u7HKIBJLdegTrqr6NZT1IcWH9bIHPN0v9enAvElNDvrI4+5i+/VOS5OWRJZbvvU3ga6Gzj96TLNyctDJTZfM9KJL5TmeMewIDAQAB` |
| Crashlytics mapping ID — `strings.xml:130` | `c285ca018b8e43579b59fafebc6797df` |
| Kunci obfuscator string (native, 16 byte ASCII) — `getStringObfuscatorKey()` | (nilai tidak ditulis di laporan ini) |
| Alias keystore (native) — `getKeystoreAlias()`, identik dengan `getSecretKeyHex()` | (nilai tidak ditulis di laporan ini) |

Catatan: key AKTIF yang ketemu hanya 1 (Firebase). Kunci publik RSA PairIP
dan kunci publik Tink ECDSA aman by-design. Secret native (AES/HMAC/
Integrity, 6 secret) + URL fallback config berhasil di-recover lewat
Ghidra (§9.9); nilai secret tidak ditulis di laporan ini. Tempat yang
digeledah dan nihil: `AKIA`, `ghp_`, `xox-`,
`supabase`, `tmdb`, `anilist`, `jikan`, `myanimelist`, `midtrans`, `xendit`,
`tripay`, `saweria`, `trakteer`, `firebaseio`, `client_secret`.

## 9.7 Evidence ID REA (semua)

| Pemeriksaan | Evidence ID |
|---|---|
| `rea doctor --provider jadx` | Sehat — JADX 0.8.0, JDK 17.0.21.1 |
| `rea doctor --provider ghidra` | Sehat — Ghidra 12.2, JDK 25.0.5.1 |
| `rea analyze` `libaes_native.so` (Ghidra 12.2) | `ev_afc09d5ae0d458158d770c72f11e098e054aeddf04c1439a4b46af9aa140e176` |
| `rea decompile` `getSecretKeyHex` / `getFallbackConfigUrls` (Ghidra) | `ev_fd2cb913dc605874b25af93c03ee8a8914162b28f77d7233718bc92174a70f72` / `ev_b5a10c53c2d8e1e4a078136950146140c397abab4f20e04896de4587052fcb73` |
| `inspect-android-package` (view) | `ev_43dd1d6eee0cff0f4fea3ba4828335fc978de5504191994cf8c1af29b9b0003e` |
| `inspect-android-package` (parent) | `ev_cb412062fe1af81bec697f2a7e81061544414d4198dc8a9e99e3bfc36f0bc51b` |
| `inspect-apk-signature` (view) | `ev_c5cc0dc6e96e16b362bf3fe8862dc66ac42b0291fa556f336bb3883e7ff2d1e2` |
| `inspect-apk-signature` (parent) | `ev_1414ad46cdb47ca3926fd22be33ff4df46f43637442d19ffded01cd9a2c2b736` |
| `identify-flutter-build` | `ev_6db65433fba4e4aed66b7020a2cf4fe20dd7f20e955c5c308fee57c859ee5a79` (`flutter_detected: false`) |
| `inspect-android-class` `NativeAES` (view) | `ev_98f33583b9f90129bf07f551982b206099f476e559353d8b9e6010fd94ff6371` |
| `inspect-android-class` `NativeAES` (parent) | `ev_a973e17b96ac24f6e8ed8ed8af12e2578a563c04bbd21aa002a111d42127e602` |
| `inspect-android-class` `DownloadForegroundService` (view) | `ev_25a0cb5a1c652c95ba3505f0eb25dea5fb825d885f249f5b1a28e52e2176f4da` |
| `inspect-android-class` `DownloadForegroundService` (parent) | `ev_16bce1821142abb4360f98e9b9cda02b3c948df15c4913db65b667a23f1c7a92` |
| `inspect-android-class` `s11` (parent) | `ev_34425dc76f72672f11dcf2907a42c46cc97eb3adc6c87c7ad3bedc9a85308bf1` |
| `inspect-android-class` `AnimeDatabase` | `ev_c4c2bd8bbffcbacb9a198166c15689d7448c954fcb41b1c6276c13c042ccdbcb` |

File evidence mentah (`evidence-*.json`) tersimpan di folder kerja ini, di luar
file laporan.

## 9.8 Catatan untuk repo (rea-anime)

- File laporan ini (01–09 + README.md) aman dipindah ke repo public —
  berisi ringkasan, tabel, dan kutipan pendek, **termasuk nilai API key yang
  ditemukan, sesuai permintaan eksplisit user**; **tidak berisi APK/XAPK,
  tidak berisi kode decompile utuh**.
- Jangan ikut-push: `*.xapk`, `*.apk`, `extracted/`, `apktool-out/`,
  `dex/`, `evidence-*.json`, `analysis/`, `API-KEYS-PRIVATE.md` (file kerja
  lama yang sudah tidak dipakai — nilainya sudah ada di 02/09),
  `app-smali-list.txt`, `strings-*.txt`, `manifest.json` APKPure (file kerja
  lokal).
- Struktur repo yang disarankan: `donghive/01-Sistem.md` …
  `donghive/09-Ringkasan.md` + `donghive/README.md`, berdampingan dengan
  folder `wibuku/` yang sudah ada.

## 9.9 Deep research native (Ghidra 12.2) — 1 Desember 2026

Ghidra **12.2** diinstal (`~/workspace/rea-tools/ghidra-12.2/`, Temurin JDK
25.0.5.1+2; `rea doctor --provider ghidra` sehat) dan dipakai membongkar
`lib/arm64-v8a/libaes_native.so` (408.608 byte, SHA-256
`418bd1cfe5c375d2be3a1df882d56d5fdcda7235c7c37b37656a7e4b19790b87`)
sampai level pseudocode + decoder XOR. Detail lengkap (metode, tabel JNI
16 method, format tiap fungsi) ada di `02-API.md` §2.9 dan
`03-Keamanan.md` §3.4/§3.15 — ringkasan hasil:

- **URL fallback config ketemu: `https://fallingku.com/fallback/`**
  (satu-satunya nilai `getFallbackConfigUrls()`). Base URL API sendiri
  tidak hardcode — kemungkinan ada di JSON config dari URL tersebut /
  Remote Config.
- **Keenam secret native berhasil di-recover** (masing-masing string hex
  64 karakter = 32 byte): secret key, integrity, GCM, release,
  release-alt, HMAC — plus kunci obfuscator string 16 byte. Nilai secret
  **tidak ditulis di laporan ini**.
- **`getSecretKeyHex()` = `getKeystoreAlias()`** (nilai sama, satu
  producer). `decrypt()` = **AES-256-CBC**; `encryptGCM/decryptGCM` =
  AES-256-GCM; `signRequest` = HMAC-SHA256 atas pesan kanonis
  `a:b:c:d:e`; `encryptDeviceHash` = JSON + `ni`/`np`/`sg` lalu
  AES-256-CBC (kunci device-hash di-hardcode di native — titik lemah).
- **Kode `getEnvironmentStatus` 0–4 terpetakan**: 0 = bersih;
  1 = debugger (`TracerPid` di `/proc/self/status`); 2 = hooking
  framework (`frida`/`xposed`/`substrate`/`lsposed` di
  `/proc/self/maps`, cache ±8,3 jam); 3 = nama package bukan
  `com.anichin.donghub`; 4 = SHA-256 sertifikat signing tidak cocok
  (dua fingerprint diterima; satu = APK ini, satu belum teridentifikasi).
  Gate yang sama menjaga hampir semua method native (gagal → getter
  mengembalikan string kosong).
- **`isKnownInstaller()`** hanya `true` untuk `com.android.vending`
  (Play Store saja).

Yang masih belum terjawab: isi JSON config fallback + base URL API
definitif, host video/CDN streaming, fingerprint SHA-256 kedua, bentuk
body `sign-url`, dan status pinning aktif/tidak.
