# 05 — Fitur: Home, Search, Detail, Player, Download, Sosial — Wibuku 1.4.9

> Analisis statis (model Kotlin + fragment + layout + strings).
> Status tiap fitur: TERKONFIRMASI (bukti kuat) / TERINDIKASI (bukti tidak langsung) /
> TIDAK TERKONFIRMASI (tidak ada bukti di APK).

## 5.1 Ringkasan status fitur

| Fitur | Status | Bukti |
|---|---|---|
| Home / beranda + carousel | TERKONFIRMASI | `HomeFragment`, `HomeModel`, `home_carousel_pages`, `home_banner_url` |
| Browse / katalog | TERKONFIRMASI | `BrowseFragment`, `BrowsePoster`, `BrowseSort` |
| Search / pencarian | TERKONFIRMASI | `HomeSearch`, `floating_home_search`, `FriendSearchFragment` |
| Genre | TERKONFIRMASI | `GenreFragment`, model `Genre` |
| Popular | TERKONFIRMASI | `PopularFragment`, remote config `enable_popular` |
| Jadwal (schedule) | TERKONFIRMASI | `ScheduleFragment`, `ScheduleData/Header` |
| Detail anime | TERKONFIRMASI | `DetailFragment`, `AnimeDetail` (20 field) |
| Daftar episode | TERKONFIRMASI | `Episode`, `EpisodeDetail`, `EpisodeMeta` |
| Streaming video | TERKONFIRMASI | ExoPlayer + `StreamSource` + `getDirectLink()` |
| Kualitas & kecepatan stream | TERKONFIRMASI | `bottom_sheet_stream_quality`, `bottom_sheet_stream_speed`, `StreamQuality` |
| Multi-mirror / multi-server | TERKONFIRMASI | `BatchMirror`, `preferred_sources`, `max_stream_retries` |
| Download / batch download | TERINDIKASI | String "Download", "Download Batch Anime", "Download Batch (Sekaligus)"; mekanisme tidak ditemukan |
| Subtitle | TIDAK TERKONFIRMASI | Tidak ada model/field/layout subtitle |
| Bookmark / subscribe | TERKONFIRMASI | `SubscribeData`, `SubscribedFragment`, `subscribed` di `AnimeDetail` |
| History / riwayat | TERKONFIRMASI | `HistoryFragment`, `History`, `SyncHistoryResponse` |
| Library / koleksi | TERKONFIRMASI | `LibraryFragment` |
| Komentar episode/anime | TERKONFIRMASI | `AnimeComment`, `EpisodeComments`, `enable_comments`, `comment_cooldown_sec` |
| Reaksi | TERKONFIRMASI | `Reaction`, `enable_reactions` |
| Notifikasi | TERKONFIRMASI | FCM + `NotificationFragment`, 13+ tipe payload |
| Chat (global/clan/teman/DM) | TERKONFIRMASI | 17 model chat + 6 fragment chat |
| Teman (friend) | TERKONFIRMASI | `Friend*`, batas `friend_limit_regular/premium` |
| Clan | TERKONFIRMASI | 61 model + 12 fragment (detail di `06-Game-dan-Gacha.md`) |
| Gacha | TERKONFIRMASI | `GachaFragment`, `ClanGachaFragment`, `enable_gacha` |
| Mini game (WibuFish, WibuZoo) | TERKONFIRMASI | Fragment + deep link + remote config |
| Premium | TERKONFIRMASI | `PremiumNewFragment`, Play Billing, mulai Rp 12.000 |
| Berita / news | TERKONFIRMASI | 8 model news + notif `news` |
| Musik | TERINDIKASI | Model `Music`, `PanelMusic` — tanpa fragment bernama jelas |
| Giveaway | TERKONFIRMASI | `Giveaway`, `ClaimGiveawayResponse`, batas harian di config |
| Cast ke TV | TERKONFIRMASI | `CastOptionsProvider`, `cast_receiver_app_id` |
| Picture-in-Picture | TERKONFIRMASI | `supportsPictureInPicture`, aksi `PIP_PLAY_PAUSE` |
| Login 1 device | TERKONFIRMASI | String peringatan login device lain |
| Donasi / top giver | TERKONFIRMASI | `TopGiver`, `TopDonorTimeline`, dialog donasi |

