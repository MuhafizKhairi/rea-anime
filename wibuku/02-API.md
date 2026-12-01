# 02 — API: Domain, Base URL, Endpoint & Auth — Wibuku 1.4.9

> Analisis statis (REA 7.0.0 + JADX 0.8.0 + strings DEX + smali apktool).
> APK tidak pernah dijalankan; tidak ada traffic jaringan yang diamati.
>
> **UPDATE — Deep Research 1 Des 2026:** laporan awal (0 endpoint, base URL
> tersembunyi, "tidak ada Retrofit") **terbantahkan** — lihat §2.10. Base URL
> ketemu, 114 endpoint Retrofit terpetakan, dan string obfuscator berhasil
> di-reverse dengan menjalankan kode DEX asli di JVM. Detail metode di §2.4
> dan §2.9. Nilai secret di file ini diganti `[REDACTED]`; versi lengkap
> hanya ada di salinan asli (Drive), bukan di repo public ini.

## 2.1 Base URL API — KETEMU

**`https://panel.wibuku.app/`**

- Disimpan sebagai string terobfuscasi di lazy field `pu4.g` (= dispatcher
  `ou4` byte 8), di-decode saat pertama dipakai.
- Dipakai sebagai `baseUrl` Retrofit di `o74` case 12
  (`Objects.requireNonNull(baseUrl, "baseUrl == null")`, lalu
  `Retrofit.Builder` + `create(y04.class)` via dynamic Proxy).
- **Override runtime:** interceptor `uy` (`pswitch_2`) bisa menulis ulang
  scheme/host/port request dari StringPref DataStore `p74.m0` — base URL
  bisa diubah server-side/panel tanpa update APK. Siapa yang mengisi
  `p74.m0` dan nama key DataStore-nya belum terpetakan.

## 2.2 Interface Retrofit `y04` — 114 endpoint

File: `smali_classes2/y04.smali`. Anotasi Retrofit ikut ter-obfuscate R8
(`i04` = POST, `b92` = GET, `f11` = DELETE, `uy1` = `@FormUrlEncoded`,
`ns` = `@Body`, `pr1` = `@Field`, `pe4` = `@Query`, `i24` = `@Path`,
`eh2` = `@Header("device_hash")` pada 116 method,
`ph2` = `@Headers("X-Skip-Panel-Auth: 1")` pada 3 method).

| Metode | Jumlah |
|---|---|
| POST (`i04`) | 86 |
| GET (`b92`) | 25 |
| DELETE (`f11`) | 3 |
| **Total method** | **114** (104 path unik) |

Bukti Retrofit di DEX: string `"Multiple Retrofit annotations found"`,
`"No Retrofit annotation found"`, `"baseUrl must end in /:"`.

### Daftar endpoint per kelompok

#### anime (7)
- POST `anime/browse` (×2 method)
- POST `anime/comment/{episodeId}/{page}`
- POST `anime/detail/{id}`
- POST `anime/episodemeta/{id}`
- POST `anime/home`
- POST `anime/popular`

#### app (1)
- GET `app/public-config` (`X-Skip-Panel-Auth: 1`)

#### charisma (3)
- GET `charisma/fans`
- POST `charisma/give`
- GET `charisma/status`

#### chat (14)
- GET `chat/friend`
- POST `chat/friend`
- POST `chat/friend/delete`
- GET `chat/friend/{peer_id}`
- GET `chat/global`
- POST `chat/global`
- GET `chat/global/around`
- GET `chat/global/channels`
- POST `chat/global/clear`
- POST `chat/global/delete`
- DELETE `chat/global/pin`
- POST `chat/global/pin`
- GET `chat/global/pin`
- POST `chat/global/report`

