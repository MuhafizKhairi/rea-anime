# 05 — Fitur: Home, Search, Detail, Player, Download, Sosial — Donghive 6.0

> Analisis statis (route Navigation3 + model + strings + worker + Room).
> Status tiap fitur: TERKONFIRMASI (bukti kuat) / TERINDIKASI (bukti tidak
> langsung) / TIDAK TERKONFIRMASI (tidak ada bukti di APK).

## 5.1 Ringkasan status fitur

| Fitur | Status | Bukti |
|---|---|---|
| Home / beranda + carousel | TERKONFIRMASI | `HomeTabRoute`, `HomeUiState`, `HomeSliderResponse`, `HomeRecommendedResponse`, `HomeHistoryItem` |
| Jadwal rilis | TERKONFIRMASI | `ScheduleTabRoute`; string `Jadwal Rilis`, `Hiatus · Jadwal kembali belum diumumkan` |
| Explore / Jelajahi | TERKONFIRMASI | `ExploreTabConfig`, `ExploreRail`, `ExploreCoversResponse`, `ExploreRandomResponse` |
| Search + pencarian lanjutan + A-Z | TERKONFIRMASI | `SearchRoute`, `AdvancedSearchRoute`, `AZListRoute`; API `api/v1/list/search`, `search-advanced`, `search-meta` |
| Detail series | TERKONFIRMASI | `DetailSeriesRoute`; entity Room `detail_series` |
| Daftar episode | TERKONFIRMASI | Entity Room `episodes`; string `Daftar Episode` |
| Streaming video | TERKONFIRMASI | ExoPlayer + `api/v1/episode/sign-url` |
| Kualitas & kecepatan stream | TERKONFIRMASI | `availableResolutions`, `selectedResolution`, `autoQualityEnabled`, `exo_controls_playback_speeds` 0.25x–2x |
| Multi-server | TERKONFIRMASI | `streamServers` / `downloadServers` di `EpisodeDetailItem`; CDN speed test |
| Subtitle | TERKONFIRMASI | Subtitle terpisah WebVTT + gaya kustom (font, warna, posisi, outline) — lihat `07-Jaringan-dan-Player.md` |
| Download offline | TERKONFIRMASI | DownloadManager + `DownloadForegroundService` + tabel `download_results` (berbeda dari Wibuku yang hanya TERINDIKASI) |
| Bookmark / favorit / library | TERKONFIRMASI | `LibraryTabRoute`, tabel Room `libraries` + `linked_favorite` |
| History / riwayat | TERKONFIRMASI | `HistoryRoute`, tabel Room `linked_history` + `history_reports` |
| Komentar episode/anime + like/dislike | TERKONFIRMASI | API `api/v1/comment/*`, `api/v1/action/episode-like`; tabel `like_comment`, `like_dislike` |
| Lapor episode | TERKONFIRMASI | `dialog_lapor_*`: Link Rusak, Konten tidak layak, DMCA Owner, Lainnya |
| Notifikasi | TERKONFIRMASI | FCM + `NotificationWorker`; API `api/v1/notification/*` |
| Chat global + DM | TERKONFIRMASI | `GlobalChatRoute`, `DirectChatRoute`; GIF + stiker; API `api/v1/chat/*` |
| Teman / follow | TERKONFIRMASI | `FriendSearchRoute`, `SocialHubRoute`, `FollowUserRequest` |
| Nobar (nonton bareng) | TERKONFIRMASI | `NobarLobbyRoute`, `NobarRoomRoute`; API `api/v1/nobar/*` + WebSocket |
| Asisten AI | TERKONFIRMASI | `AssistantRoute`; API `api/v1/assistant/` |
| Speed test CDN | TERKONFIRMASI | `SpeedTestRoute`, `SeriesSpeedTestRoute`; API `api/v1/cdn/speed-test-*` |
| Mode Lite | TERKONFIRMASI | String `Mode Lite` — sebagian fitur sosial dimatikan |
| Pengingat istirahat / screen time | TERKONFIRMASI | `screenTimeTracker`, `BreakReminderDialogConfig` |
| Cast ke TV | TERKONFIRMASI | `CastOptionsProvider`, receiver default `CC1AD845` |
| Picture-in-Picture + mini player | TERKONFIRMASI | `supportsPictureInPicture`, `miniPlayerController`, `autoPipEnabled` |
| Quest / gacha / leaderboard / clan / giveaway | TERKONFIRMASI | Detail di `06-Game-dan-Gacha.md` |
| Premium | TERKONFIRMASI | Berbasis hari; QRIS/DANA/OVO/GoPay/VA (bukan Play Billing) |
| Style Shop (dekorasi profil) | TERKONFIRMASI | `StyleShopRoute`; API `api/v1/store/style-shop/*` |
| Login Google Sign-In | TERKONFIRMASI | `Continue with Google`, `SignInHubActivity` |

