# 09 — Ringkasan: Index Laporan & Kesimpulan — Wibuku 1.4.9

> Analisis REA statis (tidak install, tidak jalankan APK). Bahasa Indonesia.
> Laporan lengkap dipecah per topik — file ini adalah index + kesimpulan.

## 9.1 Identitas aplikasi

| Item | Nilai |
|---|---|
| Aplikasi | Wibuku (`wibuku.app.wibuku`) |
| Versi | 1.4.9 (versionCode 87), rilis 10 Nov 2026 |
| Sumber | APKPure (XAPK split: base + arm64-v8a + en + mdpi) |
| SHA-256 XAPK | `6e9d68470ccf0438013165e0925229e0cdc389be86ca45bf8556c4d604830d75` |
| SHA-256 APK base | `42410906cef8c8b01518039984ff38673a160b5a11d71fb8214313cdffd7782e` |
| Min / target SDK | 32 / 37 |
| Metode | REA 7.0.0 + JADX 0.8.0 (static only), apktool 3.0.3, strings DEX; **Deep Research 1 Des 2026:** Ghidra 12.2 + JVM harness (dex2jar/enjarify) untuk string obfuscator |
| Tanggal analisis | 1 Desember 2026 |

## 9.2 Index laporan

| File | Topik |
|---|---|
| [01-Sistem.md](01-Sistem.md) | Identitas, hash, versi, teknologi, arsitektur, struktur package/DEX, native libs, build, remote config |
| [02-API.md](02-API.md) | Domain, base URL, endpoint, request/response, auth, parameter |
| [03-Keamanan.md](03-Keamanan.md) | Obfuscation, pinning, enkripsi, permission berisiko, exported component, deteksi root/debug |
| [04-UI.md](04-UI.md) | Activities/fragments, navigasi, layout, tema, alur layar |
| [05-Fitur.md](05-Fitur.md) | Home, search, detail, episode, player, download, bookmark, history, notifikasi, chat, premium |
| [06-Game-dan-Gacha.md](06-Game-dan-Gacha.md) | Clan, gacha, charisma, energi, WibuGem, WibuFish, WibuZoo — ADA, dibongkar lengkap |
| [07-Jaringan-dan-Player.md](07-Jaringan-dan-Player.md) | Networking library, video player, streaming/download, subtitle, CDN |
| [08-Data-dan-Penyimpanan.md](08-Data-dan-Penyimpanan.md) | Database, SharedPreferences/DataStore, cache, akun/login |
| [09-Ringkasan.md](09-Ringkasan.md) | File ini — index + kesimpulan + keterbatasan |

## 9.3 Kesimpulan utama

1. **Aplikasi native Kotlin + Jetpack Compose (Material 3), bukan Flutter.**
   11.532 kelas, 3 DEX, 1.818 resource. Single-Activity + Navigation + ±44 fragment.
2. **Wibuku bukan sekadar aplikasi nonton anime.** Sekitar sepertiga model
   aplikasi adalah sistem sosial/game: Clan (61 model), Gacha, Charisma,
   Energi, WibuGem, WibuFish, WibuZoo, leaderboard, giveaway, chat 3 jalur.
3. **API panel via Retrofit — TERBONGKAR (deep research).** Base URL
   `https://panel.wibuku.app/`, interface Retrofit `y04` dengan **114
   endpoint** (86 POST, 25 GET, 3 DELETE) — clan mendominasi (36), lalu user
   (16) dan friend (16). String penting disembunyikan lewat obfuscator
   `tu3.b` (Vigenère 5 ronde + SHA-256) + Base64 `cd2.i`; 35 string berhasil
   di-decode dengan menjalankan kode DEX asli di JVM. HTML-parse (Jsoup)
   hanya dipakai untuk resolve link mirror video, bukan untuk konten panel.
4. **Video di-resolve di client.** `StreamSource.getDirectLink()` men-decode
   link dulu (`cd2.j` + Base64), lalu scraping halaman mirror (Blogger,
   WordPress, kfiles, neomc, pdrain, shareweb, linkbox, pixeldrain) dan
   mengekstrak URL video langsung sebagai `{"play_url":"…"}`. Player adalah
   **Media3 ExoPlayer** (PiP + Cast). Tidak ada CDN video milik sendiri
   yang terlihat.
