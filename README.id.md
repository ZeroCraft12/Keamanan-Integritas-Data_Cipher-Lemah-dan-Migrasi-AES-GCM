# Kasus 7: Audit Sistem Lama yang Memakai Cipher Lemah

[English](README.md) | Bahasa Indonesia

Repositori ini mendokumentasikan proyek Ujian Akhir Semester (UAS) mata kuliah Keamanan dan Integritas Data dengan subjudul *Kriptanalisis Vigenère, Kebocoran Pola AES-ECB, dan Rancangan Migrasi Menuju AES-256-GCM*. Pengujian dilakukan terhadap dua arsip sintetis dalam lingkungan notebook Jupyter yang dapat dijalankan ulang: pemulihan kunci dan teks pada *ciphertext* Vigenère berbahasa Indonesia tanpa kunci awal, evaluasi kebocoran pola struktural AES-256-ECB dibandingkan AES-256-GCM pada citra raster RGB, serta simulasi migrasi arsip menuju format *envelope* JSON/Base64 terautentikasi.

Hasil utama eksekusi tersimpan pada notebook akhir menunjukkan pemulihan karakter sebesar 100,0% di ketiga skenario Vigenère, penurunan pengulangan blok 16 byte dari 90,548% (AES-256-ECB) menjadi 0,000% (AES-256-GCM), keberhasilan 13 dari 13 skenario uji normal, manipulasi, dan serangan, serta penolakan ketiga pengujian *tampering* pasca-migrasi dengan pengecualian `InvalidTag`.

Python 3.10+ | AES-256-GCM | Kriptanalisis IoC & Kasiski | Kasus 7, Kelompok 2

## Temuan Eksperimen Utama

Seluruh angka pada bagian ini berasal langsung dari output eksekusi [UAS_KID_Kasus7_Kelompok2_Audit.ipynb](UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Audit.ipynb) (`nbformat 4.5`, 36 sel yang terdiri atas 24 sel markdown dan 12 sel kode, `execution_count` 1 hingga 12 tanpa galat). Lingkungan eksekusi yang tercatat pada metadata dan output Sel 2 adalah `Python 3.14.4`, `cryptography 50.0.2`, `numpy 2.4.4`, dan `pandas 3.0.2`. Versi `matplotlib`, `Pillow`, dan `jupyter` saat eksekusi tersebut tidak dicetak di output notebook, dan spesifikasi CPU, RAM, maupun sistem operasi mesin eksekusi tidak dicatat pada metadata notebook maupun laporan.

### Kriptanalisis Vigenère

Korpus utama (`arsip_sintetis`) bertema pengelolaan arsip administrasi Indonesia (4 paragraf, 329 kata, 2.634 karakter mentah) dinormalisasi ke huruf kapital A sampai Z menjadi 2.269 karakter. Analisis frekuensi dan *chi-square* memakai korpus referensi Indonesia terpisah (`referensi_indonesia`, 4 paragraf, 293 kata, 2.487 karakter mentah, 2.157 karakter setelah normalisasi) dengan *smoothing* Laplace `+1` per huruf.

Pada eksekusi tersimpan, kunci Vigenère 5 karakter yang dibangkitkan oleh `secrets.choice` dengan pengembalian adalah `AJRRV` (kunci degenerasi satu huruf tunggal ditolak). Lima huruf tersering pada *ciphertext* (`N = 2.269`) adalah `R` (222; 9,78%), `V` (181; 7,98%), `J` (149; 6,57%), `A` (133; 5,86%), dan `N` (126; 5,55%), jauh menyimpang dari garis dasar seragam `1/26` (sekitar 3,85%).

