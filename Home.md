# **Dokumen Sistem Manajemen Alur Kerja untuk Dataset AL ILLM**

## **1. Pendahuluan**

### **1.1 Tujuan**
Dokumen ini bertujuan untuk mendeskripsikan sistem manajemen alur kerja untuk aplikasi "AL ILLM Dataset Creator." Dokumen ini mencakup alur kerja, peran pengguna, dan langkah-langkah yang diperlukan untuk mengelola dataset dari awal hingga akhir.

### **1.2 Lingkup**
Dokumen ini mencakup:
- Alur kerja dari unggah sumber teks hingga ekspor dataset.
- Peran dan tugas masing-masing pengguna.
- Diagram alur kerja dan tabel yang memudahkan pemahaman.

## **2. Peran dan Tugas Pengguna**

| **Peran**          | **Tugas**                                                                 |
|--------------------|---------------------------------------------------------------------------|
| Manajer Dataset    | Mengunggah sumber teks, mengimpor dokumen teks, mengelola dataset, mengekspor dataset. |
| Pembuat Chunk      | Membuat chunk dari dokumen teks, menentukan detail chunk, menyimpan chunk. |
| Pengisi Elemen     | Memilih chunk, mengisi elemen formulir, menyimpan perubahan.              |
| Reviewer           | Memilih chunk, mereview elemen, menandai chunk sebagai disetujui atau perlu revisi. |
| Quality Assurance  | Memantau kualitas data, memvalidasi data, menandai data sebagai valid atau tidak valid. |

## **3. Alur Kerja**

### **3.1 Diagram Alur Kerja**

```mermaid
flowchart TD
    A[Unggah Sumber Teks]:::manager -->|Manajer Dataset| B[Impor Dokumen Teks]:::manager
    B -->|Pembuat Chunk| C[Buat Chunk]:::creator
    C -->|Pembuat Chunk| D[Simpan Chunk]:::creator
    D -->|Pengisi Elemen| E[Pilih Chunk]:::filler
    E -->|Pengisi Elemen| F[Isi Elemen Formulir]:::filler
    F -->|Pengisi Elemen| G[Simpan Perubahan]:::filler
    G -->|Reviewer| H[Pilih Chunk]:::reviewer
    H -->|Reviewer| I[Review Elemen]:::reviewer
    I -->|Reviewer| J{Setujui atau Revisi?}:::reviewer
    J -->|Revisi| E
    J -->|Setujui| K[Tandai Sebagai Disetujui]:::reviewer
    K -->|Quality Assurance| L[Pantau Kualitas Data]:::qa
    L -->|Quality Assurance| M[Validasi Data]:::qa
    M -->|Quality Assurance| N{Data Valid?}:::qa
    N -->|Tidak| E
    N -->|Ya| O[Tandai Sebagai Valid]:::qa
    O -->|Manajer Dataset| P[Kelola Dataset]:::manager
    P -->|Manajer Dataset| Q[Ekspor Dataset]:::manager
    Q -->|Manajer Dataset| R[Dataset Diekspor]:::manager

    classDef manager fill:#8BC34A,stroke:#333,stroke-width:2px,color:#FFF
    classDef creator fill:#FFC107,stroke:#333,stroke-width:2px,color:#FFF
    classDef filler fill:#03A9F4,stroke:#333,stroke-width:2px,color:#FFF
    classDef reviewer fill:#9C27B0,stroke:#333,stroke-width:2px,color:#FFF
    classDef qa fill:#F44336,stroke:#333,stroke-width:2px,color:#FFF
```

### **3.2 Deskripsi Langkah-Langkah**