5. **Keamanan biasa saja — plus obfuscation string.** Model/UI tidak
   diobfuscate, tapi network/logika inti R8-obfuscate + string obfuscator
   `tu3.b`. Tidak ditemukan certificate pinning, deteksi root/debug, atau
   enkripsi kustom (statis — termasuk setelah 35 string ter-decode).
   `usesCleartextTraffic=true`, `allowBackup=true` tanpa pengecualian.
   Signing v2+v3, 1 signer. Kedua `.so` terbukti trivial via Ghidra (library
   AndroidX, tanpa secret). Pembayaran lewat **Saweria + WebView JS
   injection** (autofill + capture QR) dan auto-klik DANA/GoPay.
6. **Monetisasi:** AdMob + house ads + Premium sekali bayar (mulai Rp 12.000,
   bukan langganan) via Play Billing + Midtrans + DANA.
7. **Akun:** login aplikasi + Google Sign-In, **satu device per akun**
   (sesi lama ditendang), sinkronisasi riwayat & preferensi ke server,
   database lokal Room hanya 4 tabel (chat + notifikasi).

## 9.4 Angka kunci

| Metrik | Jumlah |
|---|---|
| Total kelas DEX | 11.532 |
| Kelas milik aplikasi | 275 |
| Kelas model clan | 61 |
| Komponen manifest | 50 (16 activity, 16 service, 14 receiver, 4 provider) |
| Permission | 18 (+1 di metadata XAPK) |
| Fragment (layout) | 44 |
| Field remote config (`MyAppConfig`) | 79 |
| Tabel Room | 4 |
| File `.so` native | 2 (keduanya milik AndroidX) |
| Endpoint API yang berhasil dipetakan | **114** (Retrofit `y04`: 86 POST, 25 GET, 3 DELETE; 104 path unik) |
| Base URL API | `https://panel.wibuku.app/` (deep research) |
| String terobfuscasi ter-decode | 35 (`tu3.b` + `cd2.i`, ground truth JVM) |
| Secret ditemukan | 2 Firebase API key (proyek `wibuku-c87cc`) + 1 OAuth client ID + 8 konstanta token-like — nilai `[REDACTED]` di repo ini |
| Native `.so` (Ghidra) | 2 — keduanya trivial (AndroidX), tanpa secret |
| Domain terkait aplikasi | ±8 host wibuku.* + Midtrans + DANA + Firebase/Google |
| Host video mirror yang ditangani resolver | ±7 pola/host bernama + pola generik |

## 9.5 Keterbatasan & hal yang belum terjawab

### Keterbatasan metode

- **Static only.** APK tidak diinstal/dijalankan; tidak ada observasi traffic,
  tidak ada pengujian runtime. Semua alur adalah kesimpulan dari kode statis.
- **Project graph REA gagal dibuat** (`project-android-application-graph`,
  2 percobaan: input contract tidak cocok — `inventory_evidence` ditolak,
  lalu `evidence_integrity_mismatch`). Bukan karena APK, tapi format input
  perintah yang tidak terdokumentasi cukup di CLI.
- **Tidak ada `mapping.txt` R8** — kelas obfuscate (±10.241 file smali root)
  hanya bisa dibaca sebagai smali mentah.
- Decompile `getDirectLink()` oleh JADX tidak rapi (fallback smali).

### Hal yang belum terjawab

1. Siapa yang mengisi `p74.m0` (override base URL runtime) dan nama key
   DataStore-nya.
2. Tujuan pasti konstanta `pu4.s`/`pu4.t` (dipakai `bla`, `fj8`, `qu1`),
   `pu4.b` (dipakai `q5`), dan `pu4.q` (`PremiumNewFragment`).
3. Isi JSON fallback / remote config (panel) dan host video/CDN definitif —
   tidak ada di DEX statis.
4. Reimplementasi Python `decode_tu3.py` masih gagal — ada detail algoritma
   yang belum dipahami; ground truth saat ini hanya lewat JVM.
