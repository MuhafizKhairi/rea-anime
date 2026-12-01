# 07 — Jaringan & Player: Networking, Streaming, Download, Subtitle, CDN — Donghive 6.0

> Analisis statis (DEX strings, smali, manifest, model, layout).
> Tidak ada traffic jaringan yang diamati.

## 7.1 Networking library

| Library | Bukti | Status |
|---|---|---|
| **Retrofit** | String validasi `Retrofit.Builder` (`"baseUrl == null"`, `"baseUrl must end in /: "`) di `smali_classes2/msd.smali`; anotasi `Lij4`=@GET, `Lfx7`=@POST, `Lqw8`/`Lg18`=@Query, `Lfz4`=@Header; 28 interface Retrofit dengan 208 path `api/v1..v4` | TERKONFIRMASI — HTTP client utama (berbeda dari Wibuku: tanpa Retrofit) |
| **OkHttp** | `smali_classes2/okhttp3/internal/platform/PlatformInitializer.smali`; `assets/PublicSuffixDatabase.list`; interceptor `dv2.smali` (Bearer + `X-Retry-Count` + auto-refresh token) | TERKONFIRMASI |
| **kotlinx.serialization** | Model config `Lg36` (field `c` = String + tanggal kedaluwarsa) di-parse dari JSON hasil dekripsi DataStore | TERKONFIRMASI (JSON parsing) |
| **Kotlin Coroutines** | `kotlinx_coroutines` + interceptor refresh token coroutine (`Ln68`) | TERKONFIRMASI |
| **Firebase** | Messaging, Remote Config, Installations, Crashlytics, Analytics | TERKONFIRMASI |
| **WebSocket (aplikasi)** | `api/v1/nobar/ws/` (Nobar) + `api/v1/realtime/stream` (kemungkinan SSE) | TERKONFIRMASI (Nobar + realtime) |
| **WorkManager** | `androidx.work` + 5 worker sinkronisasi + worker download/notifikasi | TERKONFIRMASI (background) |
| **DNS-over-HTTPS** | String `1.1.1.1/dns-query`, `8.8.8.8/resolve`, model `DohConfig` | TERINDIKASI |
| **Volley / Ktor** | Volley 0; Ktor hanya 6 referensi string (kemungkinan transitif) | TIDAK ADA (sebagai client utama) |

Pola yang disimpulkan: aplikasi memakai **Retrofit + OkHttp** dengan
interceptor auth (Bearer + HMAC request signing via `NativeAES.signRequest`),
token auto-refresh (> 30 menit), dan base URL yang disembunyikan di native
(`getFallbackConfigUrls`) + remote config terenkripsi. Konten dari REST API
JSON — bukan scraping HTML seperti Wibuku.

## 7.2 Video player

| Komponen | Bukti |
|---|---|
| **Media3 ExoPlayer** | `androidx/media3` hadir penuh: 79 file smali mereferensikan `Landroidx/media3` (termasuk `smali/androidx/media3/exoplayer/ExoPlayer.smali`, `.../hls/HlsMediaSource$Factory.smali`, `.../dash/DashMediaSource$Factory.smali`) |
| Wrapper player app | `smali/a78.smali` — field `c:Landroidx/media3/exoplayer/ExoPlayer`; kelas pemakai lain: `be`, `bna`, `br3`, `bz6`, `cf7`, `cg7`, `cq3` (nama obfuscated) |
| Format stream | **HLS + DASH** — `smali/it6.smali` (~8.800+ baris) membangun `HlsMediaSource$Factory` dan `DashMediaSource$Factory` dari satu `DataSource.Factory`; string `#EXT-X-STREAM-INF`, `DashMediaSource`, `HlsPlaylistParser`, `FragmentedMp4Extractor` |
| Layout player | `exo_player_view.xml`, `exo_player_control_view.xml` |
| Kualitas | `availableResolutions`, `selectedResolution`, `resolutionToPlay`, `preferredResolution`, `defaultResolution`, `cellularResolution`, `dataSaverResolution`, `downloadedResolution`, `hasMultipleResolutions`, `autoQualityEnabled`, `Auto Quality`; 4K terkunci premium |
| Kecepatan | `exo_controls_playback_speeds` 0.25x–2x |
| Picture-in-Picture | `MainActivity supportsPictureInPicture`, aksi `PIP_PLAY_PAUSE`, `PIP_SEEK_*`, `PiP tidak tersedia` |
| Mini player | `miniPlayerController`, `MiniPlayerSessionBlob`, `autoPipEnabled`, `autoPipMiniEnabled` |
| Cast ke TV | `CastOptionsProvider`, receiver default `CC1AD845` (Default Media Receiver Google, bukan receiver kustom); `MediaIntentReceiver`, `ReconnectionService` |
| Auto-next | `autoNextEpisodeEnabled` |
| DRM / Widevine | String DRM yang ada berasal dari library Media3 (`DefaultDrmSessionManager`, dsb.); ada string eksplisit `DRM on subtitles is not supported`. **Tidak ada indikasi DRM dipakai untuk konten** |
| Library native video | Tidak ada `.so` video (FFmpeg/dll.) — player murni Media3/ExoPlayer |

