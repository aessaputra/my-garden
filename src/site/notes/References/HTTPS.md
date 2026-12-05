---
{"dg-publish":true,"dg-path":"HTTPS.md","permalink":"/https/","title":"HTTPS","hideInFiletree":true,"tags":["references","security","programming","http","networking"],"noteIcon":"","dg-note-properties":{"title":"HTTPS","category":"references","tags":["references","security","programming","http","networking"],"sources":["_raw/articles/https-expanded.md","_raw/articles/cloudflare-what-is-https-2026-12-05.md","_raw/articles/webdev-why-https-2026-12-05.md"],"created":"2026-08-29","updated":"2026-12-05","confidence":"high"}}
---

![2026-08-29-how-https-works.jpeg](/img/user/Attachments/2026-08-29-how-https-works.jpeg)
HTTPS (*Hypertext Transfer Protocol Secure*) adalah HTTP yang dikirim lewat koneksi TLS (*Transport Layer Security*). Setelah *handshake*, TLS menjaga kerahasiaan dan integritas data selama transit, serta membantu klien memastikan identitas server. Pada situs publik, autentikasi biasanya hanya berjalan dari klien ke server; autentikasi klien tersedia, tetapi bukan pengaturan umum.

HTTPS tetap berguna meski situs tidak menangani transaksi sensitif. Tanpanya, orang yang bisa mengamati jaringan dapat membaca atau mengubah isi halaman. Browser juga mensyaratkan *secure context* untuk banyak Web API, jadi beberapa fitur web tidak tersedia lewat HTTP biasa.

## Jaminan yang diberikan HTTPS

Kerahasiaan berarti pihak di antara kedua endpoint TLS tidak dapat membaca isi aplikasi. Integritas membuat perubahan data selama transit terdeteksi. Autentikasi membantu klien memastikan bahwa ia terhubung ke server yang memiliki sertifikat valid untuk nama domain tersebut.

HTTPS tidak memperbaiki kerentanan aplikasi seperti injeksi SQL, *cross-site scripting*, atau kontrol akses yang lemah. TLS juga tidak melindungi data sebelum dienkripsi atau setelah didekripsi. Malware di perangkat, server yang diretas, pencatatan aplikasi yang tidak aman, dan pihak yang sah di endpoint tetap dapat melihat data dalam bentuk terbuka.

Ikon koneksi aman hanya menunjukkan bahwa browser membangun koneksi TLS yang valid untuk domain itu. Ikon tersebut bukan penilaian atas isi situs, reputasi pemiliknya, atau kemiripan domain dengan layanan yang ingin dituju pengguna.

## Cara kerja TLS

Sebelum HTTP dipertukarkan, klien dan server menjalankan TLS *handshake*. Mereka menyepakati parameter kriptografi dan membentuk kunci sesi. Dalam HTTPS publik, sertifikat biasanya mengautentikasi server; autentikasi klien bersifat opsional.

Pada TLS 1.3, klien mengirim `ClientHello` dengan versi dan parameter yang ditawarkan serta material pertukaran kunci atau identitas PSK. Server memilih parameter lewat `ServerHello`. Pesan setelah pertukaran kunci dilindungi oleh kunci yang telah diturunkan. Sertifikat, `CertificateVerify`, dan `Finished` mengikat identitas server pada pertukaran kunci dan membuktikan integritas *handshake*.

Setelah *handshake*, *record protocol* membagi lalu lintas aplikasi menjadi rekaman dan melindungi tiap rekaman dengan kunci simetris. Kriptografi kunci publik dipakai untuk autentikasi dan pembentukan rahasia bersama, bukan untuk mengenkripsi seluruh data aplikasi.

TLS 1.3 mewajibkan algoritma AEAD, mengenkripsi pesan *handshake* setelah `ServerHello`, dan menyediakan *forward secrecy* untuk pertukaran kunci ephemeral. Mode 0-RTT dapat menghemat satu perjalanan jaringan pada koneksi lanjutan, tetapi rentan terhadap pemutaran ulang dan tidak memberi *forward secrecy* yang sama. Batasi 0-RTT pada operasi yang aman jika dikirim ulang.

