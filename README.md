# Legacy Weak-Cipher Analysis and AES-256-GCM Migration

English | [Bahasa Indonesia](README.id.md)

This repository contains the code, report, presentation materials, and archived drafts for Group 2's Data Security and Integrity final case study (`Kasus 7: Audit Sistem Lama yang Memakai Cipher Lemah`) at Universitas Negeri Surabaya. We analyze a legacy archive scheme built on the classical Vigenère cipher and deterministic AES-256-ECB mode, execute 13 attack and integrity scenarios, and implement an AEAD archive migration prototype using AES-256-GCM with canonical JSON Associated Authenticated Data (AAD). In the saved notebook run, statistical cryptanalysis recovers 100.0% of the key and plaintext across all 3 test configurations, AES-256-GCM eliminates the 90.548% 16-byte block repetition observed under ECB on the Tux test image at +0.350 ms encryption overhead on 933,888 bytes, and all 3 post-migration envelope tamper tests fail authentication with `InvalidTag`.

`Python 3.10+ | AES-256-GCM | IoC & Kasiski Cryptanalysis | Case 7, Group 2`

## Key Experimental Findings

All numbers below come directly from the saved execution of [`UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Audit.ipynb`](UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Audit.ipynb) (36 cells: 24 markdown, 12 code, all executed without errors). Notebook metadata records `Python 3.14.4`, and Cell 2 output (notebook index 2, code cell 1) prints `cryptography 50.0.2`, `numpy 2.4.4`, and `pandas 3.0.2`. Notebook output does not print versions for `matplotlib`, `Pillow`, or `jupyter`, and it does not record CPU model, RAM, or OS specifications for the saved run.

### Vigenère Cryptanalysis and Validation

We encrypt a synthetic Indonesian administrative archive (`329` words, `2,634` raw characters, `2,269` normalized uppercase `A-Z` characters) using a dynamically generated 5-letter key (`AJRRV` in the saved run, generated with `secrets.choice` with replacement). Key-length estimation uses a separate Indonesian reference corpus (`293` words, `2,487` raw characters, `2,157` normalized `A-Z` characters, `IoC_ref = 0.08721`) with threshold interpolation `alpha = 0.70` (`0.07258`).

| Metric | Measured Result |
| :--- | :--- |
| Top ciphertext letter frequencies (`N = 2,269`) | `R`: 222 (9.78%), `V`: 181 (7.98%), `J`: 149 (6.57%), `A`: 133 (5.86%), `N`: 126 (5.55%) |
| IoC reference and threshold (`m = 1..20`) | `IoC_ref = 0.08721`, threshold `0.07258` |
| IoC peaks at multiples of 5 | `m=5`: `0.08242`, `m=10`: `0.08310`, `m=15`: `0.08386`, `m=20`: `0.08359` |
| IoC non-multiples of 5 (16 candidates) | Range `0.04886` to `0.05077`, mean `0.05003` |
| Kasiski examination (trigrams, all pairs) | `497` repeated trigrams, `1,439` pairwise distances |
| Top Kasiski factor candidates | `m=5`: `1,274` (88.53%), `m=2`: `740` (51.42%), `m=10`: `658` (45.73%) |
| Chi-square recovered key (`AJRRV`) | `1: A` (35.87), `2: J` (24.11), `3: R` (46.17), `4: R` (21.56), `5: V` (44.56) |

Validation across 3 text-length and key-length configurations recovers every key and plaintext identically:

| Scenario | Text Length (chars) | True Key Length | Estimated Key Length | Key Match | Character Accuracy | Identical Plaintext |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Main archive | 2,269 | 5 | 5 | `True` | 100.0% | `True` |
| Case minimum | 500 | 5 | 5 | `True` | 100.0% | `True` |
| Longer key | 2,269 | 8 | 8 | `True` | 100.0% | `True` |

Notebook output prints `AJRRV` for the main run only; the randomly generated keys for the 500-character and 8-character tests are not printed. This 100.0% recovery applies only to the tested normalized `A-Z` Indonesian texts (`500` to `2,269` characters, keys of `5` to `8` letters) with spaces, digits, and punctuation stripped before encryption.

### AES-256-ECB vs AES-256-GCM Image Encryption