## 5.2 Home

- `HomeTabRoute` + `HomeUiState`: slider (`HomeSliderResponse`,
  `api/v3/home/slider`), banner (`api/v3/home/banner`), konten rekomendasi
  (`api/v4/home/content`, `api/v4/home/recommended`), daftar terbaru
  (`api/v3/home/more-latest`), riwayat di home (`HomeHistoryItem`).
- Iklan native home + banner dari Remote Config (`AdsConfig`).

## 5.3 Search

- Pencarian dasar (`api/v1/list/search`, `api/v1/list/search-meta`) +
  pencarian lanjutan (`api/v1/list/search-advanced` — parameter `type,
  order, genre, year, status, studio, season, page, limit`) + daftar A-Z
  (`api/v2/list/a-z` — parameter `alfa, type, order, page, limit`) +
  `api/v2/list/airedon` (berdasarkan tanggal tayang) + explore acak
  (`api/v1/explore/random`) + sampul explore (`api/v1/explore/covers`).

## 5.4 Detail series & episode

- `DetailSeriesRoute`; entity Room `detail_series` (`seriesId` PK, `title`,
  `image`, `type`, `bookmarked`, `createdAt`, `lastEpisodeNumber`,
  `libraryId` FK → `libraries(uuid)`).
- String detail: `Sinopsis`, `Tidak Ada Sinopsis`, `Skor belum tersedia`,
  `Studio`, `Genre`, `Daftar Episode`.
- Episode: `GET api/v3/detail/episode-single/{episodeId}` mengembalikan
  `EpisodeDetailItem` (`episodeId, seriesId, number, views, createdAt, like,
  dislike, streamServers, streaming, downloadServers, download, bannerAds,
  segments, timingAction, giveawayAction`).
- Lapor episode: opsi Link Rusak / Konten tidak layak / DMCA Owner / Lainnya
  (`api/v1/report/episode`, `api/v1/report/member`).

## 5.5 Episode & player

- Player: **Media3 ExoPlayer** (`exo_player_view.xml`,
  `exo_controls_playback_speeds` 0.25x–2x), mini player, PiP, Cast, subtitle
  kustom, auto-next episode (`autoNextEpisodeEnabled`).
- Resolve link: detail episode → `streamServers`/`downloadServers` → `POST
  api/v1/episode/sign-url` → `videoUrl` bertanda tangan (detail di
  `07-Jaringan-dan-Player.md`).
- Kualitas per-resolusi + mode hemat data (`cellularResolution`,
  `dataSaverResolution`); **4K terkunci premium**
  (`4K resolution is only available for premium users`).
- Klaim/timer episode: `episodeClaimDelaySeconds` /
  `defaultEpisodeClaimDelaySeconds` — episode terkunci bisa dibuka dengan
  menonton iklan atau menunggu timer (`api/v1/access/claim-ads`,
  `claim-timer`, `start-timer`).
- Notifikasi episode baru via FCM (onboarding notifikasi: update episode
  baru, rilisan musiman, rekomendasi, event).

## 5.6 Download

- **Status: TERKONFIRMASI, mekanisme lengkap.**
- Engine: `android.app.DownloadManager` sistem (bukan ExoPlayer offline) —
  `d1c.smali` memetakan error DownloadManager (`ERROR_UNKNOWN`,
  `ERROR_FILE_ERROR`, `ERROR_TOO_MANY_REDIRECTS`,
  `ERROR_INSUFFICIENT_SPACE`, `PAUSED_WAITING_FOR_NETWORK`, dsb.);
  enqueue di `hge.smali` (`DownloadManager$Request` →
  `setDestinationInExternalPublicDir` → `enqueue()`).
