# URLBLAZ
Generate long URLs with random parameters and multiple encoding methods. Features online license validation, interactive progress bar, automatic file saving, and clipboard copy. Can run from .pyc for secure distribution without exposing source code.


# URLBLASTER – URL Generator v2.0

## Deskripsi

**URLBLASTER** adalah program Python untuk **membangun URL panjang dengan parameter acak** dan mendukung berbagai metode encoding. Program ini juga memiliki **sistem lisensi online** sebelum bisa dijalankan, menyimpan hasil ke file, dan menyalin URL ke clipboard otomatis.

Program ini cocok untuk pengguna yang ingin:
- Mengenerate URL dengan banyak parameter acak.
- Mengamankan URL dengan berbagai metode encoding.
- Mendistribusikan URL encoded tanpa menampilkan logika parameter asli.

---

## Fitur Utama

1. **Lisensi Online**
   - Meminta lisensi saat pertama dijalankan.
   - Validasi melalui server online.
   - Lisensi invalid → program berhenti.

2. **Interactive Banner**
   - Banner keren di terminal menandakan versi program: `URL GENERATOR v2.0`.

3. **URL Generator Interaktif**
   - Membuat URL panjang dengan parameter acak.
   - Input jumlah parameter (`num_params`) dan panjang masing-masing (`param_len`).
   - Menampilkan progress bar interaktif menggunakan `tqdm`.

4. **Menyimpan & Menyalin Hasil**
   - URL hasil generate disimpan otomatis di `hasil_links.txt`.
   - URL juga disalin ke clipboard menggunakan `pyperclip`.

5. **Cross-Platform Headless Selenium**
   - Validasi lisensi menggunakan Selenium + Chrome headless.

---

## Metode Encoding Lengkap

Program mendukung berbagai metode encoding untuk hasil URL. Berikut penjelasan masing-masing metode beserta contoh:

| Metode | Deskripsi | Contoh Input | Contoh Output |
|--------|-----------|-------------|---------------|
| **url** | URL encoding standar menggunakan `%XX` untuk karakter non-alfanumerik | `param=Hello World!` | `param=Hello+World%21` |
| **base64** | Encode string menjadi Base64 | `param=Hello` | `cGFyYW09SGVsbG8=` |
| **base32** | Encode string menjadi Base32 | `param=Hello` | `UEFSQU09SEVMU==` |
| **base85** | Encode string menjadi Base85 (lebih padat dari Base64) | `param=Hello` | `BOu!rD]j7BEbo7` |
| **base91** | Encode string menjadi Base91 (lebih efisien dari Base85) | `param=Hello` | `>OwJh>Io0Tv!` |
| **hex** | Hexadecimal encoding setiap byte | `param=Hello` | `param=48656c6c6f` |
| **rot13** | Substitution cipher huruf digeser 13 posisi | `param=Hello` | `param=Uryyb` |
| **rot47** | Substitution cipher karakter ASCII 33–126 digeser 47 | `param=Hello` | `param=o@88@` |
| **unicode** | Encode setiap karakter menjadi escape Unicode `\uXXXX` | `param=Hi!` | `param=\u0048\u0069\u0021` |
| **htmlentity** | Encode setiap karakter menjadi HTML entity `&#NNN;` | `param=Hi!` | `param=&#72;&#105;&#33;` |
| **binary** | Encode setiap karakter menjadi representasi biner 8-bit | `param=Hi` | `param=0100100001101001` |
| **octal** | Encode setiap karakter menjadi representasi oktal | `param=Hi` | `param=110151` |
| **substitution** | Custom substitution cipher: huruf dan angka dibalik urutannya | `param=abc123` | `param=zxy987` |
| **compress** | Kompresi string menggunakan zlib lalu Base64 | `param=HelloHello` | `eJwrzs9TSC4tyU9K` |
| **gzip** | Kompresi string menggunakan gzip lalu Base64 | `param=HelloHello` | `H4sIAAAAAAAA/8vIzcnJVwjPL8pJUQQAlRmFGwwAAAA=` |
| **bz2** | Kompresi string menggunakan bz2 lalu Base64 | `param=HelloHello` | `QlpoOTFBWSZTWXH...` |
| **lzma** | Kompresi string menggunakan lzma lalu Base64 | `param=HelloHello` | `XQAAAAAAAAD//w==` |

> Catatan: Output dapat berbeda tergantung implementasi dan panjang parameter.

---

## Persiapan Sebelum Menjalankan Program

1. **Python minimal:** 3.7 (direkomendasikan 3.10–3.13)  
2. **Install dependencies Python:**

```bash
pip install -r requirements.txt

selenium>=4.18.0
tqdm>=4.65.0
pyperclip>=1.8.2
base91>=1.0.2


Install Google Chrome jika belum ada.

Download ChromeDriver yang sesuai versi Chrome:

Link: https://chromedriver.chromium.org/downloads

Letakkan chromedriver.exe di folder script atau PATH Windows.

Cek versi dengan:

chromedriver --version

Contoh Penggunaan
python __pycache__\URLBLASTER.cpython-313.pyc


Input lisensi:

Masukkan lisensi Anda: ( SILAHKAN HUBUNGI TELEGRAM @dedsecid )


Input URL dan parameter:

Masukkan URL: https://example.com
Jumlah parameter (contoh: 50): 10
Panjang tiap parameter (contoh: 20): 15


Pilih metode encode:

Pilih metode encode:
1. url
2. base64
3. hex
...
Masukkan nomor pilihan: 2


Hasil URL ditampilkan, disalin ke clipboard, dan disimpan ke hasil_links.txt.

Catatan

Jangan ubah nama file .pyc atau folder __pycache__.

Pastikan versi Chrome dan ChromeDriver sama.

Hasil URL disalin otomatis ke clipboard untuk mempermudah penggunaan.

Lisensi & Distribusi

Program ini memerlukan lisensi valid untuk dijalankan.
