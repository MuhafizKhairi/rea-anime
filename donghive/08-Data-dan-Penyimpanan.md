# 08 — Data & Penyimpanan: Database, Preferensi, Cache, Akun — Donghive 6.0

> Analisis statis (Room smali, manifest, model pref, strings, DEX).
> Isi database asli pengguna tidak ada di APK — yang dianalisis hanya skema.

## 8.1 Database lokal — Room (`DongHub_db_v1`)

- Database: `com.anichin.donghub.data.local.AnimeDatabase` (+
  `AnimeDatabase_Impl`). Nama database (string DEX): `DongHub_db_v1`.
- **Versi 17** — `AnimeDatabase.smali`: 16 field statis migrasi `Lgy6`
  untuk versi 1→2 s.d. 16→17. 10 method abstrak DAO (`A()`…`z()`).
- **11 tabel** (dari `AnimeDatabase_Impl.smali` method `d()` + CREATE TABLE
  di string pool) — jauh lebih banyak dari Wibuku yang hanya 4 tabel:

| Tabel | Keterangan |
|---|---|
| `detail_series` | Detail series yang di-cache (`seriesId` PK, `title`, `image`, `type`, `bookmarked`, `createdAt`, `lastEpisodeNumber`, `libraryId` FK → `libraries(uuid)` ON DELETE SET NULL) |
| `episodes` | Episode (kolom `syncStatus`, `lastWatchedTime` dari migrasi) |
| `download_results` | Hasil unduhan (`seriesId, episodeId, number, resolution` PK; `downloadId, requestId, state, url, bytesDownloaded, pathVideo, reAdd, needsSign, realDate, dummy`) |
| `like_dislike` | Like/dislike episode (+ kolom `dummy` dari migrasi) |
| `favorite_stickers` | Stiker favorit (`stickerId` PK, `stickerUrl`, `stickerName`, `usageCount`, `lastUsed`, `dateAdded`) |
| `libraries` | Kategori library (`uuid` PK, `name`, `sortOrder`, `createdAt`, `updatedAt`) |
| `like_comment` | Like komentar (`commentId` PK, `likedAt`) |
| `linked_history` | Riwayat akun tertaut (PK `episodeId, memberId`; `seriesId, image, title, number, type, maxTime, runningTime, simpleDate, realDate`) |
| `linked_favorite` | Favorit akun tertaut (PK `seriesId, memberId`; `title, image, type, lastEpisodeNumber, lastEpisodeCreatedAt, createdAt, syncedAt`) |
| `linked_library` | Library akun tertaut (PK `memberId, uuid`; `name, sortOrder`) |
| `history_reports` | Laporan tontonan (`reportId` PK, `userId, episodeId, seriesId, maxTime, runningTime, watchingDelta, source, action, watchedAt, createdAt`) |

**Implikasi penting:** pola `linked_*` = salinan data milik akun tertaut
(multi-akun/linked account): history/favorit/library per `memberId`,
dibedakan dari data lokal milik sendiri (`detail_series`, `episodes`,
`libraries`). Satu perangkat bisa menautkan beberapa akun/member dan
menyinkronkan history/favorit/library masing-masing.

- Nama 10 DAO ter-obfuscate (`Lyr0`, `Lm05`, `Ls53`, `Lu46`, `Lf24`,
  `Lv06`, `Ly66`, `Ll66`, `Lc76`, `Le15`) — pemetaan DAO↔tabel tidak bisa
  dipastikan tanpa dekompilasi; tabelnya sendiri terkonfirmasi.
- Tidak ada enkripsi database (SQLCipher tidak ditemukan).
- `MultiInstanceInvalidationService` (Room) terdaftar di manifest.
- WorkManager ikut memakai Room terpisah (`WorkSpec`, `WorkProgress`,
  `WorkTag`, `Dependency`, `SystemIdInfo`, `Preference` — tabel standar
  WorkManager).

## 8.2 SharedPreferences / DataStore

- **SharedPreferences `prefs`** (dipakai banyak worker): key terlihat —
  `history_delta_last_sync_at`, `linked_favorite_last_sync_at`,
  `linked_favorite_member_key`, `linked_favorite_sync_retry*`,
  `favorite_meta_last_sync_at`, `favorite_resync_prefix`,
  `device_token_last_sync_at`, `device_token_last_value`,
  `device_token_refresh_prefix`, `retry_attempt`, `force`.
- **`donghub_app_prefs`** (DonghubApplication.smali:905) + key
  `last_exit_reported_at`.
