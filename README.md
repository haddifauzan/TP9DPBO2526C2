# Recruitment Management System – Sistem Informasi Pengelolaan Kandidat dan Lowongan Pekerjaan

Aplikasi web berbasis PHP Native murni yang dibangun dengan arsitektur **Model-View-Presenter (MVP)** edisi **Strict Passive View (*Dumb View*)** dan paradigma berorientasi objek (*Object-Oriented Programming* / OOP) untuk mengelola data kandidat pelamar kerja dan lowongan pekerjaan perusahaan. Aplikasi terhubung ke basis data MySQL `mvp_kandidat_db` menggunakan PDO (*PHP Data Objects*) dengan *Prepared Statements* penuh untuk menjamin keamanan dari ancaman *SQL Injection*. Sistem mengimplementasikan pemisahan tanggung jawab secara ketat (*Separation of Concerns*): View dibuat 100% pasif tanpa akses ke class Model/Entity, tanpa perulangan (*loop*), dan tanpa agregasi (*count*), melainkan murni melakukan substitusi *placeholder token* pada template HTML; sedangkan Presenter bertindak sebagai pusat logika bisnis dan perakitan elemen visual. Aplikasi dilengkapi fitur CRUD lengkap, bilah navigasi bersama (*unified navbar*), konfirmasi penghapusan berbasis JavaScript, pengurutan dinamis berdasarkan skor seleksi tes, serta antarmuka modern yang responsif.

---

## 1. Desain dan Fungsi Program

Antarmuka **Recruitment Management System** dirancang secara bersih, minimalis, dan responsif. Sistem mengelola 2 modul entitas utama dalam lingkup rekrutmen sumber daya manusia (*Human Resources*):

- **Kandidat Pelamar (`kandidat`):** Mengelola berkas data pelamar kerja yang mencakup nama lengkap, posisi yang dilamar, domisili/kota asal, skor tes seleksi (skala 0 s.d. 100), dan durasi pengalaman kerja dalam hitungan tahun. Pada halaman daftar, data kandidat secara otomatis ditampilkan terurut dari nilai skor tes tertinggi (`ORDER BY skorTes DESC, id ASC`) untuk mempermudah evaluasi peringkat kelayakan pelamar.
- **Lowongan Pekerjaan (`lowongan`):** Mengelola data kebutuhan formasi kerja perusahaan yang mencakup nama/posisi lowongan, departemen penempatan (seperti Engineering, Product, Data & BI, Infrastructure), tipe pekerjaan (`Full-Time`, `Part-Time`, `Contract`, `Remote`), kuota posisi yang dibutuhkan, serta status pembukaan lowongan (`Buka` atau `Tutup`) yang ditandai dengan badge visual berwarna hijau dan merah.

### Diagram Relasi Entitas (ERD)

```mermaid
erDiagram
    KANDIDAT {
        int id PK
        varchar nama
        varchar posisi
        varchar domisili
        int skorTes
        int pengalamanTahun
    }

    LOWONGAN {
        int id PK
        varchar namaLowongan
        varchar departemen
        varchar tipePekerjaan
        int kuota
        varchar status
    }
```

### Diagram Arsitektur MVP (Strict Passive View)

```mermaid
flowchart LR
    subgraph Browser ["Client / Browser"]
        User["Pengguna"]
    end

    subgraph EntryPoint ["Router / Dispatcher"]
        Index["index.php / lowongan.php"]
    end

    subgraph MVP ["Arsitektur MVP Strict Passive View"]
        Presenter["Presenter\n(PresenterKandidat / PresenterLowongan)\n- Business Logic\n- Hitung Total (count)\n- Rakit Baris HTML (buildRowHtml)"]
        Model["Model & Database\n(TabelKandidat / TabelLowongan)\n- PDO Prepared Statements\n- Mapping ke Objek Entity"]
        View["Strict Passive View\n(ViewKandidat / ViewLowongan)\n- Bebas dari Model/Entity\n- Bebas loop (foreach/for)\n- Murni Token Replacement"]
        Template["Template HTML\n(skin.html / form.html)"]
    end

    subgraph Storage ["Basis Data"]
        MySQL[("MySQL\nmvp_kandidat_db")]
    end

    User -->|HTTP GET / POST| Index
    Index -->|Delegasi Aksi| Presenter
    Presenter -->|Minta Data / Mutasi| Model
    Model -->|Query Prepared| MySQL
    MySQL -->|Hasil Query| Model
    Model -->|Array Objek Entity| Presenter
    Presenter -->|Kirim String HTML & Total Data| View
    View -->|Baca & Substitusi Token| Template
    Template -->|Kembalikan HTML Utuh| View
    View -->|Kirim Output Render| Presenter
    Presenter -->|Respons Tampilan| Index
    Index -->|Kirim Halaman Web| User
```

