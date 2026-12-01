# Wibuku — Analisis REA

Analisis reverse engineering statis aplikasi anime **Wibuku 1.4.9** memakai
[REA](https://github.com/morluto/rea) (rea-agents 7.0.0 + JADX 0.8.0).
APK tidak pernah diinstal atau dijalankan — semua temuan berasal dari analisis
statis (manifest, DEX, resource, smali).

## Identitas aplikasi

| Item | Nilai |
|---|---|
| Aplikasi | Wibuku |
| Package | `wibuku.app.wibuku` |
| Versi | 1.4.9 (versionCode 87) |
| Rilis | 10 November 2026 |
| Sumber | APKPure (XAPK split APK) |
| Min / target SDK | 32 / 37 |
| SHA-256 APK base | `42410906cef8c8b01518039984ff38673a160b5a11d71fb8214313cdffd7782e` |
| SHA-256 XAPK | `6e9d68470ccf0438013165e0925229e0cdc389be86ca45bf8556c4d604830d75` |
| Tanggal analisis | 1 Desember 2026 |

## Ringkasan temuan

- **Native Kotlin + Jetpack Compose** (bukan Flutter). 11.532 kelas, 3 DEX.
- Bukan sekadar aplikasi nonton anime: ada sistem **Clan, Gacha, Charisma,
  Energi, WibuGem, WibuFish, WibuZoo**, chat 3 jalur, dan leaderboard.
- **API panel via Retrofit: base URL `https://panel.wibuku.app/`, 114 endpoint
  (`y04`)** — terbongkar di Deep Research 1 Des 2026 (laporan awal sempat
  mencatat 0 endpoint karena string-nya diobfuscate).
- Konten panel diambil via REST Retrofit; HTML-parse (Jsoup) hanya untuk
  resolve link mirror video.
- Video di-resolve di client (`StreamSource.getDirectLink()` men-decode link
  lalu men-scrape halaman mirror) dan diputar dengan **Media3 ExoPlayer**
  (PiP + Cast).
- Keamanan biasa saja: tidak ditemukan certificate pinning / deteksi root /
  enkripsi kustom (statis); `usesCleartextTraffic=true`, `allowBackup=true`.
  Ada string obfuscator `tu3.b` (Vigenère + SHA-256) — 35 string berhasil
  di-decode via JVM.
- Monetisasi: AdMob + house ads + Premium sekali bayar (mulai Rp 12.000)
  via Play Billing + **Saweria** (WebView JS injection) + DANA/GoPay.
- Native `.so` terbukti trivial via **Ghidra 12.2** (keduanya library
  AndroidX, tanpa secret).

> **Deep Research 1 Des 2026** — Ghidra untuk kedua `.so` + deep DEX
> (string obfuscator `tu3.b`, interface Retrofit `y04`, default `MyAppConfig`).
> Hasilnya sudah diintegrasikan ke `02-API.md`, `03-Keamanan.md`, dan
> `09-Ringkasan.md`. Nilai secret di repo ini diganti `[REDACTED]`; versi
> lengkap hanya ada di salinan asli (Drive).

## Isi laporan

| File | Topik |
|---|---|
| [01-Sistem.md](01-Sistem.md) | Identitas, hash, versi, teknologi, arsitektur, struktur package/DEX, native libs, build, remote config |
| [02-API.md](02-API.md) | Domain, base URL, endpoint, request/response, auth, parameter |
| [03-Keamanan.md](03-Keamanan.md) | Obfuscation, pinning, enkripsi, permission berisiko, exported component, deteksi root/debug |
| [04-UI.md](04-UI.md) | Activities/fragments, navigasi, layout, tema, alur layar |
| [05-Fitur.md](05-Fitur.md) | Home, search, detail, episode, player, download, bookmark, history, notifikasi, chat, premium |
| [06-Game-dan-Gacha.md](06-Game-dan-Gacha.md) | Clan, gacha, charisma, energi, WibuGem, WibuFish, WibuZoo |
| [07-Jaringan-dan-Player.md](07-Jaringan-dan-Player.md) | Networking library, video player, streaming/download, subtitle, CDN |
| [08-Data-dan-Penyimpanan.md](08-Data-dan-Penyimpanan.md) | Database, SharedPreferences/DataStore, cache, akun/login |
| [09-Ringkasan.md](09-Ringkasan.md) | Index, kesimpulan, keterbatasan & hal yang belum terjawab |

## Catatan

- Laporan berisi ringkasan, tabel, dan kutipan pendek. **Tidak berisi file
  APK/XAPK, tidak berisi kode hasil decompile utuh, dan tidak berisi kunci API.**
- Temuan negatif dicatat jujur: 0 endpoint API berhasil dipetakan (path tidak
  literal di DEX), mekanisme download & dukungan subtitle belum terkonfirmasi,
  dan project graph REA gagal dibuat (input contract).
- Analisis ini dilakukan untuk keperluan tugas akhir / pembelajaran
  (reverse engineering aplikasi milik teman, atas izin pemiliknya).
