---
{"dg-publish":true,"dg-path":"Python.md","permalink":"/python/","title":"Python","hideInFiletree":true,"tags":["references","programming"],"noteIcon":"","dg-note-properties":{"title":"Python","categories":["Programming Languages"],"tags":["references","programming"],"sources":["_raw/articles/python-research-packet.md","_raw/articles/python-homepage-2026-12-06.md","_raw/articles/python-release-3152-2026-12-06.md","_raw/articles/python-doc-versions-2026-12-06.md","_raw/articles/python-license-2026-12-06.md"],"created":"2026-09-07","updated":"2026-12-06","confidence":"high"}}
---

Python adalah bahasa pemrograman high-level dan general-purpose dengan dynamic typing. Python mendukung pendekatan object-oriented, procedural, dan functional, serta memiliki sintaks yang menekankan keterbacaan. [FAQ resmi](https://docs.python.org/3/faq/general.html) menjelaskan kemampuan ini; istilah sederhana bukan jaminan bahwa setiap program mudah dipelihara. Beranda resmi menambahkan bahwa Python ditujukan untuk pemula maupun developer berpengalaman, dan menyediakan source code serta installer; halaman rilis mencantumkan macOS, Windows, Android, iOS, dan source tarball.

## Rilis dan dukungan

Versi stabil yang ditampilkan python.org dan dokumentasi resmi per 6 Desember 2026 adalah **Python 3.15.2**, dirilis 25 Oktober 2026. Rilis ini adalah maintenance release kedua dari 3.15 sekaligus expedited security release: sekitar 130 bugfix, perbaikan build, dan perubahan dokumentasi dari 70 kontributor sejak 3.15.1, termasuk penolakan intermediate CA eMudhra yang dikompromikan. Python 3.15.0 sendiri dirilis 9 Oktober 2026.

Halaman rilis menyediakan installer macOS, Windows 64-bit/32-bit/ARM64, paket Android dan iOS, serta source tarball. Dokumentasi untuk 3.14.10, 3.13.18, dan 3.12.16 juga masih dipublikasikan. Ketersediaan dokumentasi bukan jaminan masa dukungan; kebijakan dukungan dan EOL harus dicek pada halaman rilis resmi. Instalasi 3.15.0 atau 3.15.1 tidak memuat perbaikan keamanan yang ada di 3.15.2.

## Bahasa, interpreter, dan modules

Python menyediakan modules, classes, exceptions, dan struktur data tingkat tinggi. Standard library mencakup pengolahan teks, protokol internet, testing, logging, profiling, filesystem, dan sockets. Kemampuan tersebut mendukung scripting, otomasi, dan integrasi sistem tanpa membatasi Python pada satu bidang. [FAQ Python](https://docs.python.org/3/faq/general.html#what-is-python-good-for) membedakan standard library dari third-party extensions.

Sebutan interpreted tidak berarti tanpa kompilasi. CPython dapat menyimpan compiled modules sebagai `.pyc` dalam `__pycache__`. [Dokumentasi modules](https://docs.python.org/3/tutorial/modules.html#compiled-python-files) menyatakan bahwa cache mempercepat loading, bukan kecepatan eksekusi program yang sama. Konsekuensinya dibahas dalam [[Python bytecode caches reduce loading work rather than execution work\|Python bytecode caches reduce loading work rather than execution work]].

## Ekosistem dan penggunaan

Python dipakai di beberapa bidang; beranda resmi mencantumkan contoh berikut. Daftar ini ilustrasi, bukan klasifikasi resmi atau jaminan kualitas.

| Bidang | Contoh |
|---|---|
| Web development | Django, Flask, FastAPI, Pyramid |
| Scientific computing dan analisis data | pandas, SciPy, NumPy, IPython |
| AI dan machine learning | PyTorch, TensorFlow, scikit-learn, Transformers |
| Administrasi sistem | Ansible, Salt, OpenStack, xonsh |
| GUI development | Tkinter, PyQt, PySide, Kivy |

Paket tersebut bukan fitur bawaan bahasa. Untuk array numerik, [NumPy](https://numpy.org/doc/stable/user/whatisnumpy.html) menyediakan `ndarray` multidimensi dan operasi seperti linear algebra, statistik dasar, serta transformasi array. Banyak operasi berjalan di compiled code. [[NumPy vectorization moves loops into compiled operations\|NumPy vectorization moves loops into compiled operations]] menjelaskan mekanismenya tanpa menganggap semua kode Python otomatis cepat.

Standard library dan paket pihak ketiga memiliki siklus rilis, lisensi, dan beban pemeliharaan masing-masing; memilih Python tidak menghilangkan kebutuhan menilai dependensi. Dalam web development, Python beserta framework-nya merupakan pilihan implementasi. Tanggung jawab kontrak layanan dan pengelolaan data tetap dibahas pada [[References/Backend Development\|Backend Development]], bukan ditentukan oleh nama bahasa.

## Asal dan lisensi

Python dibuat pada awal 1990-an oleh Guido van Rossum di Stichting Mathematisch Centrum (CWI), Belanda, sebagai penerus bahasa ABC. Pada 2001 dibentuk Python Software Foundation (PSF), organisasi nirlaba yang memiliki kekayaan intelektual terkait Python.

Semua rilis Python bersifat open source. Perangkat lunak dan dokumentasi memakai Python Software Foundation License Version 2; contoh kode dalam dokumentasi sejak 3.8.6 juga dilisensikan dengan Zero-Clause BSD. Sebagian besar rilis historis kompatibel GPL, tetapi kompatibilitas itu tidak berarti Python didistribusikan di bawah GPL, dan tidak semua rilis lama memiliki status yang sama.

## Dokumentasi dan komunitas

Dokumentasi resmi mencakup standard library, tutorial, dan panduan; dokumentasi 3.15.2 menjadi rujukan versi saat ini, sementara dokumentasi versi lama tetap tersedia. PSF mempromosikan, melindungi, dan memajukan bahasa Python serta mendukung komunitas programmer internasional.

## Sumber

- `_raw/articles/python-research-packet.md` — paket riset lama: FAQ umum, tutorial modules, NumPy, dan dokumentasi terkait; dipakai untuk definisi bahasa, standard library, cache bytecode, dan vectorization.
- `_raw/articles/python-homepage-2026-12-06.md` — beranda python.org; posisi bahasa, tautan unduhan, contoh ekosistem, dan misi PSF.
- `_raw/articles/python-release-3152-2026-12-06.md` — halaman rilis Python 3.15.2; tanggal, isi security release, dan artefak unduhan.
- `_raw/articles/python-doc-versions-2026-12-06.md` — indeks dokumentasi per versi; 3.15.2 serta versi 3.14, 3.13, dan 3.12.
- `_raw/articles/python-license-2026-12-06.md` — sejarah lisensi dan PSF License Version 2; status open source dan kompatibilitas GPL.
