# Skrip Presentasi: Audit Sistem Lama yang Memakai Cipher Lemah

Panduan bicara ini disusun mengikuti isi [UAS_KID_Kasus7_Kelompok2_Presentasi.pdf](UAS_KID_Kasus7_Kelompok2_Presentasi.pdf) yang terdiri dari 13 slide. Bahasanya dibuat lisan dan sederhana agar nyaman diucapkan di depan dosen dan teman kelas.

Aturan baca cepat:
- Bagian **Naskah Bicara** adalah kalimat yang bisa langsung Anda ucapkan atau sesuaikan dengan gaya bicara sendiri.
- Bagian **Istilah di Slide Ini** memuat kepanjangan dan arti singkat istilah baru yang muncul di slide tersebut.
- Di bagian akhir ada **Kamus Lengkap Istilah dan Singkatan** untuk rujukan cepat saat latihan maupun sesi tanya jawab.
- Jangan memakai angka di luar yang tertulis pada slide. Untuk pembagian pembicara, Anda dapat membagi per bagian sesuai tabel kontribusi di Slide 2 (saran opsional ada di bawah).

## Saran Opsional Pembagian Pembicara

Pembagian ini hanya saran berdasarkan kontribusi masing-masing anggota yang tertulis di Slide 2, dan bisa diubah sesuai kesepakatan kelompok:

| Pembicara | Nama (berdasarkan Slide 2) | Slide | Topik |
| --- | --- | --- | --- |
| 1 | Muhammad Irfan Pratama | Slide 1 sampai 3 | Pembukaan, tim penyusun, dan ruang lingkup audit |
| 2 | Najwan Farhan Kusuma | Slide 4 sampai 5 | Hasil audit teks Vigenère dan audit gambar ECB |
| 3 | Fathan Faqrurozi | Slide 6 sampai 8 | Kinerja, cara kerja AES-256-GCM, dan uji integritas |
| 4 | Ariq Yusran | Slide 9 sampai 11 | Proses migrasi, hasil migrasi, dan efisiensi PNG |
| 5 | Renaldo Agatha Sugiono | Slide 12 sampai 13 | Tahap penerapan ke produksi, kesimpulan, dan diskusi |

---

## Slide 1 / 13: Sampul dan Judul

**Tampilan slide:** Judul "Audit Sistem Lama yang Memakai Cipher Lemah", subjudul "Migrasi arsip teks dan gambar ke AES-256-GCM", identitas Kelompok 2.

**Naskah Bicara:**

Selamat pagi/siang Bapak dan Ibu dosen serta teman-teman semuanya. Kami dari Kelompok 2, Program Studi S1 Sains Data, FMIPA, Universitas Negeri Surabaya. Pada Ujian Akhir Semester mata kuliah Keamanan dan Integritas Data ini, kami mempresentasikan hasil pengerjaan Studi Kasus 7 dengan judul: Audit Sistem Lama yang Memakai Cipher Lemah, beserta simulasi migrasi arsip teks dan gambar ke AES-256-GCM.

Secara singkat, kami memeriksa seberapa aman cara penguncian data lama, lalu menguji penggantinya yang lebih modern. Mari kita mulai dari susunan tim kami.

**Istilah di Slide Ini:**
- **KID**: Keamanan dan Integritas Data. Nama mata kuliah yang membahas cara menjaga data agar tetap rahasia dan utuh.
- **UAS**: Ujian Akhir Semester. Evaluasi akhir pada satu semester perkuliahan.
- **S1**: Strata 1. Jenjang pendidikan sarjana.
- **FMIPA**: Fakultas Matematika dan Ilmu Pengetahuan Alam. Nama fakultas di Universitas Negeri Surabaya.
- **Cipher**: Sandi atau aturan untuk mengacak data agar tidak mudah dibaca orang tanpa izin.
- **AES-256-GCM**: Advanced Encryption Standard 256-bit Galois/Counter Mode. Standar penguncian data modern yang memakai kunci 256 bit dan sekaligus mengecek keutuhan berkas.

---

## Slide 2 / 13: Tim Penyusun

**Tampilan slide:** Daftar dosen pengampu serta 5 anggota Kelompok 2 beserta NIM dan tugas utamanya.

**Naskah Bicara:**

Proyek ini dibimbing oleh Bapak Hasanuddin Al-Habib, M.Si. dan Ibu Siska Puspitaningsih, S.Kom., M.Kom. Tim kami terdiri dari lima orang:
- Muhammad Irfan Pratama, NIM 25031554135, pada arsitektur kriptografi dan implementasi audit.
- Fathan Faqrurozi, NIM 25031554107, pada audit kode dan pengujian integritas.
- Najwan Farhan Kusuma, NIM 25031554045, pada model ancaman dan formulasi matematis.
- Ariq Yusran, NIM 25031554070, pada simulasi migrasi dan pembahasan hasil.
- Renaldo Agatha Sugiono, NIM 25031554211, pada rencana migrasi dan penyusunan laporan.

