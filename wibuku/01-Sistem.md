# 01 — Sistem: Identitas, Build, Teknologi & Arsitektur — Wibuku 1.4.9

> Analisis statis (REA 7.0.0 + JADX 0.8.0). APK tidak pernah diinstal atau dijalankan.
> **UPDATE — Deep Research 1 Des 2026:** Ghidra 12.2 untuk kedua `.so` + deep DEX
> (JVM harness untuk string obfuscator). Base URL API ketemu
> (`https://panel.wibuku.app/`), 114 endpoint Retrofit terpetakan — detail di
> `02-API.md` §2.1–§2.4 dan §1.6/§1.8 di bawah.
> Bahasa: Indonesia. Ringkasan — tidak ada kode decompile utuh di file ini.

## 1.1 Identitas aplikasi

| Item | Nilai |
|---|---|
| Nama aplikasi | Wibuku |
| Package | `wibuku.app.wibuku` |
| Version name | 1.4.9 |
| Version code | 87 |
| Rilis (APKPure) | 10 November 2026 |
| Sumber file | APKPure, format XAPK (split APK) |
| Min SDK | 32 (Android 12L) |
| Target SDK | 37 (Android 17) |
| Compile SDK | 37 |
| Application class | `wibuku.app.wibuku.singleton.MyApp` |
| Tema | `@style/Theme.Wibuku` |
| Split APK | base + `config.arm64_v8a` + `config.en` + `config.mdpi` |

## 1.2 Hash & ukuran file

| File | Ukuran (byte) | SHA-256 |
|---|---|---|
| `Wibuku-1.4.9-APKPure.xapk` | 16.041.692 | `6e9d68470ccf0438013165e0925229e0cdc389be86ca45bf8556c4d604830d75` |
| `wibuku.app.wibuku.apk` (base) | 15.702.718 | `42410906cef8c8b01518039984ff38673a160b5a11d71fb8214313cdffd7782e` |

MD5 XAPK: `fe08db0bcee9dc9e0fe955222650062a`.
Isi XAPK: `wibuku.app.wibuku.apk`, `config.arm64_v8a.apk` (57.672 byte),
`config.en.apk` (90.322 byte), `config.mdpi.apk` (167.218 byte), `icon.png`,
`manifest.json` (XAPK v2, `total_size` 16.017.930).
Catatan: manifest XAPK mencantumkan satu permission tambahan
(`READ_EXTERNAL_STORAGE`) yang tidak muncul di manifest APK base — kemungkinan
berasal dari metadata APKPure, bukan dari APK.

## 1.3 Tanda tangan (signing)

- Skema: **v2 + v3** (v1 tidak ada, v3.1 tidak ada). Satu signer untuk v2 dan v3.
- Sertifikat signer SHA-256:
  `d94a29e98b7420edd47dad6b9162d02107ff96e6659c30b018946c69697b3574`
- Source stamp: ada (sertifikat `3257d599a49d2c961a471ca9843f59d341a405884583fc087df4237b733bbd6d`).
- Tidak ada rotation lineage (tidak ada pergantian signer yang dideklarasikan).
- Self-consistent: ya (digest yang dideklarasikan cocok dengan isi saat ini).
- **Batasan:** REA tidak memverifikasi tanda tangan secara kriptografis — identitas
  signer di atas adalah apa yang dideklarasikan APK, bukan bukti keaslian.
  Keaslian terhadap kunci developer asli tidak dapat dipastikan dari analisis statis ini.

## 1.4 Teknologi — kesimpulan