| Metode atau Parameter | Hasil Tercatat |
| :--- | :--- |
| IoC korpus referensi (`ioc_referensi`) | `0,08721` |
| Ambang IoC (`alpha = 0,70`, `m_max = 20`) | `0,07258` |
| Nilai IoC pada kelipatan 5 (`m = 5, 10, 15, 20`) | `0,08242`, `0,08310`, `0,08386`, `0,08359` |
| IoC non-kelipatan 5 (16 kandidat) | rentang `0,04886` hingga `0,05077` (rerata `0,05003`) |
| Uji Kasiski (trigram, seluruh pasangan) | `497` trigram berulang, `1.439` jarak pasangan |
| Kandidat panjang kunci teratas (Kasiski) | `m = 5` dengan `1.274` jarak habis dibagi (`88,53%`), diikuti `m = 2` (`740`; `51,42%`) dan `m = 10` (`658`; `45,73%`) |
| Skor minimum *chi-square* kunci `AJRRV` | `A`: `35,87`, `J`: `24,11`, `R`: `46,17`, `R`: `21,56`, `V`: `44,56` |

Pengujian validasi dan ketahanan berjalan pada tiga konfigurasi berbeda dengan hasil pemulihan penuh (`3/3` lulus):

| Skenario Uji | Panjang Teks | Panjang Kunci Asli | Estimasi Panjang | Kunci Cocok | Akurasi Karakter | *Plaintext* Identik |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Utama | 2.269 | 5 | 5 | `True` | `100,0%` | `True` |
| Minimum soal | 500 | 5 | 5 | `True` | `100,0%` | `True` |
| Kunci lebih panjang | 2.269 | 8 | 8 | `True` | `100,0%` | `True` |

Kunci acak pada skenario 500 karakter dan skenario 8 karakter dibangkitkan secara dinamis saat eksekusi dan tidak dicetak di output notebook.

### Audit Citra: AES-256-ECB dibandingkan AES-256-GCM

Citra uji [gambar_tux.png](UAS_KID_Kasus7_Kelompok2/gambar_tux.png) berukuran `512 × 608` piksel dengan 3 kanal RGB `uint8` (vektor maskot Linux Tux dirasterisasi ke `480 × 571` piksel di tengah kanvas putih `512 × 608`). Berkas PNG terkompresi berukuran `44.952` byte, sedangkan buffer RGB mentah berukuran `933.888` byte (rasio `20,78×`), tepat terbagi ke dalam `58.368` blok AES 16 byte (96 blok per baris). Kedua mode memakai kunci 256 bit independen yang dibangkitkan saat eksekusi, dan GCM menggunakan *nonce* 96 bit (12 byte) serta tag autentikasi 128 bit (16 byte) dengan AAD JSON kanonis `{"arsip":"gambar-tux","dimensi":"512x608","mode":"RGB","versi":1}`.

| Data atau Mode | Total Blok (16 byte) | Blok Unik | Pengulangan Berlebih | Persentase Pengulangan |
| :--- | :---: | :---: | :---: | :---: |
| *Plaintext* RGB mentah | 58.368 | 5.517 | 52.851 | `90,548%` |
| AES-256-ECB | 58.368 | 5.517 | 52.851 | `90,548%` |
| AES-256-GCM | 58.368 | 58.368 | 0 | `0,000%` |

Uji dua blok identik (`bytes([42]) * 16` berulang) mengonfirmasi bahwa ECB menghasilkan *ciphertext* identik (`C1 = C2: True`), sedangkan GCM menghasilkan *ciphertext* berbeda (`C1 = C2: False`). Peta koordinat blok berulang pada `plaintext` dan hasil AES-256-ECB terverifikasi identik elemen demi elemen melalui `np.array_equal`.

Pengukuran kinerja dilakukan sebanyak 20 iterasi atas `933.888` byte RGB mentah pada satu lingkungan eksekusi (`Python 3.14.4`, `cryptography 50.0.2`):

| Mode | Enkripsi (ms) | Dekripsi (ms) | *Throughput* Enkripsi (MB/s) |
| :--- | :---: | :---: | :---: |
| AES-256-ECB | `0,702` | `0,545` | `1.269,4` |
| AES-256-GCM | `1,052` | `0,781` | `846,9` |

Selisih waktu enkripsi AES-256-GCM terhadap AES-256-ECB adalah `+0,350` ms (`1,50×`), sedangkan selisih waktu dekripsinya adalah `+0,236` ms (`1,43×`). Rasio *throughput* enkripsi ECB terhadap GCM adalah `1,50×` (dari `1.269,4 / 846,9`).

### Simulasi Manipulasi dan Serangan (13/13 Sesuai)