5. `o74` case 0–11 (selain 12): blok builder Retrofit/OkHttp lain yang belum
   dipetakan satu per satu.
6. Sumber konten anime (domain asal) — tidak ada di DEX.
7. Mekanisme download yang sebenarnya (ada UI-nya, tanpa bukti implementasi).
8. Dukungan subtitle (tidak ada bukti fitur).
9. Apakah ada pinning / root detection di kelas obfuscate lain (setelah 35
   string ter-decode, tidak ada pin yang muncul).
10. Apakah `RECORD_AUDIO` benar-benar dipakai dan untuk apa.
11. Struktur bottom navigation persis & nama fragment player.
12. Apakah WibuGem bisa dibeli dengan uang asli (top-up) atau hanya dari
    aktivitas.
13. Tidak ada endpoint `anime/search` di `y04` — pencarian kemungkinan
    memakai `anime/browse` atau filter client-side.

### Yang SUDAH terjawab oleh deep research (sebelumnya belum terjawab)

- Base URL & seluruh path endpoint API → `https://panel.wibuku.app/`, 114
  endpoint `y04`.
- Angka pasti ekonomi game → `gacha_cost` 10, `gacha_min_version_code` 64,
  refund duplikat 50%, `max_energy` 2, `energy_per_episode` 1,
  `energy_recharge_amount` 2, charisma harian 2/5, friend limit 100/250,
  gift multiplier 1.2/1.3 (default `MyAppConfig`, lihat `02-API.md` §2.9).
- Transport chat → default `"fcm"` (Firebase Cloud Messaging).
- Skema token sesi (sebagian) → header `per`/`user`/`session`/`device` +
  `device_hash` via interceptor `uy`.
- Pembayaran → Saweria + WebView JS injection + auto-klik DANA/GoPay
  (bukan Midtrans sebagai jalur utama).

### Perbandingan dengan versi sebelumnya

Tidak ada pembanding — ini analisis pertama Wibuku di sesi ini (tidak ada
hasil analisis 1.4.9 lain yang bisa dibandingkan). Jika ada analisis versi
lama di repo nanti, bandingkan terutama: jumlah kelas, field `MyAppConfig`,
dan daftar mirror di `getDirectLink()`.

## 9.6 Evidence ID REA (semua)

| Pemeriksaan | Evidence ID |
|---|---|
| `rea doctor --provider jadx` | Sehat — JADX 0.8.0, JDK 17.0.21.1, heap 1984 MiB |
| `inspect-android-package` (view) | `ev_62d73b04bf1fb87a942e410e46b1af1808750d3ce7856be6c0c22ceb976f4dd5` |
| `inspect-android-package` (parent) | `ev_2e2f96f83f3c6787ae1e3a7b0580de0117b6a33fc71a64ee5986669901a951d0` |
| `inspect-apk-signature` (parent) | `ev_0e6dce09fe2327c6de22ddfdeef4d132c9cf37508948baf875fdfdb6fd3d07ba` |
| `identify-flutter-build` | `ev_667fd768a96b98735a175a1b8e22f8852a91801a87e760b0b889f2c7d88b241f` |
| `inspect-android-class` MyAppConfig (view) | `ev_f7a11f9cec6e348a578be12c17fb2372a7ec5eac45c062ffe9753b68674d28bd` |
| `inspect-android-class` MyAppConfig (parent) | `ev_22d3905579dd11051cef8823ca1ab3825fb419508a91f9cb31b9c8b8ef658961` |
| `inspect-android-class` PublicAppConfig (parent) | `ev_b34ebe552e61565b8f1d784c1c5d7649579f2ea927dd8958e97cc3c1b466b6f3` |
| `inspect-android-class` StreamSource (view) | `ev_04184e606aaa6f46d11ff9df0eef23a6c860e22e524d04a22e7ba6c3989f2829` |
| `inspect-android-class` StreamSource (parent) | `ev_8f1cc41e1a7b2ddc00b3795c566ff2849b582735eded527e265b19e827a65b31` |
| `inspect-android-method` StreamSource.getDirectLink (parent) | `ev_e1f26c236c71ea50f54d4bfc6431e5fe6652463686aceb1b83221bfa50deaba8` |
| `inspect-android-class` AnimeDetail (view) | `ev_5e880188ae6b2439ee5ba5476c48e9aa39342e04f858757dde2e2fb2c0329764` |
| `inspect-android-class` AnimeDetail (parent) | `ev_8a3acfd5735355a8e96db26b4a7466ecc2154b765cb30eaae22784ab8b1a1fb8` |
| `search-android-classes` `wibuku.app.wibuku` | 275 kelas |
| `search-android-classes` retrofit2 / media3 / okhttp3 / glide / jsoup | retrofit2: 0, jsoup: 0, media3/okhttp3/glide: ada |
| `project-android-application-graph` | **Gagal** (input contract) — tidak ada evidence graph |
| Deep research — `inspect-android-method` `tu3.b` | file kerja `deep-research/evidence-tu3-b.json` |
| Deep research — `inspect-android-method` `dm0.u0`, `lu2.e` | file kerja `deep-research/evidence-dm0-u0.json`, `evidence-lu2-e.json` |
| Deep research — `inspect-android-method` `cd2.i` | file kerja `deep-research/evidence-cd2-i.json` |
| Deep research — Ghidra kedua `.so` | file kerja `deep-research/ghidra/` (checkpoint, strings, decompile, README) |