Sebagai keterangan sumber, penyusunan slide kami bantu dengan Codex dan ilustrasinya dibuat dengan ImageGen, mengacu pada Lampiran C laporan kelompok.

Sekarang kita masuk ke masalah yang ingin kami audit.

**Istilah di Slide Ini:**
- **NIM**: Nomor Induk Mahasiswa. Nomor identitas unik setiap mahasiswa.
- **M.Si.**: Magister Sains. Gelar pascasarjana bidang sains.
- **S.Kom.**: Sarjana Komputer. Gelar sarjana bidang komputer.
- **M.Kom.**: Magister Komputer. Gelar pascasarjana bidang komputer.
- **Kriptografi**: Ilmu mengacak dan melindungi informasi agar aman saat disimpan atau dikirim.
- **Codex & ImageGen**: Alat bantu berbasis kecerdasan buatan yang digunakan kelompok dalam menyusun slide dan membuat ilustrasi.

---

## Slide 3 / 13: Ruang Lingkup (Apa yang harus dilindungi?)

**Tampilan slide:** Perbandingan dua pertanyaan utama (kerahasiaan dan integritas) serta dua arsip simulasi: `TEKS-001` dan `GAMBAR-001` (ilustrasi Tux).

**Naskah Bicara:**

Bayangkan sebuah instansi yang masih memakai dua cara lama untuk menyimpan arsip. Teks administrasi dikunci dengan sandi klasik Vigenère, sedangkan gambar dikunci dengan AES-256-ECB.

Dari kondisi itu, kami mengajukan dua pertanyaan sederhana:
Pertama, soal kerahasiaan: kalau seseorang menyalin berkas terenkripsi tanpa izin, informasi apa yang masih bisa dia kenali?
Kedua, soal integritas: kalau isi atau identitas berkas diam-diam diubah, bisakah aplikasi menyadarinya sebelum petugas membuka arsip itu?

Untuk mengujinya dengan aman, kami tidak memakai data pribadi dan tidak menyentuh sistem produksi nyata. Semua pengujian berjalan di notebook menggunakan dua arsip simulasi: `TEKS-001`, yaitu teks administrasi buatan sepanjang 2.269 huruf setelah dinormalisasi, dan `GAMBAR-001`, yaitu ilustrasi Tux berukuran 512 kali 608 piksel RGB.

Mari kita lihat hasil audit yang pertama, yaitu pada arsip teks.

**Istilah di Slide Ini:**
- **Vigenère**: Sandi klasik yang menggeser setiap huruf memakai kata kunci berulang.
- **AES-256-ECB**: Advanced Encryption Standard 256-bit Electronic Codebook. Penguncian data yang mengunci tiap potongan (blok) secara terpisah dan memakai aturan yang sama persis untuk isi yang sama.
- **Kerahasiaan**: Sifat data agar tidak bisa dibaca oleh pihak yang tidak berhak.
- **Integritas**: Kepastian bahwa isi dan identitas data tidak berubah tanpa terdeteksi.
- **Teks sintetis**: Teks buatan untuk keperluan uji coba, bukan dokumen asli.
- **Normalisasi**: Menyeragamkan teks sebelum dikunci, dalam uji ini menjadi huruf A sampai Z saja.
- **Piksel RGB**: Picture Element Red, Green, Blue. Titik warna terkecil pada gambar yang disusun dari komponen merah, hijau, dan biru.
- **Notebook**: Lembar kerja digital (seperti Jupyter Notebook) tempat kode, data uji, dan hasil dijalankan bersama.
- **Sistem produksi**: Sistem asli yang dipakai operasional sehari-hari oleh instansi.
- **Tux**: Ilustrasi maskot penguin Linux karya Larry Ewing, versi vektor dari Inkscape.

---

## Slide 4 / 13: Audit Teks (Kerahasiaan teks Vigenère)

**Tampilan slide:** Kutipan teks sintetis `TEKS-001` di kiri, angka besar `100%` di kanan.

**Naskah Bicara:**

Di sebelah kiri ada contoh kutipan dari `TEKS-001` sebelum dinormalisasi ke huruf A sampai Z. Isinya kalimat administrasi biasa berbahasa Indonesia, misalnya tentang instansi yang menerima dokumen dari bagian pelayanan setiap hari.

Hasil pengujian kami pada sandi Vigenère menunjukkan angka 100%. Artinya, seluruh huruf teks asli berhasil kami pulihkan pada ketiga skenario uji. Tim dapat membaca kembali isi teks administrasi itu tanpa mengetahui kunci awalnya sama sekali.