Rangkaian uji pada Sel 11 (indeks notebook 29) menjalankan 13 skenario dengan seluruh hasil sesuai ekspektasi (`Sesuai = True`). Pada uji *block-swap*, citra dipotong tepat di tengah (`466.944` byte atau `29.184` blok) untuk menukar paruh atas dan paruh bawah. Uji *nonce-reuse* memakai dua pesan sintetis sepanjang 48 byte dengan pasangan kunci dan *nonce* yang sengaja diulang.

| No | Skenario | Hasil Aktual | Sesuai |
| :-: | :--- | :--- | :---: |
| 1 | ECB normal (RGB mentah) | Data pulih identik | `True` |
| 2 | ECB normal (PKCS#7, 37 byte) | *Padding* dan *unpadding* memulihkan data identik | `True` |
| 3 | GCM normal (RGB mentah) | Data pulih identik dan tag valid | `True` |
| 4 | ECB *ciphertext* diubah 1 bit | Korupsi diam-diam tanpa galat | `True` |
| 5 | ECB *block-swap* (*cut-and-paste*) | Dekripsi berhasil tanpa galat; `60,71%` piksel berpindah | `True` |
| 6 | ECB kunci salah | Output derau acak tanpa galat | `True` |
| 7 | GCM *ciphertext* diubah 1 bit | Ditolak (`InvalidTag`) | `True` |
| 8 | GCM *block-swap* *ciphertext* | Ditolak (`InvalidTag`) | `True` |
| 9 | GCM tag diubah 1 bit | Ditolak (`InvalidTag`) | `True` |
| 10 | GCM AAD diubah | Ditolak (`InvalidTag`) | `True` |
| 11 | GCM kunci salah | Ditolak (`InvalidTag`) | `True` |
| 12 | GCM *nonce* salah | Ditolak (`InvalidTag`) | `True` |
| 13 | GCM *nonce* dipakai ulang (demo) | *Keystream* saling meniadakan: `C1 XOR C2 == P1 XOR P2` (`True`) | `True` |

Keenam kasus tidak valid pada citra AES-256-GCM (nomor 7 hingga 12) memicu `InvalidTag`.

### Simulasi Migrasi ke *Envelope* AEAD

Sel 12 (indeks notebook 32) memigrasikan arsip teks (`TEKS-001`) dan buffer citra RGB mentah (`GAMBAR-001`) ke dalam *envelope* JSON (`sort_keys=True`) yang menyimpan `id`, `jenis`, `versi` (`2`), `key_id` (`key-migrasi-01`), `nonce_b64`, `aad_b64`, `ciphertext_b64`, dan `tag_b64`. Kunci rahasia tidak disertakan di dalam *envelope*. Fungsi `buka_amplop` membangun ulang AAD dari kolom metadata *header* alih-alih mempercayai `aad_b64` secara langsung, sehingga perubahan `key_id` atau atribut *header* lain menggagalkan verifikasi tag GCM.

| ID Arsip | Jenis | Ukuran *Ciphertext* (B) | Ukuran *Envelope* JSON (B) | Penambahan Ukuran | Verifikasi |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `TEKS-001` | `teks-normalisasi` | 2.269 | 3.332 | `+1.063` B (`1,47×`) | `Lulus` |
| `GAMBAR-001` | `gambar-RGB-512x608` | 933.888 | 1.245.496 | `+311.608` B (`1,33×`) | `Lulus` |

Seluruh *nonce* migrasi terverifikasi unik (`True`). Tiga pengujian *tampering* pasca-migrasi terhadap *envelope* `TEKS-001` seluruhnya ditolak dengan pengecualian `InvalidTag`: perubahan *ciphertext*, perubahan tag autentikasi, serta perubahan metadata `key_id` pada AAD menjadi `'key-migrasi-99'`. Notebook juga memigrasikan berkas PNG terkompresi (`GAMBAR-001-PNG`, `44.952` byte) dan memverifikasi pemulihan byte identik (`png_pulih == raw_png`), tetapi ukuran *envelope* JSON terenkripsi untuk `GAMBAR-001-PNG` tidak dicetak pada output notebook (yang dicetak adalah perbandingan ukuran masukan RGB mentah `933.888` byte terhadap PNG `44.952` byte sebesar `20,78×`).

## Metodologi dan Alur Sistem

Alur eksperimen berangkat dari replikasi skema lama tanpa autentikasi, membuktikan kelemahannya secara empiris, lalu mengemas data terverifikasi ke dalam format penyimpanan baru berbasis AES-256-GCM.

```mermaid
flowchart LR
    A["Skema Lama (Vigenère & AES-256-ECB)"] --> B["Kriptanalisis Teks (IoC, Kasiski, Chi-Square)"]
    A --> C["Audit Citra & Simulasi Serangan (13 Skenario)"]
    B --> D["GCMKeyContext & AAD JSON Kanonis"]
    C --> D
    D --> E["Envelope AEAD JSON/Base64 & Uji Tampering (3/3)"]
```

Kelas `GCMKeyContext` menegakkan kunci sepanjang 32 byte (256 bit) dan menghasilkan *nonce* 12 byte (96 bit) melalui kombinasi prefiks acak 4 byte dan *counter* monoton *big-endian* 8 byte sesuai pola konstruksi deterministik NIST SP 800-38D §8.2.1 (`OverflowError` dilempar apabila *counter* mencapai `1 << 64`). AAD dibentuk dalam JSON kanonis tanpa spasi dengan pengurutan kunci:

```python
json.dumps(
    {'id': id_arsip, 'jenis': jenis, 'key_id': key_id, 'versi': versi},
    sort_keys=True,
    separators=(',', ':'),
).encode('utf-8')
```

Contoh AAD yang dihasilkan untuk `TEKS-001` (80 byte) adalah `{"id":"TEKS-001","jenis":"teks-normalisasi","key_id":"key-migrasi-01","versi":2}`, dan untuk `GAMBAR-001` (84 byte) adalah `{"id":"GAMBAR-001","jenis":"gambar-RGB-512x608","key_id":"key-migrasi-01","versi":2}`.

Rencana penerapan produksi dalam [UAS_KID_Kasus7_Kelompok2_Laporan.pdf](UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Laporan.pdf) (Bab 6) dan bagian slide 12 pada [Skrip_Presentasi_UAS_KID_Kasus7_Kelompok2.md](presentation/Skrip_Presentasi_UAS_KID_Kasus7_Kelompok2.md) membagi migrasi ke dalam 6 tahap yang merujuk pada NIST SP 800-57 Part 1 Rev. 5.

## Struktur Repositori

```text
.
├── .gitignore
├── .gitattributes
├── README.md                                  # versi English (halaman utama GitHub)
├── README.id.md                               # berkas ini (Bahasa Indonesia)
├── requirements.txt                           # dependensi di root (selaras dengan paket final)
├── CITATION.cff                               # metadata sitasi
├── UAS_KID_Kasus7_Kelompok2/                  # paket final pengumpulan (7 berkas, tidak diubah)
│   ├── UAS_KID_Kasus7_Kelompok2_Audit.ipynb
│   ├── UAS_KID_Kasus7_Kelompok2_Laporan.pdf
│   ├── UAS_KID_Kasus7_Kelompok2_Laporan.docx
│   ├── README.md
│   ├── requirements.txt
│   ├── gambar_tux.png
│   └── LICENSE_TUX.txt
├── presentation/
│   └── Skrip_Presentasi_UAS_KID_Kasus7_Kelompok2.md
├── docs/
│   └── Soal UAS Case Study Kriptografi.pdf
├── releases/
│   └── UAS_KID_Kasus7_Kelompok2.zip
└── archive/
    ├── KID_UAS.ipynb
    ├── Laporan Akhir_Project_Keamanan_dan_Integritas_data.docx
    ├── image.png
    └── _.jpeg
```

Direktori [UAS_KID_Kasus7_Kelompok2/](UAS_KID_Kasus7_Kelompok2/) berisi 7 berkas final yang dipertahankan tanpa modifikasi. Enam berkas di dalamnya (`UAS_KID_Kasus7_Kelompok2_Laporan.pdf`, `UAS_KID_Kasus7_Kelompok2_Audit.ipynb`, `README.md`, `requirements.txt`, `gambar_tux.png`, dan `LICENSE_TUX.txt`) identik byte-per-byte berdasarkan checksum SHA-256 dengan isi arsip [releases/UAS_KID_Kasus7_Kelompok2.zip](releases/UAS_KID_Kasus7_Kelompok2.zip) (`2.470.272` byte). Berkas [UAS_KID_Kasus7_Kelompok2_Laporan.docx](UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Laporan.docx) hanya disimpan di folder tersebut dan tidak termasuk di dalam arsip ZIP. Dokumen laporan akhir PDF terdiri atas 19 halaman total (sampul, daftar isi dan daftar tabel/gambar, 14 halaman isi utama Bab 1 hingga 7 serta referensi 13 pustaka IEEE, dan 2 halaman lampiran A hingga D).

Direktori `presentation/` memuat [Skrip_Presentasi_UAS_KID_Kasus7_Kelompok2.md](presentation/Skrip_Presentasi_UAS_KID_Kasus7_Kelompok2.md) (403 baris) yang merinci alur bicara untuk 13 slide presentasi beserta pembagian pembicara dan glosarium. Berkas slide HTML dan PDF hasil render yang dirujuk di dalam skrip presentasi tersebut dikecualikan dari pelacakan Git sehingga tidak dipublikasikan di repositori ini.

Dokumen acuan tugas tersimpan di [docs/Soal UAS Case Study Kriptografi.pdf](docs/Soal%20UAS%20Case%20Study%20Kriptografi.pdf) (6 halaman; rubrik penilaian 15% analisis kasus, 20% desain kriptografi, 25% implementasi kode, 20% pengujian dan simulasi serangan, 10% keterbatasan dan rekomendasi, serta 10% kualitas laporan).

Direktori `archive/` menyimpan artefak pra-final dan aset lama tanpa menghapus riwayat repositori. Berkas [archive/KID_UAS.ipynb](archive/KID_UAS.ipynb) merupakan draf awal Google Colab (37 sel dengan satu sel akhir kosong, kunci `HJQFD` tanpa pengembalian, rentang IoC 1 hingga 15 dengan toleransi tetap `0,006`, tanpa *benchmark*, 6 skenario uji, dan AAD berformat pemisah pipa), sedangkan [archive/Laporan Akhir_Project_Keamanan_dan_Integritas_data.docx](archive/Laporan%20Akhir_Project_Keamanan_dan_Integritas_data.docx) adalah draf laporan yang masih memuat *placeholder* identitas. Berkas [archive/image.png](archive/image.png) adalah salinan identik byte-per-byte dari `UAS_KID_Kasus7_Kelompok2/gambar_tux.png`, dan [archive/_.jpeg](archive/_.jpeg) (`672 × 676` piksel, `152.289` byte) adalah foto eksterior gedung kampus UNESA yang nama spesifik gedungnya tidak tercatat dalam berkas repositori.

## Menjalankan Proyek dan Reproduktibilitas

Berkas [requirements.txt](requirements.txt) di root repositori mencerminkan dependensi yang sama persis dengan [UAS_KID_Kasus7_Kelompok2/requirements.txt](UAS_KID_Kasus7_Kelompok2/requirements.txt) untuk Python 3.10 atau lebih baru: `cryptography>=42.0.0`, `numpy>=1.26.0`, `pandas>=2.1.0`, `matplotlib>=3.8.0`, `Pillow>=10.0.0`, dan `jupyter>=1.0.0`.

1. Buat dan aktifkan lingkungan virtual lokal, lalu pasang dependensi dari root repositori.

   ```bash
   python -m venv .venv
   # Windows (PowerShell):
   .\.venv\Scripts\Activate.ps1
   # Linux / macOS:
   source .venv/bin/activate

   pip install -r requirements.txt
   ```

2. Untuk menjalankan notebook secara interaktif di Jupyter dari folder paket final (agar berkas lokal `gambar_tux.png` terbaca langsung), jalankan perintah berikut lalu pilih **Kernel > Restart & Run All**.

   ```bash
   cd UAS_KID_Kasus7_Kelompok2
   jupyter notebook UAS_KID_Kasus7_Kelompok2_Audit.ipynb
   ```

3. Untuk eksekusi ulang otomatis tanpa membuka antarmuka peramban (*headless*):

   ```bash
   jupyter nbconvert --to notebook --execute --inplace UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Audit.ipynb
   ```

4. Untuk menjalankan notebook di Google Colab, unggah `UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Audit.ipynb` melalui menu **File > Upload notebook** lalu jalankan **Runtime > Run all**. Unggahan `gambar_tux.png` bersifat opsional karena notebook memiliki *fallback* Base64 di memori yang diverifikasi SHA-256. Rincian langkah Google Colab dan paket pengumpulan tersedia di [UAS_KID_Kasus7_Kelompok2/README.md](UAS_KID_Kasus7_Kelompok2/README.md).

Sebelum menjalankan eksperimen citra, pastikan nilai hash SHA-256 dari `UAS_KID_Kasus7_Kelompok2/gambar_tux.png` cocok dengan nilai berikut:

```text
7fa2b39fd7a34c763052748cd778dcb1bb7f2f27595cafc5ee85840cd437ddcd
```

Perintah verifikasi menurut platform:

```powershell
# Windows (PowerShell)
Get-FileHash .\UAS_KID_Kasus7_Kelompok2\gambar_tux.png -Algorithm SHA256
```

```bash
# Python lintas platform
python -c "import hashlib; print(hashlib.sha256(open('UAS_KID_Kasus7_Kelompok2/gambar_tux.png','rb').read()).hexdigest())"

# Linux / macOS
sha256sum UAS_KID_Kasus7_Kelompok2/gambar_tux.png
```

## Catatan Keamanan, Keterbatasan, dan Keterbukaan

Pengelola konteks `GCMKeyContext` menyimpan prefiks acak dan *counter* *nonce* hanya di memori runtime. Desain ini memadai untuk simulasi satu proses di notebook, tetapi berisiko menyebabkan pengulangan *nonce* apabila proses dihentikan lalu dimulai ulang atau dijalankan paralel oleh beberapa *worker*. Pada lingkungan produksi, penyimpanan status *nonce* yang persisten dan pengelolaan kunci terpusat melalui KMS atau HSM tetap diperlukan.

Kunci Vigenère, kunci AES 256 bit, dan prefiks *nonce* GCM dibangkitkan secara dinamis pada setiap eksekusi memakai modul `secrets` atau `AESGCM.generate_key(bit_length=256)`. Tidak ada kunci kriptografi statis atau rahasia produksi yang ditanam (*hardcoded*) di dalam kode maupun laporan. Karena seluruh kunci dibangkitkan ulang per eksekusi, keluaran teks kunci dan byte *ciphertext* antar-eksekusi akan berbeda, sedangkan mekanisme verifikasi dan metrik strukturalnya tetap konsisten.

Angka pemulihan Vigenère 100,0% hanya berlaku pada korpus teks sintetis berbahasa Indonesia yang telah dinormalisasi ke huruf A sampai Z (panjang 500 sampai 2.269 karakter, panjang kunci 5 sampai 8 huruf) dengan spasi, angka, dan tanda baca dihapus sebelum enkripsi. Laporan akhir Bab 6.1 mencatat bahwa teks yang jauh lebih pendek (di bawah sekitar 250 karakter), kunci yang lebih panjang, atau teks dengan banyak singkatan tidak baku dapat menurunkan akurasi pemulihan.

Angka pengulangan blok AES-256-ECB sebesar 90,548% mencerminkan karakteristik ilustrasi vektor berbidang warna datar (Tux). Foto alami dapat memperlihatkan pola visual yang lebih samar, tetapi sifat tidak aman IND-CPA dan kerentanan *block-swap* diam-diam tetap berlaku. Di sisi lain, autentikasi AES-256-GCM tidak membuktikan keaslian arsip lama sebelum proses migrasi dimulai dan tidak menyediakan nirsangkal (*non-repudiation*) karena memakai kunci simetris.

Waktu *benchmark* (`0,702` ms dan `1,052` ms untuk enkripsi `933.888` byte) hanya diukur pada satu lingkungan eksekusi tanpa catatan model CPU, kapasitas RAM, maupun versi sistem operasi, sehingga angka absolutnya tidak dapat dijadikan acuan lintas perangkat keras. Nilai entropi Shannon ataupun entropi byte tidak dihitung pada notebook maupun laporan akhir, sehingga tidak dicantumkan dalam repositori ini.

Pencatatan penggunaan alat AI berbeda pada beberapa artefak sesuai waktu pembuatannya: draf [archive/KID_UAS.ipynb](archive/KID_UAS.ipynb) (Sel 35) menyebut `ChatGPT`, notebook akhir [UAS_KID_Kasus7_Kelompok2_Audit.ipynb](UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Audit.ipynb) (Sel 35) memuat pernyataan penggunaan AI generatif secara umum tanpa menyebut nama model, laporan akhir [UAS_KID_Kasus7_Kelompok2_Laporan.pdf](UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Laporan.pdf) (Lampiran D) mencatat `Gemini 4 Hydrogen (Medium)` beserta lima contoh *prompt*, dan berkas slide presentasi lokal yang tidak dilacak di Git (Slide 2, 13 slide) mencatat `Codex` untuk penyusunan slide serta `ImageGen` untuk ilustrasi.

Repositori root ini belum memiliki berkas `LICENSE` perangkat lunak yang ditetapkan. Keterangan lisensi yang tersedia di repositori hanya mengatur aset gambar maskot Linux Tux melalui [UAS_KID_Kasus7_Kelompok2/LICENSE_TUX.txt](UAS_KID_Kasus7_Kelompok2/LICENSE_TUX.txt), yakni desain asli Larry Ewing (`lewing@isc.tamu.edu`) menggunakan The GIMP (1996) dan sumber vektor merek Inkscape `share/branding/tux.svg`.

## Tim Penyusun dan Konteks Akademik

Proyek ini disusun oleh Kelompok 2 untuk Ujian Akhir Semester (UAS) mata kuliah Keamanan dan Integritas Data pada Semester Gasal 2026/2027 (tahun sampul laporan 2026), Program Studi S1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam (FMIPA), Universitas Negeri Surabaya (UNESA). Kode mata kuliah dan pembagian kelas paralel tidak tercatat pada artefak repositori.

Dosen pengampu: Hasanuddin Al-Habib, M.Si. dan Siska Puspitaningsih, S.Kom., M.Kom.

| No | Nama Lengkap | NIM | Peran dan Kontribusi |
| :-: | :--- | :---: | :--- |
| 1 | Muhammad Irfan Pratama | `25031554135` | Perancangan arsitektur kriptografi serta implementasi inti kriptanalisis Vigenère (IoC, Kasiski, *chi-square*) dan enkripsi citra AES-ECB dibandingkan AES-GCM pada notebook. |
| 2 | Fathan Faqrurozi | `25031554107` | Tinjauan teknis dan keamanan kode, perluasan simulasi serangan dan manipulasi (*ECB block-swap*, *wrong-key*/*wrong-nonce*, *nonce-reuse* GCM, *tampering* pasca-migrasi), verifikasi reproduktibilitas, dan pengemasan paket pengumpulan. |
| 3 | Najwan Farhan Kusuma | `25031554045` | Pemodelan kasus dan ancaman (Bab 1 hingga 2), formulasi matematis IoC, Kasiski, AES-ECB, dan CTR/GHASH (Bab 3), serta penyelarasan Bahasa Indonesia sesuai EYD V. |
| 4 | Ariq Yusran | `25031554070` | Implementasi simulasi migrasi arsip lama (`GCMKeyContext`, AAD JSON kanonis, serialisasi *envelope*), diagram alur data, kunci, dan metodologi, serta penyusunan Bab 4 hingga 5. |
| 5 | Renaldo Agatha Sugiono | `25031554211` | Analisis keterbatasan sistem dan rencana migrasi produksi (Bab 6), kesimpulan dan saran pengembangan (Bab 7), daftar pustaka IEEE, penyusunan `README.md` dan `requirements.txt` paket, serta finalisasi dokumen PDF. |

Metadata sitasi formal repositori tersedia di [CITATION.cff](CITATION.cff).
