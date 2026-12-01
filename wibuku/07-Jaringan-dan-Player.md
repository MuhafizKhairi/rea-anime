# 07 — Jaringan & Player: Networking, Streaming, Download, Subtitle, CDN — Wibuku 1.4.9

> Analisis statis (DEX strings, smali, manifest, model Kotlin, layout).
> Tidak ada traffic jaringan yang diamati.

## 7.1 Networking library

| Library | Bukti | Status |
|---|---|---|
| **OkHttp** | Paket `okhttp3` di smali; `PlatformInitializer` di startup; `assets/PublicSuffixDatabase.list` | TERKONFIRMASI — HTTP client utama |
| **Retrofit** | Interface `y04` (114 method: 86 POST, 25 GET, 3 DELETE); anotasi ter-obfuscate R8 (`i04`/`b92`/`f11`); base URL `https://panel.wibuku.app/` | TERKONFIRMASI (deep research 1 Des 2026) |
| **Jsoup** | Wrapper `eu3` (bangun `JsoupHtmlResponse`) + `pl2` (1.413 baris, `isSuccess()`/`getDoc()` + parsing DOM); dipakai `StreamSource.getDirectLink()` | TERKONFIRMASI (deep research) |
| **Gson** | String troubleshooting Gson di DEX | TERKONFIRMASI (JSON parsing) |
| **Kotlin Coroutines** | `kotlinx_coroutines` + suspend function (`getDirectLink`) | TERKONFIRMASI |
| **Firebase** | Messaging, Remote Config, App Check, Installations, Crashlytics, Analytics | TERKONFIRMASI |
| **WebSocket (aplikasi)** | Tidak ada string `wss://`/Socket.IO/Pusher milik aplikasi | TIDAK TERKONFIRMASI — transport chat dipilih via `chat_transport` |
| **WorkManager** | `androidx.work` + `SystemJobService`/`SystemAlarmService` | TERKONFIRMASI (background) |

Pola yang disimpulkan (update deep research): aplikasi memakai **Retrofit +
OkHttp** ke panel `https://panel.wibuku.app/` (interface `y04`, 114 endpoint),
dengan interceptor `uy` (header `per`/`user`/`session`/`device`, override
base URL runtime via pref `p74.m0`). HTML-parse (Jsoup) hanya dipakai untuk
resolve link mirror video; JSON via Gson. String penting disembunyikan lewat
obfuscator `tu3.b` + `cd2.i` (35 string, di-decode via JVM). Detail di
`02-API.md` §2.2–§2.4.

## 7.2 Video player

| Komponen | Bukti |
|---|---|
| **Media3 ExoPlayer** | `androidx.media3.exoplayer.ExoPlayer`, `PlayerView`, `PlayerControlView`, `DefaultTimeBar`, `AspectRatioFrameLayout` |
| Layout player | `exo_player_view.xml`, `exo_player_control_view.xml`, `fragment_stream.xml`, `comment_video_player_layout.xml`, `clan_hall_player_view.xml`, `clan_hall_player_control_view.xml` |
| Kualitas | `bottom_sheet_stream_quality.xml`, `StreamQuality`, `StreamSource.quality` |
| Kecepatan | `bottom_sheet_stream_speed.xml` |
| Picture-in-Picture | `MainActivity supportsPictureInPicture`, aksi `wibuku.app.wibuku.PIP_PLAY_PAUSE` |
| Cast ke TV | `CastOptionsProvider`, `DefaultCastOptionsProvider` (media3 cast), `cast_receiver_app_id` |
| MotionLayout player | `PlayerScreenMotionLayout`, `fragment_stream_scene.xml` |
| DRM / Widevine | String DRM Microsoft PlayReady di DEX milik ExoPlayer (`http://schemas.microsoft.com/DRM/2007/03/protocols/AcquireLicense`) — **keberadaan string library bukan bukti DRM dipakai** |
| Library native video | Tidak ada `.so` video (FFmpeg/dll.) — player murni Media3/ExoPlayer |

Tidak ada pemutar lain (tidak ada VLC, IJK, atau WebView player sebagai pemutar utama).

## 7.3 Alur streaming (disimpulkan dari kode)

```
Detail anime → pilih episode
  → EpisodeDetail (daftar StreamSource: id, link, type, quality)
  → pilih mirror/kualitas (preferred_sources, max_stream_retries)
  → StreamSource.getDirectLink() [suspend]
      → request halaman mirror (OkHttp)
      → parse HTML, ekstrak URL video langsung
      → kembalikan JSON {"play_url": "<url>"}
  → ExoPlayer memutar URL langsung
  → (opsional) Cast / PiP
```

### 7.3.1 `getDirectLink()` — resolver mirror (update deep research)

- Method suspend di `StreamSource`, ±1.100 baris smali (decompile JADX gagal
  rapi — `fell_back: true`, "Code decompiled incorrectly" — jadi dibaca sebagai
  smali).
- **Langkah 0 (baru):** link di-decode dulu — `cd2.j(pu4.u, link)` dalam loop
  retry, lalu `cd2.i` (Base64). Kunci decode `[REDACTED]` (lihat `02-API.md`
  §2.5). Kalau gagal → `printStackTrace`, lanjut.
