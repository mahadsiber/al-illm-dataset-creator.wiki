### **Mockup UI untuk Quality Assurance (QA)**

#### **1. Halaman Utama (Dashboard)**
```
-------------------------------------------------
| Dashboard Quality Assurance                   |
-------------------------------------------------
| Welcome, [Nama Pengguna]!                      |
|                                               |
| Quick Actions:                                |
| - Select Chunk to Validate                    |
| - View My Validated Chunks                    |
|                                               |
| Recent Chunks:                                |
| - Chunk 1 (In Progress)                       |
| - Chunk 2 (Completed)                         |
| - Chunk 3 (Completed)                         |
| - Chunk 4 (In Progress)                       |
| - Chunk 5 (Completed)                         |
-------------------------------------------------
| Home | Select Chunk | My Validated Chunks | Help | Logout|
-------------------------------------------------
```

#### **2. Halaman Pilih Chunk untuk Validasi**
```
-------------------------------------------------
| Select Chunk to Validate                      |
-------------------------------------------------
| Chunk ID | Book Title | Start Index | End Index | Status       | Actions |
|-----------------------------------------------|
| 1        | Book A     | 10          | 20        | In Progress  | Validate|
| 2        | Book B     | 30          | 40        | Completed    | View    |
| 3        | Book C     | 50          | 60        | Completed    | View    |
| 4        | Book D     | 70          | 80        | In Progress  | Validate|
| 5        | Book E     | 90          | 100       | Completed    | View    |
-------------------------------------------------
| Home | Select Chunk | My Validated Chunks | Help | Logout|
-------------------------------------------------
```

#### **3. Halaman Validasi Elemen**
```
-------------------------------------------------
| Validate Element Form                         |
-------------------------------------------------
| Chunk ID: 1                                   |
| Book Title: Book A                            |
| Start Index: 10                               |
| End Index: 20                                 |
| Text Chunk:                                   |
| [______________________________]              |
|                                               |
| Metadata:                                     |
| - Content Type 1: [____________________]      |
| - Content Type 2: [____________________]      |
| - Keywords: [____________________]            |
| - Difficulty: [____________________]          |
|                                               |
| QA Synthetic:                                 |
| - Synthetic Question 1: [____________________]|
| - Answer Confidence 1: [____________________] |
| - Synthetic Question 2: [____________________]|
| - Answer Confidence 2: [____________________] |
|                                               |
| Cross Reference:                              |
| - Cross Reference 1: [____________________]   |
| - Cross Reference 2: [____________________]   |
|                                               |
| Validation Feedback:                          |
| - Ratings: [Dropdown]                         |
| - Comments: [____________________]            |
|                                               |
| Actions:                                      |
| - Mark as Valid                               |
| - Request Revision                            |
| - Cancel                                      |
-------------------------------------------------
| Home | Select Chunk | My Validated Chunks | Help | Logout|
-------------------------------------------------
```

#### **4. Halaman Daftar Chunk yang Divalidasi**
```
-------------------------------------------------
| My Validated Chunks                           |
-------------------------------------------------
| Chunk ID | Book Title | Start Index | End Index | Status       | Actions |
|-----------------------------------------------|
| 1        | Book A     | 10          | 20        | In Progress  | Edit    |
| 2        | Book B     | 30          | 40        | Completed    | View    |
| 3        | Book C     | 50          | 60        | Completed    | View    |
| 4        | Book D     | 70          | 80        | In Progress  | Edit    |
| 5        | Book E     | 90          | 100       | Completed    | View    |
-------------------------------------------------
| Home | Select Chunk | My Validated Chunks | Help | Logout|
-------------------------------------------------
```

### **Penjelasan Mockup UI**

#### **1. Halaman Utama (Dashboard)**
- **Quick Actions**: Tombol cepat untuk mengakses fitur utama seperti memilih chunk untuk divalidasi dan melihat daftar chunk yang telah divalidasi.
- **Recent Chunks**: Daftar chunk terakhir yang divalidasi dengan status (e.g., "In Progress", "Completed").

#### **2. Halaman Pilih Chunk untuk Validasi**
- **Tabel**: Menampilkan daftar chunk dengan ID, judul buku, indeks awal, indeks akhir, status, dan aksi (Validate, View).

#### **3. Halaman Validasi Elemen**
- **Informasi Chunk**: Menampilkan informasi lengkap tentang chunk tertentu.
- **Metadata**: Menampilkan elemen-elemen metadata yang telah diisi oleh Pengisi Elemen. QA hanya memeriksa dan memberikan feedback.
- **QA Synthetic**: Menampilkan pertanyaan sintetik dan tingkat kepercayaan jawaban yang telah diisi oleh Pengisi Elemen. QA hanya memeriksa dan memberikan feedback.
- **Cross Reference**: Menampilkan referensi silang yang telah diisi oleh Pengisi Elemen. QA hanya memeriksa dan memberikan feedback.
- **Validation Feedback**: Formulir untuk memberikan rating dan komentar.
- **Actions**: Tombol untuk menandai sebagai valid, meminta revisi, atau membatalkan.

#### **4. Halaman Daftar Chunk yang Divalidasi**
- **Tabel**: Menampilkan daftar chunk yang telah divalidasi dengan ID, judul buku, indeks awal, indeks akhir, status, dan aksi (Edit, View).
