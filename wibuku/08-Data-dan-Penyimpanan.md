# 08 — Data & Penyimpanan: Database, Preferensi, Cache, Akun — Wibuku 1.4.9

> Analisis statis (Room smali, manifest, model pref, strings, DEX).
> Isi database asli pengguna tidak ada di APK — yang dianalisis hanya skema.

## 8.1 Database lokal — Room (`wibuku_db`)

- Database: `wibuku.app.wibuku.db.AppDatabase` (+ `AppDatabase_Impl`).
- Nama database (string DEX): `wibuku_db`.
- **Hanya 4 tabel** — semuanya terkait chat & notifikasi:

| Tabel | Keterangan |
|---|---|
| `chat_friend` | Pesan chat teman (entitas `ChatFriendEntity`) |
| `chat_friend_peer` | Data lawan chat (`ChatFriendPeerEntity`) |
| `chat_friend_read` | Status baca chat (`ChatFriendReadEntity`) |
| `notifications` | Notifikasi tersimpan (`NotificationEntity`) |

**Implikasi penting:** riwayat tonton, bookmark/subscribe, dan preferensi
**tidak** disimpan di Room. Riwayat disinkronkan ke server
(`SyncHistory` / `SyncHistoryResponse`), dan preferensi memakai DataStore
(lihat 8.2). Jadi hapus data aplikasi kemungkinan tidak menghapus riwayat
selama akun tersinkron — tapi ini tidak diuji runtime.

- Tidak ada enkripsi database (SQLCipher tidak ditemukan).
- `MultiInstanceInvalidationService` (Room) terdaftar di manifest.

## 8.2 SharedPreferences / DataStore

- **DataStore** terkonfirmasi: `androidx.datastore` (Preferences + Proto +
  `datastore_shared_counter.so` native), model `model.pref.*`:
  `DataPref`, `StringPref`, `IntPref`, `LongPref`, `FloatPref`, `TogglePref`,
  `ParentPref`, `Syncable`.
- Model `Syncable` menunjukkan preferensi tertentu **disinkronkan ke server**
  (bukan hanya lokal).
- Tidak ditemukan nama file DataStore/SharedPreferences yang eksplisit di
  kode bernama jelas (kemungkinan di kelas obfuscate).
- **Deep research:** helper DataStore/prefs `fa3.smali` (1.108 baris) memakai
  key `news_topics_token`, `pending_recharge_token`, `wibuku_db`,
  `wibuku_setting`, `clan_static_config`, …; interceptor `uy` membaca
  StringPref `p74.p` (header `user`/`session`) dan `p74.m0` (override base
  URL runtime — siapa yang mengisinya belum terpetakan).
- Tidak ada EncryptedSharedPreferences / enkripsi DataStore yang terlihat.
- Backup: `allowBackup=true` tanpa pengecualian (lihat `03-Keamanan.md` §3.11) —
  data DataStore/Room ikut dalam backup Android secara default.

## 8.3 Cache & file

- **Gambar:** Glide (cache disk + memori standar Glide; `MyGlideModule`).
- **CDN gambar:** `image.wibuku.app`.
- **FileProvider:** `wibuku.app.wibuku.fileprovider` (non-exported,
  `grantUriPermissions=true`, path di `res/xml/share_paths.xml` +
  `image_share_filepaths.xml`) — untuk berbagi file (mis. gambar) ke aplikasi lain.
- **Download:** ada string download batch; lokasi penyimpanan unduhan tidak
  terkonfirmasi (lihat `07-Jaringan-dan-Player.md` §7.4).
- **Baseline Profile** (`assets/dexopt/baseline.prof`) untuk optimasi startup.

## 8.4 Akun & login

| Item | Bukti |
|---|---|
| Akun aplikasi sendiri | `RegisterRequest`, `LoginResponse`, `AppUser` |
| Google Sign-In | `SignInHubActivity`, `GoogleApiActivity`, Credential Manager (`androidx.credentials`) |
| Login 1 device | String "Kamu hanya bisa login 1 device per akun / Silahkan login kembali" dan "Login di Device lain terdeteksi" — sesi lama ditendang server |
| Biometrik | Permission `USE_BIOMETRIC` / `USE_FINGERPRINT` |
| Profil | `ProfileModel`, `ProfileUser`, `ProfileV2Fragment`, `SyncPhotoResponse` (foto profil) |
| Ban | `BanInfo` |
| Premium | Field `premium` (long, kemungkinan timestamp expiry) di `AppUser` |
| ID pengguna | "Masukkan ID pengguna" — pengguna punya ID publik untuk dicari/ditambah teman |

- **Token sesi:** sebagian terpetakan (deep research) — header per-request
  dari interceptor `uy`: `per` (`cd2.g(pu4.a, pu4.r, 1)`), `user`/`session`
  (StringPref `p74.p`), `device` (`p65.b()`), plus `device_hash` di 116
  method Retrofit. Penyimpanan token sesi dan pengisian `p74.m0` belum
  terpetakan.
- **Sinkronisasi akun:** riwayat (`SyncHistory`), preferensi (`Syncable`),
  foto profil (`SyncPhotoResponse`).

## 8.5 Firebase — data cloud

- Project: `wibuku-c87cc` (dari `strings.xml`: `project_id`,
  `google_storage_bucket: wibuku-c87cc.appspot.com`).
- Layanan: FCM (push), Remote Config (lihat `01-Sistem.md` §1.8), App Check,
  Installations, Crashlytics, Analytics, (kemungkinan) Storage.
- Kunci API Firebase ada di `strings.xml` (plaintext, umum untuk client
  Android) — nilainya sengaja tidak ditulis di laporan ini.

## 8.6 Evidence ID REA

| Pemeriksaan | Evidence ID |
|---|---|
| `inspect-android-package` (parent) | `ev_2e2f96f83f3c6787ae1e3a7b0580de0117b6a33fc71a64ee5986669901a951d0` |
| `search-android-classes` `wibuku.app.wibuku` | 275 kelas (db: 2, pref: 8, user: 23) |

## 8.7 Yang belum terjawab

- Nama file DataStore / SharedPreferences dan daftar key-nya.
- Skema token sesi & cara penyimpanannya.
- Apakah riwayat/bookmark benar-benar pulih penuh setelah install ulang
  (perlu uji runtime dengan akun).