Tidak ada pemutar lain (tidak ada VLC, IJK, mpv, atau WebView player sebagai
pemutar utama).

## 7.3 Alur streaming (disimpulkan dari kode)

```
Detail series → pilih episode
  → GET api/v3/detail/episode-single/{episodeId}
      → EpisodeDetailItem (streamServers, downloadServers)
  → pilih server/kualitas (CDN speed test memilih server tercepat)
  → POST api/v1/episode/sign-url (body Lyca + 2 String)
      → signUrl / videoUrl (URL bertanda tangan)
  → ExoPlayer (HLS/DASH) memutar videoUrl
  → (opsional) Cast / PiP / mini player / auto-next
```

### 7.3.1 Resolve link video — `sign-url`

- Detail episode mengembalikan daftar `streamServers`/`downloadServers`
  (`EpisodeDetailItem`, `smali/pr2.smali`).
- `POST api/v1/episode/sign-url` (body `Lyca` + 2 String) dan batch
  `POST api/v1/episode/sign-urls` (body `Loda`). Respons berisi `signUrl`
  dan `videoUrl`.
- **Tidak ada** string `play_url`, `getDirectLink`, `drive.google`, atau
  `.m3u8` literal milik app di DEX — URL video tidak pernah berbentuk
  literal; selalu hasil `sign-url` runtime. Ekstensi `.mp4` dan
  `.vtt`/`.webvtt` ada sebagai konstanta.
- Berbeda dari Wibuku: tidak ada scraping mirror di client
  (`getDirectLink()` yang men-scrape Blogger/WordPress/kfiles/dsb.).
  Donghive meminta URL bertanda tangan ke servernya sendiri.
- Download resolve: `api/v1/downloads/resolve` +
  `api/v1/downloads/batch` untuk antrean download.

### 7.3.2 CDN speed test

- `api/v1/cdn/speed-test-config` / `speed-test-report`, field `cdnMbps`,
  `currentServer`, `defaultServerColor`, `legacyServerAccessEnabled`,
  `serverAccessEnabled` — app mengukur kecepatan CDN lalu memilih server
  tercepat (string UI: `MB per server · sekitar`).
- String `/cdn-cgi/trace` (Cloudflare trace) kemungkinan dipakai untuk
  deteksi IP/colo pada speed-test.

## 7.4 Download

- **Status: TERKONFIRMASI, mekanisme lengkap** (berbeda dari Wibuku yang
  hanya TERINDIKASI).
- Engine: `android.app.DownloadManager` sistem (bukan ExoPlayer offline —
  0 referensi `androidx/media3/exoplayer/offline` di smali).
- `d1c.smali` (1.700+ baris) memetakan error DownloadManager;
  `hge.smali` melakukan enqueue (`DownloadManager$Request(Uri)` →
  `setDestinationInExternalPublicDir(...)` →
  `allowScanningByMediaScanner()` → `setNotificationVisibility(...)` →
  `enqueue()`).