- **DataStore proto (blob, terenkripsi/serial):** `blob_user_session_v1`
  (sesi login), `blob_player_settings_v1` (pengaturan player),
  `blob_mini_player_session_v1` (mini player), `blob_device_security_v1`
  (keamanan perangkat). Nama file DataStore tidak terlihat sebagai string
  literal (nama blob di atas adalah key/identifier di string pool); string
  `datastore/`, `preferences_pb`, `sessionConfigsDataStore.data` /
  `sessionDataStore.data` (Firebase) juga ada.
- Tidak ada EncryptedSharedPreferences yang terlihat secara eksplisit —
  tapi blob DataStore di atas bersifat serial/terenkripsi (config di
  DataStore didekripsi via `NativeAES.decrypt`, lihat `02-API.md` §2.1).
- Backup: `allowBackup=true` dengan pengecualian (lihat `03-Keamanan.md`
  §3.6) — `datastore/` dan seluruh `sharedpref` dikecualikan dari cloud
  backup; database **tidak** dikecualikan dari device-transfer.

## 8.3 Sinkronisasi (5 worker + 1 worker notifikasi)

Semua worker didaftarkan di `DonghubApplication` (smali:664–706) dan
dijadwalkan periodik unik (`enqueueUniquePeriodic_`).

| Worker | Yang disinkronkan (bukti smali) |
|---|---|
| `UserSyncDataWorker` (6.647 baris — paling besar) | Sinkronisasi data user menyeluruh, 7 langkah berlabel: 1) `Mempersiapkan sinkronisasi...`, 2) `Menyinkronkan kategori library...`, 3) `Memulai sinkronisasi favorite...`, 4) `Memulai sinkronisasi episode likes...`, 5) `Memulai sinkronisasi history...`, 6) (langkah 6 dari 6, isi ter-obfuscate); notifikasi progres channel `user_sync_worker_channel` (`Sinkronisasi Data User`); string fase `sync_phase_*`: Inisialisasi, Kategori, Bookmark, Episode Likes, History, Finalisasi. Endpoint terkait: `api/v1/user/sync-state`, `api/v1/user/sync-action` |
| `HistoryDeltaSyncWorker` (1.237 baris) | Delta history: membandingkan `own` vs `linked` vs `bulk`, log `skip=/ok=/src=/items=/fg=`; state `history_delta_last_sync_at`; kondisi `not_logged_in`, `blocked`, `initial_sync_pending`, `account_link_changed`, `linked_history_reset_pending`, `not_linked`, `history_changed`, `stale`, `cold_start` |
| `LinkedFavoriteSyncWorker` (726 baris) | Favorit akun tertaut → tabel `linked_favorite`; key `linked_favorite_member_key`, `linked_favorite_last_sync_at`, `linked_favorite_sync_retry*`; pemicu `account_link_changed`, `favorite_changed`, `linked_favorite_reset_pending` |
| `FavoriteMetaRefreshWorker` (1.115 baris) | Refresh metadata favorit (episode terbaru dsb.); key `favorite_meta_last_sync_at`, `favorite_resync_prefix`; pemicu `cold_start`, `library_open` |
| `SyncActionWorker` (347 baris) | Antrean aksi tertunda ke server: membaca `action` + `params`, POST `user.sync_action`; drop 400 (`user.sync_action 400 drop: action=…`); terkait `api/v1/user/pending-actions/ack` |
| `DeviceTokenWorker` (784 baris) | Token FCM → `api/v1/user/device-token` (drop 400); key `device_token_last_*` |
| `NotificationWorker` (463 baris) | Menampilkan notifikasi dari payload server (lihat `05-Fitur.md` §5.8) |

Sinkronisasi bersifat **delta + antrean aksi**: perubahan lokal
(like/history/favorit) dicatat lalu dikirim bertahap; ada konsep akun
tertaut (`linked_*`).

## 8.4 Cache & file

- **Gambar:** Coil 3 (`coil3/compose/AsyncImagePainter`,
  `coil3/network/ConnectivityChecker`, `coil#disk_cache_key`) — bukan Glide.
- **CDN gambar:** `img.malasmikir.com` (+ `cdn.malasmikir.com`,
  `cdn.bucketku.com`).
- **FileProvider:** `androidx.core.content.FileProvider`,
  `res/xml/provider_paths.xml`, `image_share_filepaths.xml` (berbagi
  gambar/file). Catatan: `root-path path="."` terlalu luas (lihat
  `03-Keamanan.md` §3.11).