Perlu kami catat dengan jujur, hasil 100% ini terbatas pada teks sintetis berbahasa Indonesia yang kami uji, termasuk sampel pendek berisi 500 huruf. Intinya, Vigenère sudah tidak layak dipakai untuk melindungi arsip teks.

Selanjutnya, bagaimana nasib arsip gambar yang memakai AES-256-ECB?

**Istilah di Slide Ini:**
- **Enkripsi / Teks terenkripsi**: Data yang sudah diacak memakai kunci agar tidak langsung terbaca.
- **Pemulihan teks asli**: Proses mendapatkan kembali isi teks semula dari teks terenkripsi tanpa mengetahui kunci awalnya.

---

## Slide 5 / 13: Audit Gambar (Siluet Tux masih terlihat pada ECB)

**Tampilan slide:** Angka besar `90,548%` di kiri, perbandingan gambar hasil enkripsi AES-256-ECB (kiri, siluet Tux terlihat) dan AES-256-GCM (kanan, tampak acak penuh).

**Naskah Bicara:**

Kalau kita lihat gambar di kanan, perbedaannya langsung kelihatan jelas. Pada sisi kiri, hasil enkripsi AES-256-ECB masih memperlihatkan siluet penguin Tux dengan garis warna vertikal. Sebaliknya, pada sisi kanan, hasil enkripsi AES-256-GCM tampak seperti titik acak penuh tanpa bentuk apa pun.

Kenapa bentuk Tux bisa tembus pada ECB? Gambar ini memiliki 933.888 byte data piksel RGB mentah. Ketika dipecah menjadi blok 16 byte, totalnya ada 58.368 blok. Karena mode ECB selalu menghasilkan keluaran yang sama untuk masukan blok yang sama, area warna polos pada Tux menghasilkan pengulangan besar. Tercatat ada 52.851 blok yang berulang, atau 90,548% dari seluruh blok, sehingga hanya tersisa 5.517 blok unik.

Pada hasil GCM, setiap blok dari 58.368 blok itu berbeda. Tidak ada pola yang bisa ditebak dari gambar hasil enkripsi.

Melihat hasilnya jauh lebih aman, pertanyaan berikutnya wajar muncul: apakah GCM jauh lebih lambat?

**Istilah di Slide Ini:**
- **Blok**: Potongan data berukuran tetap. Pada AES, satu blok berisi 16 byte data.
- **Byte**: Satuan ukuran data komputer; 1 byte sama dengan 8 bit.
- **Blok unik**: Potongan data terenkripsi yang berbeda dari potongan lainnya.
- **GCM**: Galois/Counter Mode. Mode enkripsi modern yang membuat keluaran tampak acak dan sekaligus mengecek keutuhan data.

---

## Slide 6 / 13: Kinerja (Berapa waktu tambahan untuk GCM?)

**Tampilan slide:** Batang perbandingan waktu rata-rata 20 iterasi (enkripsi dan dekripsi) di kiri, angka besar `0,350 ms` di kanan.

**Naskah Bicara:**

Kami mengukur rata-rata waktu proses sebanyak 20 iterasi pada 933.888 byte piksel RGB mentah.

Untuk enkripsi, ECB butuh rata-rata 0,702 milidetik, sedangkan GCM butuh 1,052 milidetik. Tambahan waktunya hanya 0,350 milidetik per gambar. Untuk dekripsi, ECB butuh 0,545 milidetik dan GCM butuh 0,781 milidetik, jadi selisihnya 0,236 milidetik.

Tambahan waktu sekecil ini sangat masuk akal, apalagi saat membuka arsip GCM juga sekaligus memeriksa apakah data masih utuh atau sudah berubah. Tentu angka ini berlaku khusus pada lingkungan uji kelompok kami.

Sekarang, bagaimana sebenarnya cara AES-256-GCM menjaga keamanan arsip kita?

**Istilah di Slide Ini:**
- **Iterasi**: Jumlah pengulangan pengujian untuk mendapatkan nilai rata-rata (dalam uji ini 20 kali).
- **Dekripsi**: Proses membuka kembali data terenkripsi menjadi data asli memakai kunci.
- **ms (milidetik)**: Satuan waktu seperseribu detik (0,001 detik).

---

## Slide 7 / 13: Rancangan Pengganti (Cara AES-256-GCM melindungi arsip)

**Tampilan slide:** Tiga poin mekanisme perlindungan AEAD, AAD, tag 128 bit, dan nonce 96 bit, disertai ilustrasi lapisan perlindungan di kanan.

**Naskah Bicara:**

