### **Mockup UI untuk Pengisi Elemen**

#### **1. Halaman Utama (Dashboard)**
```
-------------------------------------------------
| Dashboard Pengisi Elemen                      |
-------------------------------------------------
| Welcome, [Nama Pengguna]!                      |
|                                               |
| Quick Actions:                                |
| - Select Chunk to Fill                        |
| - View My Filled Chunks                       |
|                                               |
| Recent Chunks:                                |
| - Chunk 1 (In Progress)                       |
| - Chunk 2 (Completed)                         |
| - Chunk 3 (Completed)                         |
| - Chunk 4 (In Progress)                       |
| - Chunk 5 (Completed)                         |
-------------------------------------------------
| Home | Select Chunk | My Filled Chunks | Help | Logout|
-------------------------------------------------
```

#### **2. Halaman Pilih Chunk**
```
-------------------------------------------------
| Select Chunk to Fill                          |
-------------------------------------------------
| Chunk ID | Book Title | Start Index | End Index | Status       | Actions |
|-----------------------------------------------|
| 1        | Book A     | 10          | 20        | In Progress  | Fill    |
| 2        | Book B     | 30          | 40        | Completed    | View    |
| 3        | Book C     | 50          | 60        | Completed    | View    |
| 4        | Book D     | 70          | 80        | In Progress  | Fill    |
| 5        | Book E     | 90          | 100       | Completed    | View    |
-------------------------------------------------
| Home | Select Chunk | My Filled Chunks | Help | Logout|
-------------------------------------------------
```

#### **3. Halaman Isi Elemen Formulir**
```
-------------------------------------------------
| Fill Element Form                             |
-------------------------------------------------
| Chunk ID: 1                                   |
| Book Title: Book A                            |
| Start Index: 10                               |
| End Index: 20                                 |
| Text Chunk:                                   |
| [______________________________]              |
|                                               |
| Metadata:                                     |
| - Content Type 1: [Dropdown]                  |
| - Content Type 2: [Dropdown]                  |
| - Keywords: [____________________]            |
| - Difficulty: [Dropdown]                      |
|                                               |
| QA Synthetic:                                 |
| - Synthetic Question 1: [____________________]|
| - Answer Confidence 1: [Dropdown]             |
| - Synthetic Question 2: [____________________]|
| - Answer Confidence 2: [Dropdown]             |
|                                               |
| Cross Reference:                              |
| - Cross Reference 1: [____________________]   |
| - Cross Reference 2: [____________________]   |
|                                               |
| Actions:                                      |
| - Save                                        |
| - Cancel                                      |
| - Add Content Type                            |
| - Add Synthetic Question                      |
| - Add Cross Reference                         |
-------------------------------------------------
| Home | Select Chunk | My Filled Chunks | Help | Logout|
-------------------------------------------------
```

#### **4. Halaman Daftar Chunk yang Diisi**
```
-------------------------------------------------
| My Filled Chunks                              |
-------------------------------------------------
| Chunk ID | Book Title | Start Index | End Index | Status       | Actions |
|-----------------------------------------------|
| 1        | Book A     | 10          | 20        | In Progress  | Edit    |
| 2        | Book B     | 30          | 40        | Completed    | View    |
| 3        | Book C     | 50          | 60        | Completed    | View    |
| 4        | Book D     | 70          | 80        | In Progress  | Edit    |
| 5        | Book E     | 90          | 100       | Completed    | View    |
-------------------------------------------------
| Home | Select Chunk | My Filled Chunks | Help | Logout|
-------------------------------------------------
```

### **Penjelasan Mockup UI**

#### **1. Halaman Utama (Dashboard)**
- **Quick Actions**: Tombol cepat untuk mengakses fitur utama seperti memilih chunk untuk diisi dan melihat daftar chunk yang telah diisi.
- **Recent Chunks**: Daftar chunk terakhir yang diisi dengan status (e.g., "In Progress", "Completed").

#### **2. Halaman Pilih Chunk**
- **Tabel**: Menampilkan daftar chunk dengan ID, judul buku, indeks awal, indeks akhir, status, dan aksi (Fill, View).

#### **3. Halaman Isi Elemen Formulir**
- **Informasi Chunk**: Menampilkan informasi lengkap tentang chunk tertentu.
- **Metadata**: Formulir untuk mengisi elemen seperti `content_type`, `keywords`, dan `difficulty`. Terdapat tombol "Add Content Type" untuk menambahkan lebih dari satu `content_type`.
- **QA Synthetic**: Formulir untuk mengisi pertanyaan sintetik dan tingkat kepercayaan jawaban. Terdapat tombol "Add Synthetic Question" untuk menambahkan lebih dari satu pertanyaan sintetik.
- **Cross Reference**: Formulir untuk mengisi referensi silang. Terdapat tombol "Add Cross Reference" untuk menambahkan lebih dari satu referensi silang.
- **Actions**: Tombol untuk menyimpan atau membatalkan.

#### **4. Halaman Daftar Chunk yang Diisi**
- **Tabel**: Menampilkan daftar chunk yang telah diisi dengan ID, judul buku, indeks awal, indeks akhir, status, dan aksi (Edit, View).
