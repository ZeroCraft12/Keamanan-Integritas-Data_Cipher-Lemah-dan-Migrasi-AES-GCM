# Sistem Lama Ber-Cipher Lemah dan Migrasi ke AES-256-GCM

Repositori ini menyimpan seluruh berkas pengerjaan proyek Ujian Akhir Semester (UAS) mata kuliah **Keamanan dan Integritas Data** (S1 Sains Data, FMIPA, Universitas Negeri Surabaya) untuk **Kasus 7: Sistem Lama yang Memakai Cipher Lemah** oleh **Kelompok 2**.

Proyek ini menganalisis kelemahan skema kriptografi klasik (cipher Vigenère) dan mode blok deterministik (AES-256-ECB), mendemonstrasikan simulasi serangan integritas dan kerahasiaan, lalu merancang simulasi migrasi arsip ke enkripsi terautentikasi **AES-256-GCM** dengan format *envelope* dan *Associated Authenticated Data* (AAD).

---

## Tim Penyusun (Kelompok 2)

- **Program Studi:** S1 Sains Data, Fakultas Matematika dan Ilmu Pengetahuan Alam, Universitas Negeri Surabaya
- **Dosen Pengampu:** Hasanuddin Al-Habib, M.Si. & Siska Puspitaningsih, S.Kom., M.Kom.

| No | Nama Lengkap | NIM | Peran Utama |
| :-: | :--- | :---: | :--- |
| 1 | **Muhammad Irfan Pratama** | `25031554135` | Perancangan arsitektur kriptografi, implementasi inti kriptanalisis Vigenère (IoC, Kasiski, *chi-square*), serta enkripsi citra AES-ECB vs AES-GCM. |
| 2 | **Fathan Faqrurozi** | `25031554107` | Pengujian teknis dan keamanan kode, perluasan simulasi serangan (*ECB block-swap*, *wrong-key*/*wrong-nonce*, *nonce-reuse* GCM, *tampering* pasca-migrasi), verifikasi reproduktibilitas, dan pengemasan paket pengumpulan. |
| 3 | **Najwan Farhan Kusuma** | `25031554045` | Analisis kasus dan model ancaman, formulasi matematis IoC, Kasiski, AES-ECB, dan CTR/GHASH, serta penyelarasan tata bahasa EYD V. |
| 4 | **Ariq Yusran** | `25031554070` | Implementasi simulasi migrasi arsip (`GCMKeyContext`, *canonical JSON AAD*, serialisasi *envelope*), diagram alur data/kunci, dan penyusunan pembahasan hasil pengujian. |
| 5 | **Renaldo Agatha Sugiono** | `25031554211` | Analisis keterbatasan dan rencana migrasi produksi, kesimpulan, penataan daftar pustaka IEEE, penyusunan dokumentasi paket, serta finalisasi laporan PDF. |

---

## Struktur Repositori

Direktori akar berisi bahan soal, draf pengerjaan awal, arsip pengumpulan, dan folder paket final `UAS_KID_Kasus7_Kelompok2/`:

```text
Project KID UAS/
├── README.md                                                     # Dokumentasi utama repositori
├── .gitignore                                                    # Aturan pengecualian Git
├── Soal UAS Case Study Kriptografi.pdf                           # Dokumen soal studi kasus UAS
├── KID_UAS.ipynb                                                 # Notebook kerja awal (draf)
├── Laporan Akhir_Project_Keamanan_dan_Integritas_data.docx       # Draf laporan akhir
├── image.png                                                     # Aset gambar uji awal
├── _.jpeg                                                        # Aset referensi/lampiran kerja
├── UAS_KID_Kasus7_Kelompok2.zip                                  # Arsip pengumpulan final
└── UAS_KID_Kasus7_Kelompok2/                                     # Paket final siap eksekusi
    ├── UAS_KID_Kasus7_Kelompok2_Audit.ipynb                      # Notebook pengujian & simulasi migrasi
    ├── UAS_KID_Kasus7_Kelompok2_Laporan.pdf                      # Laporan akhir final (PDF)
    ├── UAS_KID_Kasus7_Kelompok2_Laporan.docx                     # Laporan akhir final (DOCX)
    ├── README.md                                                 # Panduan khusus paket pengumpulan
    ├── requirements.txt                                          # Dependensi Python
    ├── gambar_tux.png                                            # Citra uji enkripsi (512×608 px)
    └── LICENSE_TUX.txt                                           # Lisensi dan atribusi gambar_tux.png
```

---

## Cakupan Eksperimen pada Notebook

Notebook final [`UAS_KID_Kasus7_Kelompok2_Audit.ipynb`](UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Audit.ipynb) menjalankan lima rangkaian pengujian:

1. **Penyiapan Aset Sintetis:** Korpus teks Bahasa Indonesia sintetis (2.269 karakter) dan citra uji `gambar_tux.png` dengan verifikasi hash SHA-256.
2. **Kriptanalisis Vigenère Klasik:** Estimasi panjang kunci menggunakan *Index of Coincidence* (IoC) dan metode Kasiski, pemulihan karakter kunci melalui analisis frekuensi *chi-square*, serta uji sensitivitas pada teks pendek (500 karakter) dan kunci 8 huruf.
3. **Analisis Enkripsi Citra (AES-256-ECB vs AES-256-GCM):** Perbandingan kebocoran pola struktural pada blok 16-byte mode ECB terhadap keluaran acak mode GCM, analisis distribusi blok identik, dan pengukuran waktu eksekusi.
4. **Simulasi Serangan dan Pengujian Integritas:** Uji *bit-flip* pada ciphertext, serangan *ECB block-swap*, pengujian *wrong-key* dan *wrong-nonce*, simulasi dampak *nonce-reuse* pada AES-GCM (kebocoran XOR *keystream*), serta penolakan manipulasi (*tampering*) melalui `InvalidTag`.
5. **Simulasi Migrasi ke Format Envelope AEAD:** Migrasi arsip teks dan citra lama ke format *envelope* AES-256-GCM menggunakan `GCMKeyContext` (nonce 96-bit deterministik unik per pesan), metadata `AAD` berformat JSON kanonis, serialisasi *envelope* (`versi`, `ID kunci`, `nonce`, `AAD`, `ciphertext`, `tag autentikasi 128-bit`), dan verifikasi integritas pasca-migrasi.

---

## Menjalankan Proyek

Prasyarat: **Python 3.10+** dan pustaka pada [`UAS_KID_Kasus7_Kelompok2/requirements.txt`](UAS_KID_Kasus7_Kelompok2/requirements.txt) (`cryptography>=42.0.0`, `numpy>=1.26.0`, `pandas>=2.1.0`, `matplotlib>=3.8.0`, `Pillow>=10.0.0`, `jupyter>=1.0.0`).

```bash
cd UAS_KID_Kasus7_Kelompok2
pip install -r requirements.txt
jupyter notebook UAS_KID_Kasus7_Kelompok2_Audit.ipynb
```

Atau jalankan seluruh sel tanpa antarmuka peramban (*headless*):

```bash
cd UAS_KID_Kasus7_Kelompok2
jupyter nbconvert --to notebook --execute --inplace UAS_KID_Kasus7_Kelompok2_Audit.ipynb
```

Panduan lengkap penggunaan di Google Colab dan verifikasi SHA-256 untuk `gambar_tux.png` tersedia di [`UAS_KID_Kasus7_Kelompok2/README.md`](UAS_KID_Kasus7_Kelompok2/README.md).