## 5.2 Home

- `HomeFragment` + `HomeModel`: carousel (`home_carousel_pages` dari remote
  config), banner (`home_banner_url/link`), daftar poster, blok Top Giver.
- `random_refresh` + `random_refresh_percent` — home bisa diacak sebagian.
- Iklan native home + house ad banner (`home_ad1`, `home_ad2`).

## 5.3 Search

- Model `HomeSearch` + layout `floating_home_search` — pencarian dari home.
- `FriendSearchFragment` — cari teman berdasarkan ID pengguna
  ("Masukkan ID teman untuk mencari").
- Sortir browse: `BrowseSort`, `SubscribedSort`.

## 5.4 Detail anime

`AnimeDetail` (20 field): judul (utama + alternatif `title2`), tipe, status,
skor, studio, tanggal rilis, durasi, sinopsis, genre, daftar episode, anime
terkait, jadwal, jumlah views, jumlah subscriber, status subscribe, riwayat.
- MotionLayout: poster mengecil + judul menempel saat scroll.
- Batch: `Batch` / `BatchMirror` — satu anime bisa punya paket batch + mirror.
- Tombol: subscribe, share, lapor episode (`dialog_report_episode`), komentar.

## 5.5 Episode & player

- Episode: `Episode`, `EpisodeDetail`, `EpisodeMeta`, komentar per episode.
- Player: **Media3 ExoPlayer** (`exo_player_view.xml`, `PlayerView`,
  `PlayerControlView`), bottom sheet kualitas & kecepatan, PiP, Cast.
- Stream source: `StreamSource{id, link, type, quality}`; `LoadedStreamSource`
  adalah hasil resolve; `max_stream_retries` + `preferred_sources` di config.
- Resolve link: `getDirectLink()` mengambil halaman mirror dan mengekstrak URL
  video langsung (detail di `07-Jaringan-dan-Player.md`).
- Energi: menonton episode memakai energi (`energy_per_episode`, `max_energy`,
  `energy_recharge_amount`) — lihat `06-Game-dan-Gacha.md`.
- Notifikasi episode baru: `notif.newanime`, `notif.subscribe`.

## 5.6 Download

- **Status: TERINDIKASI, mekanisme tidak terkonfirmasi.**
- Bukti UI: string `Download`, `Download Batch Anime`, `Download Batch (Sekaligus)`.
- Bukti model: `Batch` + `BatchMirror` (paket batch untuk diunduh).
- Tidak ditemukan: kelas `DownloadManager`, WorkManager download worker, atau
  path penyimpanan download di kode bernama jelas; permission
  `WRITE_EXTERNAL_STORAGE` mendukung adanya unduhan file.
- Kemungkinan: unduhan dilakukan lewat link mirror yang dibuka di browser /
  download manager sistem — perlu runtime untuk memastikan.

## 5.7 Bookmark, history, library

- **Subscribe (bookmark):** `SubscribeData`, `SubscribedFragment`,
  `subscribed: boolean` di detail; sorting `SubscribedSort`.
- **History:** `HistoryFragment`, model `History` + `PanelHistory` +
  `ProfileHistory`; sinkronisasi server via `SyncHistory` /
  `SyncHistoryResponse` (riwayat tersimpan di akun, bukan hanya lokal —
  konsisten dengan Room yang hanya punya 4 tabel chat/notifikasi).