#### clan (36)
- POST `clan`
- POST `clan/invites/{inviteId}/accept`
- GET `clan/name-available`
- DELETE `clan/{id}`
- GET `clan/{id}`
- POST `clan/{id}/bulletin`
- GET `clan/{id}/chat`
- POST `clan/{id}/chat/delete`
- POST `clan/{id}/chat/pin`
- POST `clan/{id}/chat/send`
- POST `clan/{id}/chat/unpin`
- POST `clan/{id}/daily-claim`
- POST `clan/{id}/daily-claim/token`
- POST `clan/{id}/donate`
- POST `clan/{id}/donate/reset-self`
- POST `clan/{id}/donation-target`
- POST `clan/{id}/equip`
- GET `clan/{id}/gacha/history`
- GET `clan/{id}/gacha/pity`
- POST `clan/{id}/gacha/pull`
- GET `clan/{id}/identity`
- POST `clan/{id}/invite`
- POST `clan/{id}/join`
- POST `clan/{id}/leave`
- GET `clan/{id}/log`
- GET `clan/{id}/members`
- DELETE `clan/{id}/members/{userId}`
- POST `clan/{id}/members/{userId}/role`
- GET `clan/{id}/owned`
- POST `clan/{id}/recruitment`
- POST `clan/{id}/rename`
- GET `clan/{id}/requests`
- POST `clan/{id}/requests/{reqId}/decide`
- POST `clan/{id}/retag`
- POST `clan/{id}/transfer`
- GET `clan/{id}/treasury`

#### clan-catalog (2)
- GET `clan-catalog/banners`
- GET `clan-catalog/colors`

#### clan-create-config (1)
- GET `clan-create-config`

#### clans (2)
- GET `clans/leaderboard`
- GET `clans/search`

#### comment (2)
- POST `comment/media/ticket`
- POST `comment/replies/{id}`

#### device (1)
- POST `device/token`

#### friend (16)
- POST `friend/accept` (×2 method)
- POST `friend/cancel`
- POST `friend/gift-premium`
- POST `friend/list`
- POST `friend/list/{id}`
- POST `friend/reject` (×2 method)
- POST `friend/remove` (×2 method)
- POST `friend/request`
- POST `friend/requests` (×2 method)
- POST `friend/requests/count`
- POST `friend/search`
- POST `friend/timeline-mixed/{page}`

#### gacha (4)
- POST `gacha/catalog`
- POST `gacha/equip`
- POST `gacha/home`
- POST `gacha/pull`

#### giveaway (4)
- POST `giveaway/claim`
- POST `giveaway/create`
- POST `giveaway/replies/{id}`
- POST `giveaway/{id}`

#### home (3)
- POST `home/top-charisma`
- POST `home/top-donor-badges`
- POST `home/top-givers`

#### report (2)
- POST `report/comment`
- POST `report/episode`

#### user (16)
- POST `user/comment/`
- POST `user/comment/delete`
- POST `user/devlogin` (`X-Skip-Panel-Auth: 1`)
- POST `user/histories/`
- POST `user/histories/delete`
- POST `user/login`
- POST `user/premium/consume`
- POST `user/profile/{id}`
- POST `user/react/`
- POST `user/recharge/`
- POST `user/recharge/token`
- POST `user/register` (`X-Skip-Panel-Auth: 1`)
- POST `user/session`
- POST `user/sync-photo`
- POST `user/sync/history`
- POST `user/sync/pinned`

Catatan:
- **Tidak ada endpoint `anime/search`** di interface `y04` — pencarian
  kemungkinan memakai `anime/browse` atau filter client-side (belum
  terkonfirmasi).
- `chat/global/ws` muncul sebagai string kandidat, tapi **bukan** method
  Retrofit di `y04` — chat global memakai HTTP polling (lihat §2.3,
  `chat_transport="fcm"` di `MyAppConfig`).
- Return type tiap method adalah `ResourceResponse<…>` (model di §2.6).
  Daftar lengkap per method + return type: file kerja
  `deep-research/patterns/endpoints-y04.tsv` (tidak ikut push).

## 2.3 HTTP client — interceptor `uy`

- `smali/uy.smali` (OkHttp interceptor): menambahkan header:
  - `per` = `cd2.g(pu4.a, pu4.r, 1)` — lihat §2.4;
  - `user` = StringPref `p74.p`, `session` = StringPref `p74.p`,
    `device` = `p65.b()`;
  - menghapus `X-Skip-Panel-Auth` bila ada (supaya header itu tidak bocor
    ke server).
