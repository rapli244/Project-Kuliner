# Naskah Presentasi Milestone 6: Webservice Server (Expose API Endpoint)

## 1. Tujuan Milestone 6
- Menyediakan server API menggunakan prinsip RESTful untuk resource `kuliner`.
- Menambahkan autentikasi API key/token agar hanya client yang valid dapat mengakses API.
- Menyediakan dokumentasi endpoint agar pengguna/developer tahu cara pakai API.

## 2. Konsep Utama yang Diterapkan
1. **RESTful API lengkap**
   - GET list semua kuliner
   - GET detail kuliner berdasarkan ID
   - POST untuk membuat data kuliner
   - PUT untuk memperbarui data kuliner
   - DELETE untuk menghapus data kuliner

2. **Autentikasi menggunakan API key** 
   - API key diatur di file `app/Config/Api.php`.
        Menyimpan pengaturan API key dan opsi `requireHttps`.
   - Filter `App/Filters/ApiKeyFilter.php` memeriksa header:
     - `Authorization: Bearer <API_KEY>`
     - `X-API-KEY: <API_KEY>`
   - Jika key tidak valid, API mengembalikan response JSON dan status HTTP 401/403.

3. **Dokumentasi endpoint**
   - Disimpan di file `dokumentasi_api.md`
   - Ditulis dalam Bahasa Indonesia agar mudah dipahami oleh dosen dan tim.

4. **Response JSON konsisten**
   - Semua endpoint mengembalikan format JSON.
   - Error ditandai dengan `status: false` dan pesan yang jelas.

5. **pada app/config/filters.php**
    menambahkan 'apikey' => \App\Filters\ApiKeyFilter::class,
    untuk mendaftarkan filter baru bernama apikey ke sistem CodeIgniter.

## 3. Implementasi Teknis
### 3.1 Config API
- File: `app/Config/Api.php`
- Menyimpan pengaturan API key dan opsi `requireHttps`.
- Contoh:
  - `public array $keys = ['demo' => 'CHANGE_ME_API_KEY_ABC1234567890'];`
  - `public bool $requireHttps = false;`

### 3.2 Filter API key
- File: `app/Filters/ApiKeyFilter.php`
- Fungsi:
  - Memeriksa header request
  - Memvalidasi key terhadap daftar di config
  - Mengembalikan error jika tidak valid

### 3.3 Router RESTful
- File: `app/Config/Routes.php`
- Menambahkan group route `api` dengan filter `apikey`
- Route yang dibuat:
  - `GET /api/kuliner`
  - `GET /api/kuliner/(:num)`
  - `POST /api/kuliner`
  - `PUT /api/kuliner/(:num)`
  - `DELETE /api/kuliner/(:num)`

### 3.4 Controller API Kuliner
- File: `app/Controllers/Api/KulinerController.php`
- Menggunakan model `KulinerModel`
- Fungsi yang ada:
  - `index()` untuk list dengan pagination dan filter radius
  - `show($id)` untuk menampilkan detail kuliner
  - `create()` untuk menambah data baru
  - `update($id)` untuk mengubah data
  - `delete($id)` untuk menghapus data

### 3.5 Dokumentasi endpoint
- File: `dokumentasi_api.md`
- Isi dokumentasi:
  - Base URL
  - Cara autentikasi
  - Daftar endpoint beserta method dan contoh curl
  - Catatan penting dan rekomendasi

### 3.6 File yang ditambahkan dan diedit
1. `app/Config/Api.php` — file baru. Menyimpan konfigurasi API key dan pengaturan HTTPS.
2. `app/Filters/ApiKeyFilter.php` — file baru. Melakukan validasi API key dari header request.
3. `app/Config/Filters.php` — diedit. Menambahkan alias `apikey` agar filter bisa dipakai di route.
4. `app/Config/Routes.php` — diedit. Menambahkan group `api` dan route RESTful untuk resource `kuliner`.
5. `app/Controllers/Api/KulinerController.php` — file baru. Menangani semua endpoint CRUD dan filter radius.
6. `dokumentasi_api.md` — file baru. Menjelaskan cara pakai API dalam Bahasa Indonesia.
7. `naskah_presentasi_milestone_6.md` — file baru. Naskah presentasi ini untuk membantu menjelaskan ke dosen.