We test `gambar_tux.png`, a `512 x 608` RGB PNG (`44,952` bytes compressed; `933,888` bytes raw RGB, equal to `58,368` 16-byte AES blocks, a `20.78x` raw-to-PNG ratio). Both modes use independent 256-bit keys generated at runtime. GCM uses a 12-byte (96-bit) nonce, a 16-byte (128-bit) tag, and canonical JSON AAD (`{"arsip":"gambar-tux","dimensi":"512x608","mode":"RGB","versi":1}`).

| Data / Mode | Total 16-Byte Blocks | Unique Blocks | Extra Repeats | Repetition Rate |
| :--- | :---: | :---: | :---: | :---: |
| Plaintext RGB | 58,368 | 5,517 | 52,851 | 90.548% |
| AES-256-ECB | 58,368 | 5,517 | 52,851 | 90.548% |
| AES-256-GCM | 58,368 | 58,368 | 0 | 0.000% |

In the two-identical-block check (`bytes([42]) * 16` repeated twice), ECB produces identical ciphertext blocks (`C1 = C2: True`) while GCM produces distinct blocks (`C1 = C2: False`). The duplicate-block map assertion confirms that the ECB duplicate-block grid equals the plaintext grid exactly.

Performance measurements run 20 iterations over the `933,888`-byte raw RGB buffer in the unrecorded host environment noted above (`Python 3.14.4`, `cryptography 50.0.2`):

| Mode | Encryption (ms) | Decryption (ms) | Encryption Throughput (MB/s) |
| :--- | :---: | :---: | :---: |
| AES-256-ECB | 0.702 | 0.545 | 1,269.4 |
| AES-256-GCM | 1.052 | 0.781 | 846.9 |

AES-256-GCM adds `+0.350 ms` to encryption and `+0.236 ms` to decryption for this buffer in that single environment.

### Security, Manipulation, and Attack Scenarios (13/13 Matched)

Cell 29 runs 13 verification and attack scenarios across both modes. The ECB block-swap splits the buffer at byte `466,944` (`29,184` blocks) and swaps the top and bottom halves. The PKCS#7 check uses a `37`-byte input. The GCM nonce-reuse demo encrypts two `48`-byte payloads under the same key and nonce to confirm XOR keystream cancellation.