- Nama file: pola `"Episode_" + … + ".mp4"` (disanitasi) di subfolder
  `"Donghub/"` — folder publik `Download/Donghub` (string UI menyebutnya
  `Download/Donghive`). Pulihkan unduhan: pilih folder
  `Download/Donghive` lewat pemilih folder, episode tersimpan dipindai
  otomatis.
- Pelacakan: tabel Room `download_results` (PK: `seriesId, episodeId,
  number, resolution`; kolom `downloadId, requestId, state, url,
  bytesDownloaded, pathVideo, reAdd, needsSign, realDate, dummy`) —
  **`needsSign`** = URL download perlu di-sign ulang (kedaluwarsa).
- Service: `DownloadForegroundService` (foreground `dataSync`, notifikasi
  progres `"Mengunduh…"`, `"Dijeda"`, `"Menunggu jaringan…"`, deeplink
  `donghub-internal://download`, channel `download_progress`).
- Worker: `DownloadAutoDeleteWorker` (hapus otomatis, query `DELETE FROM
  download_results WHERE …`).
- Batch: `BatchDownloadPlan/Request/ResultItem`; **download batch hanya
  untuk member premium**; endpoint `api/v1/downloads/batch`,
  `api/v1/downloads/resolve`.
- Pengaturan: `Pengaturan Unduhan`, hapus cache video otomatis saat buka
  aplikasi.

## 5.7 Bookmark, history, library

- **Bookmark/favorit:** `LibraryTabRoute`, `LibraryCategoryRoute`; tabel
  Room `libraries` + `linked_favorite`; API `api/v1/like/list-sync`;
  string `Bookmark` (17 kemunculan), `Favorit` (55),
  `sync_phase_bookmarks = Sinkronisasi Bookmark`.
- **History:** `HistoryRoute`; tabel Room `linked_history` +
  `history_reports`; string `Riwayat`, `sync_phase_history`; tab aktivitas
  profil (Comments/Favorites/History).
- **Library:** `LibraryTabRoute` — koleksi pengguna dengan kategori
  (`LibraryEntity`: `uuid` PK, `name`, `sortOrder`, `createdAt`,
  `updatedAt`); ada konsep akun tertaut (`linked_*` per `memberId`).
- **Sinkronisasi:** delta + antrean aksi via 5 worker (detail di
  `08-Data-dan-Penyimpanan.md`).

## 5.8 Komentar, like/dislike, notifikasi

- Komentar anime & episode + balasan (`Membalas @%1$s`, `Tambah
  Komentar...`), like/dislike episode (`api/v1/action/episode-like`,
  `api/v1/action/episode-views`), tabel `like_comment`, `like_dislike`;
  `MarkAllCommentsReadReceiver`.
- Notifikasi: FCM (`FirebaseMessagingService`, 1.583 baris) + `DeviceTokenWorker`
  + `NotificationWorker` (463 baris) + receiver `DmNotificationReceiver`,
  `MarkAllCommentsReadReceiver`. Event: `force_logout`, `config_changed`,
  `profile_changed`, `refresh_background`, `DIRECT_MESSAGE`, `ASSISTANT_REPLY`,
  `CHAT_*`, `GIVEAWAY_STARTED`. API: `api/v1/notification/` (list,
  categories, topics, unread-count, mark-read, mark-all-read, clear-all,
  delete).

## 5.9 Profil, sosial & komunitas

- Profil: `ProfileTabRoute`, `UserProfileRoute`, `EditProfileRoute`; string
  `profile_user_*` (`Member`, `#tag`, level, `Aktivitas Terbaru`, `Akun
  Diblokir`, `Private Account`); edit profil dengan avatar (GIF 1:1, maks
  5 MB), gradient preset, field kustom.
- Kosmetik profil / Style Shop: API `api/v1/profile-cosmetics/*`,
  `api/v1/profile/avatars|backgrounds|badges`, `api/v1/store/style-shop/*`;
  model `ProfileFrame`, `ProfileEffect`, `ProfileThemeColors`,
  `CollectionShowcaseData` (CollectorRank, Tier).
