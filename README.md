# Gemini-Web2API

[简体中文](README.md) | [English](README.en.md)

## Fitur

* **Kompatibel dengan OpenAI**: `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, `/v1/files`, `/v1/audio/*`, `/v1/videos`, `/v1/models`
* **Kompatibel dengan Claude**: `/v1/messages`, Files API
* **Kompatibel dengan Gemini**: `/v1beta/models/{model}:generateContent`, `:streamGenerateContent`, `:predictLongRunning`, Files API
* **Output Streaming**: Teks dan konten pemikiran (*thinking*) dikembalikan secara inkremental secara *real-time*; tingkat pemikiran dari tiap protokol dipetakan ke Low, Medium, High di situs resmi, dan nama model juga dapat menyertakan akhiran `(high)`, `(low)`, `(-1)`, atau `@think=high` untuk menentukan tingkat pemikiran
* **Output Terstruktur**: OpenAI `response_format`, Anthropic `output_format`, serta Gemini `responseSchema` dan `responseFormat` (termasuk enum `text/x.enum`) membatasi jawaban sesuai JSON Schema
* **Function Tool**: Function tool dari keempat protokol dijembatani melalui *prompt* halaman web; penjelasan yang ditulis model sebelum pemanggilan dikembalikan bersama pemanggilan, dan jika pemanggilan gagal diurai, sistem akan mengganti akun dan mencoba ulang sebelum output pertama yang terlihat
* **Kemampuan Gambar**: Mendukung input multimodal, pembuatan gambar, dan pengeditan gambar; gambar yang dihasilkan mengembalikan ukuran asli seperti fitur "Unduh gambar asli" (*Download original image*) di situs resmi
* **Alat Situs Resmi**: Create video, Create music, Canvas, Deep Research, Guided Learning, dan mode Task tersedia sebagai ID model tersendiri
* **Load Balancing Multi-Akun**: Menjadwalkan beberapa akun Google berdasarkan ketersediaan model; batas kuota hanya mendinginkan (*cool down*) model terkait, sedangkan pembatasan laju (*rate limit*) mendinginkan seluruh akun; jumlah konkurensi dan strategi penjadwalan dapat dikonfigurasi
* **Sesi Tamu**: Saat tidak ada akun yang tersedia, sesi web Gemini tanpa login menyediakan model yang tersedia untuk pengguna tanpa login di situs resmi (tidak termasuk alat situs resmi dan unggahan lampiran), dan akan memprioritaskan akun begitu akun siap
* **Panel Admin & Versi Desktop**: Panel admin web menyediakan konfigurasi integrasi untuk berbagai klien, log *real-time*, permintaan aktif, statistik penggunaan & biaya, impor & manajemen akun, katalog model, pengaturan, serta uji coba API; versi desktop Windows, macOS, dan Linux dilengkapi *tray*, *single-instance*, dan mulai otomatis saat *boot*
* **Log Operasional**: Log konsol berwarna berkolom yang mencatat awal permintaan, pemilihan akun, unggahan, output pertama, pergantian akun, penantian, dan akhir permintaan per permintaan
* **Buku Besar Permintaan (*Request Ledger*)**: Menyimpan penggunaan tiap permintaan ke SQLite, menghitung statistik berdasarkan model, akun, dan protokol, serta memperkirakan biaya berdasarkan harga satuan Gemini API
* **Gems**: Gem buatan sendiri di akun dan Gem bawaan Google tersedia dengan ID model `gem-<Gem ID>`
* **Pool Proksi**: Beberapa proksi HTTP, HTTPS, SOCKS4, dan SOCKS5 membentuk pool proksi; setiap akun terikat tetap ke salah satunya, diperiksa secara berkala, dan otomatis diikat ulang jika proksi tidak tersedia; mendukung proksi tetap per akun, koneksi langsung (*direct*), dan proksi sistem
* **Pemetaan Model**: Mendukung pemetaan nama model eksternal ke model Gemini saat ini
* **Berjalan Murni Berbasis Protokol**: Setelah konfigurasi akun selesai, tidak memerlukan browser maupun skrip *front-end*

## Model yang Didukung

| ID Model | Nama | Keterangan / Kemampuan Situs Resmi | Jendela Input | Default |
| --- | --- | --- | --- | --- |
| `gemini-4-hydrogen` | 4 Hydrogen | All-around help | 32,768–1,048,576 | Ya |
| `gemini-4-carbon` | 4 Carbon | Most complex work | 32,768–1,048,576 |  |
| `gemini-4-neon` | 4 Neon | Deeper analysis | 32,768–1,048,576 |  |
| `gemini-auto` | Auto | Adapts to your needs | 32,768–1,048,576 |  |
| `gemini-4-hydrogen-task`, `gemini-4-carbon-task`, `gemini-4-neon-task` | Task | Menjalankan tugas atas nama pengguna |  |  |
| `gemini-default` | Default | Model default resmi masing-masing akun |  |  |
| `gemini-3.1-flash-image` | Nano Banana 2 | Pembuatan dan pengeditan gambar |  |  |
| `gemini-gif` | GIF | Pembuatan dan pengeditan gambar animasi (Create image) |  |  |
| `gemini-video-gif` | Video GIF | Pembuatan gambar animasi (Create video) |  |  |
| `gemini-video` | Video | Pembuatan video |  |  |
| `gemini-music` | Music | Pembuatan musik |  |  |
| `gemini-canvas` | Canvas | Dokumen dan kode (nonaktif secara default, dapat diaktifkan di halaman Model) |  |  |
| `gemini-deep-research`, `gemini-<model>-deep-research` | Deep Research | Laporan riset (dapat memilih model dasar sesuai katalog akun) |  |  |
| `gemini-guided-learning` | Guided Learning | Pembelajaran terpandu (nonaktif secara default, dapat diaktifkan di halaman Model) |  |  |

* **Katalog Model**: Saat layanan dimulai, sistem membaca katalog model Gemini Web dan alat situs resmi dari tiap akun; setelah berjalan, `/v1/models` menjadi acuan. ID model dibuat dari nama tipe di menu situs resmi, deskripsi kegunaan di situs resmi menjadi `description`, dan model baru yang diterima akun akan otomatis dipublikasikan. ID model dapat diawali `models/` atau `google/`
* **Model Terbuka**: Pada halaman "Model" di panel admin, Anda dapat memilih satu per satu apakah model dibuka di API; penyimpanan akan menulisnya ke `.env` sebagai `HIDDEN_MODELS` dan langsung berlaku. Secara default, `gemini-canvas`, `gemini-guided-learning`, dan Gem bawaan Google (`predefined-gems`) disembunyikan, sedangkan Gem buatan sendiri, model biasa, dan model baru dari *upstream* terbuka secara default. Model yang disembunyikan tidak muncul di `/v1/models`, dan jika diminta akan mengembalikan 403 yang menjelaskan bahwa model telah dimatikan di pengaturan
* **Penggantian Nama Model**: Jika situs resmi mengganti nama model yang sama di posisi yang sama, ID lama tetap dapat digunakan dan diarahkan ke model yang sudah berganti nama; `/v1/models` mencantumkan tujuan ID lama melalui `alias_of`. Jika posisi yang sama diganti dengan model lain, ID model lama ikut dicabut bersama model lamanya. Catatan penggantian nama disimpan di `data/requests.db` dan tetap berlaku setelah *restart*; ID lama pada `MODEL_MAPPING`, `MODEL_ACCOUNTS`, dan `FIRST_EVENT_HEDGE_MODELS` juga tetap berfungsi
* **Tingkat Langganan**: Model yang hanya tersedia pada tingkat langganan lebih tinggi akan mengembalikan 403 dengan menyebutkan tingkat yang dibutuhkan dan tingkat akun saat ini
* **Field Katalog**: `available_account_count` adalah jumlah akun yang tersedia, `default` menandai model default, dan `thinking_levels` mencantumkan tingkat pemikiran yang dapat dipilih
* **Model Alat**: ID alat hanya muncul jika akun memiliki alat situs resmi terkait, dan dijalankan oleh model default resmi akun tersebut
* **Gambar**: ID gambar digunakan untuk pembuatan gambar dalam percakapan dan `/v1/images/*` (`n` mendukung 1 hingga 10 gambar); `size` dan `imageConfig.aspectRatio` mendukung 1:1, 9:16, 3:4, 4:3, 16:9, 2:3, 21:9, 1:8, dan 8:1 (gambar animasi `gemini-gif` dan `gemini-video-gif` disesuaikan ke 16:9 atau 9:16 di situs resmi)
* **Video**: `imageConfig.aspectRatio` pada ID video mendukung orientasi lanskap 16:9 dan potret 9:16
* **Riwayat Sesi**: Permintaan Task, Deep Research, GIF animasi, musik, dan video menggunakan sesi biasa; saat `GEMINI_SAVE_HISTORY=false` (default), sesi baru dari permintaan tersebut otomatis dihapus dari riwayat akun jika setelah pembuatan selesai lebih dari satu menit tidak ada kelanjutan atau saat layanan dihentikan (sesi Task juga menghapus catatan tugas terkait)
* **Deep Research**: Rencana dan progres riset dikembalikan sebagai konten pemikiran, sedangkan laporan dikembalikan sebagai teks utama; kutipan dalam laporan menyertakan sumber halaman web melalui field kutipan tiap protokol. Satu kali proses biasanya memakan waktu belasan menit, sehingga *timeout* permintaan klien perlu diatur lebih lama; `deep-research*` pada `/v1beta/interactions` diproksikan ke `gemini-deep-research` (versi web tidak memiliki tingkatan Deep Research Max tersendiri)
* **Kuota**: Jendela konteks, izin model, dan kuota ditentukan oleh paket dan wilayah akun; penggunaan akun dapat dilihat di halaman Akun pada panel admin
* **Token Usage**: Input teks, output yang terlihat, dan ringkasan pemikiran dihitung menggunakan tokenizer Gemini; pada endpoint penghitungan, gambar, audio, video, dan PDF diperkirakan sesuai aturan penghitungan Gemini API

## Mulai Cepat

### Persyaratan Sistem

* **Versi Desktop Windows**: Windows 10 atau lebih baru (64-bit); jendela menggunakan runtime WebView2 sistem; jika WebView2 tidak ada, layanan tetap berjalan dan panel admin dibuka di browser default
* **Versi Desktop macOS**: macOS 13 atau lebih baru, mendukung chip Apple dan Intel
* **Versi Desktop Linux**: x86_64 atau arm64, membutuhkan GTK 3 dan WebKitGTK 4.1: pada Ubuntu 22.04 jalankan terlebih dahulu `sudo apt install libwebkit2gtk-4.1-0`, sedangkan Ubuntu 24.04, Debian 12, dan sistem desktop yang lebih baru sudah menyertakannya
* **Versi CLI & Docker**: Tanpa dependensi tambahan
* **Menjalankan dari Sumber (*Source*)**: Go 1.27.4 atau lebih baru, Node.js 22.22+ atau 24+, pnpm

### Menjalankan Sekali Klik di Windows

Unduh paket rilis `windows-amd64.zip` dari [Releases](https://github.com/Mag1cFall/Gemini-Web2API/releases), ekstrak, lalu klik ganda `gemini-web2api.exe`:

* Panel admin terbuka di jendela desktop menggunakan runtime WebView2 sistem; saat jendela ditutup, aplikasi tetap berada di *tray*, dan menu *tray* dapat menyalin alamat API serta mengatur mulai otomatis saat *boot*
* Jendela berjalan di proses terpisah; jika jendela keluar karena eror, API dan *tray* tetap berjalan dan jendela dapat dibuka kembali dari *tray*
* Mengklik ganda `gemini-web2api.exe` kembali akan memunculkan jendela yang sedang berjalan
* Akun diimpor melalui halaman "Impor Akun" di panel admin dari Chrome lokal, browser *fingerprint*, Cookie, atau *pairing* jarak jauh
* `.env`, `auth/`, dan `data/` berada di folder yang sama dengan `gemini-web2api.exe`

Saat menjalankan perintah di cmd atau PowerShell, tulis `cmd /c start /wait gemini-web2api.exe <argumen>` agar baris perintah menunggu hingga program selesai:

```powershell
cmd /c start /wait gemini-web2api.exe --help
cmd /c start /wait gemini-web2api.exe setup --email "name@example.com"

```

### Versi Desktop macOS & Linux

Unduh versi desktop untuk sistem operasi Anda dari [Releases](https://github.com/Mag1cFall/Gemini-Web2API/releases):

| Sistem | Unduhan | Direktori Data |
| --- | --- | --- |
| macOS | `desktop-…-darwin-universal.tar.gz` | `~/Library/Application Support/Gemini-Web2API` |
| Linux | `desktop-…-linux-amd64.tar.gz` atau `desktop-…-linux-arm64.tar.gz` | `~/.config/Gemini-Web2API` |

* Semua versi desktop bersifat portabel: di macOS ekstrak lalu buka `Gemini-Web2API.app`; di Linux ekstrak lalu jalankan `gemini-web2api`, dan pada Ubuntu 22.04 instal `libwebkit2gtk-4.1-0` terlebih dahulu
* Aplikasi macOS menggunakan tanda tangan ad-hoc; jika pertama kali dibuka dan diblokir sistem, klik "Tetap Buka" (*Open Anyway*) di "Pengaturan Sistem → Privasi & Keamanan" (*System Settings → Privacy & Security*), atau jalankan `xattr -dr com.apple.quarantine Gemini-Web2API.app` di terminal lalu buka kembali
* Versi desktop membuka panel admin di dalam jendela; di macOS, saat jendela ditutup hanya menyisakan ikon *menu bar* dan ikon Dock disembunyikan, sedangkan klik ikon *menu bar* atau membuka aplikasi lagi akan memunculkan kembali jendela; di Linux, menutup jendela akan keluar dari aplikasi
* Menu *tray* dan *menu bar* dapat menyalin alamat API serta mengatur mulai otomatis saat *boot*, dan teks menu mengikuti bahasa antarmuka panel admin
* Akun diimpor melalui halaman "Impor Akun" di panel admin dari Chrome lokal, browser *fingerprint*, Cookie, atau *pairing* jarak jauh
* `.env`, `auth/`, dan `data/` berada di direktori data pada tabel di atas

### Menjalankan Secara Manual

Bangun *front-end* panel admin terlebih dahulu, lalu kompilasi programnya:

```bash
pnpm -C web install
pnpm -C web build
go build -tags nomsgpack -o gemini-web2api.exe ./cmd/gemini-web2api

```

Pada penggunaan pertama di Windows, jalankan konfigurasi interaktif untuk memilih dan mengimpor akun yang sudah login di Chrome lokal; cara impor lainnya lihat bagian berikutnya:

```powershell
.\gemini-web2api.exe setup

```

Untuk penggunaan sehari-hari, cukup jalankan:

```powershell
.\gemini-web2api.exe

```

Secara default, aplikasi membaca direktori `auth` dan mendengarkan di `127.0.0.1:8007`. Jika layanan sudah berjalan, impor akun melalui halaman "Impor Akun" di panel admin; jika direktori `auth` yang akan ditulis oleh `setup` sedang digunakan oleh layanan yang berjalan, `setup` akan keluar dan menampilkan pemberitahuan.

### Mengimpor Akun lewat Baris Perintah

`setup` menulis akun ke `auth/<akun>/storage-state.json` dan memverifikasi katalog model. Kemampuan perpanjangan sesi (*renewal*) tiap metode impor dapat dilihat di [Akun dan Status Login](https://www.google.com/search?q=%23akun-dan-status-login).

Menentukan langsung akun yang sudah login di Chrome lokal; jika satu Profile meloginkan beberapa akun Google, tiap akun akan terdaftar dan diimpor satu per satu:

```powershell
.\gemini-web2api.exe setup --email "name@example.com"

```

Menempelkan satu baris nilai dari field `Cookie` pada *request header* browser:

```powershell
.\gemini-web2api.exe setup --cookie "SAPISID=...; __Secure-1PSID=..."

```

File Playwright `storage-state.json`, JSON Cookie hasil ekspor ekstensi browser, dan file Netscape `cookies.txt` diimpor menggunakan `--cookie-file`, atau dapat ditempel, dipilih filenya, atau diseret ke kotak input di "Impor dari Cookie" pada panel admin; perintah Copy as cURL dari DevTools juga dapat langsung ditempel:

```powershell
.\gemini-web2api.exe setup --cookie-file storage-state.json

```

Mengimpor langsung dari browser yang mengaktifkan *remote debugging port* (Chromium CDP atau Firefox WebDriver BiDi, seperti browser *fingerprint*), hanya membaca Cookie Google; alamat mendukung `host:port`, `http(s)://`, atau `ws(s)://`:

```powershell
.\gemini-web2api.exe setup --cdp 127.0.0.1:9222

```

* Jika `--cookie`, `--cookie-file`, dan `--cdp` tidak menyertakan `--id`, nama akun dibuat otomatis berdasarkan email di halaman beranda
* `storage-state.json` yang berisi Cookie login `accounts.google.com` akan otomatis melengkapi `OSID` untuk `gemini.google.com` saat inisialisasi

Jika Cookie berasal dari browser yang meloginkan beberapa akun Google, gunakan `--authuser` untuk menentukan akun yang dipakai, dengan nilai `N` dari URL situs resmi `[gemini.google.com/u/N/app](https://gemini.google.com/u/N/app)` (default `0`); pada panel admin, impor browser *fingerprint* dan Cookie otomatis menampilkan akun yang login di dalamnya:

```powershell
.\gemini-web2api.exe setup --cookie-file cookies.txt --id account-name --authuser 1

```

> **Berikan satu salinan Cookie login hanya ke satu layanan**: Selama layanan berjalan, Cookie login (`__Secure-1PSIDTS`) dirotasi setiap 10 menit. Jika salinan sesi login yang sama digunakan bersamaan oleh layanan lain yang sedang berjalan, pihak lain akan terputus setelah rotasi. Migrasikan sesi, atau login terpisah untuk mendapatkan sesi independen sebelum diimpor.

Jika layanan di-*deploy* di server tanpa Chrome, buat token *pairing* di halaman "Impor Akun" pada panel admin, lalu jalankan perintah berikut di komputer yang sudah login Chrome untuk mengunggah akun ke server:

```powershell
.\gemini-web2api.exe setup --email "name@example.com" --remote https://example.com

```

* Token dibaca dari *standard input*
* Alamat non-lokal memerlukan HTTPS, atau dapat menggunakan `[http://127.0.0.1:8007](http://127.0.0.1:8007)` melalui *SSH tunnel* `ssh -L 8007:127.0.0.1:8007 <server>`
* Setelah akun hasil impor Chrome diunggah, `setup --remote` tetap berjalan di komputer asal untuk memperpanjang sesi secara berkala dan mengunggah sesi baru; jika jendela ditutup, lanjutkan kembali perpanjangan sesi dengan `setup --remote <alamat> --renew`

### Konfigurasi Opsional

Saat program dijalankan, `.env` di direktori saat ini otomatis dibaca; `setup` dan layanan harian menggunakan `PROXY` yang sama. Konfigurasi default dapat langsung digunakan; jika perlu penyesuaian, tulis `.env` dengan mengacu pada [`.env.example`](https://www.google.com/search?q=.env.example) di repositori.

```dotenv
# Default menggunakan Gemini Temporary Chat, tidak menulis ke riwayat situs resmi
GEMINI_SAVE_HISTORY=false

# Kunci akses 2API lokal, pisahkan beberapa key dengan koma
PROXY_API_KEY=

# Pool proksi, pisahkan beberapa proksi dengan koma, mendukung HTTP, HTTPS, SOCKS4, SOCKS5
PROXY=

```

### Docker

```bash
docker compose up -d

```

* `docker-compose.yml` menggunakan `ghcr.io/mag1cfall/gemini-web2api:latest`, dengan direktori data di-mount ke `./data` yang berisi `.env`, `auth/`, dan buku besar permintaan
* Atur `PROXY_API_KEY` saat port dibuka ke luar; untuk membuka panel admin dari luar kontainer diperlukan `ADMIN_AUTH_ENABLED=true` dan `ADMIN_PASSWORD`
* Impor akun menggunakan impor Cookie di panel admin, *pairing* jarak jauh, atau salin `auth/<akun>/` dari komputer lain ke `data/auth/`
* Setelah mengubah `data/.env`, jalankan `docker compose restart`; opsi konfigurasi yang ditulis pada `environment` di `docker-compose.yml` ditentukan oleh lingkungan kontainer dan tidak dapat diubah di halaman pengaturan
* Zona waktu kontainer default-nya UTC, sehingga waktu log dan rekap harian penggunaan mengikuti zona waktu kontainer; jika membutuhkan zona waktu lokal, tambahkan nama zona waktu seperti `TZ: Asia/Shanghai` pada `environment` di `docker-compose.yml`

## Akun dan Status Login

* **Impor Chrome**: `setup` memindai akun Chrome lokal dan menjalankan sementara proses Chrome terpisah untuk membaca kunci utama App-Bound, sementara jendela dan Profile Chrome yang ada tetap tidak berubah; saat impor, materi perpanjangan OAuth yang dibutuhkan setelah browser keluar serta parameter sesi terikat perangkat disimpan, sehingga akun dapat diperpanjang otomatis saat status login kedaluwarsa
* **Impor Browser *Fingerprint***: Terhubung ke browser berbasis Chromium atau Firefox yang mengaktifkan *remote debugging port* dan hanya membaca Cookie Google; dapat dipakai selama Cookie yang ada masih berlaku, tidak memiliki kemampuan perpanjangan OAuth, dan perlu diimpor ulang setelah kedaluwarsa
* **Impor Cookie**: Dapat dipakai selama Cookie yang ada masih berlaku, tidak memiliki kemampuan perpanjangan OAuth, dan perlu diimpor ulang setelah kedaluwarsa
* **Rotasi Cookie**: Selama layanan berjalan, Cookie login tiap akun dirotasi setiap 10 menit seperti pada Gemini Web; akun hasil impor Chrome juga menyegarkan sesi terikat perangkat menggunakan kunci perangkat lokal sebelum Cookie terikat perangkat kedaluwarsa. Cookie yang berubah pada respons ditulis kembali ke `auth/<akun>/storage-state.json` dan langsung dipakai ulang setelah *restart*
* **Linux & macOS**: Dapat menggunakan direktori `auth` yang sudah dibuat. Akun dengan `storage-state.json` yang memiliki `wrappedBindingKey` (materi perpanjangan terikat pada perangkat asal) dapat dipakai selama Cookie yang ada masih berlaku dan dapat terus diperpanjang oleh perangkat Windows asal melalui `setup --remote`; akun hasil impor Chrome lainnya akan diperpanjang otomatis di sistem operasi mana pun

## Proksi

`PROXY` adalah pool proksi dengan beberapa proksi dipisahkan koma, misalnya `PROXY=socks5://127.0.0.1:1080,[http://user:pass@10.0.0.2:7890](http://user:pass@10.0.0.2:7890)`, mendukung `http`, `https`, `socks4`, `socks4a`, `socks5`, dan `socks5h`. Di panel admin, edit per baris di "Pengaturan → Layanan → Proksi Keluar" (*Outgoing Proxy*) dan simpan agar berlaku.

* **Alokasi**: Akun tanpa proksi tetap dan sesi tamu masing-masing diikat ke satu proksi dan terus menggunakannya; akun baru dialokasikan ke proksi yang dipakai paling sedikit akun, dan jika jumlah akunnya sama akan dipilih yang posisinya lebih awal di daftar; saat daftar proksi berubah, penyeimbangan ulang dilakukan dengan perubahan ikatan seminimal mungkin
* **Pemeriksaan**: Saat layanan dimulai, setiap 5 menit, saat koneksi akun gagal, dan saat tombol "Periksa Sekarang" diklik di panel admin, sistem meminta halaman beranda Gemini melalui tiap proksi; proksi yang diblokir halaman verifikasi manusia (*CAPTCHA*) Google dinonaktifkan selama 2 jam dan dilewati pemeriksaannya selama masa nonaktif tersebut
* **Failover**: Akun pada proksi yang tidak tersedia akan diikat ulang ke proksi yang tersedia dan diinisialisasi ulang; jika seluruh proksi tidak tersedia, akun tetap memakai proksi semula
* **Status**: Kartu pool proksi di halaman pengaturan menampilkan status tiap proksi, latensi, serta akun yang menggunakannya
* **Proksi Sistem**: Jika `PROXY` kosong, sistem menggunakan variabel lingkungan `HTTPS_PROXY`; jika belum diatur, di Windows akan memakai pengaturan proksi sistem (jika dipisah per protokol, diambil berurutan https, http, lalu socks, dengan socks sebagai SOCKS4); jika semuanya tidak ada, koneksi dilakukan secara langsung (*direct*)

Akun juga dapat diatur ke proksi tetap yang diprioritaskan di atas pool proksi, dan mengisi `direct` berarti akun tersebut terhubung langsung. Atur melalui "Ubah Proksi" di halaman Akun pada panel admin, atau tentukan saat impor:

```powershell
.\gemini-web2api.exe setup --email "name@example.com" --proxy "socks5://127.0.0.1:1080"

```

Proksi yang diisi pada `setup --proxy` dan saat impor di panel admin ditulis ke `geminiWeb2api.proxy` pada file autentikasi akun `auth/<akun>/storage-state.json`; jika dikosongkan, permintaan impor dikirim melalui salah satu proksi di `PROXY`, sedangkan saat berjalan akun dialokasikan dari pool proksi. *Exit* proksi harus berada di wilayah yang didukung Gemini.

## Endpoint API

### Kompatibel dengan OpenAI

```text
POST   /v1/chat/completions
POST   /v1/completions
POST   /v1/responses
GET    /v1/responses/{id}
DELETE /v1/responses/{id}
GET    /v1/responses/{id}/input_items
POST   /v1/responses/{id}/cancel
POST   /v1/responses/input_tokens
POST   /v1/responses/compact
POST   /v1/images/generations
POST   /v1/images/edits
POST   /v1/audio/speech
POST   /v1/audio/transcriptions
POST   /v1/audio/translations
POST   /v1/videos
GET    /v1/videos
GET    /v1/videos/{id}
GET    /v1/videos/{id}/content
DELETE /v1/videos/{id}
POST   /v1/videos/{id}/remix
POST   /v1/videos/extensions
POST   /v1/files
GET    /v1/files
GET    /v1/files/{id}
GET    /v1/files/{id}/content
DELETE /v1/files/{id}
GET    /v1/models

```

* **Responses**: Secara default disimpan di `data/requests.db` selama 30 hari, dapat dibaca, didaftar inputnya, dan dihapus; `store: false` tidak menyimpannya; `background: true` langsung mengembalikan `queued`, lalu dapat di-*poll* atau dibatalkan
* **Kelanjutan Sesi (*Continuation*)**:
* Secara default, tiap permintaan membuat sesi web baru dan mengirim seluruh percakapan: `previous_response_id` pada Responses melengkapi konteks sebelumnya dari rantai respons yang tersimpan, dan mengembalikan 404 jika respons yang dituju tidak tersimpan; `conversation` melengkapi konteks sebelumnya dari respons tersimpan dengan ID tersebut, atau memulai percakapan baru jika belum ada respons tersimpan; field kelanjutan lainnya (`previous_response_id` dan ID sesi pada Chat, Anthropic, dan Gemini, serta header `X-Conversation-ID`) mengembalikan 400
* Saat `GEMINI_CONTINUE_SESSION=true` (eksperimental), percakapan multi-giliran melanjutkan sesi web pada giliran sebelumnya dengan hanya mengirim pesan baru, dan respons menyertakan ID sesi: `previous_response_id` dan ID sesi tetap dapat dilanjutkan dalam `SESSION_TTL` setelah layanan *restart*, sedangkan klien yang mengirim seluruh riwayat tiap giliran akan melanjutkan sesi web yang sama jika riwayatnya cocok dengan jawaban giliran sebelumnya


* **File**: File yang diunggah disimpan di `data/files/` dan direferensikan dengan `file_id` pada permintaan generasi; `expires_after` mengatur waktu kedaluwarsa sesuai aturan OpenAI, dan file dengan `purpose=batch` dihapus setelah 30 hari secara default; jika total ukuran file melebihi 4 GiB, file dihapus mulai dari yang paling awal
* **Pembacaan Suara (*Speech*)**: `/v1/audio/speech` menggunakan fitur pembacaan jawaban di situs resmi dan menghasilkan mp3, opus, wav, flac, atau pcm; `voice` dan `speed` tidak berpengaruh
* **Transkripsi & Terjemahan**: Dikerjakan oleh model percakapan yang dipilih
* **Video**:
* `/v1/videos` menggunakan `gemini-video`, dengan `input_reference` (`image_url` atau `file_id`) pada permintaan JSON sebagai *frame* awal
* Video dan *thumbnail* yang dihasilkan disimpan selama 48 jam, dan `expires_at` pada objek video menunjukkan waktu kedaluwarsanya
* `remix` dan `extensions` melanjutkan pembuatan di dalam sesi web dari video selesai yang dihasilkan oleh layanan ini; hasil `extensions` berupa video utuh hasil penyambungan, dengan `seconds` sebagai durasi aktualnya


* **Kemampuan yang Tidak Ada di Situs Resmi**: Endpoint Embeddings, Moderations, dan Realtime mengembalikan 404 `model_not_found`

### Kompatibel dengan Claude

```text
POST   /v1/messages
POST   /v1/messages/count_tokens
POST   /v1/files
GET    /v1/files
GET    /v1/files/{id}
DELETE /v1/files/{id}
GET    /v1/models

```

Permintaan `/v1/files` dengan header `anthropic-version` atau `anthropic-beta` dikembalikan sesuai Anthropic Files API dan direferensikan di pesan melalui `source.file_id`.

`/v1/messages` mendukung `clear_tool_uses_20250919`, `clear_thinking_20251015`, dan `compact_20260112` pada `context_management`; saat dikompresi, model yang sama membuat ringkasan dan menggantikan seluruh riwayat.

### Kompatibel dengan Gemini

```text
POST   /v1beta/models/{model}:generateContent
POST   /v1beta/models/{model}:streamGenerateContent?alt=sse
POST   /v1beta/models/{model}:countTokens
POST   /v1beta/models/{model}:predictLongRunning
GET    /v1beta/operations/{id}
POST   /v1beta/interactions
GET    /v1beta/interactions/{id}
DELETE /v1beta/interactions/{id}
POST   /v1beta/interactions/{id}/cancel
POST   /v1beta/cachedContents
GET    /v1beta/cachedContents
GET    /v1beta/cachedContents/{name}
PATCH  /v1beta/cachedContents/{name}
DELETE /v1beta/cachedContents/{name}
POST   /upload/v1beta/files
GET    /v1beta/files
GET    /v1beta/files/{name}
DELETE /v1beta/files/{name}
GET    /v1beta/models

```

Path seperti `/v1/models/{model}:generateContent` sama dengan `/v1beta` (path default google-genai 3.x), sedangkan `GET /v1/models` dan `/v1/files` dikembalikan dalam format Gemini ketika menyertakan `x-goog-api-key` atau `?key=` tanpa `Authorization`.

Interactions disimpan di `data/requests.db` selama 30 hari seperti Responses, berjalan di latar belakang saat `background: true`, serta dapat diambil secara *streaming*, dibatalkan, dan dihapus. `cachedContents` disimpan di memori layanan dengan masa berlaku default 1 jam dan dikosongkan saat layanan *restart*; permintaan generasi dan penghitungan merujuknya melalui `cachedContent`.

Jika `streamGenerateContent` tidak menyertakan `alt=sse`, sistem mengembalikan array JSON. File yang diunggah direferensikan melalui `fileData.fileUri`, dan tautan YouTube membaca konten video sesuai situs resmi. `predictLongRunning` menggunakan `gemini-video`.

[Antigravity CLI](https://antigravity.google/docs/install?tab=cli) (`agy`) menggunakan antarmuka Gemini. Tulis `{"modelProvider": "gemini"}` ke `~/.gemini/antigravity-cli/settings.json`, atur variabel lingkungan berikut lalu jalankan `agy`, dan pilih model di dalam agy menggunakan `/model`:

```powershell
$env:GEMINI_API_KEY = "<PROXY_API_KEY>"
$env:GOOGLE_GEMINI_BASE_URL = "http://127.0.0.1:8007"
agy

```

### MCP

```text
POST   /mcp

```

Klien MCP terhubung ke `[http://127.0.0.1:8007/mcp](http://127.0.0.1:8007/mcp)` melalui Streamable HTTP dengan cara autentikasi yang sama seperti API. Alat yang tersedia: `web_search` (menjawab setelah pencarian Google dan mencantumkan sumber), `generate_image` (membuat atau mengubah gambar), `generate_music`, `create_video_task` dan `get_video_status`, serta `start_deep_research` dan `get_deep_research`; parameter `model` pada tiap alat dapat memilih model yang sesuai fungsinya dari katalog model; dua alat Deep Research akan menunggu hingga laporan selesai sebelum kembali jika dipanggil dengan `progressToken`, sambil mengirimkan notifikasi progres selama proses berlangsung.

### Status Layanan

```text
GET  /readyz

```

### Autentikasi & Penentuan Akun

Autentikasi mendukung `Authorization: Bearer xxx`, `?key=xxx`, `x-goog-api-key`, dan `x-api-key`. Jika `PROXY_API_KEY` belum diatur, di browser hanya halaman yang dibuka dari alamat lokal yang dapat memanggil antarmuka; halaman dari situs web lain memerlukan kunci yang diatur di layanan dan disertakan pada permintaan.

Header `X-Gemini-Web2API-Account: <ID akun>` menentukan agar permintaan ini hanya diproses oleh akun tersebut (ID akun adalah ID yang tampil di halaman "Semua Akun" pada panel admin), dengan irisan terhadap akun yang diizinkan oleh API key: jika akun tidak ada akan mengembalikan 400, jika di luar jangkauan API key akan mengembalikan 403, dan jika akun sedang *cool down* atau tidak tersedia akan mengembalikan eror yang menjelaskan alasannya.

### Panel Admin

Buka `[http://127.0.0.1:8007/](http://127.0.0.1:8007/)` di browser untuk masuk ke panel admin, yang menggunakan antarmuka `/api/*`.

* **Integrasi**: Halaman "Integrasi" menampilkan *base URL* untuk ketiga protokol serta konfigurasi siap pakai untuk Claude Code, Codex, OpenCode, OpenClaw, omp, Magpie, Cherry Studio, SillyTavern, dan curl berdasarkan model yang dipilih, sekaligus instruksi integrasi yang dapat langsung disalin ke agen AI seperti Claude Code atau Codex; "Uji Konektivitas" membaca daftar model dengan API key yang dipilih dan mengirim satu permintaan terpendek ke model terpilih, menampilkan hasil, durasi, dan alasan eror per baris
* **Impor Akun**: Mendukung impor dari Chrome lokal, browser *fingerprint* yang mengaktifkan *remote debugging port* (otomatis memindai port lokal atau mengisi alamat manual, kompatibel dengan Chromium CDP dan Firefox WebDriver BiDi, hanya membaca Cookie Google), menempelkan Cookie, atau *pairing* jarak jauh; pada impor browser *fingerprint* dan Cookie, akun yang login di dalamnya terdeteksi otomatis dan dapat dicentang untuk diimpor; proses impor berjalan di latar belakang server dan berlanjut meskipun halaman ditinggalkan, dengan menampilkan progres dan alasan gagal tiap akun di halaman; saat akun yang sudah diimpor diimpor ulang, status nonaktifnya tetap dipertahankan, dan jika kolom proksi dibiarkan kosong maka proksi tetap yang lama tetap dipertahankan
* **Pemanasan (*Warm-up*)**: Tombol "Pemanasan" di halaman "Semua Akun" mengirim satu permintaan generasi minimum ke tiap akun dan model yang dipilih, menampilkan hasil, durasi, dan alasan gagal per baris, serta mencatat permintaan ke riwayat permintaan; akun yang dinonaktifkan juga dapat dipanaskan dan tetap nonaktif setelahnya
* **Port Listener**: Jika port yang dikonfigurasi jatuh ke rentang port terpesan sistem Windows (Hyper-V, WSL2, Docker), layanan akan beralih ke port tersedia pertama setelahnya, dan bagian atas panel admin menampilkan alamat aktualnya
* **Akses Jarak Jauh**: Secara default hanya menerima akses lokal; setelah mengatur `ADMIN_AUTH_ENABLED=true` dan `ADMIN_PASSWORD` serta mengarahkan `LISTEN_ADDR` ke alamat yang dapat diakses dari luar, Anda dapat login dari perangkat lain; jika login dari klien yang sama gagal 5 kali berturut-turut, dalam 60 detik login-nya akan mengembalikan 429 beserta `Retry-After`
* **Reverse Proxy**: Proksi perlu meneruskan header `Host` asli dari permintaan browser ke layanan dan meneruskan alamat klien melalui `X-Forwarded-For`; alamat klien yang diteruskan oleh *reverse proxy* lokal dipakai untuk penentuan akses lokal, pembatasan laju login, dan pencatatan permintaan. Layanan juga dapat dipasang di bawah *sub-path*, dengan panel admin dibuka dari *sub-path* tersebut dan *Base URL* klien menyertakan awalan yang sama; setelah proksi mendeklarasikan *sub-path* dengan `X-Forwarded-Prefix`, URL file, URL unduh video, dan URL unggah akan menyertakan awalan tersebut. Contoh nginx:
```nginx
location /gemini/ {
    proxy_pass http://127.0.0.1:8007/;
    proxy_set_header Host $http_host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Prefix /gemini;
    proxy_buffering off;
}

```


* **Pemberlakuan Pengaturan**:
* Perubahan konfigurasi di halaman pengaturan ditulis kembali ke `.env`, dan item yang nilainya sama dengan default dihapus dari `.env`
* Alamat *listener*, jalur autentikasi, dan format log berlaku setelah *restart*, sedangkan sisanya langsung berlaku
* Item di `.env` yang nilainya tidak valid dijalankan dengan nilai default dan dicantumkan di bagian atas halaman pengaturan
* Item yang ditentukan oleh variabel lingkungan proses atau `--auth` / `--listen` ditandai sumbernya di halaman pengaturan dan tidak dapat diubah


* **Pembaruan Online**:
* Halaman "Tentang" menampilkan versi rilis terbaru dan catatan pembaruan di GitHub; setelah dikonfirmasi pada versi CLI dan desktop, sistem mengunduh paket rilis untuk platform saat ini, mengganti *executable*, dan *restart* ke versi baru sambil menampilkan progres unduhan, lalu menghapus file lama yang digantikan saat versi baru berjalan
* Pengunduhan dilakukan melalui proksi pertama di `PROXY`, atau menggunakan proksi sistem jika tidak diatur
* Deployment Docker diperbarui mengikuti pembaruan *image*



## Contoh Penggunaan

```bash
curl http://127.0.0.1:8007/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "ID model yang didapat dari /v1/models",
    "messages": [{"role": "user", "content": "Hello"}],
    "reasoning_effort": "medium",
    "stream": true
  }'

```

*Base URL* untuk OpenAI SDK menggunakan `[http://127.0.0.1:8007/v1](http://127.0.0.1:8007/v1)`; Claude dan Google GenAI SDK menggunakan `[http://127.0.0.1:8007](http://127.0.0.1:8007)`. Konfigurasi untuk klien populer dapat disalin di halaman "Integrasi" pada panel admin.

## Variabel Lingkungan

| Variabel | Keterangan | Default |
| --- | --- | --- |
| `GEMINI_SAVE_HISTORY` | Apakah menulis ke riwayat situs resmi Gemini | `false` |
| `GEMINI_CONTINUE_SESSION` | Pada percakapan multi-giliran, melanjutkan sesi situs resmi Gemini dari giliran sebelumnya dengan hanya mengirim pesan baru (eksperimental) | `false` |
| `NONSTREAM_KEEPALIVE` | Menulis satu karakter baris baru setiap 10 detik saat permintaan non-streaming menunggu hasil | `true` |
| `FAKE_STREAM` | Mengumpulkan hasil lengkap terlebih dahulu lalu mengeluarkannya secara streaming | `false` |
| `GEMINI_AUTH_STATES` | File atau direktori autentikasi, pisahkan beberapa path dengan koma | `auth` |
| `LISTEN_ADDR` | Alamat *listener* layanan | `127.0.0.1:8007` |
| `OPEN_UI` | Apakah versi CLI membuka halaman admin di browser sistem setelah start (`true` atau `false`, `--open-ui` eksplisit diprioritaskan) | Belum diatur (dibuka jika tanpa argumen start) |
| `PROXY_API_KEY` | Kunci akses 2API lokal, pisahkan beberapa key dengan koma | Kosong |
| `PROXY` | Pool proksi, pisahkan beberapa proksi dengan koma | Kosong |
| `MODEL_MAPPING` | Pemetaan nama model eksternal ke ID model saat ini | Kosong |
| `HIDDEN_MODELS` | ID model yang tidak dibuka di API (dipisahkan koma, `predefined-gems` berarti semua Gem bawaan Google; jika dikosongkan maka semua terbuka) | `gemini-canvas,gemini-guided-learning,predefined-gems` |
| `ACCOUNT_COOLDOWN` | Waktu *cool down* setelah akun gagal; pembatasan laju *upstream* berlipat ganda mulai dari 1 menit hingga maksimal 10 menit | `2m` |
| `SESSION_TTL` | Masa hidup status sesi eksplisit | `30m` |
| `INIT_TIMEOUT` | *Timeout* inisialisasi saat start per akun | `20s` |
| `PER_ACCOUNT_CONCURRENCY` | Jumlah permintaan *upstream* bersamaan per akun; permintaan yang menunggu output pertama *upstream* genap 1 menit akan melepas slot, maksimal satu permintaan dilepas per akun pada saat bersamaan | `1` |
| `ROUTING_STRATEGY` | Strategi penjadwalan untuk permintaan tanpa sesi | `round-robin` |
| `LOG_LEVEL` | Level log: `debug`, `info`, `warn`, `error` | `info` |
| `LOG_FORMAT` | Format log konsol: `text` atau `json` | `text` |
| `REQUEST_BODY_LOG` | Apakah menyimpan 1000 *request* dan *response body* terakhir di buku besar permintaan | `false` |
| `LOG_FILE` | Menulis log juga ke `data/logs/gemini-web2api.log`, rotasi per 10 MB per file | `true` |
| `LOG_MAX_TOTAL_MB` | Batas total ukuran direktori log (MB); jika terlampaui, file terlama dihapus, minimal 20 | `500` |
| `ADMIN_AUTH_ENABLED` | Login panel admin | `false` |
| `ADMIN_USERNAME` | Username panel admin | `admin` |
| `ADMIN_PASSWORD` | Password panel admin | Kosong |
| `API_KEY_ACCOUNTS` | Akun yang diizinkan untuk tiap API key, format `key:akun|akun`, pisahkan beberapa item dengan koma | Kosong |
| `ACCOUNT_ORDER` | Urutan ID akun yang dipakai terlebih dahulu pada `fill-first` di antara akun dengan jendela konteks yang sama, pisahkan dengan koma | Kosong |
| `MODEL_ACCOUNTS` | Akun yang tersedia untuk tiap model, format `ID model:akun|akun`, pisahkan beberapa item dengan koma | Kosong |
| `FIRST_EVENT_HEDGE` | Permintaan cadangan output pertama: `auto`, jumlah detik tunggu, atau `off` | `off` |
| `FIRST_EVENT_HEDGE_MODELS` | ID model yang memicu permintaan cadangan output pertama, pisahkan dengan koma | `gemini-4-carbon` |
| `FIRST_EVENT_TIMEOUT` | Waktu tunggu maksimum tiap percobaan sejak mendapat akun hingga event *upstream* pertama; jika habis, dibatalkan dan ganti akun: `off` atau bilangan bulat positif detik | `off` |
| `MAX_ACCOUNT_SWITCHES` | Batas maksimum ganti akun per permintaan saat *upstream* mengembalikan eror non-kuota seperti 5xx atau terputusnya stream; `0` berarti tanpa ganti akun | Kosong (tiap akun tersedia dicoba sekali) |
| `MAX_QUOTA_SWITCHES` | Batas pergantian akun dalam satu permintaan akibat kuota habis atau pembatasan laju (429): `off` berarti tak terbatas, `0` tanpa ganti akun, atau bilangan bulat positif | `off` |
| `ACCOUNT_SWITCH_INTERVAL` | Jeda tunggu minimum dalam detik sejak kegagalan terakhir sebelum beralih ke akun berikutnya dalam satu permintaan: `off` atau bilangan bulat positif detik | `off` |

* Format `MODEL_MAPPING` adalah `alias:ID model`, dipisahkan koma untuk beberapa item
* Akun yang gagal inisialisasi saat start akan dicoba ulang dengan interval `ACCOUNT_COOLDOWN`
* Saat `ROUTING_STRATEGY` bernilai `round-robin`, alokasi bergiliran antar akun dimulai dari posisi acak; saat bernilai `fill-first`, prioritas diberikan pada akun kosong yang berada di urutan awal: mendahulukan akun dengan jendela konteks terbesar, lalu untuk jendela konteks yang sama diurutkan sesuai `ACCOUNT_ORDER`, dan akun yang tidak tercantum ditempatkan setelahnya sesuai urutan impor
* Key yang tidak tercantum di `API_KEY_ACCOUNTS` dapat memakai semua akun, sedangkan key yang tercantum hanya memakai akun yang ditentukan dan tidak menggunakan sesi tamu
* Model yang tidak tercantum di `MODEL_ACCOUNTS` dapat memakai semua akun, sedangkan model yang tercantum hanya memilih akun dari daftar yang ditentukan dan berlaku bersamaan dengan `API_KEY_ACCOUNTS`; dapat juga dicentang di detail model pada halaman "Model" di panel admin
* `MAX_ACCOUNT_SWITCHES` tidak menghitung kuota habis dan pembatasan laju (yang dikontrol terpisah oleh `MAX_QUOTA_SWITCHES`, default-nya tak terbatas); setelah batas ganti akun habis, stream terputus dan 5xx sebelum output pertama masih dapat digenerasi ulang maksimal 3 kali pada akun yang sama
* `ACCOUNT_SWITCH_INTERVAL` hanya berlaku sebelum beralih ke akun lain; jika klien terputus selama masa tunggu maka proses berakhir, dan generasi ulang pada akun yang sama tidak menunggu
* `FIRST_EVENT_HEDGE` mengirimkan permintaan yang sama menggunakan akun kosong lain ketika permintaan awal belum juga menghasilkan output pertama, lalu memakai yang kembali lebih dulu; `auto` memicunya berdasarkan p95 waktu tunggu output pertama tiap model dalam 24 jam terakhir
* `FIRST_EVENT_TIMEOUT` menghitung waktu secara independen sejak mendapat akun pada tiap percobaan dan berhenti begitu event konten pertama diterima; jika habis, percobaan dibatalkan dan ganti akun (dihitung ke `MAX_ACCOUNT_SWITCHES`, tanpa mendinginkan akun), lalu mengembalikan 504 jika tidak ada akun pengganti atau batas ganti akun habis; tidak berlaku untuk permintaan latar belakang `background: true`, dan jika diaktifkan bersamaan dengan `FIRST_EVENT_HEDGE` maka permintaan awal dan permintaan cadangan dihitung masing-masing (disarankan lebih besar dari detik tunggu permintaan cadangan)

Argumen baris perintah `--auth` dan `--listen` dapat menimpa path autentikasi dan alamat *listener*; `--open-ui` diprioritaskan di atas `OPEN_UI` untuk mengatur apakah panel admin dibuka di browser saat start, dan jika keduanya tidak diatur maka start tanpa argumen akan membukanya secara default.

## Dokumentasi Lengkap

* [Pengembangan dan Kontribusi](https://www.google.com/search?q=docs/development.md)
* [Referensi Protokol Gemini Web](https://www.google.com/search?q=docs/protocol.md)
* [Pengambilan Data Situs Resmi dan Penyelarasan Ulang](https://www.google.com/search?q=docs/upstream.md)
* [Log Operasional dan Buku Besar Permintaan](https://www.google.com/search?q=docs/logging.md)

## 📈 Star History

[