File evidence mentah (`evidence-*.json`) tersimpan di folder kerja ini, di luar
file laporan.

## 9.7 Catatan untuk repo (rea-anime)

- File laporan ini (01–09 + README.md) aman dipindah ke repo public —
  berisi ringkasan, tabel, dan kutipan pendek; **tidak berisi APK/XAPK,
  tidak berisi kode decompile utuh, dan tidak berisi kunci API**.
- Jangan ikut-push: `*.xapk`, `*.apk`, `extracted/`, `apktool-out/`,
  `dex/`, `evidence-*.json`, `app-classes.txt`, `strings-urls.txt`,
  `manifest.json` APKPure, `apkpure-download-page.html` (file kerja lokal).
- Jangan ikut-push: `deep-research/` (checkpoint Ghidra, strings DEX,
  harness JVM, `secrets-private.md` — berisi nilai secret lengkap).
- **Versi repo ini adalah versi sanitized:** semua nilai secret diganti
  `[REDACTED]`. Versi lengkap (nilai secret utuh) hanya ada di salinan asli
  untuk Drive (`rea-anime-asli/wibuku/`), bukan di repo public ini.
- Struktur repo yang disarankan: `wibuku/01-Sistem.md` … `wibuku/09-Ringkasan.md`
  + `wibuku/README.md`, lalu satu folder per aplikasi berikutnya.

## 9.8 Deep Research (1 Des 2026) — ringkasan

**Ghidra 12.2 (native `.so`):** kedua `.so` terbukti trivial — library
AndroidX standar (`libandroidx.graphics.path.so`: 20 fungsi nyata, export
hanya `JNI_OnLoad`; `libdatastore_shared_counter.so`: 11 export JNI statis,
counter mmap + atomic, workaround Exynos 9810). Tanpa URL/host/key/secret.
Detail di `03-Keamanan.md` §3.7; checkpoint + decompile di folder kerja
`deep-research/ghidra/`.

**Deep DEX (string obfuscator + Retrofit):** base URL
`https://panel.wibuku.app/` ketemu; 114 endpoint Retrofit `y04` terpetakan;
obfuscator `tu3.b` (Vigenère 5 ronde + SHA-256) di-reverse dan 35 string
di-decode dengan menjalankan kode DEX asli di JVM (reimplementasi Python
gagal); pembayaran ternyata Saweria + WebView JS injection; default
`MyAppConfig` (79 field) terpetakan — termasuk angka ekonomi game. Secret
yang ketemu: 2 Firebase API key (proyek `wibuku-c87cc`), 1 Google OAuth
client ID, 8 konstanta token-like — semua `[REDACTED]` di repo ini.
Detail di `02-API.md` §2.1–§2.5, §2.7, §2.9–§2.10.