AES-256-GCM termasuk kategori enkripsi terautentikasi atau AEAD. Artinya, satu proses langsung menjaga dua hal sekaligus: menyamarkan isi arsip dan mengecek apakah berkasnya masih utuh saat dibuka.

Ada tiga bagian penting dalam rancangan kami, mengacu pada pedoman NIST SP 800-38D dan pustaka PyCA AESGCM:
Pertama, metadata tetap terbaca agar sistem mudah mengenali arsip. Informasi seperti ID arsip, jenis data, versi format, dan ID kunci ikut dijaga sebagai AAD, yaitu data tambahan terautentikasi. Jadi walau metadata tidak diacak, orang tidak bisa mengubahnya diam-diam.
Kedua, setiap paket punya tag autentikasi sepanjang 128 bit. Tag ini semacam segel digital. Aplikasi hanya mau menerima isi arsip kalau tag-nya cocok dengan data dan metadata.
Ketiga, setiap arsip mendapat nonce sepanjang 96 bit. Nonce adalah nilai unik yang hanya boleh dipakai satu kali untuk kunci yang sama, supaya enkripsi tidak menghasilkan pola berulang.

Mari kita buktikan apakah segel ini benar-benar bekerja saat ada perubahan data.

**Istilah di Slide Ini:**
- **AEAD**: Authenticated Encryption with Associated Data. Skema enkripsi yang menjaga kerahasiaan isi sekaligus memastikan keutuhan isi dan data tambahan terkait.
- **AAD**: Additional Authenticated Data (juga disebut Associated Authenticated Data). Data tambahan seperti metadata yang tidak dirahasiakan, tetapi ikut diperiksa keutuhannya.
- **Metadata**: Informasi penjelas tentang suatu berkas, misalnya ID arsip, jenis data, versi, dan ID kunci.
- **Tag autentikasi**: Nilai pemeriksa sepanjang 128 bit (seperti segel) untuk memastikan isi dan metadata tidak berubah.
- **Nonce**: Number used once. Nilai unik sepanjang 96 bit yang tidak boleh dipakai ulang bersama kunci yang sama.
- **Bit**: Satuan data terkecil di komputer (bernilai 0 atau 1).
- **ID**: Identifier. Kode penanda unik untuk suatu arsip atau kunci.
- **NIST SP 800-38D**: National Institute of Standards and Technology Special Publication 800-38D. Dokumen standar resmi NIST yang menjelaskan aturan AES-GCM.
- **PyCA**: Python Cryptographic Authority. Pengelola pustaka kriptografi Python, termasuk modul `AESGCM`.

---

## Slide 8 / 13: Uji Integritas (Kapan GCM menolak arsip?)

**Tampilan slide:** Tabel hasil 7 kasus verifikasi gambar GCM di kiri, angka besar `6 dari 6` dan keterangan galat `InvalidTag` di kanan.

**Naskah Bicara:**

Dari total 13 skenario pengujian pada proyek, tujuh di antaranya memeriksa verifikasi gambar pada GCM seperti pada tabel di kiri.

Saat data masih utuh, 1 kali pengujian langsung diterima. Lalu kami menguji enam kasus bermasalah:
- 2 kasus saat isi terenkripsi diubah,
- 2 kasus saat tag atau AAD diubah,
- dan 2 kasus saat kunci atau nonce yang dipakai salah.

Hasilnya, 6 dari 6 kasus bermasalah itu ditolak dan menghasilkan galat `InvalidTag`. Aplikasi langsung menolak berkas sebelum petugas membukanya. Bandingkan dengan pengujian ECB: saat data berubah atau kuncinya salah, aplikasi ECB tetap menampilkan gambar yang rusak tanpa peringatan apa pun.

Kalau begitu, bagaimana cara memindahkan arsip lama ke format baru ini?

**Istilah di Slide Ini:**
- **InvalidTag**: Pesan galat pada pustaka PyCA `AESGCM` yang menandakan segel (tag autentikasi) tidak cocok, sehingga data dianggap berubah atau kunci/nonce/AAD salah.
- **Galat**: Kesalahan atau peringatan penolakan yang dimunculkan program (dalam bahasa Inggris disebut *error*).

---

## Slide 9 / 13: Simulasi Migrasi (Bagaimana arsip lama dipindahkan?)

**Tampilan slide:** Tiga langkah migrasi bernomor 01 sampai 03 di kiri, contoh susunan paket JSON/Base64 untuk `TEKS-001` di kanan.

**Naskah Bicara:**