- `pswitch_2`: menulis ulang scheme/host/port request dari StringPref
  `p74.m0` — **base URL bisa di-override runtime** (lihat §2.1).
- Service dibuat di `o74` case 12: `baseUrl = pu4.g`, lalu
  `Retrofit.Builder` + `create(y04.class)` via dynamic Proxy.

## 2.4 String obfuscator `tu3.b` + `cd2` — cara kerja

### Dispatcher & lazy config `pu4`

- `smali/o74.smali`: `packed-switch` 29 case (byte 0–28) + default.
  Case 13–28 + default mengembalikan string via `tu3.b`; case 5/6 tambah
  lapis `cd2.i`; case 0–12 adalah blok builder Retrofit/OkHttp (case 12 =
  builder Retrofit, §2.3).
- `smali/ou4.smali`: `packed-switch` 25 case (byte 0–24) + default (default
  mengembalikan host dari `pu4.a()` = `https://fish.wibuku.app/`).
  Case 0–1, 4–16 via `tu3.b`; case 2–3 string raksasa + `cd2.i`; case 22
  mengembalikan iterator alfabet `ib5` (`a-z0-9`) — dipakai `tu3.b` sebagai
  charset.
- Total literal terobfuscasi: **35** (18 di `o74` termasuk default, 17 di
  `ou4`). `smali_classes2/pu4.smali`: 34 lazy field (A–Z, a–z), tiap field =
  `new ou4/o74(byte)` → decode saat pertama dipakai.
- **Semua 35 string berhasil di-decode** (lihat §2.5).

### Algoritma `tu3.b` (hasil reverse smali + decompile JADX)

1. Marker = `cd2.i("NDQyMzEy")` = Base64 standar → `"442312"`.
2. `a(s)` = SHA-256 hex lowercase.
3. 5 ronde Vigenère r=4..0, kunci `h_r = sha256hex(sha256hex("442312") + ":" + r)`.
4. Tiap ronde: urutkan 36 pasangan (index, char) dari alfabet `a-z0-9`
   berdasarkan `(h_r[2i:2i+2], i)`; huruf terurut = a–z, digit terurut =
   0–9; decode memetakan ke alfabet natural dengan `(idx − shift) % size`,
   shift naik tiap karakter alnum, case dipertahankan, shift reset tiap ronde.
5. Akhir: cari `"442312"`; bagian digit setelah marker di-chunk 2 → int →
   index ke charset sesudah marker.

### Ground truth via JVM (bukan tebakan)

Reimplementasi Python (`decode_tu3.py`) **GAGAL** (marker tidak ketemu
setelah semua ronde; semua varian brute-force gagal) — ada detail yang
masih salah dipahami. Solusinya: jalankan kode DEX aslinya.
`enjarify` dan `dex2jar` 2.4 dipakai untuk mengubah DEX → JAR; masalah yang
diatasi: `VerifyError` (`java -noverify`), `NoClassDefFoundError:
android/os/Parcelable` (stub), `InstantiationError: p20` karena R8
menghilangkan konstruktor `ib5` (solusi: shadow class buatan sendiri
`p20`/`ib5`/`ou4` yang didahulukan di classpath). Hasil: `tu3.b("472888…")`
= `"Kembali"` — harness lalu men-decode ke-35 string. **Semua nilai decode
di laporan ini berasal dari eksekusi kode asli, bukan dari reimplementasi
Python.**

### Pasangan encode/decode `cd2.g` / `cd2.j`

- **`cd2.g(str, str2, i)` = encoder; `cd2.j(str, str2)` = decoder.** Bukan
  enkripsi: permutasi indeks acak.
  - `g`: ambil karakter unik dari `str`, acak urutannya
    (`Collections.shuffle`), tiap karakter diganti indeksnya (2 digit,
    zero-padded), hasil = `digit + str2 + charsetAcak`. Diulang `i` kali.
  - `j`: split `str2` dengan pemisah `str` → `[bagianDigit, charset]`;
    tiap chunk 2 digit = indeks ke charset → gabung.
  - `cd2.i` = decode Base64 standar (lapis kedua di `o74` case 5/6 dan
    `ou4` case 2/3, serta di `StreamSource`).