| Aspek | Temuan |
|---|---|
| Framework UI | **Native Android, Kotlin + Jetpack Compose (Material 3)**. Bukan Flutter (cek `identify-flutter-build`: `flutter_detected: false`, tidak ada `libapp.so`). |
| Bahasa | Kotlin (coroutine, `wu0` continuation terlihat di smali; `DebugProbesKt.bin` ada) |
| Arsitektur UI | Single-Activity (`MainActivity`) + Navigation + puluhan Fragment; sebagian layar memakai MotionLayout (`fragment_detail_scene`, `fragment_stream_scene`, dsb.) |
| Networking | OkHttp + **Retrofit TERKONFIRMASI** (interface `y04`, 114 method, base URL `https://panel.wibuku.app/`). Anotasi Retrofit ter-obfuscate R8 (`i04`/`b92`/`f11`). Detail di `02-API.md`. |
| Parsing konten | Konten panel diambil via **REST Retrofit** (`ResourceResponse<…>`); HTML-parse (Jsoup via wrapper `eu3`/`pl2`) hanya dipakai untuk resolve link mirror video di `StreamSource.getDirectLink()`. |
| Gambar | Glide (`MyGlideModule`, `GeneratedAppGlideModule`) |
| Video | Media3 ExoPlayer (lihat `07-Jaringan-dan-Player.md`) |
| Database lokal | Room (`AppDatabase`, `wibuku_db`) — hanya 4 tabel |
| Preferensi | DataStore (Preferences + Proto) + model `pref/*Pref` |
| Background | WorkManager, FCM |
| Iklan | Google AdMob (App ID lihat `03-Keamanan.md`) |
| Pembayaran | Google Play Billing + **Saweria** (WebView JS injection: autofill + capture QR) + auto-klik DANA/GoPay; Midtrans hanya host tanpa client key (lihat `05-Fitur.md` §5.10 dan `02-API.md` §2.7) |
| Backend cloud | Firebase project `wibuku-c87cc` (Messaging, Crashlytics, Remote Config, App Check, Installations, Analytics) |
| Cast | Google Cast (`CastOptionsProvider`, `cast_receiver_app_id` di remote config) |
| Login | Google Sign-In + Credential Manager + Biometric (lihat `08-Data-dan-Penyimpanan.md`) |
| Animasi | Lottie (`res/raw/loading.json`, `swipe_animation.json`, `unlock.json`) |
| Font | Shippori Mincho (lisensi OFL di `assets/licenses/`) |

## 1.5 Struktur DEX & resource

| Item | Jumlah / nilai |
|---|---|
| Total kelas (JADX) | **11.532** |
| Kelas milik aplikasi (`wibuku.app.wibuku.*`) | **275** |
| File DEX | 3 — `classes.dex` 11.233.416 byte, `classes2.dex` 1.238.932 byte, `classes3.dex` 192.308 byte |
| Resource (JADX) | 1.818 |
| File dalam APK base | 1.818 entri, total 17.984.964 byte (uncompressed) |
| File smali hasil decode (apktool) | 11.954 (semua DEX) |
| Native library di APK base | **tidak ada** (0 file `.so`) |

### Native library (split `config.arm64_v8a.apk`)

Hanya 2 `.so` kecil, keduanya milik library AndroidX — bukan milik aplikasi:

| Library | Ukuran | Fungsi |
|---|---|---|
| `lib/arm64-v8a/libandroidx.graphics.path.so` | 10.096 byte | Path grafis Compose |
| `lib/arm64-v8a/libdatastore_shared_counter.so` | 10.376 byte | Counter DataStore |

Tidak ada library native untuk video (FFmpeg), audio, atau DRM. Player dan semua
logika berjalan murni di JVM/ART.

**Deep research Ghidra 12.2 (1 Des 2026):** kedua `.so` dibuktikan trivial —
library AndroidX standar, bukan kode Wibuku. `libandroidx.graphics.path.so`
(10.096 byte): satu-satunya export `JNI_OnLoad`, 20 fungsi nyata (iterator
verb SkPath + subdivisi konik→kuadratik); `libdatastore_shared_counter.so`
(10.376 byte): 11 export JNI statis, counter antar-proses via mmap 4 byte +
atomic fetch-add (dengan workaround Exynos 9810). Tidak ada URL, host, key,
atau secret di keduanya. Checkpoint + decompile di folder kerja
`deep-research/ghidra/` (tidak ikut push).

### Assets

| Asset | Keterangan |
|---|---|
| `assets/PublicSuffixDatabase.list` | Daftar suffix publik untuk OkHttp |
| `assets/dexopt/baseline.prof` + `.profm` | Baseline Profile (optimasi startup ART) |
| `assets/licenses/ShipporiMincho-OFL.txt` | Lisensi font |

## 1.6 Struktur package aplikasi (275 kelas)