Proses pemindahan arsip lama kami lakukan dalam tiga langkah:
Langkah 01, buka arsip dengan kunci lama. Pemilik arsip memakai kunci yang sah dan memeriksa isi arsip sebelum memindahkannya.
Langkah 02, enkripsi ulang dengan AES-256-GCM. Aplikasi memakai kunci baru dan nonce yang berbeda untuk setiap arsip. Metadata disusun menjadi AAD dalam format JSON kanonis.
Langkah 03, buka kembali dan bandingkan. Aplikasi memverifikasi tag, lalu mencocokkan setiap byte hasil dekripsi dengan isi arsip sebelum migrasi.

Di sebelah kanan ada contoh isi paket arsip baru untuk `TEKS-001` dalam format JSON dan Base64. Di dalamnya tercatat ID arsip `TEKS-001`, jenis `teks-normalisasi`, versi format `2`, ID kunci `key-migrasi-01`, nonce 96 bit, isi terenkripsi 2.269 byte, dan tag autentikasi 128 bit. Yang penting diperhatikan: paket ini hanya menyimpan ID kunci sebagai penanda. Kunci rahasianya tetap disimpan terpisah.

Mari kita lihat hasil migrasi kedua arsip uji kami.

**Istilah di Slide Ini:**
- **JSON**: JavaScript Object Notation. Format penyimpanan data teks yang terstruktur dalam pasangan nama dan nilai sehingga mudah dibaca mesin maupun manusia.
- **JSON kanonis**: Aturan penulisan JSON yang seragam dan baku (misalnya urutan kolom selalu sama) agar bentuk teks AAD tidak berubah-ubah saat diperiksa tag-nya.
- **Base64**: Cara mengubah data biner (seperti gambar atau hasil enkripsi) menjadi deretan karakter teks biasa agar aman disimpan di dalam berkas JSON.

---

## Slide 10 / 13: Hasil Migrasi (Kedua arsip kembali utuh)

**Tampilan slide:** Tabel ukuran byte `TEKS-001` dan `GAMBAR-001` dengan status `Lulus` di kiri, angka `3 dari 3` uji lanjutan di kanan.

**Naskah Bicara:**

Hasil migrasi kedua arsip lulus verifikasi. Setiap byte setelah dekripsi cocok persis dengan data sebelum migrasi.

Pada tabel di kiri, `TEKS-001` memiliki isi terenkripsi 2.269 byte, dan setelah dibungkus ke paket JSON ukurannya menjadi 3.332 byte. Sementara `GAMBAR-001` memiliki isi terenkripsi 933.888 byte, dan paket JSON-nya menjadi 1.245.496 byte. Ukuran paket JSON lebih besar karena memuat metadata, nonce, tag, serta pengkodean Base64.

Kami juga menjalankan uji lanjutan pada paket `TEKS-001`. Ketika isi terenkripsi diubah, tag diubah, atau ID kunci pada metadata diubah, 3 dari 3 percobaan itu ditolak dengan galat `InvalidTag`.

Tadi kita melihat ukuran `GAMBAR-001` cukup besar karena diuji sebagai piksel mentah. Ada satu temuan praktis soal efisiensi ruang penyimpanan.

**Istilah di Slide Ini:**
- **Paket JSON**: Wadah penyimpanan baru yang menyatukan metadata, nonce, isi terenkripsi, dan tag autentikasi dalam satu berkas JSON.
- **Status Lulus**: Seluruh byte hasil dekripsi setelah migrasi sama persis dengan data asli sebelum migrasi.

---

## Slide 11 / 13: Efisiensi Penyimpanan (Berkas PNG lebih hemat ruang)

**Tampilan slide:** Rasio besar `20,78×` di kiri, perbandingan batang ukuran piksel RGB mentah (933.888 byte) dan berkas PNG (44.952 byte) di kanan.

**Naskah Bicara:**

Untuk gambar Tux yang sama dengan resolusi 512 kali 608 piksel, ukuran piksel RGB mentahnya adalah 933.888 byte. Padahal jika disimpan sebagai berkas PNG, ukurannya hanya 44.952 byte. Artinya, data mentah itu 20,78 kali lebih besar daripada berkas PNG-nya.

Karena itu, kami menyarankan instansi mengenkripsi berkas PNG secara utuh, bukan piksel mentahnya saja. Selain ukuran masukannya jauh lebih kecil dan hemat ruang, bagian header berkas PNG ikut terlindungi oleh enkripsi dan tag autentikasi.

Lalu, kalau instansi ingin benar-benar menerapkan migrasi ini ke sistem nyata, langkah apa saja yang harus dijalankan?

**Istilah di Slide Ini:**
- **PNG**: Portable Network Graphics. Format berkas gambar terkompresi tanpa merusak kualitas piksel aslinya.
- **Header**: Bagian awal pada suatu berkas yang menyimpan informasi dasar seperti format dan ukuran gambar.
- **Resolusi**: Jumlah piksel lebar dan tinggi pada sebuah gambar (dalam uji ini 512 × 608 piksel).