- String konstanta yang ditangani (31 string unik): pola-pola berikut —
  `<source src="`, `video src="`, `sources: [{'file':'…`, `esu({'file':'…`,
  `data-file-hash="`, input hidden `name="token"`, `og:url`, path `/download`,
  `/file.html`, `/file/`, `/view`, `/u/`, query `?download`, `?id=`,
  `"url":"`, dan host `blogger`, `wp.` (WordPress), `kfiles`, `neomc`,
  `pdrain`, `shareweb`.
- Artinya resolver ini **scrape halaman mirror** (blog/file host) dan
  mengekstrak file video langsung — bukan memanggil API video resmi.
- Hasil dibungkus JSON `{"play_url":"…"}` (string `{"play_url":"` persis di kode).

### 7.3.2 Mirror & retry

- `BatchMirror` — satu episode/batch bisa punya beberapa mirror.
- `preferred_sources` (remote config) — urutan sumber pilihan.
- `max_stream_retries` — batas percobaan ulang saat resolve gagal.

## 7.4 Download

- **Status: TERINDIKASI, mekanisme tidak terkonfirmasi.**
- Bukti: string `Download`, `Download Batch Anime`, `Download Batch (Sekaligus)`;
  model `Batch`/`BatchMirror`; permission `WRITE_EXTERNAL_STORAGE`;
  `FileProvider` (`share_paths.xml`) untuk berbagi file.
- Tidak ditemukan: `DownloadManager`, worker unduhan, atau direktori unduhan
  di kode bernama jelas.
- Kemungkinan: unduhan berupa file video dari mirror yang dibuka lewat
  browser/sistem — perlu runtime untuk memastikan apakah ada unduhan internal.

## 7.5 Subtitle

- **Status: TIDAK TERKONFIRMASI.**
- Tidak ada model, field, layout, atau string subtitle yang ditemukan
  (pencarian `subtitle` di strings/DEX/model: nihil sebagai fitur aplikasi;
  yang ada hanya referensi TTML di library ExoPlayer).
- Kemungkinan subtitle sudah menempel di video (hardsub) atau ditangani
  ExoPlayer dari stream — tidak bisa dipastikan statis.

## 7.6 CDN & host konten

| Host | Fungsi |
|---|---|
| `image.wibuku.app` | CDN gambar (poster, `…/clan-banner/`) |
| `fish.wibuku.app` | Web game WibuFish |
| `app.wibuku.id` / `wibuku.com` / `wibuku.id` | Shortlink & web utama (`/go/<id>`) |
| `wibuku-c87cc.appspot.com` | Firebase Storage bucket |
| `panel.wibuku.app` | **Base URL API Retrofit** (panel backend) |
| `fish.wibuku.app` / `zoo.wibuku.app` / `premium.wibuku.app` | Web game WibuFish / WibuZoo / checkout premium web |
| `saweria.co` | Donasi/pembayaran (WebView JS injection) |
| `linkbox.to` / `pixeldrain.com` | File host mirror (`/api/file/detail?itemId=`, `/api/file/`) |
| `onenrico.github.io` | Halaman darurat (`/emergency.pp`, tujuan belum dipetakan) |
| Mirror video (di-resolve runtime) | Blogger, WordPress, kfiles, neomc, pdrain, shareweb, dll. — host video pihak ketiga |

Tidak ada CDN video milik sendiri yang terlihat — video berasal dari mirror
pihak ketiga yang di-resolve di client.

## 7.7 Evidence ID REA

| Pemeriksaan | Evidence ID |
|---|---|
| `inspect-android-class` `StreamSource` (parent) | `ev_8f1cc41e1a7b2ddc00b3795c566ff2849b582735eded527e265b19e827a65b31` |
| `inspect-android-method` `StreamSource.getDirectLink` (parent) | `ev_e1f26c236c71ea50f54d4bfc6431e5fe6652463686aceb1b83221bfa50deaba8` |
| `inspect-android-class` `MyAppConfig` (parent) | `ev_22d3905579dd11051cef8823ca1ab3825fb419508a91f9cb31b9c8b8ef658961` |
| `search-android-classes` (retrofit2/media3/okhttp3/glide) | retrofit2: **TERKONFIRMASI** (interface `y04`, deep research); media3: ExoPlayer terkonfirmasi; okhttp3: terkonfirmasi; glide: terkonfirmasi |
| Deep research — `inspect-android-method` `tu3.b`, `cd2.i`, `dm0.u0`, `lu2.e` | file kerja `deep-research/evidence-*.json` |

## 7.8 Yang belum terjawab

- Daftar lengkap mirror yang didukung (yang terlihat di `getDirectLink`:
  neomc/shareweb/wp./pdrain/kfiles/blogger + file host linkbox/pixeldrain;
  bisa ada di kelas obfuscate lain).
- Format stream (HLS/DASH/MP4 langsung) — tidak terlihat statis.
- Apakah subtitle didukung saat runtime.
- Mekanisme download yang sebenarnya.
- Tidak ada endpoint `anime/search` di interface Retrofit `y04` — pencarian
  kemungkinan memakai `anime/browse` atau filter client-side.
