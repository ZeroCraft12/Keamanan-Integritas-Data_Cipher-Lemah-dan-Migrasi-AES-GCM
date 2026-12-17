# UAS Keamanan dan Integritas Data — Kasus 7: Audit Sistem Lama yang Memakai Cipher Lemah (Kelompok 2)

Paket ini berisi seluruh artefak proyek Ujian Akhir Semester (UAS) mata kuliah **Keamanan dan Integritas Data** pada studi kasus **Kasus 7: Audit Sistem Lama yang Memakai Cipher Lemah** beserta simulasi migrasi arsip menuju skema enkripsi terautentikasi modern **AES-256-GCM**.

---

## Identitas Kelompok 2

- **Program Studi:** S1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya
- **Dosen Pengampu:**
  - Hasanuddin Al-Habib, M.Si.
  - Siska Puspitaningsih, S.Kom., M.Kom.

### Anggota dan Pembagian Tugas

| No | Nama Lengkap | NIM | Peran dan Kontribusi |
| :-: | :--- | :---: | :--- |
| 1 | **Muhammad Irfan Pratama** | `25031554135` | Perancangan arsitektur kriptografi serta implementasi inti kriptanalisis Vigenère (IoC, Kasiski, *chi-square*) dan enkripsi gambar AES-ECB vs AES-GCM pada notebook. |
| 2 | **Fathan Faqrurozi** | `25031554107` | Audit teknis dan keamanan kode, perluasan simulasi serangan/manipulasi (*ECB block-swap*, *wrong-key*/*wrong-nonce*, *nonce-reuse* GCM, *tampering* pasca-migrasi), verifikasi reproduktibilitas, dan pengemasan paket pengumpulan. |
| 3 | **Najwan Farhan Kusuma** | `25031554045` | Analisis kasus dan model ancaman (Bab 1–2), penyusunan formulasi matematis IoC, Kasiski, AES-ECB, dan CTR/GHASH (Bab 3), serta penyelarasan tata bahasa EYD V. |
| 4 | **Ariq Yusran** | `25031554070` | Implementasi simulasi migrasi arsip lama (`GCMKeyContext`, *canonical JSON AAD*, serialisasi *envelope*), perancangan diagram alur data/kunci dan metodologi, serta penyusunan Bab 4–5 (implementasi dan pembahasan hasil pengujian). |
| 5 | **Renaldo Agatha Sugiono** | `25031554211` | Analisis keterbatasan sistem dan rencana migrasi produksi (Bab 6), penyusunan kesimpulan dan saran pengembangan (Bab 7), penataan daftar pustaka IEEE, penyusunan `README.md` & `requirements.txt`, serta finalisasi dokumen PDF. |

---

## Struktur Isi Paket Pengumpulan

Paket `UAS_KID_Kasus7_Kelompok2.zip` memuat **6 berkas** yang seluruhnya siap dieksekusi secara mandiri:

```text
UAS_KID_Kasus7_Kelompok2/
├── UAS_KID_Kasus7_Kelompok2_Laporan.pdf   # Laporan akhir lengkap (Bab 1–7, Bab 8 Referensi IEEE, Lampiran A–D)
├── UAS_KID_Kasus7_Kelompok2_Audit.ipynb   # Notebook Jupyter mandiri (audit, simulasi serangan, benchmark, migrasi)
├── README.md                              # Panduan instalasi, eksekusi, dan verifikasi paket ini
├── requirements.txt                       # Daftar pustaka Python beserta versi minimumnya
├── gambar_tux.png                         # Aset gambar dummy uji enkripsi (maskot Linux Tux, 512×608 piksel)
└── LICENSE_TUX.txt                        # Keterangan lisensi dan atribusi aset gambar_tux.png
```

---

## Prasyarat dan Instalasi

- **Python:** versi 3.10 atau lebih baru disarankan.
- **Instalasi dependensi:**

```bash
pip install -r requirements.txt
```

*(Opsional)* Anda dapat membuat lingkungan virtual terlebih dahulu agar instalasi terisolasi:

```bash
python -m venv .venv
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
source .venv/bin/activate

pip install -r requirements.txt
```

---

## Cara Menjalankan Notebook

### 1. Menjalankan Secara Lokal (Jupyter Notebook Interaktif)

1. Ekstrak seluruh isi arsip `UAS_KID_Kasus7_Kelompok2.zip` ke satu direktori kerja.
2. Buka terminal pada direktori hasil ekstrak dan jalankan:

   ```bash
   jupyter notebook UAS_KID_Kasus7_Kelompok2_Audit.ipynb
   ```

3. Pada antarmuka Jupyter, pilih menu **Kernel → Restart & Run All** untuk menjalankan seluruh sel pengujian dari awal hingga akhir.

### 2. Menjalankan Secara Lokal dengan Satu Perintah (*Headless Execution*)

Untuk mengeksekusi ulang seluruh sel notebook secara otomatis tanpa membuka peramban:

```bash
jupyter nbconvert --to notebook --execute --inplace UAS_KID_Kasus7_Kelompok2_Audit.ipynb
```

### 3. Menjalankan di Google Colab (Akun Pribadi)

1. Buka [Google Colab](https://colab.research.google.com/) menggunakan akun Google Anda.
2. Pilih menu **File → Upload notebook**, lalu unggah berkas `UAS_KID_Kasus7_Kelompok2_Audit.ipynb`.
3. *(Opsional)* Anda dapat mengunggah berkas `gambar_tux.png` ke panel berkas sesi Colab (*Files*) berdampingan dengan notebook. Namun, apabila tidak diunggah, notebook telah dilengkapi *fallback* citra tersemat dalam format Base64 yang diverifikasi kecocokan *hash* SHA-256-nya secara otomatis sehingga tetap dapat berjalan penuh tanpa ketergantungan tautan eksternal.
4. Pilih menu **Runtime → Run all** untuk menjalankan seluruh eksperimen.

---

## Verifikasi Integritas Aset Dummy (`gambar_tux.png`)

Untuk menjamin konsistensi eksperimen enkripsi citra AES-256-ECB vs AES-256-GCM, aset gambar *dummy* `gambar_tux.png` (dimensi 512×608 piksel) harus memiliki nilai *hash* **SHA-256** berikut:

```text
7fa2b39fd7a34c763052748cd778dcb1bb7f2f27595cafc5ee85840cd437ddcd
```

Anda dapat memverifikasi integritas berkas secara mandiri sebelum menjalankan notebook:

**Windows (PowerShell):**

```powershell
Get-FileHash .\gambar_tux.png -Algorithm SHA256
```

**Python (lintas platform):**

```bash
python -c "import hashlib; print(hashlib.sha256(open('gambar_tux.png','rb').read()).hexdigest())"
```

**Linux / macOS:**

```bash
sha256sum gambar_tux.png
```

---

## Ringkasan Pengujian dan Catatan Keamanan

Notebook `UAS_KID_Kasus7_Kelompok2_Audit.ipynb` mencakup lima rangkaian eksperimen utama:

1. **Penyiapan Aset Sintetis:** Korpus teks Bahasa Indonesia sintetis (2.269 karakter) dan citra uji `gambar_tux.png` terverifikasi SHA-256.
2. **Kriptanalisis Vigenère Klasik:** Estimasi panjang kunci memakai *Index of Coincidence* (IoC) dan metode Kasiski, pemulihan karakter kunci melalui analisis frekuensi *chi-square*, serta pengujian sensitivitas pada teks pendek (500 karakter) dan kunci lebih panjang (8 huruf).
3. **Audit Enkripsi Citra (AES-256-ECB vs AES-256-GCM):** Demonstrasi kebocoran pola struktural akibat sifat deterministik blok 16-byte pada mode ECB dibandingkan penyamaran acak penuh pada mode GCM, disertai analisis distribusi blok identik dan *benchmark* performa.
4. **Simulasi Serangan dan Pengujian Integritas:** Demonstrasi kegagalan integritas akibat *bit-flip* pada ciphertext, serangan *ECB block-swap*, pengujian *wrong-key* dan *wrong-nonce*, simulasi dampak fatal *nonce-reuse* pada AES-GCM (kebocoran XOR *keystream*), serta verifikasi penolakan manipulasi (*tampering*) melalui pengecualian `InvalidTag`.
5. **Simulasi Migrasi Arsip ke Format Envelope AEAD:** Migrasi arsip teks dan citra lama menuju format *envelope* AES-256-GCM menggunakan pengelola konteks kunci `GCMKeyContext` (nonce 96-bit deterministik unik per pesan), metadata *Associated Authenticated Data* (`AAD`) dalam format JSON kanonis, serialisasi *envelope* lengkap (`versi`, `ID kunci`, `nonce`, `AAD`, `ciphertext`, `tag autentikasi 128-bit`), dan pengujian integritas pasca-migrasi.

> **Catatan Reproduktibilitas & Keamanan Kunci:** Seluruh kunci kriptografi dalam notebook (baik kunci Vigenère maupun kunci AES 256-bit dan parameter *nonce* 96-bit) dibangkitkan secara dinamis menggunakan modul `secrets` (*Cryptographically Secure Pseudo-Random Number Generator*) pada setiap kali eksekusi. Tidak ada kunci produksi ataupun materi rahasia yang ditanam secara permanen (*hardcoded*) di dalam kode maupun laporan.