- **Library:** `LibraryFragment` — koleksi pengguna (termasuk wallpaper hasil
  summon gacha: "Koleksimu masih kosong. Nanti setiap wallpaper yang berhasil
  kamu summon akan masuk ke sini…").

## 5.8 Komentar, reaksi, notifikasi

- Komentar anime & episode, dengan media (`CommentMedia`), cooldown
  (`comment_cooldown_sec`), dan moderasi (report, `BanInfo`).
- Reaksi (`Reaction`, `enable_reactions`).
- Notifikasi: FCM (`MessagingService`), receiver balasan DM (`DmReplyReceiver`),
  dan `NotificationFragment`. Tipe payload: anime baru, subscribe, DM, friend
  request/accepted/removed, friend watching, reply, news, clan invite/request,
  giveaway reply, premium gift, komentar dihapus.

## 5.9 Chat & teman

- 3 jalur chat: **global**, **clan**, **teman (DM)** + ruang chat per teman.
- Fitur chat: pin (`ClanPinEvent`, `ClanChatPinPacket`), hapus pesan
  (`ChatDeleteResult`), media, aksi bottom sheet, `chat_global_warning`.
- Teman: kirim/terima permintaan, cari via ID, batas jumlah teman berbeda
  untuk akun reguler vs premium (`friend_limit_regular/premium`).
- Keamanan chat: peringatan anti-penipuan di strings.

## 5.10 Premium & pembayaran

- `PremiumNewFragment`; harga **mulai Rp 12.000**; **sekali bayar, bukan
  langganan** ("1x pembayaran, bukan perpanjangan otomatis. No refund.");
  bisa dibeli ulang untuk menambah durasi.
- Pembayaran: Google Play Billing (`BILLING`, `ProxyBillingActivity`) +
  **Saweria** (WebView JS injection: script autofill 9.929 karakter + script
  capture QR 1.490 karakter) + auto-klik tombol DANA/GoPay di WebView
  (`dw`/`r84`, cek tiap 250 ms, maks 40×). Midtrans hanya host
  (`app.midtrans.com`, 2× di DEX) tanpa client key — bukan jalur bayar utama.
  Script Saweria mengisi form donasi (amount/from/email/message), merangkai
  pesan donatur acak berbahasa Indonesia, mengklik tombol metode
  (QRIS/GoPay/DANA/OVO/LinkAja), lalu menandai selesai lewat
  `document.title = 'PAYMENT_DONE'`. Komentar di script merujuk backend
  panel Go (`premium/payment/payment.go`).
- Manfaat premium (dari config/model): batas teman lebih besar, batas harian
  charisma lebih besar, `enable_premium_sell`, kemungkinan tanpa iklan
  (tidak terkonfirmasi eksplisit).
- Gift premium ke teman: `GiftPremiumResponse`, `PremiumGiftMessageData`.

## 5.11 Berita, musik, giveaway, lain-lain

- **Berita:** 8 model news + notifikasi `news`.
- **Musik:** model `Music`/`PanelMusic` ada; tanpa fragment bernama jelas —
  kemungkinan panel musik di dalam layar tertentu.
- **Giveaway:** buat & klaim giveaway anime, batas klaim harian
  (`giveaway_claim_daily_limit`), pengali biaya (`giveaway_cost_multiplier`).
- **Leaderboard:** `LeaderboardFragment`, Top 10, `TopGiver`/`TopDonor*`.
- **Timeline:** `TimelineFragment` (aktivitas komunitas).
- **Browser internal:** `BrowserActivity` untuk membuka link luar (mis. Discord
  `discord_url`, support `support_url`).

## 5.12 Evidence ID REA

| Pemeriksaan | Evidence ID |
|---|---|
| `inspect-android-package` (parent) | `ev_2e2f96f83f3c6787ae1e3a7b0580de0117b6a33fc71a64ee5986669901a951d0` |
| `inspect-android-class` `AnimeDetail` (parent) | `ev_8a3acfd5735355a8e96db26b4a7466ecc2154b765cb30eaae22784ab8b1a1fb8` |
| `inspect-android-class` `StreamSource` (parent) | `ev_8f1cc41e1a7b2ddc00b3795c566ff2849b582735eded527e265b19e827a65b31` |
| `inspect-android-class` `MyAppConfig` (parent) | `ev_22d3905579dd11051cef8823ca1ab3825fb419508a91f9cb31b9c8b8ef658961` |
