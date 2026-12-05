---
{"dg-publish":true,"dg-path":"Serverless.md","permalink":"/serverless/","title":"Serverless","hideInFiletree":true,"tags":["references","devops","architecture","deployment","events"],"noteIcon":"","dg-note-properties":{"title":"Serverless","aliases":["Serverless computing","Komputasi serverless","Serverless architecture","FaaS"],"categories":["Software Systems"],"type":"reference","tags":["references","devops","architecture","deployment","events"],"sources":["_raw/articles/redhat-what-is-serverless-2026-12-01.md","_raw/articles/knative-technical-overview-2026-12-01.md"],"created":"2026-12-01","updated":"2026-12-01","confidence":"medium"}}
---

Serverless adalah model pengembangan cloud-native untuk membangun dan menjalankan aplikasi tanpa mengelola server. Komputasi serverless bersifat event-driven, menskalakan otomatis, dan umumnya memakai penagihan pay-as-you-go; arsitektur serverless menggambarkan pendekatan desain di mana aplikasi dijalankan hanya saat dibutuhkan. Istilah "serverless" tidak berarti tidak ada server: server tetap ada, tetapi diabstraksikan dari pengembangan aplikasi. Provider menjalankan server fisik dan mengalokasikan resource atas nama pengguna, termasuk provisioning, pemeliharaan, dan penskalaan.

Halaman ini merangkum artikel Red Hat "What is serverless?" yang diperbarui 1 Juli 2026. Artikel itu materi edukasi vendor yang mempromosikan OpenShift Serverless, jadi klaim manfaat, keamanan, dan biaya dibaca bersama catatan batas di bagian bawah. Bagian Knative diverifikasi ulang ke dokumentasi resmi Knative.

## Serverless computing versus serverless architecture

Keduanya sering dipertukarkan, tetapi artikel membedakannya:

- **Serverless computing** adalah model pengembangan aplikasi: provider mengelola infrastruktur cloud sekaligus penskalaan aplikasi, dan aplikasi berjalan pada resource terkelola yang dinyalakan sesuai permintaan.
- **Serverless architecture** adalah pendekatan desain aplikasi: kode dijalankan ketika ada event, resource dialokasikan untuk eksekusi itu, dan aplikasi disusun agar hanya aktif saat dibutuhkan.

Perbedaan ini berguna karena satu istilah menunjuk model operasional, sedangkan yang lain menunjuk pola desain. Aplikasi bisa memakai serverless computing tanpa seluruh arsitekturnya serverless, misalnya ketika sebagian komponen tetap berupa microservices tradisional.

## Serverless computing

Pada model IaaS biasa, pengguna membeli kapasitas di muka, bertanggung jawab menaikkan kapasitas saat permintaan tinggi dan menurunkannya saat sepi, sementara infrastruktur tetap aktif meski aplikasi tidak dipakai. Serverless memindahkan pekerjaan itu ke provider: aplikasi dideploy dalam container yang diluncurkan otomatis saat dipanggil, dan penskalaan mengikuti permintaan.

Artikel membagi serverless computing menjadi beberapa jenis:

- **Function-as-a-Service (FaaS).** Fungsi event-driven berjalan di container jangka pendek; tidak ada instance server yang dikelola dan fungsi hanya dieksekusi saat dipicu. Contoh utamanya [[References/AWS Lambda\|AWS Lambda]], Azure Functions, Google Cloud Functions/Run, dan IBM Cloud Functions.
- **Backend-as-a-Service (BaaS).** Layanan backend terkelola untuk autentikasi, database, messaging, dan storage, umum dipakai aplikasi mobile dan web. [[Supabase\|Supabase]] adalah contoh platform yang menggabungkan peran ini.
- **Serverless database.** Database yang menskalakan otomatis tanpa pengelolaan infrastruktur.
- **Serverless container.** Container berjalan tanpa provisioning manual dan diskalakan secara dinamis, misalnya platform berbasis [[References/Docker\|Docker]] atau Kubernetes.
- **Serverless edge computing.** Kode dijalankan lebih dekat ke pengguna untuk menurunkan latency, seperti Functions pada [[References/Vercel\|Vercel]] dan [[References/Netlify\|Netlify]].