| Package | Kelas | Isi |
|---|---|---|
| `model.clan` | 61 | Clan, gacha clan, donasi, treasury, leaderboard, pity |
| `model.anime` | 26 | AnimeDetail, Episode, StreamSource, Poster, Batch, Genre, Giveaway |
| `model.user` | 23 | AppUser, History, RegisterRequest, SubscribeData, Profile* |
| `model.chat` | 17 | Chat global/clan/teman, pin, delete |
| `custom.view` | 15 | View kustom (badge, exp bar, partikel, player motion) |
| `model.app` | 13 | MyAppConfig (remote config), HomeSearch, LoginResponse |
| `model.notif` | 13 | Payload notifikasi (clan, teman, reply, giveaway, premium) |
| `ui.clan` | 12 | Fragment clan |
| `model.charisma` | 8 | Charisma tiers, fans, love message |
| `model.news` | 8 | Berita |
| `model.pref` | 8 | Preferensi tersinkronisasi |
| `model.friend` | 7 | Teman, friend request |
| `model.gacha` | 6 | Gacha umum (katalog, pull) |
| `model.home` | 5 | TopGiver / donatur |
| `model.network` | 5 | JsoupHtmlResponse, ParsedResponse, ResourceResponse, StatusResponse, SyncHistoryResponse |
| `model.music` | 2 | Musik panel |
| `model.notification` | 3 | Daftar notifikasi |
| `model.timeline` | 3 | Timeline |
| `singleton` | 3 | MyApp, MessagingService, MyGlideModule |
| `db` | 2 | AppDatabase, AppDatabase_Impl |
| `ui.*` (lainnya) | ~30 | Fragment: home, browse, detail, stream, genre, popular, schedule, history, library, subscribed, chat, friend, gacha, leaderboard, minigame, premium, profile, setting, splash, intro, notification, wibufish, wibuzoo |
| `notification` | 1 | DmReplyReceiver |

### Obfuscation: dua lapis

- **Nama model dan UI aplikasi tidak diobfuscate.** Nama kelas seperti
  `model.anime.AnimeDetail`, `model.clan.ClanGachaPity`, `ui.home.HomeFragment`
  terbaca utuh. Ini yang membuat inventaris di atas bisa disusun.
- **Lapisan logika inti diobfuscate (R8).** Di root DEX ada **10.241 file smali**
  bernama 1–3 huruf (`a.smali`, `dp4.smali`, `ew5.smali`, `hh5.smali`, …).
  Kelas-kelas inilah yang memegang network, pemrosesan URL, dan logika aplikasi —
  contoh: `ad2` adalah accessor singleton `MyApp`, `ew5`/`dp4` memproses link
  `app.wibuku.id` / `wibuku.com`. Tanpa `mapping.txt`, isi kelas-kelas ini hanya
  bisa dibaca sebagai smali mentah.

**Deep research — string obfuscator (1 Des 2026):** lapisan obfuscate ini
menyembunyikan 35 string penting (semua host, kunci, 2 payload JS) di balik
`tu3.b()` (Vigenère 5 ronde + SHA-256, marker `"442312"`) + Base64 `cd2.i`,
diakses lewat dispatcher `o74`/`ou4` dan 34 lazy field `pu4`. Semuanya
berhasil di-decode dengan **menjalankan kode DEX asli di JVM** (dex2jar +
shadow class; reimplementasi Python gagal). Ada juga pasangan encode/decode
`cd2.g`/`cd2.j` (permutasi indeks) untuk header `per` dan link mirror.
Detail di `02-API.md` §2.4–§2.5.

## 1.7 Manifest — ringkas (detail di `04-UI.md`, keamanan di `03-Keamanan.md`)

- 50 komponen: 16 activity, 16 service, 14 receiver, 4 provider.
- Application: `allowBackup=true`, `usesCleartextTraffic=true`,
  `extractNativeLibs=false`, `hardwareAccelerated=true`, `supportsRtl=true`.
- Tidak ada `networkSecurityConfig` di `res/xml/`.
- Backup rules: `full-backup-content` kosong, `data-extraction-rules` hanya
  `<cloud-backup />` kosong — tidak ada pengecualian file dari backup.
- 18 permission di APK base (lihat `03-Keamanan.md`).

## 1.8 Remote config — `MyAppConfig` (79 field, 166 method)

Aplikasi mengambil konfigurasi jarak jauh (kemungkinan Firebase Remote Config /
endpoint config) berbentuk model `MyAppConfig`. Field penting:

- **Update & maintenance:** `min_version`, `latest_version`, `recommended_version`,
  `force_update_version`, `maintenance`, `maintenance_message`, `update_message`,
  `app_good`, `review_mode`.
- **Feature flag:** `enable_gacha`, `enable_wibufish`, `enable_wibuzoo`,
  `enable_comments`, `enable_reactions`, `enable_popular`, `enable_premium_sell`,
  `home_clan_page`, `home_charisma_page`, `gacha_coming_soon`,
  `wibufish_coming_soon`, `wibuzoo_coming_soon`, `enable_flag_splash`.