## Sertifikat dan rantai kepercayaan

Sertifikat digital mengikat nama domain ke kunci publik server melalui tanda tangan CA. Browser memeriksa nama host, masa berlaku, tanda tangan, penggunaan sertifikat, dan jalur sertifikasi ke akar yang dipercaya. Sertifikat yang sah tetapi tidak cocok dengan domain tujuan tidak membuktikan identitas server yang diminta.

Sertifikat situs biasanya ditandatangani CA perantara. Server mengirim sertifikat endpoint beserta sertifikat perantara yang diperlukan agar klien dapat membangun rantai ke akar di *trust store* browser atau sistem operasi. Rantai yang tidak lengkap bisa berhasil pada sebagian klien dan gagal pada klien lain.

CA seperti Let's Encrypt menerbitkan sertifikat lewat ACME. Klien membuktikan kendali atas domain melalui tantangan DNS atau HTTP, membuat CSR yang ditandatangani kunci privat, lalu meminta CA menerbitkan sertifikat untuk kunci publik terkait. Proses perpanjangan mengulangi validasi domain, sehingga pembaruan sertifikat layak diotomatisasi.

Kunci privat harus tetap berada di bawah kendali operator dan tidak dikirim bersama sertifikat. Jika kunci bocor, operator perlu menggantinya, menerbitkan sertifikat baru, dan mencabut sertifikat yang terdampak.

## Versi TLS dan konfigurasi

IETF melarang negosiasi SSL 2.0, SSL 3.0, TLS 1.0, dan TLS 1.1. Panduan IETF tahun 2022 mewajibkan dukungan TLS 1.2 dan menganjurkan TLS 1.3. RFC 9846 kemudian memperbarui spesifikasi TLS 1.3 serta melarang TLS 1.0 dan 1.1.

Konfigurasi server menentukan versi TLS, algoritma, sertifikat, dan parameter lain yang dapat dinegosiasikan. Gunakan konfigurasi modern yang dipelihara oleh perangkat lunak server atau generator konfigurasi. Jangan menyalin daftar *cipher suite* lama tanpa memeriksa kebutuhan klien dan dukungan saat ini.

## Pengalihan HTTP dan HSTS

Situs publik dapat mendengarkan port 80 untuk mengalihkan permintaan HTTP ke HTTPS. Namun, permintaan HTTP pertama belum dilindungi TLS. Penyerang jaringan dapat mencegah pengalihan atau mencoba *SSL stripping*.

Header `Strict-Transport-Security` (HSTS) meminta browser memakai HTTPS pada koneksi berikutnya dan menolak pilihan untuk melewati galat sertifikat. Browser hanya memproses HSTS jika header diterima melalui HTTPS.

Contoh kebijakan:

```http
Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
```

`max-age` menentukan lama kebijakan disimpan. `includeSubDomains` memperluasnya ke subdomain. Domain dapat diajukan ke daftar *preload* browser agar koneksi pertama pun memakai HTTPS. Audit semua subdomain lebih dulu, karena host yang belum mendukung HTTPS bisa menjadi tidak dapat diakses.

## Mixed content

Halaman HTTPS masih dapat memuat sumber daya melalui HTTP. Skrip, stylesheet, gambar, font, atau unduhan seperti ini dapat dibaca atau diubah di jaringan. Browser memblokir sebagian *mixed content* aktif dan meningkatkan sebagian gambar, audio, atau video ke HTTPS secara otomatis. Perbaikan yang paling dapat diandalkan adalah menyediakan semua halaman dan sumber daya melalui HTTPS, lalu memeriksa konsol browser untuk URL yang masih tidak aman.

Kebijakan berikut dapat membantu migrasi URL lama:

```http
Content-Security-Policy: upgrade-insecure-requests
```

Kebijakan ini meminta browser mencoba HTTPS untuk URL sumber daya HTTP. Ia tidak menggantikan HSTS untuk navigasi ke situs.

## Batas perlindungan

