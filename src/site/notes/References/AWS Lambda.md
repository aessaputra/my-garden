---
{"dg-publish":true,"dg-path":"AWS Lambda.md","permalink":"/aws-lambda/","title":"AWS Lambda","hideInFiletree":true,"tags":["references","aws","devops","architecture","deployment"],"noteIcon":"","dg-note-properties":{"title":"AWS Lambda","aliases":["Lambda","AWS Lambda Event Functions","Lambda Web Functions","Lambda MicroVMs"],"categories":["Software Systems"],"type":"reference","tags":["references","aws","devops","architecture","deployment"],"sources":["_raw/articles/aws-lambda-operator-guide-intro-2026-12-01.md"],"created":"2026-12-01","updated":"2026-12-01","confidence":"high"}}
---

AWS Lambda adalah layanan komputasi serverless dari AWS: kode dijalankan tanpa menyediakan atau mengelola server. Lambda mengurus infrastruktur di bawahnya, termasuk pemeliharaan server, penyediaan kapasitas, scaling, dan patching, sehingga pengguna dapat fokus pada logika aplikasi. Halaman ini merangkum pengantar Operator Guide AWS per 1 Desember 2026.

Dokumentasi yang di-ingest tidak lagi menggambarkan Lambda sebagai satu model fungsi tunggal. Ada tiga primitif komputasi dengan model pemrograman, batas durasi, dan model penagihan yang berbeda. Ketiganya tetap berbagi fondasi serverless yang sama.

## Tiga primitif komputasi

### Lambda Event Functions

Event Functions adalah nama untuk tipe fungsi Lambda yang orisinal: kode berjalan sebagai respons atas event atau panggilan API. Pengguna menulis sebuah handler, menghubungkannya ke trigger seperti API Gateway, Amazon S3, Amazon SQS, EventBridge, atau 200+ layanan AWS lain, lalu Lambda menjalankannya. Setiap invocation berjalan independen tanpa shared state dan diskalakan horizontal mengikuti permintaan. Lambda mengelola execution environment, scaling, routing, dan fault tolerance.

Nama "Event Functions" membedakan tipe ini dari Web Functions dan MicroVMs; konsol Lambda memberi label **Event function**. Resource di bawahnya tidak berubah: operasi API seperti `CreateFunction` dan `Invoke`, AWS SDK, AWS CLI, resource type `AWS::Lambda::Function`, dan ARN tetap memakai istilah *function*. Kode, template infrastruktur, dan izin IAM tidak perlu diubah hanya karena pergantian label ini.

### Lambda Web Functions

Web Functions menjalankan aplikasi web dan backend API sebagai HTTP server. Kode Node.js mendengarkan sebuah port dan menangani request HTTP secara langsung memakai framework web seperti Express, Hono, atau React Router tanpa adapter khusus. Satu execution environment dapat melayani beberapa request konkuren. Lambda menyediakan endpoint HTTPS, menskalakan aplikasi mengikuti trafik hingga ke nol, dan dapat mereplikasinya lintas Region AWS.

Posisi ini bersinggungan dengan Functions pada platform terkelola seperti [[References/Vercel\|Vercel]] dan [[References/Netlify\|Netlify]], tetapi Web Functions berjalan di dalam runtime Node.js yang disediakan Lambda dan memakai endpoint HTTPS milik layanan, bukan model deployment platform frontend.

### Lambda MicroVMs

MicroVMs adalah lingkungan komputasi terisolasi dengan startup nyaris instan dan total masa hidup sampai 8 jam, termasuk waktu berjalan maupun waktu suspended. Primitif ini ditujukan untuk beban kerja yang membutuhkan lingkungan komputasi khusus bagi setiap pengguna atau setiap job, misalnya menjalankan kode tidak tepercaya buatan pengguna atau AI. Lambda mengelola isolasi, kapasitas, dan networking; aplikasi memakai MicroVM API dan endpoint HTTPS untuk menghubungkan setiap pengguna atau job ke lingkungannya.

Berbeda dari dua primitif lain yang lifecycle-nya sepenuhnya dikelola Lambda, MicroVM dibuat, di-suspend, di-resume, dan dihentikan oleh developer melalui API. Memory dan disk state dipertahankan saat suspend dan dipulihkan saat resume.

## Perbandingan