---

## Slide 12 / 13: Rencana Penerapan (Enam tahap migrasi ke sistem produksi)

**Tampilan slide:** Enam tahap bernomor 01 sampai 06 yang disusun dalam dua kolom.

**Naskah Bicara:**

Untuk pindah ke sistem produksi, kami memetakan enam tahap migrasi dengan pedoman pengelolaan kunci mengacu pada NIST SP 800-57 Bagian 1 Rev. 5:

1. Inventarisasi dan pencadangan. Petakan semua arsip beserta pemilik kuncinya, lalu simpan cadangan terenkripsi di luar sistem produksi.
2. Pengelolaan kunci. Siapkan layanan pengelolaan kunci atau KMS, atur siapa yang boleh mengakses, dan tetapkan jadwal rotasi kunci.
3. Validasi sumber. Buka arsip di lingkungan terisolasi. Cocokkan isinya dengan sumber tepercaya, dan pisahkan berkas yang meragukan.
4. Enkripsi ulang. Gunakan nonce unik untuk setiap kunci, dan simpan status penghitungnya agar nonce tidak terulang ketika sistem dimulai ulang.
5. Verifikasi dan pemulihan. Periksa tag dan kesamaan isi, catat hasil migrasi, lalu uji proses pemulihan dari cadangan.
6. Peralihan bertahap. Mulai simpan arsip baru memakai GCM. Kunci lama baru dicabut setelah verifikasi dan masa retensi selesai.

Terakhir, kita sampai pada kesimpulan dan satu pertanyaan diskusi.

**Istilah di Slide Ini:**
- **Inventarisasi**: Pendataan lengkap seluruh arsip yang ada beserta pemilik kuncinya.
- **KMS**: Key Management Service. Layanan khusus untuk membuat, menyimpan, membatasi akses, dan mengganti kunci kriptografi dengan aman.
- **Rotasi kunci**: Penggantian kunci enkripsi secara berkala agar risiko penyalahgunaan berkurang.
- **Lingkungan terisolasi**: Komputer atau ruang uji yang dipisahkan dari sistem produksi saat memvalidasi arsip lama.
- **Status penghitung**: Catatan angka terakhir yang dipakai untuk membuat nonce unik supaya tidak kembali ke angka lama setelah sistem dimatikan atau dimulai ulang.
- **Masa retensi**: Lama waktu wajib untuk menyimpan arsip atau kunci lama sebelum boleh dihapus atau dicabut.
- **NIST SP 800-57 Bagian 1 Rev. 5**: Special Publication 800-57 Part 1 Revision 5. Pedoman resmi NIST untuk pengelolaan kunci kriptografi.

---

## Slide 13 / 13: Kesimpulan dan Diskusi

**Tampilan slide:** Rekomendasi besar "Gunakan AES-256-GCM untuk teks dan gambar", batasan verifikasi, dan pertanyaan diskusi di bawah.

**Naskah Bicara:**

Sebagai kesimpulan, rekomendasi utama kami adalah gunakan AES-256-GCM untuk mengunci arsip teks maupun gambar yang baru. Dalam simulasi kami, kedua arsip uji kembali utuh setelah migrasi, dan sistem menolak tiga perubahan pada paket teks yang sudah dimigrasi.

Namun ada satu batasan penting: keberhasilan verifikasi GCM hanya menjamin keutuhan data sejak saat dienkripsi ulang. Verifikasi ini tidak membuktikan keaslian data sebelum migrasi dilakukan. Karena itu, sebelum produksi, tim tetap perlu memeriksa sumber arsip lama dan menyiapkan layanan pengelolaan kunci yang memadai.

Sebagai penutup dan bahan diskusi bersama Bapak, Ibu dosen, dan teman-teman, kami ingin membawa satu pertanyaan dari kasus ini: apa yang bisa menjadi bukti keaslian arsip lama? Terima kasih atas perhatiannya.

**Istilah di Slide Ini:**
- **Keaslian data sebelum migrasi**: Kepastian bahwa isi arsip lama belum diubah oleh pihak lain sebelum proses pemindahan ke AES-256-GCM dimulai.

---

## Kamus Lengkap Istilah dan Singkatan

Tabel berikut merangkum seluruh singkatan, istilah teknis, nama standar, dan pustaka yang muncul di Slide 1 sampai Slide 13.

### A. Istilah Kriptografi dan Keamanan Data