- **Header `per`** = `cd2.g(pu4.a, pu4.r, 1)` — encoding acak dari literal
  pendek dengan kunci pendek (keduanya `[REDACTED]`, lihat §2.8).
  Kemungkinan penanda versi/cek client.
- **`StreamSource` link decode**: `cd2.j(pu4.u, link)` dalam loop retry,
  lalu `cd2.i` (Base64) pada hasilnya.

## 2.5 Host & string hasil decode (sanitized)

| Field `pu4` | Nilai (non-sensitif) | Peran |
|---|---|---|
| `pu4.g` = ou4(8) | `https://panel.wibuku.app/` | **Base URL Retrofit** |
| `pu4.f` = ou4(7) | `https://fish.wibuku.app/` | Base fish; `pu4.a()` mengembalikan ini |
| `pu4.e` = ou4(6) | `https://zoo.wibuku.app/` | Base zoo |
| `pu4.j` = ou4(5) | `https://premium.wibuku.app/?session=` | Checkout premium web |
| `pu4.k` = ou4(10) | `https://saweria.co/` | Donasi Saweria |
| `pu4.l` = ou4(11) | `https://image.wibuku.app/poster/` | CDN poster |
| `pu4.c` = o74(25) | `https://panel.wibuku.app/info/wibugem` | Info WibuGem |
| `pu4.d` = ou4(4) | `https://panel.wibuku.app/info/clan` | Info clan |
| `pu4.v` = o74(19) | `https://www.linkbox.to/api/file/detail?itemId=` | File host mirror |
| `pu4.w` = o74(20) | `https://pixeldrain.com/api/file/` | File host mirror |
| `pu4.m/n/o` | `https://wibuku.app/privacy.html`, `/community.html`, `/tos.html` | Halaman legal/komunitas |
| `pu4.i` = o74(24) | `https://onenrico.github.io/emergency.pp` | Halaman darurat (tujuan belum dipetakan) |
| `pu4.x` = o74(21) | `https://play.google.com/store/apps/details?id=com.android.chrome` | Link Chrome |
| `pu4.G` = ou4(2) | JS 9.929 karakter | Script autofill Saweria (§2.7) |
| `pu4.H` = ou4(3) | JS 1.490 karakter | Script capture QR (§2.7) |
| `pu4.y` = o74(22) | Daftar kata donasi (lihat §2.7) | Pesan donatur acak |
| `pu4.z` = o74(23) | Pesan loading pembayaran | UI pembayaran |
| `pu4.A/B/C/D` | `TOTAL PEMBAYARAN`, `Scan QR code…`, `Simpan QR`, `Kembali` | UI pembayaran |
| `pu4.E/F` | `Paket`, `Google Play tidak tersedia, coba metode lain` | UI pembayaran |
| `pu4.p` = ou4(15) | `[REDACTED — Google OAuth client ID]` | Google Sign-In |
| `pu4.q` = ou4(16) | `[REDACTED]` | Dipakai `PremiumNewFragment` |
| `pu4.a` / `pu4.r` | `[REDACTED]` / `[REDACTED]` | Header `per` = `cd2.g(…)` |
| `pu4.u` = o74(18) | `[REDACTED]` | Kunci `cd2.j` decode link mirror |
| `pu4.s` / `pu4.t` | `[REDACTED]` | Pasangan token, dipakai `bla`, `fj8`, `qu1` |
| `pu4.h` = ou4(9) | `[REDACTED]` | Dipakai `xv0` (kemungkinan Saweria user ID) |
| `pu4.b` = o74(14) | `[REDACTED]` | Dipakai `q5` (tujuan belum dipetakan) |

## 2.6 Model request/response (masih berlaku dari laporan awal)

Model Kotlin (nama kelas + field) adalah kontrak API/content yang dipakai
aplikasi — daftar lengkap ada di versi laporan awal §2.3 (tidak berubah):
`AnimeDetail`, `Episode`/`EpisodeDetail`/`EpisodeMeta`, `Poster`,
`HomeModel`, `Batch`/`BatchMirror`, `StreamSource`, `LoginResponse`,
`RegisterRequest`, `AppUser`, `History`/`SyncHistory`, `Friend*`,
`Chat*`, `NotificationList`, `NewsList`, `Music`, `ProfileModel`, dan
model clan/gacha (detail di `06-Game-dan-Gacha.md`).

