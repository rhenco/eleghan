# ELEGAN — Nu Eleh Digantian

Aplikasi web sederhana untuk mencatat skor game kartu **ELEGAN** (4 pemain).
Tidak perlu lagi menghitung manual di kertas: cukup isi jumlah kartu yang tersisa, poin dihitung dan dijumlahkan otomatis.

- Tanpa login, tanpa database, tanpa install aplikasi.
- Bisa dipakai di HP maupun laptop, cukup lewat browser (Chrome, Safari, dll).
- Gratis.

---

## Daftar Isi

1. [Aturan skor singkat](#1-aturan-skor-singkat)
2. [Cara membuka aplikasi](#2-cara-membuka-aplikasi)
3. [Cara pakai, langkah per langkah](#3-cara-pakai-langkah-per-langkah)
4. [Contoh hitungan](#4-contoh-hitungan)
5. [Pertanyaan yang sering muncul](#5-pertanyaan-yang-sering-muncul)
6. [Memasang aplikasi sendiri (opsional)](#6-memasang-aplikasi-sendiri-opsional)
7. [Mengubah aturan (batas poin, nilai kartu)](#7-mengubah-aturan-batas-poin-nilai-kartu)
8. [Isi folder](#8-isi-folder)

---

## 1. Aturan skor singkat

| Hal | Aturan |
|---|---|
| Jumlah pemain | 4 orang per sesi |
| Yang dihitung | Kartu yang **masih tersisa di tangan** saat putaran selesai |
| Kartu angka | **5 poin** per kartu |
| Kartu gambar | **10 poin** per kartu |
| Akumulasi | Poin tiap putaran **dijumlahkan** ke total pemain |
| Game selesai | Saat ada pemain yang totalnya mencapai **500 poin** atau lebih |
| Yang kalah | Pemain dengan poin **terbesar** (yang tembus 500) — *digantian* |
| Yang menang | Pemain dengan poin **terkecil** |
| Game berikutnya | Semua poin kembali ke **0** |

Intinya: **makin kecil poin, makin bagus.**

---

## 2. Cara membuka aplikasi

Pilih salah satu:

**Cara A — lewat link (paling mudah)**
Buka link aplikasi yang dibagikan pemilik aplikasi di browser HP atau laptop. Selesai.

> Tips di HP: buka menu browser (titik tiga) → **Tambahkan ke layar utama**, supaya aplikasi bisa dibuka seperti aplikasi biasa.

**Cara B — langsung dari file (tanpa internet)**
1. Unduh/salin folder ini ke laptop.
2. Klik dua kali file **`index.html`**.
3. Aplikasi terbuka di browser. Tidak perlu install apa pun.

---

## 3. Cara pakai, langkah per langkah

### Langkah 1 — Isi nama pemain

1. Di bagian atas ada 4 kotak skor bertuliskan `Pemain A`, `Pemain B`, `Pemain C`, `Pemain D`.
2. Ketuk tulisan nama di salah satu kotak.
3. Ketik nama pemainnya (maksimal 14 huruf).
4. Ulangi untuk ketiga pemain lainnya.

Nama bisa diganti kapan saja, poinnya tidak ikut berubah.

### Langkah 2 — Main satu putaran

Main kartunya seperti biasa sampai putaran selesai.

### Langkah 3 — Isi sisa kartu tiap pemain

Di bagian **"Putaran 1 — sisa kartu"**, setiap pemain punya dua isian:

- **Kartu angka × 5** → isi jumlah kartu angka yang masih dipegang.
- **Kartu gambar × 10** → isi jumlah kartu gambar yang masih dipegang.

Cara mengisinya:

1. Tekan tombol **+** untuk menambah 1 kartu, tombol **−** untuk mengurangi.
2. Atau ketuk angkanya lalu ketik langsung jumlahnya.
3. Di kanan nama pemain muncul tulisan seperti `+25 poin` — itu poin pemain tersebut untuk putaran ini. Cocokkan dulu sebelum menyimpan.
4. Pemain yang kartunya **habis** (pemenang putaran) biarkan **0** dua-duanya.

> Yang diisi adalah **jumlah kartu**, bukan poinnya. Aplikasi yang mengalikan.

### Langkah 4 — Simpan putaran

1. Tekan tombol kuning **Simpan Putaran**.
2. Total di kotak skor atas langsung bertambah.
3. Isian kembali ke 0, dan judulnya berubah menjadi **"Putaran 2"**, siap untuk putaran berikutnya.

Kalau semua isian masih 0, putaran tidak akan tersimpan dan muncul peringatan merah.

### Langkah 5 — Ulangi tiap putaran

Ulangi Langkah 2 sampai 4 untuk setiap putaran. Yang bisa dilihat selama main:

- **Angka besar** di kotak skor = total poin pemain saat ini.
- **Garis kuning** di bawahnya = seberapa dekat pemain itu ke 500.
- Tulisan hijau **TERKECIL** = pemain yang sedang memimpin (poin paling sedikit).
- **Riwayat Putaran** di bagian bawah = tabel semua putaran. Angka besar adalah total berjalan, angka kecil di bawahnya (misal `+25`) adalah poin putaran itu. Putaran terbaru ada di baris paling atas.

### Langkah 6 — Game selesai

Begitu ada pemain yang totalnya **500 atau lebih**:

1. Muncul kotak kuning **"Game Selesai!"** berisi siapa yang kalah dan siapa yang menang.
2. Kotak skor pemain yang kalah berubah merah dengan tulisan **KALAH — DIGANTIAN**.
3. Kotak skor pemain dengan poin terkecil bertuliskan **MENANG**.
4. Bagian isian putaran disembunyikan, jadi tidak bisa menambah putaran lagi.

### Langkah 7 — Mulai game baru

1. Tekan tombol **Game Baru (mulai dari 0)**.
2. Semua poin dan riwayat kembali ke 0. Nama pemain tetap.
3. Kalau pemain yang kalah diganti orang lain, ketuk namanya di kotak skor lalu ketik nama pemain pengganti.

### Kalau salah input

| Masalah | Cara memperbaiki |
|---|---|
| Salah isi, **belum** menekan Simpan | Betulkan saja angkanya dengan tombol **+ / −** |
| Salah isi, **sudah** menekan Simpan | Tekan **↩ Batalkan putaran terakhir** → pilih OK → isi ulang putaran itu |
| Salah beberapa putaran ke belakang | Tekan **Batalkan putaran terakhir** berulang kali (satu tekan = mundur satu putaran) |
| Mau mengulang dari awal | Tekan **Reset game** → pilih OK. Semua poin jadi 0, nama tetap |

---

## 4. Contoh hitungan

**Putaran 1** — sisa kartu di tangan:

| Pemain | Kartu angka | Kartu gambar | Hitungan | Poin |
|---|---|---|---|---|
| A | 2 | 0 | 2×5 | **10** |
| B | 1 | 0 | 1×5 | **5** |
| C | 2 | 1 | 2×5 + 1×10 | **20** |
| D | 4 | 5 | 4×5 + 5×10 | **70** |

**Putaran 2** — misalnya A dapat 15, B dapat 0, C dapat 30, D dapat 25:

| Pemain | Setelah putaran 1 | Putaran 2 | Total |
|---|---|---|---|
| A | 10 | +15 | **25** |
| B | 5 | +0 | **5** |
| C | 20 | +30 | **50** |
| D | 70 | +25 | **95** |

Begitu seterusnya sampai ada yang tembus 500. Misalnya D mencapai 510 lebih dulu, dan saat itu B punya total terkecil → **D kalah (digantian), B menang.**

---

## 5. Pertanyaan yang sering muncul

**Apakah perlu internet?**
Hanya untuk membuka link pertama kali. Kalau dibuka dari file `index.html`, tidak perlu internet sama sekali.

**Kalau halaman tertutup atau ter-refresh, apakah skor hilang?**
Tidak. Skor game yang sedang berjalan disimpan sementara di browser perangkat itu, jadi akan muncul lagi saat dibuka. Skor baru terhapus saat menekan **Reset game** atau **Game Baru**.

**Apakah skor bisa dilihat dari HP lain?**
Tidak. Skor hanya ada di perangkat yang dipakai mencatat. Jadi cukup **satu orang** yang jadi pencatat.

**Apakah ada riwayat game-game sebelumnya?**
Tidak ada. Aplikasi ini sengaja dibuat hanya untuk satu game; setelah reset, data lama hilang.

**Kalau dua pemain sama-sama tembus 500 di putaran yang sama?**
Yang kalah adalah yang poinnya paling besar. Kalau poinnya persis sama, dua-duanya ditampilkan sebagai kalah.

**Kalau poin terkecil ada dua orang (seri)?**
Dua-duanya ditampilkan sebagai menang.

**Skor tidak tersimpan saat pakai mode penyamaran (incognito)?**
Betul, di mode penyamaran browser tidak menyimpan data. Pakai mode biasa.

---

## 6. Memasang aplikasi sendiri (opsional)

Bagian ini untuk yang ingin punya link sendiri. Butuh akun **GitHub** dan **Vercel** (dua-duanya gratis).

### A. Simpan ke GitHub

1. Buka https://github.com/new dan login.
2. Isi **Repository name**: `elegan`.
3. Pilih **Private** atau **Public**, terserah.
4. Jangan centang "Add a README".
5. Klik **Create repository**.
6. Buka terminal di folder project, jalankan satu per satu (ganti `NAMA-AKUN` dan email dengan milik sendiri):

```
git init
git config user.name "NAMA-AKUN"
git config user.email "email@contoh.com"
git branch -M main
git remote add origin https://github.com/NAMA-AKUN/elegan.git
git add .
git commit -m "commit pertama: pencatat skor game ELEGAN"
git push -u origin main
```

Berhasil kalau muncul baris `main -> main`.

### B. Jadikan link dengan Vercel

1. Buka https://vercel.com → **Login with GitHub**.
2. Klik **Add New…** → **Project**.
3. Pilih repo `elegan` → **Import**.
4. Tidak ada pengaturan yang perlu diisi. Langsung klik **Deploy**.
5. Tunggu sekitar 1 menit, lalu Vercel menampilkan link aplikasinya. Bagikan link itu ke teman main.

### C. Kalau ada perubahan

Setiap selesai mengubah file, jalankan:

```
git add .
git commit -m "tulis perubahannya di sini"
git push
```

Vercel memperbarui link secara otomatis dalam ±1 menit.

---

## 7. Mengubah aturan (batas poin, nilai kartu)

Semua angka aturan ada di satu baris dalam file `index.html`. Buka file itu dengan Notepad, cari baris ini:

```js
var LIMIT = 500, P_ANGKA = 5, P_GAMBAR = 10, KEY = 'elegan-sesi';
```

| Yang diubah | Artinya |
|---|---|
| `LIMIT = 500` | Batas poin game selesai |
| `P_ANGKA = 5` | Poin per kartu angka |
| `P_GAMBAR = 10` | Poin per kartu gambar |

Ganti angkanya, simpan file, lalu muat ulang halaman. `KEY` tidak perlu diubah.

Jumlah pemain tetap 4 dan tidak bisa diubah dari baris ini.

---

## 8. Isi folder

| File | Fungsi |
|---|---|
| `index.html` | Aplikasinya (tampilan + hitungan, semua dalam satu file) |
| `favicon.svg` | Ikon kecil di tab browser |
| `.gitignore` | Daftar file yang tidak ikut ter-upload ke GitHub |
| `push-aman.bat`, `push-aman.ps1` | Alat bantu pemilik project untuk upload ke GitHub |
| `README.md` | Panduan ini |

---

## Akun GitHub

Akun GitHub: `Djebod`