### Fitur Utama

- **Create:** Menambahkan data baru pada modul Kandidat dan Lowongan Pekerjaan dengan validasi atribut dan *prepared statement* aman.
- **Read:** Menampilkan data dari database ke dalam tabel modern yang rapi dengan nomor urut dinamis, format angka, badge status interaktif, dan penghitung total data otomatis.
- **Update:** Memperbarui data entitas terpilih melalui formulir edit yang terisi otomatis (*pre-populated*) dengan nilai yang sudah ada sebelumnya di database.
- **Delete:** Menghapus data dengan dialog konfirmasi keamanan JavaScript (`confirm()`). Permintaan dikirim via metode POST untuk mencegah eksekusi sepihak melalui manipulasi URL GET.
- **Strict Passive View (*Dumb View*):** Seluruh kelas View terisolasi secara total dari model data domain; View tidak pernah melakukan perulangan data (`foreach`), tidak melakukan perhitungan data (`count`), dan murni mengganti token placeholder (`{{TABLE_ROWS}}`, `{{TOTAL_DATA}}`, `{{FORM_TITLE}}`, dll.).
- **Perakitan HTML oleh Presenter (*HTML Assembly*):** Presenter mengambil alih tanggung jawab iterasi data objek dan menyusun potongan baris tabel (`<tr>...</tr>`) secara aman melalui fungsi pembantu `buildRowHtml()` dengan pengamanan *XSS Prevention* (`htmlspecialchars()`).
- **Abstraksi Berbasis Kontrak (*Interface Decoupling*):** Komunikasi antar ketiga komponen wajib mematuhi kontrak antarmuka (`KontrakModel`, `KontrakView`, `KontrakPresenter`) demi keterpisahan dependensi (*loose coupling*) dan kemudahan pengujian unit (*testability*).
- **Bilah Navigasi Terpadu (*Unified Navbar*):** Pengguna dapat berpindah halaman secara mulus dan konsisten antara modul Kandidat dan Lowongan tanpa kehilangan konteks navigasi.
- **Keamanan Prepared Statement:** 100% eksekusi query SQL menggunakan parameter binding PDO (`:placeholder`) pada class `TabelKandidat` dan `TabelLowongan` untuk menutup celah *SQL Injection*.

---

## 2. Teknologi yang Digunakan

- **Bahasa Pemrograman:** PHP (Versi 8.x - Native OOP dengan arsitektur Model-View-Presenter Strict Passive View tanpa framework pihak ketiga)
- **Antarmuka (GUI):** HTML5, CSS3 Modern kustom responsif (menggunakan CSS variables, auto-layout cards, badges, dan clean grid forms)
- **Basis Data:** MySQL / MariaDB (Nama Basis Data: `mvp_kandidat_db`)
- **Akses Basis Data:** PDO (*PHP Data Objects*) dengan *Prepared Statements* penuh
- **Web Server Lokal:** Apache melalui XAMPP
- **Peramban Web:** Google Chrome / Microsoft Edge / Mozilla Firefox
- **Text Editor / IDE:** Visual Studio Code

---

## 3. Penjelasan Alur Program

1. **Inisialisasi & Dispatcher (`index.php` & `lowongan.php`):**
   - Setiap permintaan HTTP yang masuk diarahkan ke berkas router yang sesuai: `index.php` untuk modul kandidat, dan `lowongan.php` untuk modul lowongan pekerjaan.
   - Router menginstansiasi Model (koneksi database PDO), View (pemuat template dan token replacer), dan Presenter dengan menginjeksi Model dan View sebagai dependensi konstruktor.
2. **Pemisahan Metode HTTP (GET vs POST):**
   - **Metode GET:** Membaca parameter query string `screen` (nilai `list`, `add`, atau `edit`) dan `id`. Jika `screen=add` atau `screen=edit`, Presenter memanggil `tampilkanForm*()`. Jika `screen=list`, Presenter memanggil `tampilkan*()`.
   - **Metode POST:** Membaca parameter `action` (`tambah`, `ubah`, atau `hapus`). Router meneruskan payload data ke method Presenter (`tambah*()`, `ubah*()`, `hapus*()`).