| Istilah / Singkatan | Kepanjangan | Definisi Singkat (Bahasa Mudah) |
| --- | --- | --- |
| AAD | Additional Authenticated Data (atau Associated Authenticated Data) | Data tambahan seperti metadata yang tetap bisa dibaca, tetapi ikut diperiksa agar tidak bisa diubah diam-diam. |
| AEAD | Authenticated Encryption with Associated Data | Jenis enkripsi yang sekaligus menjaga kerahasiaan isi dan mengecek keutuhan berkas beserta data tambahannya. |
| AES | Advanced Encryption Standard | Standar enkripsi modern yang banyak dipakai untuk mengunci data digital. |
| AES-256-ECB | Advanced Encryption Standard 256-bit Electronic Codebook | Penguncian AES berkunci 256 bit dengan mode ECB; tiap blok dikunci terpisah sehingga pola berulang masih terlihat. |
| AES-256-GCM | Advanced Encryption Standard 256-bit Galois/Counter Mode | Penguncian AES berkunci 256 bit dengan mode GCM; hasil tampak acak dan dilengkapi tag pemeriksa keutuhan. |
| Blok | (bukan singkatan) | Potongan data berukuran tetap saat diproses algoritma. Pada AES, 1 blok berukuran 16 byte. |
| Cipher | (bukan singkatan) | Sandi atau algoritma untuk mengacak data agar tidak terbaca tanpa kunci. |
| Dekripsi | (bukan singkatan) | Proses membuka kembali data terenkripsi menjadi data asli memakai kunci. |
| ECB | Electronic Codebook | Mode enkripsi blok yang memberi keluaran sama untuk masukan blok yang sama, sehingga rawan membocorkan pola pada gambar. |
| Enkripsi | (bukan singkatan) | Proses mengacak data asli menjadi data terenkripsi agar rahasia. |
| GCM | Galois/Counter Mode | Mode enkripsi terautentikasi yang menyamarkan pola data sekaligus memeriksa keutuhannya lewat tag. |
| Integritas | (bukan singkatan) | Sifat data yang memastikan isinya dan identitasnya tidak berubah tanpa terdeteksi. |
| InvalidTag | (nama galat Python) | Pesan penolakan dari pustaka `AESGCM` saat tag autentikasi tidak cocok karena isi, metadata, kunci, atau nonce salah atau berubah. |
| Kerahasiaan | (bukan singkatan) | Sifat data agar tidak bisa dibaca oleh pihak yang tidak memiliki izin atau kunci. |
| KMS | Key Management Service | Layanan khusus untuk membuat, menyimpan, mengatur hak akses, dan mengganti kunci kriptografi dengan aman. |
| Kriptografi | (bukan singkatan) | Ilmu dan teknik melindungi informasi melalui pengacakan dan verifikasi data. |
| Masa retensi | (bukan singkatan) | Jangka waktu wajib penyimpanan arsip atau kunci sebelum boleh dicabut atau dihapus. |
| Nonce | Number used once | Nilai unik sepanjang 96 bit pada rancangan ini yang hanya boleh dipakai sekali untuk kunci yang sama. |
| Rotasi kunci | (bukan singkatan) | Praktik mengganti kunci enkripsi secara terjadwal untuk mengurangi risiko jika kunci lama bocor. |
| Tag autentikasi | (Authentication Tag) | Segel pemeriksa sepanjang 128 bit untuk memverifikasi bahwa data dan metadata tidak berubah. |
| Vigenère | (nama penemu: Blaise de Vigenère) | Sandi klasik yang menggeser huruf memakai kata kunci berulang; mudah dipecahkan pada pengujian ini. |

### B. Istilah Data, Berkas, Gambar, dan Sistem