- Nama file `"Episode_" + … + ".mp4"` di subfolder `"Donghub/"` — folder
  publik `Download/Donghub` (UI menyebutnya `Download/Donghive`).
- Pelacakan di Room `download_results` (flag `needsSign` = URL perlu
  di-sign ulang sebelum diputar/diunduh ulang).
- `DownloadForegroundService` (foreground `dataSync`) + notifikasi progres
  + `DownloadAutoDeleteWorker` (hapus otomatis).
- Detail lengkap di `05-Fitur.md` §5.6.

## 7.5 Subtitle

- **Status: TERKONFIRMASI** (berbeda dari Wibuku: TIDAK TERKONFIRMASI).
- Dukungan subtitle terpisah (kemungkinan WebVTT via Media3
  `SubtitleConfiguration`): field `subtitle`, `hasSubtitles`,
  `subtitleStyle`, `subtitleFontSize`, `subtitleTextColor`,
  `subtitlePosition`, `subtitleBackgroundColor`, `subtitleOutlineColor`,
  `subtitleFontScale`, `subtitleCustomStyleEnabled`, dsb.
- String UI: `"Aktifkan gaya subtitle kustom. Jika dinonaktifkan, gaya
  subtitle bawaan dari video akan digunakan."`,
  `"Gaya subtitle kustom aktif. Ukurannya mengikuti tinggi video."`,
  `"Episode ini tidak punya subtitle terpisah. Pengaturan di sini tetap
  tersimpan dan dipakai saat episode bersubtitle."`
- Subtitle di-render oleh Media3 (string `CuesWithTimingSubtitle`,
  `Expected WEBVTT`).

## 7.6 CDN & host konten

| Host | Fungsi |
|---|---|
| `img.malasmikir.com` | CDN gambar (cover/poster) — `https://img.malasmikir.com` |
| `cdn.malasmikir.com` | CDN (kemungkinan gambar/video) |
| `cdn.bucketku.com` | CDN (peran belum pasti) |
| `asurafic.com` | Situs terkait (privacy/TOS) — kemungkinan situs asal/afiliasi konten |
| `aomedia.org` | Hanya konstanta ID3 (`https://aomedia.org/emsg/ID3`) — peran belum pasti |
| `sentry.donghubdev.com` | Sentry self-hosted |
| `donghub-1ad1f.firebasestorage.app` | Firebase Storage bucket |
| *(host API & host video)* | **Disembunyikan** — hanya didapat runtime lewat `sign-url` / config native |

Tidak ada CDN video milik sendiri yang terlihat sebagai literal — video
berasal dari server hasil `sign-url`, bukan dari mirror pihak ketiga yang
di-resolve di client seperti Wibuku.

## 7.7 Evidence ID REA

| Pemeriksaan | Evidence ID |
|---|---|
| `inspect-android-class` `NativeAES` (parent) | `ev_a973e17b96ac24f6e8ed8ed8af12e2578a563c04bbd21aa002a111d42127e602` |
| `inspect-android-class` `s11` (parent) | `ev_34425dc76f72672f11dcf2907a42c46cc97eb3adc6c87c7ad3bedc9a85308bf1` |
| `inspect-android-class` `DownloadForegroundService` (parent) | `ev_16bce1821142abb4360f98e9b9cda02b3c948df15c4913db65b667a23f1c7a92` |
| `inspect-android-class` `DownloadForegroundService` (view) | `ev_25a0cb5a1c652c95ba3505f0eb25dea5fb825d885f249f5b1a28e52e2176f4da` |

## 7.8 Yang belum terjawab

- Base URL API & host video/CDN streaming (perlu runtime).
- Bentuk body `sign-url` (`Lyca`/`Loda`) dan responsnya belum dibedah.
- Peran pasti `aomedia.org` / `asurafic.com` / `cdn.bucketku.com`.
- Anotasi Retrofit `Lrr0` belum teridentifikasi pasti (dugaan
  `@Streaming`/`@FormUrlEncoded`).
- Versi OkHttp/Retrofit (rename R8 total).
