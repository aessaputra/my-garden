---
{"dg-publish":true,"dg-path":"5 Tips to Become a Google Cloud Certified Professional Architect.md","permalink":"/5-tips-to-become-a-google-cloud-certified-professional-architect/","title":"5 Tips to Become a Google Cloud Certified Professional Architect","hideInFiletree":true,"tags":["google-cloud","learning-resources","architecture","networking","storage","database"],"noteIcon":"","dg-note-properties":{"title":"5 Tips to Become a Google Cloud Certified Professional Architect","categories":["Career"],"type":"reference","tags":["google-cloud","learning-resources","architecture","networking","storage","database"],"sources":["_raw/articles/thenewstack-google-cloud-architect-tips-2026-12-05.md"],"created":"2026-12-05","updated":"2026-12-05","confidence":"medium"}}
---

Artikel The New Stack ini terbit 4 Januari 2019 dan ditulis Janakiram MSV setelah ia lulus ujian Google Cloud Certified Professional Cloud Architect. Isinya lima tips persiapan berdasarkan pengalaman ujian, bukan panduan resmi. Kerangkanya masih berguna, tetapi nama dan pilihan layanan di dalamnya sudah banyak berubah. Pola yang bertahan adalah memetakan kebutuhan skenario ke layanan, seperti dibahas di [[Cloud certification rewards scenario mapping over product memorization\|Cloud certification rewards scenario mapping over product memorization]].

## Konektivitas hybrid

Artikel menyoroti tiga jalur: Cloud VPN lewat internet publik, Cloud Interconnect berupa pipa khusus, dan Direct Peering yang lebih murah daripada Interconnect tetapi tanpa SLA. Kerangka trade-off-nya benar: VPN murah dan cukup untuk volume kecil, Interconnect memberi bandwidth dan latensi yang lebih stabil, sedangkan peering menghindari sebagian biaya egress.

Pilihan 2019 itu tidak lengkap untuk 2026. Dokumentasi hybrid connectivity kini mencantumkan Partner Interconnect untuk kebutuhan di bawah 10 Gbps atau lokasi yang tidak terjangkau colocation Dedicated Interconnect, serta Cross-Cloud Interconnect untuk menghubungkan Google Cloud dengan AWS, Azure, atau Oracle Cloud. Dedicated Interconnect mendukung sirkuit 10, 100, dan 400 Gbps, bukan hanya 10 Gbps. Direct Peering ditujukan untuk operator jaringan berskala ISP, bukan opsi umum enterprise. Keputusan ini bagian dari [[References/Provisioning\|Provisioning]].

## Migrasi data

Artikel menyarankan gsutil untuk memindahkan beberapa GB file, Cloud Storage Transfer Service untuk sumber online seperti S3, Azure Storage, atau endpoint HTTP, Transfer Appliance untuk terabyte sampai petabyte, dan BigQuery Data Transfer Service untuk data langsung ke BigQuery.

Koreksi utama: gsutil kini CLI legacy yang dipelihara minimal. Google menyarankan `gcloud storage` dan menyatakan gsutil tidak mendukung fitur baru seperti soft delete dan managed folder. Transfer Appliance tetap ada, tetapi klaim "termurah dan tercepat" terlalu absolut: kelayakannya bergantung volume, lokasi, dan waktu unggah jaringan, serta ketersediaannya terbatas di sejumlah negara. Mode online juga tersedia, jadi data tidak selalu harus menunggu alat dikirim kembali.

## IAM dan service account

Artikel menekankan perbedaan user account dan service account, pewarisan izin pada hierarki resource, penggunaan Google Groups, serta IAM dan ACL pada Cloud Storage. Empat poin itu masih relevan.

Dua detail perlu diperbarui. Analogi service account sebagai "IAM role untuk EC2" mencampur identitas dengan mekanisme assume-role; service account adalah identitas untuk workload, bukan role. Pada Cloud Storage, IAM cocok untuk akses tingkat bucket dan ACL untuk objek, tetapi uniform bucket-level access mematikan ACL; pahami mana yang aktif sebelum menulis kebijakan. Klaim bahwa service account wajib untuk menghubungkan Compute Engine ke Cloud SQL juga terlalu absolut karena ada jalur autentikasi lain.

## Storage dan database

Artikel memakai empat kelas storage: regional, multi-regional, nearline, dan coldline. Kelas itu sudah berubah. Dokumentasi 2026 menyebut Standard, Nearline (minimum 30 hari), Coldline (90 hari), Archive (365 hari), dan Rapid untuk Rapid Bucket. Regional dan multi-regional kini kelas legacy yang setara Standard. Nearline untuk akses sekitar sekali sebulan; Coldline untuk maksimal sekali per kuartal; Archive untuk data yang diakses kurang dari sekali setahun.

Peta database artikel juga perlu disesuaikan. Datastore kini Firestore in Datastore mode, dan Firestore adalah penerusnya; saran "abaikan Firebase dan Firestore" tidak aman untuk ujian atau aplikasi baru. Cloud SQL mendukung MySQL, PostgreSQL, dan SQL Server. Bigtable adalah database wide-column untuk throughput dan latensi tinggi serta kompatibilitas HBase, bukan database transaksional umum. Cloud Spanner tetap premium untuk relational yang strongly consistent dan berskala horizontal, tetapi kini juga punya konfigurasi regional. BigQuery tetap gudang analitik, bukan pengganti database operasional.

Dataproc, Dataflow, dan Pub/Sub masih ada dengan peran yang disebut artikel: Dataproc untuk Spark dan Hadoop, Dataflow untuk pipeline batch dan streaming, Pub/Sub untuk ingestion volume tinggi. Nama produk dapat berubah, jadi periksa dokumentasi saat belajar.