- **Ekonomi game:** `gacha_cost`, `gacha_duplicate_refund_pct`,
  `gacha_min_version_code`, `max_energy`, `energy_per_episode`,
  `energy_recharge_amount`, `exp_per_day_gift`, `gift_cost_multiplier`,
  `gift_daily_limit`, `giveaway_cost_multiplier`, `giveaway_claim_daily_limit`,
  `friend_limit_regular`, `friend_limit_premium`.
- **Charisma:** `charisma_tiers` (list), `charisma_daily_limit_free`,
  `charisma_daily_limit_premium`, `charisma_give_min_level`.
- **Iklan:** `home_ad1/2` + link, `detail_ad` + link, `stream_ad` + link,
  `house_ad_*` (durasi, skip, CTA, click URL), `native_ad_home/browse/detail/profile/setting/stream`,
  `ad_delay_seconds`.
- **Lainnya:** `chat_transport`, `chat_global_warning`, `comment_cooldown_sec`,
  `max_reports_per_day`, `max_stream_retries`, `preferred_sources`,
  `cast_receiver_app_id`, `discord_url`, `support_url`, `home_banner_url/link`,
  `home_carousel_pages`, `forced_settings` + `forced_settings_revision`,
  `random_refresh` + `random_refresh_percent`.

Implikasi: banyak fitur (gacha, wibufish, wibuzoo, iklan) bisa dinyalakan/dimatikan
server-side tanpa update APK.

**Deep research — default `MyAppConfig` terpetakan (1 Des 2026):**
`preferred_sources="neomc,newmc"`, `chat_transport="fcm"`,
`max_energy`/`energy_per_episode`/`energy_recharge_amount` = 2/1/2,
`gacha_min_version_code`/`gacha_cost`/`gacha_duplicate_refund_pct` = 64/10/50,
`friend_limit_regular`/`premium` = 100/250, charisma harian 2/5,
`gift_cost_multiplier`/`giveaway_cost_multiplier` = 1.2/1.3,
`ad_delay_seconds` = 90. Tabel lengkap 79 field di `02-API.md` §2.9.

## 1.9 Evidence ID REA

| Pemeriksaan | Evidence ID |
|---|---|
| `inspect-android-package` (view) | `ev_62d73b04bf1fb87a942e410e46b1af1808750d3ce7856be6c0c22ceb976f4dd5` |
| `inspect-android-package` (parent) | `ev_2e2f96f83f3c6787ae1e3a7b0580de0117b6a33fc71a64ee5986669901a951d0` |
| `inspect-apk-signature` (parent) | `ev_0e6dce09fe2327c6de22ddfdeef4d132c9cf37508948baf875fdfdb6fd3d07ba` |
| `identify-flutter-build` | `ev_667fd768a96b98735a175a1b8e22f8852a91801a87e760b0b889f2c7d88b241f` |
| `inspect-android-class` MyAppConfig (view) | `ev_f7a11f9cec6e348a578be12c17fb2372a7ec5eac45c062ffe9753b68674d28bd` |
| `inspect-android-class` MyAppConfig (parent) | `ev_22d3905579dd11051cef8823ca1ab3825fb419508a91f9cb31b9c8b8ef658961` |
| `inspect-android-class` PublicAppConfig (parent) | `ev_b34ebe552e61565b8f1d784c1c5d7649579f2ea927dd8958e97cc3c1b466b6f3` |
| `search-android-classes` `wibuku.app.wibuku` | 275 kelas (dari total 11.532) |

Perintah REA: `rea doctor --provider jadx` — sehat (JADX 0.8.0, JDK 17.0.21.1).
File evidence tersimpan di folder ini (`evidence-*.json`).
Deep research: `rea doctor --provider ghidra` — sehat (Ghidra 12.2, JDK 25.0.5.1+2);
evidence deep DEX di `deep-research/evidence-*.json`, checkpoint Ghidra di
`deep-research/ghidra/checkpoint/` (tidak ikut push).

## 1.10 Keterbatasan bagian ini

- `mapping.txt` R8 tidak tersedia, jadi kelas obfuscate hanya bisa dibaca sebagai smali.
  Deep research memecahkan sebagian lapisan ini (string obfuscator `tu3.b` +
  interface Retrofit `y04`), tapi isi logika tiap kelas obfuscate tetap smali.
- Versi library persis (OkHttp, Media3, Compose) tidak dicatat di laporan ini karena
  tidak ada manifest versi yang lengkap — hanya keberadaan paketnya yang terkonfirmasi.
