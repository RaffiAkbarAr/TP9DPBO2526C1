# Tugas Praktikum 9 DPBO — Sistem Rekrutmen (Arsitektur MVP)

### Janji

Saya Raffi Akbar Ardiansyah dengan NIM 2511604 mengerjakan Tugas Praktikum 9 dalam mata kuliah Desain dan Pemrograman Berorientasi Objek untuk keberkahan-Nya maka saya tidak melakukan kecurangan seperti yang telah dispesifikasikan. Aamiin.

---

## 1. Desain Program

Pada tugas praktikum ini, saya melengkapi fitur CRUD pada program starter **Daftar Kandidat** sekaligus menambahkan satu modul baru yaitu **Daftar Lowongan Pekerjaan** yang masih satu tema dengan sistem rekrutmen/HR. Seluruh kode dibangun menggunakan PHP Native dan database MySQL (`mvp_db`) dengan pola arsitektur **Model–View–Presenter (MVP) Strict Passive View**.

### A. Penerapan Arsitektur MVP (Strict Passive View)

Supaya pemisahan antar komponen jelas dan sesuai aturan modul, pembagian tugas tiap bagian dibuat seperti berikut:

1. **Model (`models/`):** Mengurus koneksi database lewat class `DB.php` (PDO) dan menjalankan query SQL menggunakan *prepared statement*. Hasil query dari database dipetakan menjadi objek entity (`Kandidat` dan `Lowongan`) sebelum dikembalikan ke Presenter.
2. **View (`views/` & `template/`):** Dibuat pasif sepenuhnya (*Strict Passive View*). File di dalam `views/` tidak melakukan `require_once` ke Model maupun Entity, serta tidak punya perulangan `foreach` ataupun fungsi `count()`. Tugas View hanya membaca file `.html` di folder `template/` lalu mengganti token placeholder seperti `{{TABLE_ROWS}}` dan `{{TOTAL_DATA}}` dengan string yang sudah jadi.
3. **Presenter (`presenters/`):** Menjadi pusat logika yang menghubungkan Model dan View. Presenter mengambil array objek dari Model, menghitung jumlah datanya, merakit baris tabel HTML `<tr>...</tr>` lewat helper `buildRowHtml()`, dan menyiapkan data *prefill* saat form edit dibuka.
4. **Interface Contract:** Komunikasi antar komponen menggunakan kontrak interface (`KontrakModel`, `KontrakModelLowongan`, `KontrakPresenter`, `KontrakPresenterLowongan`, `KontrakView`, dan `KontrakViewLowongan`) sehingga tiap lapisan tidak bergantung langsung pada implementasi konkretnya.

### B. Desain Database (`mvp_db`)

Database terdiri dari 2 tabel utama yang digunakan oleh masing-masing modul:

1. **Tabel `kandidat` (Modul Starter — CRUD Lengkap)**
   * `id` (`INT`, Primary Key, Auto Increment) — ID unik kandidat
   * `nama` (`VARCHAR(100)`) — Nama lengkap pelamar
   * `posisi` (`VARCHAR(100)`) — Posisi pekerjaan yang dilamar
   * `domisili` (`VARCHAR(100)`) — Kota tempat tinggal pelamar
   * `skorTes` (`INT`) — Nilai hasil tes seleksi (skala 0–100)
   * `pengalamanTahun` (`INT`) — Lama pengalaman kerja dalam satuan tahun

2. **Tabel `lowongan` (Modul Tambahan — CRUD Lengkap)**
   * `id` (`INT`, Primary Key, Auto Increment) — ID unik lowongan
   * `judulPosisi` (`VARCHAR(100)`) — Nama posisi pekerjaan yang dibuka
   * `departemen` (`VARCHAR(100)`) — Divisi atau departemen yang membutuhkan
   * `lokasi` (`VARCHAR(100)`) — Lokasi dan sistem kerja (Onsite/Hybrid/Remote)
   * `kuota` (`INT`) — Jumlah kebutuhan kandidat
   * `status` (`VARCHAR(30)`) — Status lowongan (`Dibuka` atau `Ditutup`)

### C. Struktur Direktori Repositori