TLS melindungi data di antara endpoint TLS. TLS tidak menyembunyikan seluruh metadata koneksi: alamat IP tujuan dan pola ukuran atau waktu lalu lintas masih dapat diamati. TLS 1.3 tidak menyembunyikan panjang data, meskipun *padding* dapat mengurangi informasi yang tampak.

Jika CDN, *proxy*, atau *load balancer* mengakhiri TLS, perangkat itu menjadi endpoint TLS. Operator perlu melindungi koneksi lanjutannya ke server asal dan mengatur kepercayaan antarbagian sistem dengan benar.

## Praktik operasional

Otomatiskan penerbitan dan perpanjangan sertifikat. Lindungi kunci privat, pantau masa berlaku, kirim rantai sertifikat yang lengkap, dan uji konfigurasi setelah perubahan. Pastikan halaman, API, sumber daya, dan unduhan tetap tersedia melalui HTTPS.

Pantau kegagalan *handshake*, nama host yang tidak cocok, sertifikat kedaluwarsa, dan klien yang masih meminta protokol lama. Terapkan HSTS bertahap: uji dengan `max-age` rendah sebelum menaikkannya atau mengaktifkan `includeSubDomains` dan *preload*.

## HTTPS untuk semua situs

Google menyarankan HTTPS di seluruh situs, termasuk yang tidak menangani kata sandi atau data sensitif. Permintaan HTTP dapat mengungkap halaman yang dibuka pengguna. Jika riwayat kunjungan digabungkan, pihak lain mungkin menyimpulkan minat atau kondisi mereka. HTTPS menyembunyikan isi permintaan, tetapi tidak semua metadata jaringan.

HTTPS juga menjadi syarat *secure context* untuk API seperti `getUserMedia()` dan service worker, yang dipakai sebagian aplikasi web dan PWA. Syarat ini berbeda dari izin pengguna: service worker tidak memunculkan dialog izin sendiri, sedangkan API seperti kamera atau notifikasi dapat meminta izin.

## Koreksi terhadap artikel Cloudflare

1. **"Menggunakan dua kunci berbeda untuk mengenkripsi komunikasi."** Kunci publik dan privat berperan dalam autentikasi dan pembentukan kunci sesi. Kunci simetris sesi yang mengenkripsi data aplikasi.
2. **"Gembok menandakan halaman aman."** Gembok menunjukkan koneksi TLS yang valid untuk domain, bukan bahwa situs bebas XSS, kontrol akses lemah, atau konten menipu.
3. **"HTTPS memakai port 443, berbeda dari HTTP."** 443 adalah port default terdaftar, bukan identitas protokol. HTTPS dapat berjalan di port lain; port 443 juga dapat membawa protokol lain.
4. **"Halaman mengirim sertifikat SSL."** Server mengirim sertifikat saat *handshake*, bukan pada setiap permintaan halaman. "Sertifikat SSL" adalah sebutan umum untuk sertifikat TLS/X.509.
5. **"Sertifikat membuktikan penyedia adalah seperti yang diklaim."** PKI membuktikan kendali atas domain, bukan identitas hukum atau reputasi pemiliknya.
6. **"HTTPS menghilangkan kemampuan pihak ketiga menyuntikkan iklan."** TLS mencegah injeksi oleh perantara jaringan, bukan injeksi dari pemilik situs, server yang diretas, ekstensi berbahaya, atau XSS.
7. **"Semua komunikasi HTTP berupa teks polos."** Isi HTTP tidak terenkripsi, tetapi HTTPS pun masih dapat membocorkan IP tujuan, SNI tanpa ECH, dan pola waktu atau volume lalu lintas.

## Koreksi terhadap artikel Google