| **Langkah** | **Peran**          | **Deskripsi**                                                                 |
|-------------|--------------------|-------------------------------------------------------------------------------|
| 1           | Manajer Dataset    | Mengunggah sumber teks yang akan diolah.                                      |
| 2           | Pembuat Chunk      | Membuat chunk dari dokumen teks yang diimpor. `book_title`, `chapter`, `section`, `context_before`, `context_after`, `author`, dan `chunk_id` otomatis dihasilkan. Chunk otomatis tersimpan. |
| 3           | Pengisi Elemen     | Memilih chunk yang akan diisi.                                                |
| 4           | Pengisi Elemen     | Mengisi elemen formulir seperti `metadata`, `qa_synthetic`, `cross_reference`. |
| 5           | Pengisi Elemen     | Menyimpan perubahan yang telah dilakukan.                                     |
| 6           | Reviewer           | Memilih chunk yang akan direview.                                             |
| 7           | Reviewer           | Mereview elemen-elemen yang telah diisi.                                      |
| 8           | Reviewer           | Memutuskan apakah chunk disetujui atau perlu direvisi.                        |
| 9           | Reviewer           | Menandai chunk sebagai disetujui jika tidak perlu direvisi.                   |
| 10          | Quality Assurance  | Memantau kualitas data yang telah disetujui.                                  |
| 11          | Quality Assurance  | Memvalidasi data untuk memastikan kualitas.                                   |
| 12          | Quality Assurance  | Memeriksa apakah data valid. Jika tidak valid, kembali ke langkah 3.          |
| 13          | Quality Assurance  | Menandai data sebagai valid jika valid.                                       |
| 14          | Manajer Dataset    | Mengelola dataset, termasuk mengatur status dataset.                         |
| 15          | Manajer Dataset    | Mengekspor dataset yang telah selesai.                                        |
| 16          | Manajer Dataset    | Dataset berhasil diekspor.                                                    |

## **4. Detail Langkah-Langkah**

### **4.1 Pembuat Chunk**
- **Membuat Chunk**: Pembuat Chunk menyeleksi satu paragraf, satu kalimat, atau beberapa kalimat. Setelah itu, klik "Create Chunk". Otomatis akan dihasilkan `book_title`, `chapter`, `section`, `context_before`, `context_after`, `author`, dan `chunk_id`. Chunk otomatis tersimpan.

### **4.2 Pengisi Elemen**
- **Mengisi Elemen Formulir**:
  - **Metadata**:
    - **Content Type**: Dropdown dengan fuzzy search. Pengguna dapat memilih content type dengan mengetikkan beberapa karakter, dan sistem akan menampilkan opsi yang sesuai.
    - **Keywords**: Dapat diketik manual atau dipilih dari chunk dengan klik kanan "Set as Keyword".
    - **Difficulty**: Dropdown dengan pilihan seperti "Basic", "Intermediate", "Advanced". Tingkat kesulitan ditentukan berdasarkan kompleksitas teks dan konsep yang terkandung di dalamnya.
  - **QA Synthetic**:
    - **Synthetic Question**: Dapat diketik manual atau menggunakan AI-generated recommendation. AI akan memberikan rekomendasi pertanyaan berdasarkan teks chunk.
    - **Answer Confidence**: Dropdown dengan pilihan seperti "High", "Medium", "Low".
  - **Cross Reference**: Dapat diketik manual atau menggunakan AI-generated recommendation. AI akan memberikan rekomendasi referensi silang berdasarkan teks chunk.

### **4.3 Reviewer**
- **User Feedback**: User feedback dapat diisi oleh Reviewer setelah mereview elemen-elemen. Feedback ini akan digunakan untuk perbaikan data dan evaluasi kinerja pengguna.

### **4.4 Quality Assurance**
- **Validasi Data**: Mekanisme validasi data melibatkan pemeriksaan konsistensi, keakuratan, dan kelengkapan data. Jika data tidak valid, Quality Assurance akan memberikan feedback kepada Pengisi Elemen untuk perbaikan.

### **4.5 Sistem Locking**
- **Chunk Locking**: Ketika sebuah chunk sedang dikerjakan oleh satu pengguna, sistem akan mengunci chunk tersebut sehingga tidak dapat diakses oleh pengguna lain. Notifikasi akan diberikan jika ada pengguna lain yang mencoba mengakses chunk yang sedang dikunci.

### **4.6 Ekspor Dataset**
- **Ekspor Dataset**: Dataset diekspor dalam format JSON. Proses ekspor melibatkan pengumpulan semua chunk yang telah disetujui dan divalidasi, kemudian menggabungkannya menjadi satu file JSON.

### **4.7 Audit Log**
- **Audit Log**: Sistem mencatat setiap perubahan yang dilakukan oleh pengguna, termasuk pembuatan chunk, pengisian elemen, dan review. Audit log ini dapat diakses oleh Manajer Dataset untuk memantau aktivitas pengguna.

### **4.8 Notifikasi**
- **Notifikasi**: Pengguna akan menerima notifikasi jika ada perubahan atau revisi yang perlu dilakukan. Notifikasi ini akan muncul di dashboard pengguna.

## **5. Lampiran**
- **Lampiran A**: [[Format Dataset JSON]]
- **Lampiran B**: [[Mockup UI]]