Yang baru dari deep research:
- `JsoupHtmlResponse` / `ParsedResponse` — respons HTML yang diparse
  (dipakai `StreamSource` lewat wrapper `eu3`/`pl2`, lihat §2.7).
- `PublicAppConfig` hanya 1 field: `enable_flag_splash` (Boolean, nullable)
  — inilah yang dikembalikan `app/public-config` (endpoint dengan
  `X-Skip-Panel-Auth`).

## 2.7 Pembayaran — Saweria & DANA/GoPay (WebView JS injection)

### Saweria autofill — script 9.929 karakter (dari `ou4` case 2)

Script IIFE yang di-inject ke halaman `saweria.co`:
- Mengisi `input[name=amount]`, `from`, `email`, `message` dari placeholder
  `{AMOUNT}`, `{USER}`, `{EMAIL}`, `{METHOD}`, `{MESSAGES}`.
- `randomMsg()`: merangkai pesan donatur dari slot opener/alamat/closer/body
  (intent 0 pujian, 1 harapan, 2 permintaan, 3 hadiah) — meniru cara mengetik
  donatur asli: kebanyakan lowercase, maksimal 1 alamat, tanpa kata berulang,
  tanpa double-thanks, kadang huruf dobel, kadang kapital awal, kadang
  partikel (`ya/nih/deh/hehe/wkwk`/`?`/`!`/`~`/`^^`).
- Klik tombol metode (`qris/gopay/dana/ovo/linkaja-button` via `data-testid`),
  lalu klik `donate-button`/tombol `kirim`/`donasi`, lalu set
  `document.title = 'PAYMENT_DONE'` sebagai sinyal selesai ke WebView.
- Komentar di script merujuk ke composer Go: `premium/payment/payment.go`
  (backend panel) — pesan mendukung PERSON, bukan app.
- Dipakai bersama daftar kata donasi (`pu4.y`) dan pesan loading (`pu4.z`).

### QR capture — script 1.490 karakter (dari `ou4` case 3)

Mencari `canvas` ≥100×100 lalu `img`/`svg` persegi ≥100×100, mengembalikan
`toDataURL('image/png')` — untuk membaca QR code pembayaran dari halaman
WebView.

### Auto-klik DANA/GoPay — `smali/dw.smali`, `smali/r84.smali`

Script `__wfPayClicked`: tiap 250 ms (maks 40×) mencari button/link/submit
yang teksnya cocok regex `^(bayar sekarang|pay now|bayar|buka (aplikasi
)?(gopay|dana)|lanjut(kan)? (ke )?(gopay|dana)|open (gopay|dana))$` lalu
klik. Host yang dicek: `m.dana.id`, `link.dana.id`, `qris` (di `dw`).

### StreamSource.getDirectLink — alur resolve mirror (update)

`smali_classes2/wibuku/app/wibuku/model/anime/StreamSource.smali` (method
suspend, ~1.100 baris, 7 case switch coroutine):
1. Ambil `link` dari `StreamSource`; decode berulang dengan
   `cd2.j(pu4.u, link)` (loop retry), lalu `cd2.i` (Base64). Kalau gagal →
   `printStackTrace`, lanjut.
2. Branching berdasarkan host di link: `neomc` (default
   `preferred_sources = "neomc,newmc"`), `shareweb`, `https://wp.`
   (WordPress), `pdrain` (PixelDrain), `kfiles`, `blogger`.
3. Tiap host: bangun URL via `StringBuilder`, lalu fetch HTML via
   `eu3.a(url, …)` → `JsoupHtmlResponse` → cek `isSuccess()` → `getDoc()`
   → pilih elemen `source` → ambil atribut `src`.
4. Hasil akhir: string JSON `{"play_url":"…"}`.
- `eu3.smali` (275 baris): membangun `JsoupHtmlResponse(status, html, doc)`.
- `pl2.smali` (1.413 baris): konsumen — `isSuccess()`, `getDoc()` lalu
  parsing DOM.