## Serverless architecture

Ketika event memicu kode, provider mengalokasikan resource untuk eksekusi tersebut; pengguna berhenti membayar saat kode selesai. Tugas rutin seperti pengelolaan operating system dan filesystem, patch keamanan, load balancing, dan capacity management dialihkan ke provider. Penskalaan dan routing ini berkaitan dengan pembahasan [[References/Load Balancing\|Load Balancing]], sedangkan perpindahan penyediaan server berada di antara [[References/Provisioning\|Provisioning]] dan [[References/Deployment\|Deployment]].

Aplikasi dapat dibangun sepenuhnya serverless atau dicampur dengan microservices tradisional. Kombinasi arsitektur serverless dan microservices disebut serverless microservices: serverless menangani eksekusi dan scaling, microservices memecah aplikasi menjadi komponen yang lebih kecil.

## Kelebihan dan kekurangan

| Kelebihan | Kekurangan |
|---|---|
| Tugas server dialihkan ke provider, sehingga developer lebih fokus ke aplikasi | Alur event-driven dengan banyak fungsi asinkron bisa menjadi kompleks |
| Biaya mengikuti pemakaian, sehingga resource idle tidak dibayar seperti kapasitas tetap | Provider dapat membatasi cara komponen dipakai, mengurangi fleksibilitas |
| Development dan deployment lebih cepat karena setup infrastruktur minimal | Vendor lock-in: layanan yang terikat erat ke ekosistem provider sulit dimigrasikan |
| Scaling otomatis mengikuti permintaan | Ketergantungan pada batas, kuota, dan perilaku platform provider |
| Patch dan pembaruan keamanan infrastruktur dikelola provider | Keamanan aplikasi, dependency, IAM, dan secret tetap tanggung jawab pengguna |

## Use case

Use case yang disebut artikel: backend API dan aplikasi web, business process automation, situs serverless, serta integrasi antar-sistem. Arsitektur serverless cocok untuk aplikasi asinkron dan stateless yang bisa dimulai seketika, terutama yang menghadapi lonjakan permintaan jarang dan tidak terduga.

Contohnya batch processing file gambar yang jarang berjalan tetapi harus siap saat kiriman besar datang, atau pemantauan perubahan database yang memicu rangkaian fungsi seperti pemeriksaan kualitas dan terjemahan otomatis. Aliran data masuk, chatbot, scheduled task, dan business logic juga termasuk use case yang disebut.

## FaaS dan peran provider

FaaS adalah model serverless yang berfokus pada fungsi event-driven. Developer menulis logika sisi server, lalu provider menjalankan container terkelola dengan sifat:

- **Stateless**, sehingga integrasi data lebih sederhana.
- **Ephemeral**, berjalan sangat singkat.
- **Event-triggered**, berjalan otomatis saat dibutuhkan.
- **Fully managed**, dengan pembayaran mengikuti pemakaian.

Fungsi dipanggil melalui API dan dikelola provider lewat API gateway. Selain FaaS, ada BaaS yang memberi akses ke layanan pihak ketiga seperti autentikasi, enkripsi, dan database melalui API. BaaS menyederhanakan tugas backend tetapi memberi kontrol lebih sedikit atas logika aplikasi.

## Knative

Kubernetes menyediakan Deployment, Service, Job, dan autoscaling berbasis metrik, tetapi tidak menyediakan model FaaS request-driven dengan scale-to-zero sebagai bawaan. Knative menambahkan lapisan itu: ia berjalan di atas Kubernetes dan menyediakan abstraksi untuk men-deploy, menjalankan, dan mengelola beban serverless, termasuk di lingkungan on-premise.

Dokumentasi Knative per 1 Desember 2026 menyebut tiga komponen utama:

- **Serving.** Runtime container autoscaling yang dipicu HTTP dan mengelola lifecycle layanan HTTP stateless, termasuk deployment, routing, dan penskalaan otomatis. Resource utamanya Service, Route, Configuration, dan Revision.
- **Eventing.** Lapisan routing asinkron CloudEvents-over-HTTP untuk memproduksi dan mengonsumsi event, sehingga producer dan consumer terpisah secara longgar.
- **Functions.** Framework bagi developer untuk membangun dan men-deploy fungsi stateless sebagai container standar, memanfaatkan Serving dan Eventing.