### 3.7 Penjelasan setiap file dan kode
#### `app/Config/Api.php`
- File konfigurasi khusus API. Di sini didefinisikan daftar API key yang valid (`$keys`) dan opsi keamanan HTTPS (`$requireHttps`).
- `public array $keys` bertipe array sehingga dapat menyimpan banyak key. Contoh key demo: `CHANGE_ME_API_KEY_ABC1234567890`.
- `public bool $requireHttps = false` berarti API tidak wajib HTTPS dalam pengaturan sekarang, tetapi bisa diaktifkan jika dipakai produksi.

#### `app/Filters/ApiKeyFilter.php`
- Ini adalah filter yang dijalankan sebelum request API masuk ke controller.
- `before(RequestInterface $request, $arguments = null)` membaca header `Authorization` dan `X-API-KEY`.
- Jika header `Authorization` ada dan diawali `Bearer `, maka kode mengambil nilai setelah kata `Bearer`.
- Jika tidak ada, filter juga mencoba nilai dari header `X-API-KEY`.
- Bila tidak ada key, filter mengembalikan response JSON dengan status 401 dan pesan `API key required`.
- Bila key ada tetapi tidak cocok dengan data di `Config\Api`, filter mengembalikan status 403 dan pesan `Invalid API key`.
- Bila valid, request diteruskan ke controller.
- `after()` kosong karena tidak ada tindakan setelah response.

#### `app/Config/Filters.php`
- File ini adalah pusat daftar filter global dan alias di CodeIgniter.
- Saya menambahkan alias `'apikey' => \App\Filters\ApiKeyFilter::class`.
- Dengan ini, route API bisa menggunakan filter `apikey` pada group route.
- Hal penting: tidak menghapus filter `auth` yang digunakan untuk halaman backend; cukup menambahkan alias baru.

#### `app/Config/Routes.php`
- Di sini saya menambahkan group route `api` dengan namespace `App\Controllers\Api` dan filter `apikey`.
- Semua route API berada di prefix `/api`.
- Route yang dibuat:
  - `GET /api/kuliner` -> `KulinerController::index`
  - `GET /api/kuliner/(:num)` -> `KulinerController::show/$1`
  - `POST /api/kuliner` -> `KulinerController::create`
  - `PUT /api/kuliner/(:num)` -> `KulinerController::update/$1`
  - `DELETE /api/kuliner/(:num)` -> `KulinerController::delete/$1`
- Dengan group ini, setiap request API otomatis harus melalui pengecekan API key.

#### `app/Controllers/Api/KulinerController.php`
- Controller ini menggunakan model `KulinerModel` untuk akses database.
- Properti `protected array $allowedFields` berisi field yang bisa di-insert atau update melalui API.
- `__construct()` memuat model `KulinerModel`.

##### `index()`
- Fungsi untuk menampilkan daftar data kuliner.
- Menerima query string `page`, `per_page`, serta `lat`, `lng`, `radius` untuk filter radius.
- Jika `lat`, `lng`, dan `radius` diberikan, maka query menghitung jarak antara titik pengguna dan setiap kuliner dengan rumus Haversine. Field `distance` dihitung secara SQL.
- Hasil dipilih hanya yang jaraknya `<= radius`, lalu diurutkan berdasarkan `distance` naik.
- Jika parameter lokasi tidak lengkap, daftar ditampilkan berdasarkan `created_at` terbaru.
- Pagination dibuat dengan `$query->paginate($perPage, 'default', $page)`.
- Response JSON berisi `status`, `filter`, `data`, dan `pagination`.

##### `show($id)`
- Menampilkan detail satu kuliner berdasarkan `id`.
- Jika data tidak ditemukan, mengembalikan status 404 dengan pesan `Not found`.
- Jika ditemukan, mengembalikan data dalam `data`.