## 2.8 Auth & keamanan transport (ringkas — detail di `03-Keamanan.md`)

- Login: akun aplikasi sendiri (`RegisterRequest`/`LoginResponse`) + Google
  Sign-In (OAuth client ID `[REDACTED]`, proyek `1010948816147`).
- **Satu device per akun**: string `"Kamu hanya bisa login 1 device per
  akun — Silahkan login kembali"` dan `"Login di Device lain terdeteksi"` —
  server menendang sesi lama.
- Header per-request (interceptor `uy`): `per` (dari `cd2.g`), `user`,
  `session` (keduanya StringPref `p74.p`), `device` (`p65.b()`), plus
  `device_hash` di 116 method Retrofit.
- `usesCleartextTraffic=true` di manifest — HTTP non-TLS diizinkan aplikasi
  (tidak ada `networkSecurityConfig`).
- Tidak ditemukan certificate pinning statis (`CertificatePinner` 0 hasil)
  — termasuk setelah 35 string terobfuscasi di-decode (tidak ada pin di
  antaranya).
- Firebase App Check + Installations dipakai (kemungkinan untuk membedakan
  client asli), tapi token/kunci tidak bisa diverifikasi dari statis.
- Kunci API Firebase (`google_api_key` di `strings.xml`, proyek
  `wibuku-c87cc`) ada di APK — nilai sengaja tidak ditulis di laporan ini
  (versi lengkap hanya di salinan asli/Drive).

## 2.9 Config model — MyAppConfig (79 field, default terpetakan)

`MyAppConfig` — data class Kotlin, 79 field (semua `private final`, nilai
default dari server via `app/public-config`). Default bawaan diambil dari
synthetic ctor (decompile JADX) dan dipetakan ke nama field lewat `iput`
di primary ctor. Default yang menarik:

| Field | Default | Catatan |
|---|---|---|
| `preferred_sources` | `"neomc,newmc"` | Daftar host mirror prioritas |
| `chat_transport` | `"fcm"` | Transport chat global = Firebase Cloud Messaging |
| `ad_delay_seconds` | 90 | |
| `house_ad_duration_seconds` | 90 | |
| `house_ad_cta_text` | `"Selengkapnya"` | |
| `home_carousel_pages` | `[FEATURED, LEADERBOARD]` | |
| `max_energy` / `energy_per_episode` / `energy_recharge_amount` | 2 / 1 / 2 | Ekonomi energi nonton |
| `max_stream_retries` | 2 | |
| `gacha_min_version_code` / `gacha_cost` / `gacha_duplicate_refund_pct` | 64 / 10 / 50 | |
| `friend_limit_regular` / `friend_limit_premium` | 100 / 250 | |
| `charisma_daily_limit_free` / `premium` / `give_min_level` | 2 / 5 / 25 | |
| `gift_cost_multiplier` / `giveaway_cost_multiplier` | 1.2 / 1.3 | |
| `exp_per_day_gift` / `gift_daily_limit` / `giveaway_claim_daily_limit` | 1000 / 10 / 2 | |
| `comment_cooldown_sec` / `max_reports_per_day` | 5 / 10 | |
| `enable_premium_sell`, `enable_comments`, `enable_reactions`, `enable_popular`, `enable_gacha`, `enable_wibuzoo`, `enable_wibufish`, `home_charisma_page`, `home_clan_page` | true | |
| `wibufish_coming_soon` | true | |
| `enable_flag_splash` | null (Boolean?) | |
| `app_good`, `random_refresh`, `maintenance`, `review_mode`, semua `native_ad_*`, semua iklan `home/detail/stream` | false / 0 / `""` | |
| `forced_settings` | `pk1.z` (map kosong) | |

Tabel lengkap 79 field + default: file kerja
`deep-research/patterns/myappconfig-defaults.tsv` (tidak ikut push).

## 2.10 Koreksi terhadap laporan awal