Ketiganya dapat dipakai terpisah atau bersama. Knative mendukung dari monolith sampai microservices dan fungsi kecil, menyediakan scale-to-zero, serta mengikuti pola API Kubernetes sehingga dapat berjalan lintas cloud dan on-premise. Dokumentasi Knative menyarankan alternatif bila kebutuhan cold start sangat rendah (di bawah 100 ms) atau beban kerja membutuhkan state persisten dan proses berjalan lama.

## Catatan dan batas

1. **"Developer memaketkan kode dalam container" terlalu luas.** FaaS memang menjalankan kode dalam container terkelola, tetapi BaaS, serverless database, dan serverless edge adalah layanan terkelola yang tidak selalu memperlihatkan container kepada pengguna. Container adalah salah satu mekanisme, bukan definisi seluruh serverless.
2. **"Fungsi idle tidak memakan biaya" adalah penyederhanaan.** Pemanggilan idle memang tidak ditagih, tetapi provisioned concurrency, minimum instance, storage, request, data transfer, dan resource yang sengaja selalu aktif dapat menimbulkan biaya. Satuan penagihan juga berbeda antar-provider dan antar-primitif seperti terlihat pada [[References/AWS Lambda\|AWS Lambda]].
3. **"Built-in security" terlalu kuat.** Provider menambal infrastruktur, tetapi kode aplikasi, dependency, konfigurasi IAM, secret, validasi input, dan kesalahan konfigurasi tetap menjadi tanggung jawab pengguna. Patch infrastruktur bukan jaminan aplikasi aman.
4. **Scaling otomatis bukan tanpa batas.** Kuota concurrency, cold start, batas memori dan durasi, serta bottleneck di database atau layanan hilir tetap membatasi perilaku scaling. Scale-to-zero juga menukar biaya idle dengan latensi cold start.
5. **Stateless adalah sifat FaaS, bukan seluruh serverless.** Database serverless dan BaaS justru menyimpan state. Kalimat "serverless ideal untuk aplikasi stateless" berlaku untuk model fungsi, bukan sebagai syarat semua layanan serverless.
6. **Perbandingan dengan IaaS disederhanakan.** Provider terkelola juga mengurus infrastruktur pada PaaS; pembeda serverless bukan hanya "provider mengelola server", melainkan alokasi on-demand yang dipicu event dan penagihan berbasis pemakaian tanpa kapasitas yang dipesan di muka.
7. **Daftar komponen Knative di artikel Red Hat sudah usang.** Artikel menyebut Build, Serving, dan Eventing. Dokumentasi Knative saat ini menyebut Serving, Eventing, dan Functions; Build tidak lagi menjadi komponen inti dalam daftar resmi, sehingga gambaran arsitektur Knative harus mengikuti dokumentasi terbaru.
8. **"Kubernetes tidak mendukung serverless" perlu dirumuskan ulang.** Kubernetes mendukung autoscaling dan Job, tetapi tidak menyediakan model FaaS request-driven dengan scale-to-zero secara bawaan; Knative yang menambahkan lapisan tersebut.
9. **Artikel adalah materi vendor.** Klaim "enterprise-grade", portabilitas, dan dukungan OpenShift Serverless adalah posisi Red Hat. Knative memang open source dan dapat berjalan di Kubernetes mana pun, tetapi kualitas operasional tetap bergantung pada distribusi, konfigurasi, dan tim yang mengelolanya.

## Sumber

- [What is serverless?](https://www.redhat.com/en/topics/cloud-native-apps/what-is-serverless), Red Hat, diperbarui 1 Juli 2026, diakses 1 Desember 2026. Navigasi situs dan bagian promosi "Why choose Red Hat?" tidak diikutkan dalam paket mentah.
- [Knative Technical Overview](https://knative.dev/docs/), dokumentasi resmi Knative, diakses 1 Desember 2026; dipakai untuk memverifikasi komponen Knative saat ini.
- Verifikasi lokal: tidak ada cluster Kubernetes atau akun cloud yang dipakai; tidak ada fungsi yang dideploy atau diuji, sehingga klaim runtime dan biaya tidak diverifikasi secara lokal.