| # | Scenario | Observed Outcome | Expected Match |
| :-: | :--- | :--- | :---: |
| 1 | ECB normal (raw RGB) | Data restored identically | `True` |
| 2 | ECB normal (PKCS#7, 37 bytes) | Padding and unpadding restored identically | `True` |
| 3 | GCM normal (raw RGB) | Data restored identically and tag valid | `True` |
| 4 | ECB ciphertext 1-bit flip | Silent corruption (no error raised) | `True` |
| 5 | ECB block-swap (cut-and-paste) | Silent decrypt; `60.71%` pixels displaced | `True` |
| 6 | ECB wrong key | Silent noise output (no error raised) | `True` |
| 7 | GCM ciphertext 1-bit flip | Rejected (`InvalidTag`) | `True` |
| 8 | GCM block-swap ciphertext | Rejected (`InvalidTag`) | `True` |
| 9 | GCM tag 1-bit flip | Rejected (`InvalidTag`) | `True` |
| 10 | GCM AAD modified | Rejected (`InvalidTag`) | `True` |
| 11 | GCM wrong key | Rejected (`InvalidTag`) | `True` |
| 12 | GCM wrong nonce | Rejected (`InvalidTag`) | `True` |
| 13 | GCM nonce reused (demo) | Keystream cancels (`C1 XOR C2 == P1 XOR P2 -> True`) | `True` |

All 6 invalid GCM image cases raise `InvalidTag`.

### AEAD Envelope Migration and Tamper Checks

Cell 32 migrates the normalized text archive and raw RGB image into serialized JSON envelopes (`versi = 2`, `key_id = "key-migrasi-01"`) and verifies unique nonces (`True`).

| Archive ID | Type | Ciphertext (B) | JSON Envelope (B) | Overhead | Verification |
| :--- | :--- | :---: | :---: | :---: | :---: |
| `TEKS-001` | `teks-normalisasi` | 2,269 | 3,332 | +1,063 B (1.47x) | `Lulus` (pass) |
| `GAMBAR-001` | `gambar-RGB-512x608` | 933,888 | 1,245,496 | +311,608 B (1.33x) | `Lulus` (pass) |

Cell 32 also migrates the compressed PNG file (`GAMBAR-001-PNG`, `44,952` bytes) and verifies round-trip equality, comparing raw RGB (`933,888` bytes) against PNG (`44,952` bytes, `20.78x` ratio). The notebook does not print the JSON envelope byte length of `GAMBAR-001-PNG`.

All 3 post-migration tamper tests on the `TEKS-001` envelope fail decryption with `InvalidTag`: modifying the ciphertext, modifying the authentication tag, and altering the plaintext header `key_id` to `key-migrasi-99`. That header check succeeds because `buka_amplop` recomputes the canonical AAD from header fields rather than trusting `aad_b64` alone.

## Methodology and System Flow

```mermaid
flowchart LR
  A["Legacy Archives (Vigenère Text, AES-256-ECB Image)"] --> B["Cryptanalysis and Attack Simulation (IoC, Kasiski, Chi-Square, Block-Swap)"]
  B --> C["GCMKeyContext and Canonical JSON AAD (96-bit Nonce, 128-bit Tag)"]
  C --> D["AEAD Envelope Migration and Verification (Base64 JSON, Tamper Checks)"]
```

`GCMKeyContext` enforces a 32-byte (256-bit) AES key and constructs each 12-byte (96-bit) nonce by concatenating a 4-byte random prefix with an 8-byte big-endian monotonic counter, following the deterministic construction in NIST SP 800-38D section 8.2.1. `buat_aad` produces compact UTF-8 canonical JSON (`sort_keys=True`, `separators=(',', ':')`) binding `id`, `jenis`, `key_id`, and `versi` (`80` bytes for `TEKS-001`, `84` bytes for `GAMBAR-001`). `serialisasi_amplop` writes those header fields together with `nonce_b64`, `aad_b64`, `ciphertext_b64`, and `tag_b64` while omitting the secret key from the envelope.

## Repository Structure

```text
.
├── .gitignore
├── .gitattributes
├── README.md                                  # this file (English)
├── README.id.md                               # Bahasa Indonesia counterpart
├── requirements.txt                           # root copy mirroring package deps
├── CITATION.cff                               # citation metadata
├── UAS_KID_Kasus7_Kelompok2/                  # untouched final submission package (7 files)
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

[`UAS_KID_Kasus7_Kelompok2/`](UAS_KID_Kasus7_Kelompok2/) remains untouched internally and contains the final runnable notebook, the 19-page report PDF ([`UAS_KID_Kasus7_Kelompok2_Laporan.pdf`](UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Laporan.pdf): cover, Roman `i-ii`, 14 body pages, 2 appendix pages, and 13 IEEE references), the corresponding `.docx` source, package [`README.md`](UAS_KID_Kasus7_Kelompok2/README.md), [`requirements.txt`](UAS_KID_Kasus7_Kelompok2/requirements.txt), `gambar_tux.png`, and [`LICENSE_TUX.txt`](UAS_KID_Kasus7_Kelompok2/LICENSE_TUX.txt). Six of those 7 files match [`releases/UAS_KID_Kasus7_Kelompok2.zip`](releases/UAS_KID_Kasus7_Kelompok2.zip) (`2,470,272` bytes) byte-for-byte; only [`UAS_KID_Kasus7_Kelompok2_Laporan.docx`](UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Laporan.docx) resides in the folder alone.

`presentation/` holds the speaker script [`Skrip_Presentasi_UAS_KID_Kasus7_Kelompok2.md`](presentation/Skrip_Presentasi_UAS_KID_Kasus7_Kelompok2.md) (403 lines). The rendered 13-slide HTML and 13-page PDF slide decks (`UAS_KID_Kasus7_Kelompok2_Presentasi.html` and `UAS_KID_Kasus7_Kelompok2_Presentasi.pdf`) referenced inside the speaker script are excluded from Git tracking and are not published in this repository.

`docs/` holds the assignment sheet [`Soal UAS Case Study Kriptografi.pdf`](docs/Soal%20UAS%20Case%20Study%20Kriptografi.pdf) (6 pages).

`archive/` preserves earlier drafts and unreferenced assets without modifying their bytes: [`KID_UAS.ipynb`](archive/KID_UAS.ipynb) (initial 37-cell Google Colab draft with trailing empty cell, `HJQFD` key, 6 test scenarios, pipe-delimited AAD, and no benchmark), [`Laporan Akhir_Project_Keamanan_dan_Integritas_data.docx`](archive/Laporan%20Akhir_Project_Keamanan_dan_Integritas_data.docx) (draft report containing placeholder identity fields), [`image.png`](archive/image.png) (byte-identical copy of `gambar_tux.png`), and [`_.jpeg`](archive/_.jpeg) (exterior daytime photograph of a UNESA campus building, `672 x 676` JPEG, building name not recorded in repository files).

## Quickstart and Reproducibility

Requirements are `Python 3.10+` and the packages in root [`requirements.txt`](requirements.txt) (mirroring [`UAS_KID_Kasus7_Kelompok2/requirements.txt`](UAS_KID_Kasus7_Kelompok2/requirements.txt)): `cryptography>=42.0.0`, `numpy>=1.26.0`, `pandas>=2.1.0`, `matplotlib>=3.8.0`, `Pillow>=10.0.0`, and `jupyter>=1.0.0`.

Create a virtual environment and install dependencies from the repository root:

```bash
python -m venv .venv
# Windows (PowerShell):
.\.venv\Scripts\Activate.ps1
# Linux / macOS:
source .venv/bin/activate

pip install -r requirements.txt
```

Run the notebook interactively in Jupyter:

```bash
cd UAS_KID_Kasus7_Kelompok2
jupyter notebook UAS_KID_Kasus7_Kelompok2_Audit.ipynb
```

In the Jupyter interface, select Kernel -> Restart & Run All. To execute every cell headlessly without opening a browser:

```bash
cd UAS_KID_Kasus7_Kelompok2
jupyter nbconvert --to notebook --execute --inplace UAS_KID_Kasus7_Kelompok2_Audit.ipynb
```

For Google Colab instructions, see [`UAS_KID_Kasus7_Kelompok2/README.md`](UAS_KID_Kasus7_Kelompok2/README.md). Upload `UAS_KID_Kasus7_Kelompok2_Audit.ipynb` to Colab and run Runtime -> Run all; uploading `gambar_tux.png` alongside it is optional because the notebook includes an in-memory Base64 fallback with an active SHA-256 assertion.

Because the notebook generates all Vigenère keys, AES-256 keys, and GCM nonce prefixes dynamically via `secrets` at runtime, re-running produces new keys, ciphertexts, and timing values. Structural outcomes (IoC peak at `m=5`, 90.548% vs 0.000% block repetition, 13/13 scenario checks, and 3/3 tamper rejections) remain reproducible.

### Verify Test Image Integrity

Expected SHA-256 digest for `UAS_KID_Kasus7_Kelompok2/gambar_tux.png`:

```text
7fa2b39fd7a34c763052748cd778dcb1bb7f2f27595cafc5ee85840cd437ddcd
```

Windows (PowerShell):

```powershell
Get-FileHash .\UAS_KID_Kasus7_Kelompok2\gambar_tux.png -Algorithm SHA256
```

Linux / macOS:

```bash
sha256sum UAS_KID_Kasus7_Kelompok2/gambar_tux.png
```

Cross-platform Python:

```bash
python -c "import hashlib; print(hashlib.sha256(open('UAS_KID_Kasus7_Kelompok2/gambar_tux.png','rb').read()).hexdigest())"
```

## Security Notes, Limitations, and Disclosure

### Nonce State and Production Scope

`GCMKeyContext` stores its 4-byte prefix and 8-byte counter in runtime memory only. Process restarts or distributed workers can collide unless a persistent nonce allocator, KMS, or HSM manages key and nonce state. Chapter 6 of [`UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Laporan.pdf`](UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Laporan.pdf) outlines a 6-stage production migration plan aligned with NIST SP 800-57 Part 1 Rev. 5.

AES-GCM does not establish authenticity of legacy unauthenticated archives prior to migration, and symmetric keys do not provide non-repudiation.

### Measurement and Scope Limits

Timing values (`0.702 ms` ECB vs `1.052 ms` GCM on `933,888` bytes) come from a single run without recorded CPU, RAM, or OS specifications, so they indicate relative overhead in that run rather than general throughput bounds. Shannon byte entropy was not computed in either notebook or report. The `90.548%` block-repetition rate reflects a flat-color vector illustration (`Tux`); natural photographs produce fewer duplicate blocks visually, though ECB still breaks IND-CPA and permits silent block-swapping.

### Key Hygiene

All Vigenère keys, AES-256 keys, and GCM nonce prefixes are generated dynamically via `secrets` and `AESGCM.generate_key(bit_length=256)`. No hardcoded keys, API tokens, or credentials appear in repository files.

### AI Assistance Disclosure

AI disclosure entries vary across repository artifacts. The early draft [`archive/KID_UAS.ipynb`](archive/KID_UAS.ipynb) (Cell 35) credits `ChatGPT`. The final notebook [`UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Audit.ipynb`](UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Audit.ipynb) (Cell 35) contains a generic generative AI statement without naming a model. Appendix D of [`UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Laporan.pdf`](UAS_KID_Kasus7_Kelompok2/UAS_KID_Kasus7_Kelompok2_Laporan.pdf) lists `Gemini 4 Hydrogen (Medium)`. Slide 2 of the untracked presentation PDF deck (`UAS_KID_Kasus7_Kelompok2_Presentasi.pdf`, excluded from Git) notes that `Codex` assisted with slide preparation and `ImageGen` created illustrations.

### Licensing

No root `LICENSE` file has been selected for the repository code and documentation yet. The Tux image asset carries separate attribution in [`UAS_KID_Kasus7_Kelompok2/LICENSE_TUX.txt`](UAS_KID_Kasus7_Kelompok2/LICENSE_TUX.txt), crediting Larry Ewing (`lewing@isc.tamu.edu`, The GIMP, 1996) for the original character design and the Inkscape branding repository (`share/branding/tux.svg`) for the rasterized vector source.

## Team and Academic Context

Course: Data Security and Integrity (`Keamanan dan Integritas Data`, KID), Final Exam (`Ujian Akhir Semester`, UAS), Odd Semester (`Gasal`) `2026/2027`. Course code and class section are not recorded in repository artifacts.

Program: S1 Data Science (`S1 Sains Data`), Faculty of Mathematics and Natural Sciences (`FMIPA`), Universitas Negeri Surabaya (`UNESA`), Group 2 (`Kelompok 2`), Case 7 (`Kasus 7: Audit Sistem Lama yang Memakai Cipher Lemah`).

Lecturers: Hasanuddin Al-Habib, M.Si. and Siska Puspitaningsih, S.Kom., M.Kom.

| No | Full Name | NIM | Verified Contributions |
| :-: | :--- | :---: | :--- |
| 1 | Muhammad Irfan Pratama | `25031554135` | Cryptographic architecture design; core notebook implementation of Vigenère cryptanalysis (IoC, Kasiski, chi-square) and AES-ECB vs AES-GCM image encryption. |
| 2 | Fathan Faqrurozi | `25031554107` | Technical and code security review/testing; expanded attack and manipulation simulations (ECB block-swapping, wrong-key/wrong-nonce, GCM nonce-reuse, post-migration tampering); reproducibility verification and submission packaging. |
| 3 | Najwan Farhan Kusuma | `25031554045` | Case and threat modeling (Ch. 1-2); mathematical formulation of IoC, Kasiski, AES-ECB, and CTR/GHASH (Ch. 3); Indonesian language alignment (EYD V). |
| 4 | Ariq Yusran | `25031554070` | Legacy archive migration simulation (`GCMKeyContext`, canonical JSON AAD, envelope serialization); data/key flow and methodology diagrams; Ch. 4-5 (implementation and test discussion). |
| 5 | Renaldo Agatha Sugiono | `25031554211` | System limitations and production migration plan (Ch. 6); conclusions and future work (Ch. 7); IEEE bibliography; package `README.md` and `requirements.txt`; final PDF formatting. |

Citation metadata is available in [`CITATION.cff`](CITATION.cff).