| Klaim lama | Koreksi (deep research) |
|---|---|
| 0 endpoint terpetakan | 114 endpoint di interface Retrofit `y04` (86 POST, 25 GET, 3 DELETE) |
| Base URL tersembunyi | `https://panel.wibuku.app/` (`pu4.g` = `ou4` byte 8) |
| "Tidak ada Retrofit" | Retrofit + OkHttp terkonfirmasi (anotasi, Proxy `create()`, string error Retrofit) |
| "Tidak ada custom string obfuscation" | Ada: `tu3.b` (Vigenère 5 ronde + SHA-256) + `cd2.i` (Base64), 35 string |
| (lanjutan) | Ada juga pasangan encode/decode `cd2.g`/`cd2.j` (permutasi indeks) |
| Firebase key di `strings.xml` | Dikonfirmasi, proyek `wibuku-c87cc` (nilai di salinan asli/Drive) |
| `StreamSource.getDirectLink` scraping mirror | Dikonfirmasi + detail: decode `cd2.j`/`cd2.i` dulu, lalu Jsoup via `eu3`/`pl2`, host: neomc/shareweb/wp./pdrain/kfiles/blogger, output `{"play_url":"…"}` |
| Konten diambil sebagai HTML lalu diparse | Sebagian benar: konten panel diambil via REST Retrofit; HTML-parse (Jsoup) hanya untuk resolve link mirror video |
| Pembayaran via Midtrans + DANA | Midtrans hanya host (tanpa client key); pembayaran premium/donasi lewat Saweria + WebView JS injection + auto-klik DANA/GoPay |

## 2.11 Evidence ID REA

| Pemeriksaan | Evidence ID |
|---|---|
| `inspect-android-package` (parent) | `ev_2e2f96f83f3c6787ae1e3a7b0580de0117b6a33fc71a64ee5986669901a951d0` |
| `search-android-classes` `wibuku.app.wibuku` | 275 kelas (model network: 5) |
| `inspect-android-class` `MyAppConfig` (parent) | `ev_22d3905579dd11051cef8823ca1ab3825fb419508a91f9cb31b9c8b8ef658961` |
| `inspect-android-class` `StreamSource` (parent) | `ev_8f1cc41e1a7b2ddc00b3795c566ff2849b582735eded527e265b19e827a65b31` |
| `inspect-android-method` `StreamSource.getDirectLink` (parent) | `ev_e1f26c236c71ea50f54d4bfc6431e5fe6652463686aceb1b83221bfa50deaba8` |
| `inspect-android-class` `AnimeDetail` (parent) | `ev_8a3acfd5735355a8e96db26b4a7466ecc2154b765cb30eaae22784ab8b1a1fb8` |
| `identify-flutter-build` | `ev_667fd768a96b98735a175a1b8e22f8852a91801a87e760b0b889f2c7d88b241f` |
| Deep research — `inspect-android-method` `tu3.b` | file kerja `deep-research/evidence-tu3-b.json` |
| Deep research — `inspect-android-method` `dm0.u0`, `lu2.e` | file kerja `deep-research/evidence-dm0-u0.json`, `evidence-lu2-e.json` |
| Deep research — `inspect-android-method` `cd2.i` | file kerja `deep-research/evidence-cd2-i.json` |

## 2.12 Yang belum terjawab

- Siapa yang mengisi `p74.m0` (override base URL runtime) dan nama key
  DataStore-nya; berapa nilai override yang mungkin (panel remote config?).
- Tujuan pasti `pu4.s`/`pu4.t` (dipakai `bla`, `fj8`, `qu1`) dan `pu4.b`
  (dipakai `q5`) serta `pu4.q` (`PremiumNewFragment`).
- Isi JSON fallback / remote config (panel) dan host video/CDN definitif —
  tidak ada di DEX statis.
- `o74` case 0–11 (selain 12): blok builder Retrofit/OkHttp lain yang belum
  dipetakan satu per satu (converter, call adapter, dsb.).
- Apakah header `per` (`cd2.g`) dipakai juga di tempat lain selain `uy`.
- Apakah konten anime diambil dari `wibuku.com` sendiri atau dari situs
  pihak ketiga (tidak ada domain sumber konten di DEX).
- Nilai `chat_transport` saat runtime — default config `"fcm"`, nilai
  aktual dari server bisa berbeda.