3. **Alur Menampilkan Data (Read):**
   - Presenter memanggil method `getAll*()` pada Model.
   - Model mengeksekusi query SQL dengan PDO Prepared Statement, mengambil array baris hasil, dan memetakan setiap baris menjadi objek Entity (`Kandidat` atau `Lowongan`).
   - Presenter menerima koleksi objek Entity, menghitung total data menggunakan `count()`, dan melakukan perulangan untuk merakit baris HTML tabel menggunakan helper `buildRowHtml()`.
   - Presenter menyerahkan string baris tabel dan jumlah total data ke View melalui method kontrak `renderDaftar()`.
   - View membaca file template `skin*.html`, mengganti token `{{TABLE_ROWS}}` dan `{{TOTAL_DATA}}`, lalu mengembalikan dokumen HTML utuh ke Presenter untuk dicetak ke browser.
4. **Alur Penambahan Data (Create):**
   - Pengguna menekan tombol "+ Tambah". Router memicu `tampilkanForm*(null)` pada Presenter.
   - Presenter memanggil `renderForm()` pada View dengan judul "Tambah ... Baru", action "tambah", dan data form kosong.
   - Pengguna mengisi data formulir dan mengirimkannya via POST. Router menangkap `action=tambah` dan memanggil method `tambah*()` pada Presenter.
   - Presenter memanggil method `add*()` pada Model yang mengeksekusi query `INSERT` dengan PDO Prepared Statement.
   - Setelah eksekusi berhasil, Presenter melakukan pengalihan halaman (*redirect*) kembali ke halaman utama melalui `header("Location: ...")`.
5. **Alur Pembaruan Data (Update):**
   - Pengguna menekan tombol "Edit" pada baris data. Router memanggil `tampilkanForm*($id)`.
   - Presenter mengambil data entitas lama dari Model via `get*ById($id)`, menyusun array asosiatif `$formData`, dan memanggil `renderForm()` pada View dengan action "ubah".
   - View mengganti token form sehingga input formulir terisi otomatis (*pre-filled*).
   - Saat formulir dikirim ulang via POST dengan `action=ubah`, Presenter memanggil method `update*()` pada Model untuk memperbarui baris data di MySQL, lalu melakukan pengalihan halaman (*redirect*).
6. **Alur Penghapusan Data (Delete):**
   - Pengguna menekan tombol "Hapus" pada baris data. Dialog konfirmasi JavaScript (`onsubmit="return confirm(...)"`) muncul untuk meminta verifikasi pengguna.
   - Jika disetujui, formulir mengirim request POST dengan nilai `action=hapus` dan `id`.
   - Presenter memanggil `delete*($id)` pada Model yang mengeksekusi query `DELETE` dengan PDO Prepared Statement, lalu melakukan pengalihan halaman (*redirect*).

---

## 4. Dokumentasi Demonstrasi

Video demonstrasi pengujian program mencakup pengujian fungsionalitas seluruh fitur CRUD pada kedua modul entitas (Kandidat Karyawan dan Lowongan Pekerjaan), pembuktian form prefill, dialog konfirmasi hapus, pengurutan skor tes, serta navigasi antarmuka:

- **Folder Rekaman Layar:** [dokumentasi/](dokumentasi/) *(berkas rekaman layar .mp4)*
- **Tautan Video YouTube:** [Tonton Video Demo](https://youtu.be/fWH143v50uA)

---

## 5. Struktur Project

```text
MPV_Kandidat/
├── dokumentasi/
│   └── screen_record.mp4                 (File rekaman demo)
├── models/
│   ├── DB.php                            (Wrapper koneksi dan eksekusi query PDO)
│   ├── Kandidat.php                      (Entity domain Kandidat)
│   ├── KontrakModel.php                  (Interface Kontrak Model Kandidat)
│   ├── TabelKandidat.php                 (Model Kandidat extends DB implements KontrakModel)
│   ├── Lowongan.php                      (Entity domain Lowongan Pekerjaan)
│   ├── KontrakModelLowongan.php          (Interface Kontrak Model Lowongan)
│   └── TabelLowongan.php                 (Model Lowongan extends DB implements KontrakModelLowongan)
├── views/
│   ├── KontrakView.php                   (Interface Kontrak View Kandidat)
│   ├── ViewKandidat.php                  (Strict Passive View Kandidat)
│   ├── KontrakViewLowongan.php           (Interface Kontrak View Lowongan)
│   └── ViewLowongan.php                  (Strict Passive View Lowongan)
├── presenters/
│   ├── KontrakPresenter.php              (Interface Kontrak Presenter Kandidat)
│   ├── PresenterKandidat.php             (Presenter Kandidat implements KontrakPresenter)
│   ├── KontrakPresenterLowongan.php      (Interface Kontrak Presenter Lowongan)
│   └── PresenterLowongan.php             (Presenter Lowongan implements KontrakPresenterLowongan)
├── template/
│   ├── form.html                         (Template form Kandidat + Navbar)
│   ├── skin.html                         (Template tabel daftar Kandidat + Navbar)
│   ├── form_lowongan.html                (Template form Lowongan + Navbar)
│   └── skin_lowongan.html                (Template tabel daftar Lowongan + Navbar)
├── index.php                             (Router & Entrypoint modul Kandidat)
├── lowongan.php                          (Router & Entrypoint modul Lowongan)
├── mvp_db.sql                            (Dump database MySQL mencakup tabel kandidat & lowongan)
└── README.md                             (Dokumentasi resmi laporan proyek)
```

---

## 6. Penjelasan Class dan File

### `index.php`
Titik masuk utama (*Front Controller / Router*) untuk modul **Kandidat Karyawan**. Bertanggung jawab menginisialisasi `TabelKandidat`, `ViewKandidat`, dan `PresenterKandidat`. Memetakan request HTTP GET untuk menampilkan tabel atau form (tambah/edit), serta menangani payload HTTP POST untuk aksi `tambah`, `ubah`, dan `hapus` dengan mendelegasikannya ke Presenter.

### `lowongan.php`
Titik masuk utama (*Front Controller / Router*) untuk modul **Lowongan Pekerjaan**. Bertanggung jawab menginisialisasi `TabelLowongan`, `ViewLowongan`, dan `PresenterLowongan`. Menangani rute HTTP GET dan aksi manipulasi data HTTP POST secara terisolasi dan mandiri mengikuti pola yang sama dengan `index.php`.

### `models/DB.php`
Kelas fondasi pengelola koneksi basis data menggunakan ekstensi PDO (*PHP Data Objects*). Mengonfigurasi parameter koneksi ke basis data MySQL `mvp_kandidat_db`, mengatur error handling berbasis exception (`ATTR_ERRMODE => ERRMODE_EXCEPTION`), menyetel mode pengambilan default ke array asosiatif (`FETCH_ASSOC`), serta menyediakan method serbaguna `executeQuery(string $query, array $params = [])` dan `getAllResult(): array` yang mengamankan query dengan prepared statement.

### `models/Kandidat.php`
Kelas entitas domain murni (*Domain Entity*) yang merepresentasikan satu baris data kandidat pelamar. Memiliki atribut privat: `id`, `nama`, `posisi`, `domisili`, `skorTes`, dan `pengalamanTahun`, dilengkapi konstruktor bertipe data serta method getter dan setter lengkap.

### `models/KontrakModel.php`
Antarmuka (*Interface*) kontrak data untuk entitas Kandidat. Menentukan spesifikasi method yang wajib diimplementasikan oleh model data: `getAllKandidat(): array`, `getKandidatById(int $id): ?Kandidat`, `addKandidat(...)`, `updateKandidat(...)`, dan `deleteKandidat(int $id): void`.

### `models/TabelKandidat.php`
Kelas model konkret untuk tabel `kandidat`. Mewarisi (*extends*) `DB` dan mengimplementasikan (*implements*) `KontrakModel`. Menyediakan method pembantu privat `mapRowToKandidat(array $row): Kandidat` untuk mengubah representasi array basis data menjadi objek domain, serta mengeksekusi operasi CRUD dengan query terurut dan prepared statements.

### `models/Lowongan.php`
Kelas entitas domain murni yang merepresentasikan satu baris data lowongan pekerjaan perusahaan. Memiliki atribut privat: `id`, `namaLowongan`, `departemen`, `tipePekerjaan`, `kuota`, dan `status`, lengkap dengan konstruktor, getter, dan setter.

### `models/KontrakModelLowongan.php`
Antarmuka (*Interface*) kontrak data untuk entitas Lowongan Pekerjaan. Mendefinisikan method standar: `getAllLowongan(): array`, `getLowonganById(int $id): ?Lowongan`, `addLowongan(...)`, `updateLowongan(...)`, dan `deleteLowongan(int $id): void`.

### `models/TabelLowongan.php`
Kelas model konkret untuk tabel `lowongan`. Mewarisi `DB` dan mengimplementasikan `KontrakModelLowongan`. Mengubah baris hasil query menjadi objek `Lowongan` via `mapRowToLowongan()` serta mengeksekusi seluruh operasi CRUD basis data dengan PDO parameter binding.

### `views/KontrakView.php`
Antarmuka (*Interface*) kontrak tampilan untuk modul Kandidat. Menentukan kontrak metode render pasif: `renderDaftar(string $tableRowsHtml, int $totalData): string` dan `renderForm(string $title, string $action, array $formData = []): string`.

### `views/ViewKandidat.php`
Kelas View konkret untuk modul Kandidat yang mengimplementasikan **Strict Passive View**. Kelas ini tidak mengimpor class Model atau Entity, tidak melakukan looping, dan tidak menghitung agregat. Tugasnya murni membaca file template `template/skin.html` atau `template/form.html`, lalu mengganti token placeholder seperti `{{TABLE_ROWS}}`, `{{TOTAL_DATA}}`, `{{FORM_TITLE}}`, `{{ACTION}}`, `{{ID}}`, `{{NAMA}}`, `{{POSISI}}`, `{{DOMISILI}}`, `{{SKOR_TES}}`, dan `{{PENGALAMAN_TAHUN}}`.

### `views/KontrakViewLowongan.php` & `views/ViewLowongan.php`
Pasangan antarmuka kontrak dan kelas implementasi Strict Passive View untuk modul Lowongan Pekerjaan. Bekerja dengan membaca template `template/skin_lowongan.html` dan `template/form_lowongan.html` serta melakukan penggantian token string representasi lowongan.

### `presenters/KontrakPresenter.php`
Antarmuka (*Interface*) kontrak logika presenter untuk modul Kandidat. Menentukan method: `tampilkanKandidat(): string`, `tampilkanFormKandidat(?int $id = null): string`, `tambahKandidat(...)`, `ubahKandidat(...)`, dan `hapusKandidat(int $id): void`.

### `presenters/PresenterKandidat.php`
Kelas Presenter konkret yang menjadi otak penghubung antara `KontrakModel` dan `KontrakView`. Menerima model dan view melalui *Dependency Injection* pada konstruktor. Bertanggung jawab mengambil data kandidat dari model, menghitung total baris, merakit baris HTML tabel secara aman via `buildRowHtml()`, memicu render ke view, serta menangani mutasi data dan redirection browser.

### `presenters/KontrakPresenterLowongan.php` & `presenters/PresenterLowongan.php`
Pasangan antarmuka kontrak dan kelas Presenter konkret untuk modul Lowongan Pekerjaan. Bertanggung jawab atas logika bisnis lowongan, perhitungan total kuota/lowongan, perakitan baris tabel dengan badge status dinamis (`badge-open` / `badge-closed`), serta pengalihan ke `lowongan.php`.

### `template/skin.html` & `template/skin_lowongan.html`
Berkas template HTML murni untuk menampilkan tabel data daftar kandidat dan lowongan pekerjaan. Dilengkapi gaya CSS modern, bilah navigasi bersama (Navbar), struktur tabel responsif, dan penampung token substitusi.

### `template/form.html` & `template/form_lowongan.html`
Berkas template HTML murni untuk formulir tambah dan edit data. Mendukung mode ganda (*reusable*) untuk tambah dan ubah melalui token `{{FORM_TITLE}}`, `{{ACTION}}`, dan nilai bidang masukan yang terisi otomatis.

### `mvp_db.sql`
Berkas skrip SQL lengkap yang memuat perintah DDL pembuatan basis data `mvp_kandidat_db`, tabel `kandidat`, dan tabel `lowongan`, serta perintah DML data awal (*seeding*) yang mencakup 5 data kandidat karyawan dan 5 data lowongan pekerjaan siap uji.
