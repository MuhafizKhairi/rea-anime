# Donghive — Analisis REA

Analisis reverse engineering statis aplikasi anime **Donghive 6.0** memakai
[REA](https://github.com/morluto/rea) (rea-agents 7.0.0 + JADX 0.8.0) dan
deep research native memakai Ghidra 12.2 (1 Des 2026). APK tidak pernah
diinstal atau dijalankan — semua temuan berasal dari analisis statis
(manifest, DEX, resource, smali, native `.so`).

## Identitas aplikasi

| Item | Nilai |
|---|---|
| Aplikasi | Donghive |
| Package | `com.anichin.donghub` |
| Versi | 6.0 (versionCode 85) |
| Rilis | 14 November 2026 |
| Sumber | APKPure (XAPK split APK) |
| Min / target SDK | 32 / 36 (compile 37) |
| SHA-256 APK base | `114992cd64008d4358b1e9a2f43a5f771a93145993f71efb3c78c6b9494c1d36` |
| SHA-256 XAPK | `08942eb4ce70684655d443968ef74a5114b26093850c75e54b2268c3b08aa8fc` |
| Tanggal analisis | 1 Desember 2026 |

## Ringkasan temuan

- **Native Kotlin + Jetpack Compose (Material 3) + Navigation3** (bukan
  Flutter). 17.722 kelas, 2 DEX. R8 full-mode: 93% kelas diobfuscate, hanya
  24 kelas app tidak diobfuscate.
- **API-first: 208 path endpoint** (`api/v1`–`api/v4`) di 28 interface
  Retrofit + OkHttp — base URL tidak hardcode; URL fallback config
  berhasil di-decode dari native: `https://fallingku.com/fallback/`
  (deep research Ghidra 1 Des 2026).
- Video di-resolve lewat server (`POST api/v1/episode/sign-url` → `videoUrl`
  bertanda tangan) dan diputar **Media3 ExoPlayer** (HLS + DASH, subtitle
  WebVTT kustom, PiP + mini player + Cast). Download terkonfirmasi lengkap
  via DownloadManager sistem.
- Bukan sekadar aplikasi nonton anime: ada sistem **quest, gacha, peti
  mingguan, achievement + badge, level/EXP/booster, koin, leaderboard, clan,
  giveaway**, chat global + DM, Nobar, Asisten AI, dan Style Shop.
- Keamanan jauh lebih kuat dari Wibuku: **PairIP license check + Play
  Integrity + gate lingkungan native + enkripsi AES-256-CBC/GCM native**;
  cleartext diblokir; pinning belum terbukti aktif. Kode environment
  0–4 terpetakan (debugger / Frida-Xposed / package / signature) dan
  keenam secret native berhasil di-recover (nilai tidak ditulis di
  laporan).
- Monetisasi: AdMob + Premium berbasis hari via **gateway lokal
  (QRIS/DANA/OVO/GoPay/VA) — bukan Play Billing**.
- **API key ketemu 1 yang aktif** (Firebase, proyek `donghub-1ad1f`) —
  nilainya diredact dari repo public ini (nilai asli tersimpan di arsip
  Drive `rea-anime-asli/donghive/`); detailnya di
  [02-API.md](02-API.md) §2.6 dan [09-Ringkasan.md](09-Ringkasan.md) §9.6.

## Isi laporan

| File | Topik |
|---|---|
| [01-Sistem.md](01-Sistem.md) | Identitas, hash, versi, teknologi, arsitektur, struktur package/DEX, native libs, build, remote config |
| [02-API.md](02-API.md) | Domain, base URL, endpoint (208 path), request/response, auth, API key (nilai mentah) |
| [03-Keamanan.md](03-Keamanan.md) | Obfuscation, pinning, enkripsi, permission berisiko, exported component, deteksi root/debug, PairIP + Play Integrity |
| [04-UI.md](04-UI.md) | Activities, navigasi Navigation3, route, layout, tema, alur layar |
| [05-Fitur.md](05-Fitur.md) | Home, search, detail, episode, player, download, bookmark, history, notifikasi, chat, Nobar, premium |
| [06-Game-dan-Gacha.md](06-Game-dan-Gacha.md) | Quest, gacha, peti mingguan, achievement, level/EXP/booster, koin, leaderboard, clan, giveaway |
| [07-Jaringan-dan-Player.md](07-Jaringan-dan-Player.md) | Networking library, video player, streaming/download, subtitle, CDN |
| [08-Data-dan-Penyimpanan.md](08-Data-dan-Penyimpanan.md) | Database Room v17 (11 tabel), SharedPreferences/DataStore, cache, akun/login, sinkronisasi |
| [09-Ringkasan.md](09-Ringkasan.md) | Index, kesimpulan, perbandingan dengan Wibuku, keterbatasan, API key |

## Catatan

- Laporan berisi ringkasan, tabel, dan kutipan pendek, **termasuk nilai API
  key yang ditemukan, sesuai permintaan user**. **Tidak berisi file APK/XAPK
  dan tidak berisi kode hasil decompile utuh.**
- Temuan negatif dicatat jujur: base URL API definitif dan host video
  belum berhasil dipetakan (base URL diambil dari JSON config — URL
  fallback-nya ketemu, isinya belum di-fetch), 27 interface Retrofit
  belum dibedah satu per satu, dan nilai kunci native (AES/HMAC/Integrity)
  berhasil di-recover lewat Ghidra tapi tidak ditulis di laporan ini.
- Analisis ini dilakukan untuk keperluan tugas akhir / pembelajaran
  (reverse engineering aplikasi anime, seperti analisis Wibuku sebelumnya di
  repo ini).