- Follow/teman: `FriendSearchRoute`, `SentRequestsRoute`, `SocialHubRoute`;
  string `Daftar teman`, `Hapus Teman`; API `api/v1/user/username/check`,
  `FollowUserRequest`/`UnfollowBatchRequest`.
- Chat: Global Chat (`GlobalChatRoute`, API `api/v1/chat/global/*` +
  `airdrop/{id}/claim`, `command`, `mention-search`, `tags`) dengan GIF
  (`api/v1/gif/*`), stiker (`api/v1/sticker/*`, tabel Room
  `favorite_stickers`), perintah chat (`ChatCommand*`); DM
  (`DirectChat*Route`, API `api/v1/chat/direct/*` lengkap: archive, clear,
  pin, read, report, typing, unread-count, upload, accept/decline request);
  `DmNotificationReceiver` (aksi `DM_MARK_READ`, `DM_REPLY`).
- **Nobar (nonton bareng):** `NobarLobbyRoute`, `NobarRoomRoute`; API
  `api/v1/nobar/rooms` (list, mine, stream, `{code}`, members, verify) +
  WebSocket `api/v1/nobar/ws/`; model `NobarRoom`, `NobarMember`,
  `NobarChatMessage`, `NobarReadiness`; string `Nobar`, `Buat Room`.
- **Asisten AI:** `AssistantRoute`; API `api/v1/assistant/` (messages,
  history); string `Asisten AI`, `Asisten sedang mengetik...`; notifikasi
  `ASSISTANT_REPLY`.
- **Speed test CDN:** `SpeedTestRoute`, `SeriesSpeedTestRoute`; API
  `api/v1/cdn/speed-test-config`, `speed-test-report`; string `Speed Test`,
  `Tes Kecepatan Series`, `Tes kecepatan per series khusus Premium. Tonton
  iklan singkat untuk mencobanya.`
- **Mode Lite:** string `Mode Lite`, `Mode Lite Direkomendasikan`,
  `Global Chat di Mode Lite`, `Komentar di Mode Lite`, `Dinonaktifkan karena
  Mode Lite` — mode hemat (sebagian fitur sosial dimatikan).
- **Pengingat istirahat / screen time:** `screenTimeTracker` di MainActivity;
  `BreakReminderDialogConfig`, `breakReminderIntervalMinutes`,
  `isBreakReminderEnabled`; string `Ingatkan untuk istirahat setelah
  menonton terlalu lama`, `Kamu sudah cukup lama menonton. Yuk regangkan
  badan dan istirahatkan mata sebentar.`
- **Pengaturan:** `SettingsRoute`; kategori: Aplikasi, Cache, Komentar,
  Notifikasi (+ chat & pesan), Otomatis, Player, Riwayat, Subtitle, Unduhan.
- Komentar di profil orang lain, blokir akun, banding banned via email
  (`banned_email_*`).

## 5.10 Premium & pembayaran

- String profil: `✨ Premium Aktif`, `Upgrade ke Premium`, `Berlaku %1$s
  hari lagi`, `Telah kadaluarsa`, `Berakhir hari ini`, `Perpanjang`,
  `Upgrade Sekarang`; `profile_user_item_premium_text_info_*` di strings.xml.
- **Berbasis hari** (bukan sekali bayar seperti Wibuku, bukan langganan
  otomatis yang terkonfirmasi): `… hari premium`, `… hari premium ·
  … hari untuk bagi-bagi premium`, `GiveawayEligibility(premiumDaysLeft=…)`.
- Manfaat premium (dari string): kualitas 4K, episode premium terkunci,
  download batch, tes kecepatan per-series, arsip chat khusus Premium,
  booster EXP menumpuk dengan premium, `Bantuan Premium`.
- Halaman premium: `PremiumSurfaceRoute`, `api/v1/premium/`,
  `premium/layout`, `premium/vouchers`; model `SduiPlanItem`,
  `SduiPlanListData`, `PremiumTransactionsResponse`,
  `PremiumVouchersResponse`, `PremiumPaymentResponse`.