##### `create()`
- Menerima input dari request JSON atau form-data.
- `getJSON(true)` menghasilkan array dari body JSON. Jika tidak ada JSON, fallback ke `getPost()`.
- Input disaring menggunakan `array_intersect_key()` dengan daftar `allowedFields` agar hanya field yang valid yang disimpan.
- Memanggil `$this->model->insert($filtered)` untuk memasukkan data baru.
- Jika insert berhasil, mengembalikan status 201 dan `id` baru. Jika gagal, mengembalikan status 500.

##### `update($id)`
- Menerima parameter ID dari URL.
- Memeriksa apakah `id` ada; jika tidak, mengembalikan status 400.
- Membaca body request dengan `getJSON(true)` atau `getRawInput()` ketika PUT.
- Mencari data lama dengan `$this->model->find($id)`; jika tidak ditemukan, status 404.
- Menyaring input dengan `allowedFields`, lalu memanggil `$this->model->update($id, $filtered)`.
- Mengembalikan status success atau error jika update gagal.

##### `delete($id)`
- Menghapus data berdasarkan `id` jika ditemukan.
- Jika `id` tidak diberikan, response 400; jika data tidak ditemukan, response 404.
- Jika berhasil dihapus, response `status: true`.

#### `dokumentasi_api.md`
- File dokumentasi API ditulis dalam Bahasa Indonesia.
- Menjelaskan Base URL API, cara autentikasi, parameter setiap endpoint, contoh curl, dan catatan penting.
- Dokumentasi ini membantu dosen atau pengguna memahami cara pakai API tanpa melihat kode langsung.

#### `naskah_presentasi_milestone_6.md`
- File presentasi ini berisi ringkasan tujuan, konsep, implementasi, dan telaah file yang dibuat.
- Dilengkapi dengan contoh kalimat presentasi dan saran pengembangan.

## 4. Alasan Memilih Implementasi Ini
- **RESTful**: sesuai ketentuan webservice server dan standar API modern.
- **API key**: memenuhi syarat auth token/API key.
- **Dokumentasi jelas**: memudahkan dosen menilai dan pengguna memahami cara panggil API.
- **Pencarian radius**: menambah fungsi yang berguna untuk aplikasi kuliner lokasi.
- **Jawaban cepat**: semua response menggunakan JSON dan HTTP status code sesuai.

## 5. Contoh Presentasi Singkat
1. "Milestone 6 fokus pada pembuatan Webservice Server untuk `kuliner`."
2. "Saya membuat RESTful API lengkap dengan CRUD, autentikasi menggunakan API key, dan dokumentasi endpoint." 
3. "Rute API berada di `app/Config/Routes.php` dalam group `api` dan menggunakan filter `apikey`."
4. "Proses API key dilakukan di `app/Filters/ApiKeyFilter.php`; hanya client dengan key yang valid yang boleh memanggil endpoint."
5. "Data kuliner diproses di `app/Controllers/Api/KulinerController.php` dengan model `KulinerModel` dan mendukung pagination."
6. "Dokumentasinya ada di `dokumentasi_api.md` sehingga siapa pun bisa mencoba API dengan contoh curl."
7. "Untuk keamanan, API key demo harus diganti dan `requireHttps` bisa diaktifkan di config jika dipakai produksi."

## 6. Kelebihan dan Catatan
### Kelebihan
- Implementasi sudah memenuhi syarat API server.
- Autentikasi API key sudah berjalan.
- Endpoint dokumentasi lengkap untuk presentasi.
- Mendukung response yang konsisten dan error handling sederhana.

### Catatan
- API key saat ini masih disimpan di file config, belum di database.
- Belum ada fitur manajemen key, rate-limiting, atau logging khusus API.
- Upload gambar pada API belum ditambahkan; field `gambar` hanya menerima teks saat ini.

## 7. Saran Pengembangan Selanjutnya
- Buat tabel `api_keys` dan endpoint manajemen API key.
- Tambah upload gambar dengan resize 800px.
- Tambah seeder data kuliner untuk testing.
- Buat Postman collection dan test otomatis untuk endpoint API.