## Studi kasus

Artikel menyarankan membaca studi kasus perusahaan dan memetakan kata kunci requirement ke layanan. Tiga contoh yang disebut: Dress4Win untuk migrasi lingkungan development dan test, TerramEarth untuk IoT dan pipeline data, serta Mountkirk Games untuk backend game mobile dan analitik.

Saran ini masih tepat, tetapi jumlah dan isi studi kasus berubah. Halaman sertifikasi 2026 menyebut dua studi kasus per ujian dengan bobot 20-30% dan empat studi kasus yang tersedia. Jangan berpatokan pada tiga nama dari edisi 2019; ambil daftar terbaru dari exam guide.

## Bentuk ujian saat ini

Halaman resmi Professional Cloud Architect (diakses 5 Desember 2026) mencatat ujian standar berdurasi 2 jam, 50-60 soal pilihan ganda dan pilihan ganda kompleks, biaya 200 dolar AS, serta masa berlaku 2 tahun. Setiap ujian memuat 2 studi kasus dengan bobot 20-30%. Pengalaman yang disarankan 3+ tahun industri, termasuk 1+ tahun merancang dan mengelola solusi di Google Cloud. Tidak ada prasyarat formal.

Pemegang sertifikat aktif dapat memperpanjang lewat ujian renewal 1 jam dengan 25 soal dan biaya 100 dolar AS, atau menyelesaikan course dan skill badge tertentu di Google Skills. Jalur renewal ini tidak ada saat artikel ditulis.

## Koreksi dan catatan sumber

1. Artikel adalah pengalaman satu orang, bukan exam guide resmi. Tanggal terbitnya 4 Januari 2019; katalog layanan dan bentuk ujian sudah berubah.
2. gsutil kini CLI legacy; Google menyarankan `gcloud storage`, yang mendukung fitur baru seperti soft delete dan managed folder.
3. Kelas storage berubah: regional dan multi-regional menjadi kelas legacy setara Standard; Archive dan Rapid adalah tambahan yang tidak disebut artikel.
4. Datastore kini Firestore in Datastore mode, dan Firestore adalah penerusnya; saran mengabaikan Firestore tidak lagi aman.
5. Cloud SQL juga mendukung SQL Server, bukan hanya MySQL dan PostgreSQL.
6. Bigtable bukan database transaksional umum; ia wide-column untuk throughput dan latensi tinggi dengan kompatibilitas HBase.
7. Cloud Spanner tidak hanya untuk database global; tersedia konfigurasi regional, meski tetap premium.
8. Hybrid connectivity kini mencakup Partner Interconnect dan Cross-Cloud Interconnect. Direct Peering untuk operator skala ISP, dan Dedicated Interconnect mendukung 10, 100, serta 400 Gbps.
9. Transfer Appliance bukan otomatis pilihan termurah dan tercepat; ketersediaan dan kelayakannya bergantung volume, lokasi, dan waktu unggah.
10. Bonus tips memakai nama lama: Preemptible VM kini Spot VM, Stackdriver kini Cloud Operations atau Observability, dan primitive IAM roles kini disebut basic roles.
11. Angka ujian 2019 tidak bisa dipakai. Halaman resmi 2026 menyebut 2 jam, 50-60 soal, 2 studi kasus, biaya 200 dolar AS, dan masa berlaku 2 tahun.
12. Klaim bahwa Direct Peering tidak punya SLA tidak dikonfirmasi halaman hybrid connectivity 2026; jangan menganggapnya fakta.
13. Klaim bahwa service account wajib untuk menghubungkan Compute Engine ke Cloud SQL terlalu absolut; service account adalah cara umum, bukan satu-satunya jalur autentikasi.

## Sumber

- [5 Tips to Become a Google Cloud Certified Professional Architect](https://thenewstack.io/5-tips-to-become-a-google-cloud-certified-professional-architect/), Janakiram MSV, 4 Januari 2019; diakses 5 Desember 2026.
- [Professional Cloud Architect Certification](https://cloud.google.com/learn/certification/cloud-architect), halaman resmi ujian, diakses 5 Desember 2026.
- [Storage classes](https://cloud.google.com/storage/docs/storage-classes), Google Cloud Documentation, diperbarui 30 Oktober 2026.
- [gsutil tool](https://cloud.google.com/storage/docs/gsutil), Google Cloud Documentation, diperbarui 26 Oktober 2026.
- [Datastore overview](https://cloud.google.com/datastore/docs/concepts/overview), Firestore in Datastore mode, diakses 5 Desember 2026.
- [Hybrid Connectivity](https://cloud.google.com/hybrid-connectivity), Google Cloud, diakses 5 Desember 2026.
- [Dedicated Interconnect overview](https://cloud.google.com/network-connectivity/docs/interconnect/concepts/dedicated-overview), Google Cloud Documentation, diakses 5 Desember 2026.
- [Partner Interconnect overview](https://cloud.google.com/network-connectivity/docs/interconnect/concepts/partner-overview), Google Cloud Documentation, diakses 5 Desember 2026.
- [Transfer Appliance](https://cloud.google.com/transfer-appliance), Google Cloud Documentation, diperbarui 26 Oktober 2026.
- [Spot VMs](https://cloud.google.com/compute/docs/instances/spot), Compute Engine Documentation, diakses 5 Desember 2026.
- [Cloud SQL for SQL Server](https://cloud.google.com/sql/docs/sqlserver), Google Cloud Documentation, diakses 5 Desember 2026.
- [Observability](https://cloud.google.com/products/observability), Cloud Monitoring dan Cloud Logging, diakses 5 Desember 2026.