- **Pembayaran via gateway lokal (bukan Play Billing):** endpoint
  `api/v1/store/payment/`, `payment/{transactionId}`,
  `payment/{transactionId}/check-status`, `api/v1/store/transactions`;
  model `PaymentData(transactionId=…)`, `PaymentFeeQuote(fee=…)`; metode
  terlihat di string pool: `QRIS` + `Kode QRIS`, `DANA`, `OVO`, `GoPay`,
  `Nomor Virtual Account` (VA bank), `Pembayaran Berhasil/Gagal/Kedaluwarsa`,
  `Pembayaran belum diterima. Coba lagi setelah membayar.`; model SDUI
  `SduiPaymentQrData`, `SduiPaymentVaData`, `SduiPaymentLogosData`,
  `SduiPaymentCountdownData`, `SduiPaymentReceiptData`,
  `SduiPaymentStatusData`. **Tidak ditemukan** string Play Billing /
  `BillingClient` milik aplikasi (hit `billing` hanya `productId`
  toko/style-shop dan string library). Jadi pembelian premium kemungkinan
  memakai payment gateway Indonesia (QRIS/VA/e-wallet) lewat SDUI, bukan
  Google Play Billing.
- **Harga tidak ditemukan di statis:** nominal Rp tidak ada di string pool
  (harga paket datang dari server via `premium/layout` / SDUI). Tidak ada
  klaim harga di laporan ini.
- Voucher premium: `api/v1/premium/vouchers`, `SduiVoucherListData`,
  `GIVEAWAY_INVALID_VOUCHER`, `GIVEAWAY_VOUCHER_UNAVAILABLE`.
- Toko lain: Style Shop / toko dekorasi (`api/v1/store/style-shop/home|
  items|items/{productId}|suggest`, checkout via
  `donghub-internal://premium?surface=style_checkout&productId=`); promo
  (`api/v1/promo/`, `promo/all`, `promo/me`).

## 5.11 Login / akun

- **Google Sign-In adalah pintu masuk utama.** Bukti:
  `onboarding_continue_with_google = Continue with Google`,
  `common_signin_button_text_long = Sign in with Google`,
  `SignInHubActivity` + `RevocationBoundService` di manifest, `LoginRequest`
  di string pool.
- **Tidak ada registrasi akun sendiri yang terlihat.** Pencarian
  `register`/`daftar akun`/`buat akun` di string pool hanya menghasilkan
  noise library. Tidak ada string `Daftar`/`Guest`/`Tamu` sebagai alur akun
  (0 kemunculan `Guest`/`Tamu` di strings-all.txt; `Daftar` 8× semuanya
  bermakna "daftar/list", mis. `Daftar Episode`, `Daftar teman`).
  Onboarding: `onboarding_login_title = Join the Adventure`,
  `onboarding_skip = Skip` (bisa dilewati → mode tamu implisit, tapi tanpa
  label "guest" di string).
- Sesi: `UserSessionBlob` (`blob_user_session_v1`), refresh token
  (`RefreshTokenRequest`, splash `Menyambungkan sesi kamu…`,
  `Gagal memperbarui sesi`), `force_logout` via FCM,
  `ACTION_LOGOUT_AND_CLEAR`, API `api/v1/auth/logout`, hapus akun
  (`DeleteAccountRoute`, `api/v1/user/delete-account`).
- Ada `TesterLoginRequest` (login internal tester) dan
  `BanStatusRequest`/`AdminUserActionRequest` (admin/ban) — bukan alur
  pengguna umum.

## 5.12 Evidence ID REA

| Pemeriksaan | Evidence ID |
|---|---|
| `inspect-android-package` (parent) | `ev_cb412062fe1af81bec697f2a7e81061544414d4198dc8a9e99e3bfc36f0bc51b` |
| `inspect-android-class` `AnimeDatabase` | `ev_c4c2bd8bbffcbacb9a198166c15689d7448c954fcb41b1c6276c13c042ccdbcb` |
| `inspect-android-class` `DownloadForegroundService` (parent) | `ev_16bce1821142abb4360f98e9b9cda02b3c948df15c4913db65b667a23f1c7a92` |