- **Download:** folder publik `Download/Donghub` (UI: `Download/Donghive`),
  file `Episode_*.mp4`; cache video bisa dihapus otomatis saat buka aplikasi.
- **Baseline Profile** (`assets/dexopt/baseline.prof`) untuk optimasi startup.

## 8.5 Akun & login

| Item | Bukti |
|---|---|
| Akun aplikasi sendiri | **Tidak ada** — tidak ditemukan registrasi akun sendiri |
| Google Sign-In | `SignInHubActivity`, `GoogleApiActivity`, `LoginRequest`, `Continue with Google` |
| Sesi | `UserSessionBlob` (`blob_user_session_v1`), refresh token, `force_logout` via FCM, `ACTION_LOGOUT_AND_CLEAR` |
| Hapus akun | `DeleteAccountRoute`, `api/v1/user/delete-account` |
| Ban | `BanStatusRequest`, `AdminUserActionRequest`, `banned_email_*` |
| Premium | Berbasis hari (`Berlaku %1$s hari lagi`), `GiveawayEligibility(premiumDaysLeft=…)` |
| ID pengguna | `api/v1/user/username/check`, `profile_user_tag = #%1$s` — pengguna punya tag/username publik |
| Akun tertaut | Tabel `linked_*` + `SduiLinkedAccountManagerData` — satu perangkat bisa menautkan beberapa akun/member |

- **Token sesi:** Bearer + refresh token (otomatis bila berumur > 30
  menit); skema detail penyimpanan token di DataStore blob sesi
  (`blob_user_session_v1`).
- **Sinkronisasi akun:** riwayat, favorit, library, episode likes —
  delta + antrean aksi (lihat §8.3).

## 8.6 Firebase — data cloud

- Project: `donghub-1ad1f` (project number 1013843930515; dari
  `strings.xml`: `project_id`, `google_app_id`,
  `google_storage_bucket: donghub-1ad1f.firebasestorage.app`).
- Layanan: FCM (push), Remote Config, Installations, Crashlytics,
  Analytics, (kemungkinan) Storage.
- API key Firebase (nilai diredact dari repo public ini; nilai asli tersimpan
  di arsip Drive `rea-anime-asli/donghive/`, detail di `02-API.md` §2.6.1):
  `[REDACTED — nilai asli tersimpan di arsip Drive rea-anime-asli]`
- OAuth client ID Google Sign-In (`default_web_client_id`, nilai mentah di
  `02-API.md` §2.6.2):
  `1013843930515-48tdd2r1a8c5cdgjlgpptq8onecr4gej.apps.googleusercontent.com`

## 8.7 Remote Config / SDUI (server-driven UI)

- `RemoteConfigResponse` raksasa: `AdsConfig`, `AdblockConfig`,
  `BlockingConfig`, `ExploreTabConfig`, `FavoriteConfig`, `FeaturesConfig`,
  `FontConfig`, `HistoryConfig`, `ImagesConfig`, `MaintenanceConfig`,
  `SaverConfig`, `SearchExploreConfig`, `GlobalChatLink`, `RealtimeConfig`,
  `DohConfig`, `CdnSpeedTestConfig`, `BreakReminderDialogConfig`,
  `FcmConfig`, `InfoConfig`, `ApiConfig`.
- SDUI: endpoint `api/v1/sdui/bootstrap`, `api/v1/sdui/layout`; route
  `SduiSurfaceRoute`; model `Sdui*Data` (puluhan) — banyak layar (premium,
  pembayaran, giveaway, toko dekorasi) dirender dari layout server, bukan
  kode lokal.

## 8.8 Evidence ID REA

| Pemeriksaan | Evidence ID |
|---|---|
| `inspect-android-package` (parent) | `ev_cb412062fe1af81bec697f2a7e81061544414d4198dc8a9e99e3bfc36f0bc51b` |
| `inspect-android-class` `AnimeDatabase` | `ev_c4c2bd8bbffcbacb9a198166c15689d7448c954fcb41b1c6276c13c042ccdbcb` |

## 8.9 Yang belum terjawab

- Nama file DataStore `.preferences_pb` persis dan daftar key lengkapnya.
- Pemetaan 10 DAO Room (nama ter-obfuscate) ke tabel.
- Apakah riwayat/bookmark benar-benar pulih penuh setelah install ulang
  (perlu uji runtime dengan akun).
- Isi blob DataStore terenkripsi (kunci di native `.so`).