| Aspek | Event Functions | Web Functions | MicroVMs |
|---|---|---|---|
| Cocok untuk | Beban request-response atau event-driven: API, pemrosesan data, otomasi | Aplikasi web dan backend API yang melayani trafik HTTP langsung | Lingkungan persisten untuk kode tidak tepercaya milik pengguna atau AI |
| Model pemrograman | Handler fungsi pada runtime yang didukung | HTTP server yang mendengarkan port, memakai framework web standar | Aplikasi apa pun: binary sendiri, port sendiri, kapabilitas OS Linux |
| Durasi | Sampai 30 menit per invocation; sampai 90 menit per invocation asynchronous atau event source mapping pada Lambda Managed Instances; workflow multi-langkah sampai satu tahun dengan Lambda Durable Functions | Sampai 15 menit per request HTTP (default 30 detik) | Sampai 8 jam per sesi; dapat suspend dan resume antar-sesi |
| Runtime | Runtime bahasa yang disediakan layanan, plus runtime buatan pelanggan | Runtime Node.js yang disediakan layanan | Image MicroVM yang disediakan pelanggan |
| Networking masuk | Invocation langsung atau integrasi event source dengan layanan AWS | Endpoint HTTPS dengan TLS dari layanan; opsional latency-based routing lintas Region | Akses masuk ke port mana pun memakai protokol OSI Layer 7 |
| Concurrency | Satu request per execution environment pada satu waktu secara default; beberapa request konkuren per environment pada Lambda Managed Instances | Beberapa request konkuren per execution environment | Beberapa koneksi konkuren per MicroVM |
| State environment | Execution environment dapat dipakai ulang (warm start), tetapi state mungkin tidak bertahan antar-invocation | Sama: warm start mungkin terjadi, state tidak dijamin bertahan | Memory dan disk state dipertahankan saat suspend, dipulihkan saat resume |
| Scaling | Otomatis; Lambda membuat dan menghancurkan execution environment mengikuti trafik | Otomatis; termasuk scale to zero saat idle | Dikendalikan developer lewat API create, suspend, resume, terminate |
| Lifecycle | Sepenuhnya dikelola Lambda | Sepenuhnya dikelola Lambda | Dikendalikan developer; ada opsional idle policy untuk suspend-resume otomatis |
| Penagihan | Per request plus GB-seconds waktu eksekusi | Per request plus active CPU time (satuan 1 ms) dan memory selama masa hidup setiap execution environment | Per detik compute saat berjalan plus penyimpanan snapshot saat suspended |

## Fondasi bersama

- **Tanpa manajemen server.** AWS mengelola infrastruktur, patching instance, dan kapasitas.
- **Pay-per-use.** Tidak ada komitmen di muka; pengguna membayar resource yang dipakai.
- **Networking terkelola.** Ketiga primitif menyediakan akses jaringan masuk dan keluar yang dikelola layanan.
- **Virtualisasi Firecracker.** Isolasi tingkat VM antar-workload. Ini berbeda dari container yang berbagi kernel host seperti pada [[References/Docker\|Docker]] dan container sistem pada [[References/LXC\|LXC]].

Penskalaan otomatis dan routing yang dijelaskan di tabel berkaitan dengan pembahasan [[References/Load Balancing\|Load Balancing]], sedangkan hilangnya langkah penyediaan server menempatkan Lambda sebagai target runtime dalam alur [[References/Deployment\|Deployment]] dan [[References/Provisioning\|Provisioning]].

## Catatan dan batas

1. **"Serverless" bukan berarti tanpa server.** Server tetap ada; yang dihilangkan adalah pengelolaan server oleh pengguna. Klaim ini hanya memindahkan tanggung jawab operasional ke AWS.
2. **"Tanpa shared state" merujuk pada invocation, bukan pada environment.** Dokumen yang sama menyatakan execution environment dapat dipakai ulang (warm start) dan state mungkin tidak bertahan. Environment yang hangat bukan penyimpanan durabel; state yang penting harus disimpan di layanan eksternal.
3. **"Scale to zero" hanya dinyatakan eksplisit untuk Web Functions.** Tabel Event Functions hanya menyebut scaling otomatis, jadi jangan menggeneralisasi perilaku ke nol ke semua primitif.
4. **Delapan jam MicroVM adalah total masa hidup, termasuk waktu suspended**, bukan delapan jam komputasi aktif. Penagihan MicroVM juga memisahkan compute saat berjalan dan snapshot storage saat suspended.
5. **Model penagihan ketiga primitif tidak bisa dibandingkan langsung.** Halaman sumber tidak memuat angka harga; perbandingan biaya harus memakai halaman AWS Lambda Pricing dan kalkulator, bukan tabel ini.
6. **Banyak topik operator tidak tercakup halaman ini.** Kuota, batas memory, cold start, VPC, IAM, observability, dan daftar runtime berada di bab lain. Halaman ini hanya pengantar dan tabel perbandingan.
7. **Lambda Managed Instances dan Lambda Durable Functions hanya muncul sebagai keterangan durasi.** Keduanya tidak didefinisikan di halaman ini, jadi diperlakukan sebagai penunjuk ke dokumentasi lain, bukan fitur yang sudah dijelaskan.
8. **Sumber adalah dokumentasi vendor yang bergerak cepat.** Perilaku, batas, dan nama primitif dapat berubah; klaim di halaman ini berlaku untuk versi dokumentasi yang diambil pada 1 Desember 2026.

## Sumber

- [What is AWS Lambda?](https://docs.aws.amazon.com/lambda/latest/operatorguide/intro.html), AWS Lambda Operator Guide, diakses 1 Desember 2026. URL ini menyajikan halaman berjudul "What is AWS Lambda?" dan tautan internalnya menunjuk ke Developer Guide `/lambda/latest/dg/welcome.html`.
- [AWS Lambda Pricing](https://aws.amazon.com/lambda/pricing/), ditaut oleh halaman sumber tetapi tidak di-ingest.
- Verifikasi lokal: tidak ada. Tidak ada akses akun AWS, deployment, atau pemanggilan fungsi; seluruh klaim berasal dari dokumentasi resmi.
