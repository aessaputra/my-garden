---
{"dg-publish":true,"dg-path":"Amazon Web Services.md","permalink":"/amazon-web-services/","title":"Amazon Web Services","hideInFiletree":true,"tags":["references","aws","devops","architecture","security","deployment"],"noteIcon":"","dg-note-properties":{"title":"Amazon Web Services","aliases":["AWS","AWS Cloud"],"categories":["Software Systems"],"type":"reference","tags":["references","aws","devops","architecture","security","deployment"],"sources":["_raw/articles/aws-overview-whitepaper-2026-12-05.md"],"created":"2026-12-05","updated":"2026-12-05","confidence":"high"}}
---

Amazon Web Services (AWS) adalah platform cloud dari Amazon. Layanannya mencakup komputasi, penyimpanan, basis data, analitik, jaringan, alat pengembang, dan kategori lain dengan penagihan pay-as-you-go. Whitepaper "Overview of Amazon Web Services" terbit 2 Juni 2026 menyebut lebih dari 200 layanan dan ratusan ribu bisnis di 190 negara. Ringkasan ini memakai abstract dan introduction whitepaper, ditambah lima bab pendukung dan katalog kategori layanan.

Inti whitepaper ada pada perubahan cara memperoleh infrastruktur. Belanja modal di muka diganti biaya variabel yang mengikuti pemakaian, sehingga provisioning berjalan cepat dan perencanaan kapasitas berbulan-bulan tidak lagi diperlukan.

## Definisi cloud computing

Whitepaper mendefinisikan cloud computing sebagai pengiriman on-demand atas compute power, database, storage, aplikasi, dan sumber daya TI lain lewat platform layanan cloud di internet, dengan harga pay-as-you-go. Pengguna tidak perlu berinvestasi besar di perangkat keras atau menghabiskan waktu mengelolanya. Mereka menyediakan tipe dan ukuran resource yang dibutuhkan hampir seketika, lalu membayar yang dipakai.

Platform cloud seperti AWS memiliki dan memelihara perangkat keras yang terhubung jaringan; pelanggan menyediakan dan memakai resource lewat aplikasi web. Definisi ini menjelaskan model komersial. Arsitektur teknisnya dibahas di [[References/Serverless\|Serverless]] untuk model serverless, dan di [[References/AWS Lambda\|AWS Lambda]] untuk layanan komputasi terkait.

## Enam keuntungan yang diklaim

1. Tukar biaya tetap dengan biaya variabel. Tidak perlu membeli data center sebelum tahu pola pemakaian.
2. Skala ekonomi masif. Agregasi pemakaian ratusan ribu pelanggan menurunkan harga variabel.
3. Berhenti menebak kapasitas. Kapasitas bisa naik-turun dalam hitungan menit, menghindari resource idle atau kekurangan.
4. Kecepatan dan kelincahan. Resource baru tersedia dalam menit, bukan minggu, sehingga biaya eksperimen turun.
5. Berhenti membiayai operasional data center. Fokus berpindah dari merakit server ke kebutuhan pelanggan.
6. Global dalam hitungan menit. Aplikasi dapat dipasang di beberapa region dengan beberapa klik.

Daftar ini adalah framing vendor. Kemampuan platformnya nyata, tetapi besar penghematan, latensi, dan kelincahan bergantung pada beban kerja, arsitektur, dan disiplin biaya. Halaman sumber tidak memuat angka biaya.

## Model deployment

Whitepaper membedakan tiga model deployment:

- Cloud: seluruh bagian aplikasi berjalan di cloud, baik dibuat di sana maupun dimigrasikan.
- Private cloud (on-premises): resource dijalankan di lokasi sendiri memakai virtualisasi dan alat manajemen resource. Sering hanya infrastruktur TI lama dengan utilisasi yang ditingkatkan.
- Hybrid: infrastruktur dan aplikasi cloud dihubungkan dengan resource di luar cloud, umumnya on-premises.

Bab types yang diambil hanya membahas deployment; pembagian IaaS, PaaS, dan SaaS tidak muncul di sana.

## Infrastruktur global

Infrastruktur AWS dibangun dari Region dan Availability Zone. Region adalah lokasi fisik yang berisi beberapa Availability Zone. Setiap Availability Zone terdiri dari satu atau lebih data center terpisah dengan daya, jaringan, dan konektivitas redundan. Susunan ini membuat aplikasi produksi dan basis data lebih tersedia dan tahan gangguan dibanding satu data center.

Bab global infrastructure di whitepaper sangat tipis dan menyerahkan detail terbaru ke situs AWS Global Infrastructure. Jumlah Region dan Availability Zone karena itu tidak dicatat di sini; angka di whitepaper cepat usang. Ketersediaan dan pembagian trafik dibahas lebih lanjut di [[References/Load Balancing\|Load Balancing]] dan [[References/Deployment\|Deployment]].

