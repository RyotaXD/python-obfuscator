# 🛡️ Python Obfuscator & Compiler

Alat berbasis CLI untuk melindungi *source code* Python milik Anda sendiri. Script ini meng-obfuscate kode Python standar menjadi file `.py` yang sangat sulit dibaca manusia, dan source tool-nya sendiri dikompilasi menjadi *Shared Object* (`.so`) berbasis C/C++ agar lebih sulit di-*reverse engineering*. Sangat optimal dijalankan pada lingkungan Termux (aarch64) maupun Linux.

> **Catatan jujur:** obfuscation menaikkan biaya membaca kode, bukan membuatnya mustahil dibongkar. Untuk perlindungan maksimal, kombinasikan dengan mode lisensi per pembeli (di bawah) dan jangan bagikan file hasil beserta lisensinya di tempat publik.

## ⚙️ Fitur Tersedia

* **Obfuscate AST** — kode diproses lewat *Abstract Syntax Tree*, bukan sekadar acak teks
* **Rename identifier** — nama fungsi, class, variabel, dan parameter diganti nama acak; nama builtin, dunder (`__init__` dll), dan nama yang diakses lewat string tidak ikut diganti agar program tidak rusak
* **Obfuscate string & angka** — semua string dan integer diubah menjadi lambda dengan **template yang divariasikan** per konstanta (3 pola berbeda), sehingga sulit dikenali deobfuscator otomatis
* **Hide builtins** — `print`, `open`, `range`, dll disembunyikan di balik pemanggilan dinamis yang aman terhadap variabel buatan user sendiri
* **Junk code** — kode sampah mati disuntikkan di antara baris asli untuk mengotori hasil analisis
* **Marshal + kompresi 3 lapis** — bytecode di-marshal lalu dikompres LZMA → zlib → bz2 dan di-encode Base85
* **Payload terenkripsi** — hasil kompresi di-XOR dengan keystream SHA-256 dan dilindungi **tag HMAC**: file hasil diedit 1 karakter saja akan menolak berjalan
* **Anti-tamper** — pengecekan integritas `print` / `exec` / `sys.exit` ditanam di setiap file hasil
* **Mode lisensi RYXD per pembeli** — file hasil dikunci dengan lisensi unik berisi kode nama pembeli. Kunci dekripsi payload *diturunkan dari lisensi itu sendiri*, jadi lisensi bukan sekadar cek `if` yang bisa dihapus. Lisensi salah = file tidak bisa dibuka
* **Watermark kepemilikan** — nama dan kontak pemilik tertanam di stub, di dalam payload terenkripsi, dan tersebar di junk code. Jika ada yang memaksa membongkar file hasil, identitas pemilik akan muncul di hasil bongkarannya
* **Compile Python ke C/C++** — source tool ini dikonversi dengan Cython menjadi `obfuscate.cpp`, lalu di-build menjadi `.so`

## 📦 Persyaratan Sistem

* Python 3 (file hasil obfuscate hanya berjalan di versi Python minor yang sama dengan versi saat meng-obfuscate)
* Clang / GCC (diperlukan untuk build `.so`)
* Modul Python: `Cython`, `setuptools`
* Tidak butuh library tambahan untuk menjalankan tool (hanya *standard library*)

## 🚀 Cara Install & Build (Termux / Linux)

```bash
# 1. Update dan upgrade sistem dasar (Termux)
pkg update && pkg upgrade -y

# 2. Install Python, Clang, dan Git
pkg install python clang git -y

# 3. Install modul Python yang dibutuhkan
pip install Cython setuptools

# 4. Clone repositori ini
git clone https://github.com/RyotaXD/python-obfuscator

# 5. Masuk ke direktori script
cd python-obfuscator

# 6. Build script menjadi .so dari obfuscate.cpp
python setup.py build_ext --inplace

# 7. Jalankan script
python run.py
```

Di Linux (Debian/Ubuntu) ganti langkah 1–2 dengan:

```bash
sudo apt update
sudo apt install python3 python3-pip gcc g++ git -y
```

> File `.so` hasil build mengikuti arsitektur & versi Python mesin yang dipakai build (misal Termux aarch64). Build ulang di mesin tujuan jika arsitekturnya berbeda.

## 🧑‍💻 Cara Pakai Script

### Mode interaktif

```bash
python run.py
```

Lalu jawab pertanyaannya:

```text
[?] Masukkan nama file : script_anda.py
[?] Hide Builtins? (n): y
[?] Junk Code? (n): y
[?] Pakai Lisensi RYXD buat pembeli? (n): y
[?] Nama pembeli (boleh kosong): Budi
```

Hasilnya tersimpan sebagai `obf_ryota_<nama_file>.py` di folder yang sama dengan file input.

### Mode CLI

```bash
# Dasar
python run.py script_anda.py

# Dengan hide builtins + junk code
python run.py script_anda.py --builtins --junk

# Dengan lisensi untuk pembeli bernama Budi
python run.py script_anda.py --builtins --junk --license --buyer Budi

# Nama output sendiri / matikan rename identifier
python run.py script_anda.py -o hasil.py
python run.py script_anda.py --no-rename
```

Daftar opsi: `--builtins`, `--junk`, `--license`, `--buyer NAMA`, `-o/--output FILE`, `--no-rename`.

### Cara pembeli menjalankan file berlisensi

Saat build dengan `--license`, tool mencetak **satu lisensi unik**, contoh:

```text
RYXD-BUDI-XXXXXX-XXXXXX-XXXXXXXX
```

Berikan file hasil **dan** lisensi itu ke pembeli. Pembeli menjalankan file dengan salah satu cara:

1. **File `license.key`** — buat file bernama `license.key` berisi lisensi, taruh satu folder dengan file hasil, lalu jalankan seperti biasa:
   ```bash
   python obf_ryota_script_anda.py
   ```
2. **Environment variable:**
   ```bash
   RYOTA_LICENSE=RYXD-BUDI-XXXXXX-XXXXXX-XXXXXXXX python obf_ryota_script_anda.py
   ```
3. **Ketik manual** — jika dua cara di atas tidak ada, file akan meminta lisensi saat dijalankan.

Lisensi setiap pembeli berbeda dan tidak bisa dipakai di build milik pembeli lain. Nama pembeli tertanam di lisensinya, sehingga kebocoran dapat dilacak ke pembelinya.

## 📁 Struktur Direktori

```text
python-obfuscator/
├── README.md                              # Dokumentasi ini
├── obfuscate.cpp                          # Source utama tool (hasil konversi Cython dari Python, yang di-build)
├── setup.py                               # Script build: kompilasi obfuscate.cpp menjadi .so
├── run.py                                 # Entry point: import obfuscate; obfuscate.main()
├── obfuscate.cpython-*.so                 # Hasil build (terbentuk setelah langkah build, tidak wajib di-commit)
└── Screenshot_2026_1108_203005.jpg        # Screenshot contoh tampilan tool
```

Catatan maintainer: `obfuscate.cpp` digenerate dari source Python dengan:

```bash
cython --cplus -3 obfuscate.py -o obfuscate.cpp
```

## 👤 Pemilik

* **Bayu Putra Tama (RyotaXD)**
* GitHub: [github.com/RyotaXD](https://github.com/RyotaXD)
* Facebook: Bayu Putra Tama
* WhatsApp: +62 838-6274-3192

Kode ini milik RyotaXD. Dilarang diperjualbelikan ulang, dibagikan, atau diklaim sebagai karya sendiri tanpa izin pemiliknya.