| Istilah / Singkatan | Kepanjangan | Definisi Singkat (Bahasa Mudah) |
| --- | --- | --- |
| Base64 | (bukan singkatan) | Cara mengubah data biner (misalnya gambar atau hasil enkripsi) menjadi teks biasa berbasis 64 karakter agar cocok disimpan di JSON. |
| Bit | Binary digit | Satuan data terkecil dalam komputer yang bernilai 0 atau 1. |
| Byte | (bukan singkatan) | Satuan ukuran data komputer; 1 byte terdiri dari 8 bit. |
| GIMP / The GIMP | GNU Image Manipulation Program | Aplikasi pengolah gambar sumber terbuka yang digunakan untuk membuat ilustrasi Tux asli. |
| Header | (bukan singkatan) | Bagian awal berkas yang memuat informasi dasar seperti jenis dan ukuran berkas. |
| ID | Identifier | Kode unik untuk mengenali suatu arsip atau kunci (misalnya `TEKS-001` atau `key-migrasi-01`). |
| Inkscape | (bukan singkatan) | Aplikasi desain grafis vektor yang menghasilkan versi vektor gambar Tux. |
| Iterasi | (bukan singkatan) | Pengulangan proses uji (20 iterasi dipakai untuk menghitung rata-rata waktu enkripsi dan dekripsi). |
| JSON | JavaScript Object Notation | Format teks terstruktur berbasis pasangan nama dan nilai untuk menyimpan paket arsip beserta metadata. |
| JSON kanonis | Canonical JSON | Penulisan JSON dengan susunan baku yang selalu konsisten agar pemeriksaan tag autentikasi tidak gagal karena perbedaan spasi atau urutan. |
| Lingkungan terisolasi | (bukan singkatan) | Ruang uji terpisah dari sistem utama agar aman saat membuka dan memeriksa arsip lama. |
| Metadata | (bukan singkatan) | Data penjelas tentang suatu berkas, misalnya ID arsip, jenis data, versi format, dan ID kunci. |
| ms | Millisecond (milidetik) | Satuan waktu seperseribu detik (0,001 detik). |
| Normalisasi | (bukan singkatan) | Proses menyeragamkan bentuk teks sebelum dienkripsi (di proyek ini menjadi huruf A sampai Z). |
| Notebook | Jupyter Notebook | Lembar kerja interaktif untuk menjalankan kode Python, menyimpan data uji, dan menampilkan hasil. |
| Piksel | Picture Element | Titik warna terkecil penyusun gambar digital. |
| Piksel RGB mentah | Red, Green, Blue (tanpa kompresi) | Susunan nilai warna merah, hijau, dan biru setiap piksel secara langsung tanpa dikompresi. |
| PNG | Portable Network Graphics | Format berkas gambar terkompresi tanpa mengurangi ketajaman piksel; jauh lebih kecil dari piksel RGB mentah. |
| Resolusi | (bukan singkatan) | Jumlah piksel pada lebar dan tinggi gambar (pada uji ini 512 × 608 piksel). |
| RGB | Red, Green, Blue | Model warna gambar digital yang menggabungkan cahaya merah, hijau, dan biru. |
| Sistem produksi | (bukan singkatan) | Sistem asli yang sudah berjalan dan dipakai untuk pekerjaan sehari-hari instansi. |
| Teks sintetis | (bukan singkatan) | Teks buatan untuk simulasi pengujian agar tidak memakai data pribadi asli. |
| Tux | (bukan singkatan) | Maskot penguin sistem operasi Linux yang dipakai sebagai gambar uji (`GAMBAR-001`). |

### C. Standar, Pustaka, dan Alat Bantu

| Istilah / Singkatan | Kepanjangan | Definisi Singkat (Bahasa Mudah) |
| --- | --- | --- |
| AESGCM | AES Galois/Counter Mode (kelas pustaka) | Nama kelas pemrograman di pustaka Python `cryptography` (kelolaan PyCA) untuk enkripsi dan dekripsi AES-GCM. |
| Codex & ImageGen | (nama produk/alat bantu) | Alat bantu berbasis AI yang dicatat di Slide 2 untuk membantu penyusunan slide dan pembuatan ilustrasi. |
| NIST | National Institute of Standards and Technology | Lembaga standar dan teknologi dari Amerika Serikat yang menerbitkan pedoman kriptografi. |
| NIST SP 800-38D | NIST Special Publication 800-38D | Dokumen pedoman resmi NIST untuk mode operasi AES-GCM. |
| NIST SP 800-57 Bagian 1 Rev. 5 | NIST Special Publication 800-57 Part 1 Revision 5 | Dokumen pedoman resmi NIST untuk manajemen kunci kriptografi secara umum. |
| PyCA | Python Cryptographic Authority | Komunitas pengelola pustaka kriptografi resmi untuk bahasa pemrograman Python. |
| SP | Special Publication | Publikasi khusus dari NIST yang berisi pedoman teknis dan standar keamanan. |

### D. Singkatan Akademik dan Mata Kuliah

| Istilah / Singkatan | Kepanjangan | Definisi Singkat (Bahasa Mudah) |
| --- | --- | --- |
| FMIPA | Fakultas Matematika dan Ilmu Pengetahuan Alam | Fakultas tempat Program Studi S1 Sains Data berada di Universitas Negeri Surabaya. |
| KID | Keamanan dan Integritas Data | Mata kuliah yang menjadi konteks proyek studi kasus ini. |
| M.Kom. | Magister Komputer | Gelar akademik pascasarjana bidang ilmu komputer. |
| M.Si. | Magister Sains | Gelar akademik pascasarjana bidang sains. |
| NIM | Nomor Induk Mahasiswa | Kode identitas resmi setiap mahasiswa di perguruan tinggi. |
| S1 | Strata 1 | Jenjang pendidikan tinggi tingkat sarjana. |
| S.Kom. | Sarjana Komputer | Gelar akademik sarjana bidang ilmu komputer. |
| UAS | Ujian Akhir Semester | Penilaian akhir semester pada mata kuliah. |