1. **"HTTPS mencegah penyadap mendengarkan komunikasi."** Isi aplikasi terlindungi, tetapi IP, SNI tanpa ECH, serta pola waktu dan volume masih dapat diamati.
2. **"Intrusi bisa terjadi di mesin pengguna."** TLS berakhir di browser. Malware, ekstensi, atau endpoint yang disusupi tetap dapat membaca data setelah dekripsi.
3. **Contoh karyawan yang kondisi kesehatannya terungkap dari artikel medis.** Ini ilustrasi, bukan temuan terukur. Di jaringan korporat, DNS dan SNI dapat tetap terlihat meski HTTPS aktif, kecuali perlindungan seperti DoH dan ECH digunakan.
4. **"Fitur memerlukan izin eksplisit melalui HTTPS."** *Secure context* adalah syarat teknis, sedangkan dialog izin merupakan mekanisme terpisah dari TLS.
5. **"Service worker memerlukan izin eksplisit."** Service worker memerlukan *secure context*, tetapi tidak memunculkan prompt izin dengan sendirinya. API seperti kamera atau notifikasi dapat meminta izin.
6. Halaman tidak bertanggal dan URL lama mengalihkan ke `web.dev/articles/why-https`. Perlakukan isinya sebagai materi edukasi, bukan dokumentasi terkini untuk perilaku browser.

## Verifikasi

OpenSSL lokal versi 3.0.13 menyediakan `-no_ssl3` dan `-tls1_3`, tetapi tidak menyediakan pemilih `-ssl3`. `getent services https` menghasilkan `443/tcp`, sedangkan `http` menghasilkan `80/tcp`; keduanya port default, bukan penanda yang menentukan protokol. Penjelasan tentang *secure context* dirujuk ke MDN. Kedua artikel tidak mencantumkan tanggal terbit; tanggal akses 2026-12-05. Tidak ada konfigurasi atau layanan yang diubah.

## Lihat juga

- [[References/HTTP\|HTTP]]
- [[References/SSL\|SSL]]
- [[References/Content Security Policy\|Content Security Policy]]
- [[References/Web Browser\|Web Browser]]
- [[References/Jaringan (Network)\|Jaringan (Network)]]
- [[References/DNS\|DNS]]

## Sumber

- [Transport Layer Security: MDN](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Transport_Layer_Security): konsep HTTPS, jaminan TLS, *handshake*, autentikasi server, dan batas perlindungan selama transit.
- [TLS configuration: MDN](https://developer.mozilla.org/en-US/docs/Web/Security/Practical_implementation_guides/TLS): konfigurasi TLS, pengalihan HTTP, HSTS, serta pemuatan sumber daya yang aman.
- [Mixed content: MDN](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Mixed_content): klasifikasi, risiko, peningkatan otomatis, dan pemblokiran sumber daya HTTP.
- [Strict-Transport-Security: MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security): sintaks, masa berlaku, subdomain, dan *preload* HSTS.
- [RFC 9846: TLS 1.3](https://www.rfc-editor.org/rfc/rfc9846.html): spesifikasi TLS 1.3, alur *handshake*, AEAD, 0-RTT, dan *forward secrecy*.
- [RFC 9325: Secure Use of TLS and DTLS](https://www.rfc-editor.org/rfc/rfc9325.html): rekomendasi versi protokol dan konfigurasi TLS yang aman.
- [How Let's Encrypt Works](https://letsencrypt.org/how-it-works): validasi domain, penerbitan, perpanjangan, dan pencabutan sertifikat melalui ACME.
- [Let's Encrypt Chains of Trust](https://letsencrypt.org/certificates): CA akar, CA perantara, dan pembentukan rantai sertifikat menuju akar tepercaya.
- [Secure contexts: MDN](https://developer.mozilla.org/en-US/docs/Web/Security/Secure_Contexts): definisi *secure context* dan API yang memerlukannya.
- [What is HTTPS? oleh Cloudflare Learning](https://www.cloudflare.com/en-gb/learning/ssl/what-is-https/): definisi HTTPS, TLS/SSL, port 443, dan sertifikat; tidak bertanggal. Disimpan sebagai `_raw/articles/cloudflare-what-is-https-2026-12-05.md`.
- [Why HTTPS matters oleh web.dev/Google](https://developers.google.com/web/fundamentals/security/encrypt-in-transit/why-https) (mengalihkan ke `web.dev/articles/why-https`): integritas, privasi agregat, dan fitur yang membutuhkan *secure context*. Disimpan sebagai `_raw/articles/webdev-why-https-2026-12-05.md`.