## Keamanan dan kepatuhan

Model keamanan AWS memakai shared responsibility: AWS mengelola keamanan of the cloud (infrastruktur, fasilitas, jaringan), sedangkan pelanggan bertanggung jawab atas keamanan in the cloud (konten, platform, aplikasi, sistem, dan jaringan yang mereka jalankan). Pelanggan tetap mengendalikan kontrol yang mereka pilih, seperti di data center sendiri.

Whitepaper mengklaim manfaat keamanan berupa perlindungan data, pemenuhan sebagian program kepatuhan, penghematan biaya fasilitas, dan keamanan yang ikut terskala. Program assurance yang disebut sebagian: SOC 1/ISAE 3402, SOC 2, SOC 3; FISMA, DIACAP, FedRAMP; PCI DSS Level 1; ISO 9001, ISO 27001, ISO 27017, ISO 27018.

Kepatuhan tetap tanggung jawab bersama. Sertifikasi infrastruktur AWS tidak otomatis membuat aplikasi pelanggan patuh; konfigurasi, data, dan kontrol milik pelanggan harus diaudit sendiri. Prinsip ini sejalan dengan pembahasan [[References/Firewall\|Firewall]] dan batas keamanan aplikasi di [[References/HTTPS\|HTTPS]].

## Kategori layanan

Halaman layanan whitepaper mendaftar 23 kategori: Analytics, Application integration, Blockchain, Business applications, Cloud Financial Management, Compute, Customer enablement, Containers, Databases, Developer tools, End user computing, Front-end web and mobile, Game tech, Internet of Things, Machine Learning dan AI, Management and governance, Media, Migration and transfer, Networking and content delivery, Quantum technologies, Satellite, Security/identity/compliance, dan Storage.

Kategori ini hanya pintu masuk katalog; tiap layanan tidak dijelaskan di sini. Containers berkaitan dengan [[References/Docker\|Docker]] dan [[References/LXC\|LXC]], provisioning layanan mengikuti alur [[References/Provisioning\|Provisioning]], dan layanan komputasi tanpa server dijelaskan di [[References/AWS Lambda\|AWS Lambda]].

## Catatan dan batas

1. Whitepaper ini materi vendor. "Hundreds of thousands of businesses in 190 countries", "over 200 services", dan enam keuntungan adalah klaim AWS tanpa data pendukung di halaman.
2. Tanggal terbit 2 Juni 2026. Jumlah layanan, Region, dan program kepatuhan berubah cepat; angka di halaman ini hanya snapshot.
3. Halaman introduction hanya abstract yang ringkas dan promosional. Substansi di sini berasal dari bab what-is-cloud-computing, six-advantages, types-of-cloud-computing, global-infrastructure, security-and-compliance, dan katalog kategori.
4. Bab types tidak membagi layanan menjadi IaaS, PaaS, dan SaaS. Jangan memakai halaman ini untuk memilih model layanan; bagian itu perlu sumber lain.
5. Halaman global infrastructure tidak memuat jumlah Region atau Availability Zone. Detail diserahkan ke situs AWS, jadi jangan mengutip angka dari halaman ini.
6. Daftar kepatuhan disebut sebagian. Tidak adanya sebuah sertifikasi di daftar bukan bukti AWS tidak memilikinya, dan adanya sertifikasi bukan bukti beban kerja pelanggan patuh.
7. Tidak ada angka harga. Perbandingan biaya harus memakai halaman pricing dan kalkulator AWS; klaim "low-cost" di whitepaper tidak cukup.
8. Tidak ada verifikasi lokal. Tidak ada akses akun AWS, CLI, atau deployment; seluruh klaim berasal dari dokumentasi resmi AWS.

## Sumber

- [Overview of Amazon Web Services](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/introduction.html), AWS Whitepaper, terbit 2 Juni 2026, diakses 5 Desember 2026. Versi Markdown kanonik: `introduction.md`.
- [What is cloud computing?](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/what-is-cloud-computing.html), bab yang sama, diakses 5 Desember 2026.
- [Six advantages of cloud computing](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/six-advantages-of-cloud-computing.html), bab yang sama, diakses 5 Desember 2026.
- [Types of cloud computing](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/types-of-cloud-computing.html), bab yang sama, diakses 5 Desember 2026.
- [Global infrastructure](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/global-infrastructure.html), bab yang sama, diakses 5 Desember 2026.
- [Security and compliance](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/security-and-compliance.html), bab yang sama, diakses 5 Desember 2026.
- [AWS services by category](https://docs.aws.amazon.com/whitepapers/latest/aws-overview/amazon-web-services-cloud-platform.html), bab yang sama, diakses 5 Desember 2026. Hanya katalog kategori; layanan individual tidak di-ingest.
- Verifikasi lokal: tidak ada.
