---
{"dg-publish":true,"dg-path":"Microsoft Azure.md","permalink":"/microsoft-azure/","title":"Microsoft Azure","hideInFiletree":true,"tags":["references","architecture","security","deployment","devops","database"],"noteIcon":"","dg-note-properties":{"title":"Microsoft Azure","aliases":["Azure","Azure Cloud"],"categories":["Software Systems"],"type":"reference","tags":["references","architecture","security","deployment","devops","database"],"sources":["_raw/articles/microsoft-azure-homepage-2026-12-05.md","_raw/articles/microsoft-azure-what-is-azure-2026-12-05.md","_raw/articles/microsoft-azure-global-infrastructure-2026-12-05.md","_raw/articles/microsoft-azure-products-2026-12-05.md"],"created":"2026-12-05","updated":"2026-12-05","confidence":"high","contested":true}}
---

Microsoft Azure adalah platform cloud dari Microsoft, diluncurkan pada 2010. Microsoft mengelolanya lewat jaringan datacenter global. Layanannya mencakup lebih dari 200 produk: komputasi, penyimpanan, basis data, jaringan, analitik, dan AI. Beranda dan katalog produk hanya indeks; substansi berasal dari halaman "What is Azure?" dan Global Infrastructure.

## Model layanan

Halaman "What is Azure?" membagi layanan menjadi lima model:

- Infrastructure as a service (IaaS) menyediakan infrastruktur TI dasar yang dibuat dan dikelola sendiri.
- Platform as a service (PaaS) menyediakan platform untuk membangun dan menjalankan aplikasi tanpa mengelola infrastruktur di bawahnya.
- Software as a service (SaaS) menyediakan aplikasi lewat internet tanpa instalasi lokal.
- Artificial intelligence as a service (AIaaS) menyediakan alat dan layanan AI lewat cloud.
- Model as a service (MaaS) menyajikan model machine learning sebagai API serverless.

Pembagian ini adalah kerangka vendor, bukan panduan memilih model. Keputusan tetap bergantung pada beban kerja, seperti dibahas di [[References/Deployment\|Deployment]] dan [[References/Provisioning\|Provisioning]].

## Infrastruktur global

Halaman Global Infrastructure menyebut 80+ region Azure dan 500+ datacenter. Region dipakai untuk mendekatkan workload ke pengguna dan memenuhi data residency. Halaman itu menautkan daftar region, ketersediaan layanan per region, dan kalkulator harga per region. Untuk ketahanan, halaman yang sama menautkan Azure Reliability serta opsi high availability, disaster recovery, dan backup. Mekanismenya tidak dijelaskan rinci.

Angka infrastruktur tidak konsisten di dalam satu sumber. Bagian Key takeaways menyebut 400+ datacenter di 70+ region. Bagian Benefits menyebut 300+ datacenter di 60+ region. Halaman Global Infrastructure memakai 80+ region dan 500+ datacenter. Ketiganya berasal dari Microsoft. Tidak ada tanggal pembaruan per angka. Catat ketiganya sebagai snapshot yang bertentangan. Jangan mengutip satu angka sebagai fakta tunggal.

## AI, open source, dan keamanan

Halaman "What is Azure?" mengklaim Azure AI Foundry menyediakan lebih dari 11.000 model. Cakupannya meliputi model open, frontier, OpenAI, dan keluarga Phi. Microsoft menyebut Azure sebagai satu-satunya penyedia cloud untuk OpenAI. Azure juga menyediakan silikon dari AMD, NVIDIA, serta akselerator Maia. Lebih dari 60% core pelanggan Azure diklaim berjalan di Linux. Dukungannya mencakup Kubernetes, PostgreSQL, MySQL, Redis, Apache, Cassandra, dan MongoDB. Ini klaim vendor; angka pangsa dan jumlah model tidak disertai metodologi.

Keamanan diposisikan sebagai bawaan dari kode ke cloud. Microsoft menyebut 10.000+ ahli keamanan, 78 triliun sinyal keamanan per hari, dan rencana investasi 20 miliar dolar selama lima tahun. Klaim ini melengkapi, bukan menggantikan, kontrol yang harus dipilih sendiri. Batas serupa dibahas di [[References/Firewall\|Firewall]] dan [[References/HTTPS\|HTTPS]].

## Katalog layanan

Katalog produk mengelompokkan layanan ke 21 kategori. Kategorinya mencakup AI dan machine learning, analytics, compute, containers, databases, developer tools, DevOps, hybrid dan multicloud, identity, dan integration. Kategori lainnya: Internet of Things, management and governance, media, migration, mixed reality, mobile, networking, security, storage, virtual desktop infrastructure, dan web. Contoh layanan menonjol adalah Microsoft Foundry untuk aplikasi dan agen AI, Azure Kubernetes Service (AKS), dan Azure Functions. Ada juga Azure Container Apps, Azure SQL, Azure Database for PostgreSQL, Azure Cosmos DB, dan Azure Arc. Katalog ini hanya pintu masuk; detail tiap layanan tidak di-ingest. Container dan orkestrasi berkaitan dengan [[References/Docker\|Docker]] dan [[References/LXC\|LXC]]. Layanan komputasi tanpa server dibandingkan dengan [[References/AWS Lambda\|AWS Lambda]] dan konsep di [[References/Serverless\|Serverless]].

## Catatan dan batas

1. Seluruh halaman adalah materi Microsoft. Beberapa klaimnya: "95% Fortune 500", 11.000+ model, "exclusive cloud provider for OpenAI", 78 triliun sinyal, dan 20 miliar dolar. Semuanya tanpa data independen di halaman.
2. Tiga angka infrastruktur saling bertentangan: 400+/70+, 300+/60+, dan 80+/500+. Halaman ini mencatat ketiganya, bukan memilih salah satu.
3. Beranda dan katalog produk adalah indeks dan materi pemasaran. Hanya "What is Azure?" dan Global Infrastructure yang memuat penjelasan. Klaim dari kedua halaman indeks dibatasi pada daftar kategori dan tautan.
4. "What is Azure?" diekstrak lewat browser karena extractor memotong bagian awal. Accordion FAQ tidak dibuka, jadi jawaban lima pertanyaan tidak tersimpan.
5. Daftar pengumuman region di Global Infrastructure adalah snapshot tanggal. Isinya termasuk pembukaan region India South Central, Denmark, Belgia, dan Austria, serta rencana di Thailand, Israel, dan Chile. Daftar itu bukan rekomendasi lokasi.
6. Tidak ada akun, CLI, atau deployment Azure yang dipakai untuk verifikasi lokal; seluruh klaim berasal dari halaman resmi.
7. Halaman tidak menjelaskan Availability Zone secara teknis. Sebutan "Availability Zones umum tersedia di Norway East" muncul sebagai pengumuman, bukan definisi.

## Sumber

- [Cloud Computing Services | Microsoft Azure](https://azure.microsoft.com/en-us/), beranda, diakses 5 Desember 2026.
- [What is Azure?](https://azure.microsoft.com/en-us/resources/cloud-computing-dictionary/what-is-azure/), diakses 5 Desember 2026; dirender lewat browser karena body terpotong saat ekstraksi.
- [Global Infrastructure](https://azure.microsoft.com/en-us/explore/global-infrastructure/), diakses 5 Desember 2026.
- [Cloud Products](https://azure.microsoft.com/en-us/products/), katalog 200+ produk, diakses 5 Desember 2026.