```text
TP9DPBO2526C_Raffi/
├── dokumentasi/                           # Rekaman layar (screen record) uji coba CRUD
├── project/                               # Kode utama aplikasi dengan arsitektur MVP
│   ├── models/
│   │   ├── DB.php                         # Wrapper koneksi & eksekusi query PDO
│   │   ├── Kandidat.php                   # Class entity untuk data Kandidat
│   │   ├── KontrakModel.php               # Interface kontrak Model Kandidat
│   │   ├── KontrakModelLowongan.php       # Interface kontrak Model Lowongan
│   │   ├── Lowongan.php                   # Class entity untuk data Lowongan
│   │   ├── TabelKandidat.php              # Query CRUD tabel kandidat
│   │   └── TabelLowongan.php              # Query CRUD tabel lowongan
│   ├── presenters/
│   │   ├── KontrakPresenter.php           # Interface kontrak Presenter Kandidat
│   │   ├── KontrakPresenterLowongan.php   # Interface kontrak Presenter Lowongan
│   │   ├── PresenterKandidat.php          # Pengelola logika & perakitan HTML tabel kandidat
│   │   └── PresenterLowongan.php          # Pengelola logika & perakitan HTML tabel lowongan
│   ├── template/
│   │   ├── form.html                      # Template HTML form tambah/edit kandidat
│   │   ├── form_lowongan.html             # Template HTML form tambah/edit lowongan
│   │   ├── skin.html                      # Template HTML halaman daftar kandidat
│   │   └── skin_lowongan.html             # Template HTML halaman daftar lowongan
│   ├── views/
│   │   ├── KontrakView.php                # Interface kontrak View Kandidat (Strict Passive View)
│   │   ├── KontrakViewLowongan.php        # Interface kontrak View Lowongan (Strict Passive View)
│   │   ├── ViewKandidat.php               # Renderer template HTML modul kandidat
│   │   └── ViewLowongan.php               # Renderer template HTML modul lowongan
│   ├── index.php                          # Entry point & pengatur alur request GET/POST
│   └── mvp_db.sql                         # Salinan file SQL database
├── mvp_db.sql                             # File database terbaru (tabel kandidat & lowongan)
└── README.md                              # Penjelasan desain, alur program, dan dokumentasi
```

---

## 2. Penjelasan Alur Program

Seluruh interaksi pengguna masuk melalui satu pintu utama di `project/index.php`. Di bagian awal, `index.php` membaca parameter `page` (`kandidat` sebagai halaman default, atau `lowongan` saat tab **Data Lowongan** diklik), lalu menginisialisasi pasangan objek Model, View, dan Presenter yang sesuai.

### A. Alur Menampilkan Data (`GET` — Read)

1. Saat pengguna membuka halaman utama (`index.php?page=kandidat` atau `index.php?page=lowongan`), `index.php` memanggil method `tampilkanKandidat()` atau `tampilkanLowongan()` pada Presenter.
2. Presenter meminta seluruh data ke Model melalui `getAllKandidat()` atau `getAllLowongan()`.
3. Model menjalankan query `SELECT` ke MySQL dan mengubah setiap baris hasil query menjadi array berisi objek `Kandidat` atau `Lowongan`.
4. Presenter menghitung jumlah total data dengan `count()`, lalu melakukan perulangan `foreach` untuk merakit baris HTML `<tr>...</tr>` menggunakan helper `buildRowHtml()`.
5. Presenter mengirimkan string `rowsHtml` dan angka `totalData` ke method `renderDaftar()` milik View.
6. View membaca file `skin.html` (atau `skin_lowongan.html`), mengganti token `{{TABLE_ROWS}}` dan `{{TOTAL_DATA}}`, lalu menampilkan halaman ke browser.

### B. Alur Menampilkan Form Tambah & Edit (`GET` — Create & Update Form)

1. Saat tombol **+ Tambah** diklik (`screen=add`), `index.php` memanggil `tampilkanFormKandidat()` atau `tampilkanFormLowongan()` tanpa parameter ID. Presenter langsung menyuruh View merender form kosong dengan `action="tambah"`.
2. Saat tombol **Edit** diklik (`screen=edit&id=...`), Presenter mengambil data lama terlebih dahulu lewat `getKandidatById($id)` atau `getLowonganById($id)`. Data tersebut dimasukkan ke array `$formData` lalu dikirim ke `renderForm()` agar kolom input otomatis terisi data lama (*prefill*) dengan `action="ubah"`.

### C. Alur Simpan, Ubah, dan Hapus Data (`POST` — Create, Update, Delete)

1. Ketika form disubmit atau tombol **Hapus** ditekan, browser mengirim request `POST` beserta input tersembunyi `action` (`tambah`, `ubah`, atau `hapus`) ke `index.php`.
2. `index.php` meneruskan input `$_POST` ke method Presenter yang sesuai (`tambah...`, `ubah...`, atau `hapus...`).
3. Presenter memanggil method query pada Model (`add...`, `update...`, atau `delete...`) yang mengeksekusi perintah `INSERT`, `UPDATE`, atau `DELETE` menggunakan *prepared statement* PDO.
4. Setelah query berhasil dijalankan, Presenter memanggil `header("Location: index.php?page=...")` agar pengguna langsung diarahkan kembali ke halaman daftar tabel terbaru.

## Dokumentasi tampilan

### Kandidat

**Tampilan daftar**

![Tampilan awal daftar kandidat](dokumentasi/Tampilan%20awal.png)

**Tambah kandidat**

![Form tambah kandidat](dokumentasi/Tambah%20data.png)

**Edit kandidat**

![Edit data kandidat](dokumentasi/Edit%20data.png)

**Hapus kandidat**

![Konfirmasi atau hasil hapus kandidat](dokumentasi/Hapus%20Data.png)

### Lowongan

**Tampilan daftar**

![Tampilan daftar lowongan](dokumentasi/Tampilan%20lowongan.png)

**Tambah lowongan**

![Form tambah lowongan](dokumentasi/Tambah%20Lowongan.png)

**Edit lowongan**

![Edit data lowongan](dokumentasi/edit%20Lowongan.png)

**Hapus lowongan**

![Konfirmasi atau hasil hapus lowongan](dokumentasi/Hapus%20lowongan.png)
