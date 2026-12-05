---
{"dg-publish":true,"dg-path":"Datadog.md","permalink":"/datadog/","title":"Datadog","hideInFiletree":true,"tags":["references","monitoring","devops","products","architecture"],"noteIcon":"","dg-note-properties":{"title":"Datadog","aliases":["Datadog Agent","Datadog SaaS"],"categories":["DevOps","Software Systems"],"type":"reference","tags":["references","monitoring","devops","products","architecture"],"sources":["_raw/articles/datadog-homepage-2026-12-05.md"],"created":"2026-12-05","updated":"2026-12-05","confidence":"high"}}
---

Datadog adalah platform observability dan security berbasis SaaS. Agen berjalan di host atau container, mengumpulkan metrik, serta log, trace, dan proses bila fitur tersebut diaktifkan, lalu mengirimkannya ke backend Datadog untuk dikorelasikan. Berbeda dari [[References/Grafana\|Grafana]] yang menjadi lapisan query di atas backend milik sendiri, Datadog menyediakan backend analitik sekaligus antarmuka, dengan biaya dan batas data yang mengikuti model layanan.

## Model agent dan SaaS

Datadog Agent adalah perangkat lunak open source (Apache 2.0) yang berjalan di host. Tugasnya:

- Mengumpulkan 75-100 metrik sistem setiap 15-20 detik melalui check bawaan seperti CPU, disk, memori, jaringan, NTP, dan uptime.
- Menerima log, trace, dan data proses bila fitur tersebut diaktifkan; koleksi log nonaktif secara default (`logs_enabled: false`).
- Menjalankan integrasi untuk teknologi lain, serta mengirim metrik kesehatan agen sendiri seperti `datadog.agent.running` dan `datadog.agent.started`.
- Dikonfigurasi lewat `datadog.yaml`, dengan API key dan situs Datadog sebagai parameter utama.
- Dikelola pada skala besar lewat Fleet Automation untuk instalasi, upgrade, konfigurasi, dan troubleshooting.

Dokumentasi menyebut overhead awal sekitar 0,08% CPU dan disk 880 MB sampai 1,3 GB, tetapi angka ini bergantung pada konfigurasi dan volume data. Angka tersebut adalah benchmark dokumentasi, bukan jaminan untuk semua host.

Karena data dikirim ke Datadog, platform ini SaaS-first. Sebagian data log dapat ditahan di cloud sendiri lewat BYOC Log Management, tetapi tidak ada edisi self-hosted penuh seperti Grafana OSS. Konsekuensinya, ketersediaan, retensi, dan lokasi data mengikuti layanan vendor. Trade-off ini dibahas di [[SaaS observability trades data locality for cross-signal correlation\|SaaS observability trades data locality for cross-signal correlation]].

## Produk

Datadog tidak menjual satu dashboard saja; ia menggabungkan banyak produk yang dapat dibeli terpisah:

- **Infrastructure**: metrik host, container, Kubernetes, serverless, network, GPU, dan cloud cost.
- **APM dan aplikasi**: distributed tracing, service monitoring, continuous profiler, dynamic instrumentation, dan agent observability.
- **Logs**: log management, error tracking, audit trail, observability pipelines, sensitive data scanner, dan BYOC log management.
- **Digital experience**: browser dan mobile RUM, session replay, synthetic monitoring, product analytics, dan experiments.
- **Security**: cloud SIEM, CSPM, CIEM, workload protection, app/API protection, code security, SCA, SAST, dan secret scanning.
- **Software delivery**: CI visibility, test optimization, code coverage, feature flags, DORA metrics, dan internal developer portal.
- **Service management**: incident management, SLO, workflow automation, event management, dan software catalog.
- **AI**: Bits AI, Bits Chat, Bits Investigation, Bits Agent Builder, MCP server, dan Pup CLI.

Dokumentasi mengklaim ratusan integrasi, termasuk integrasi AWS yang mengumpulkan log, event, dan metrik dari lebih dari 90 layanan AWS. Jumlah dan cakupan integrasi perlu dicek per layanan, bukan dianggap seragam.

## OpenTelemetry

Datadog menerima data OpenTelemetry lewat beberapa jalur:

- **Full OpenTelemetry**: memakai SDK dan API OTel secara vendor-neutral, lalu mengekspor lewat OTLP. Fleksibilitas tinggi, tetapi sebagian fitur khas Datadog tidak tersedia.
- **OTel API dengan Datadog SDK**: instrumentasi memakai API OTel, implementasi memakai SDK Datadog. Fitur Datadog lebih lengkap.
- **Datadog Agent atau DDOT Collector**: agen menerima OTLP, atau memakai distribusi collector yang dibangun Datadog. Ini memberi fitur seperti Fleet Automation dan live container monitoring.
- **Direct OTLP ingestion**: untuk serverless atau lingkungan yang tidak bisa menjalankan agent/collector.

Pilihannya bukan sekadar format data. Semakin vendor-neutral jalurnya, semakin besar kemungkinan kehilangan fitur yang bergantung pada agent Datadog.

## Harga dan batas

Datadog menagih per produk dan per dimensi pemakaian, bukan satu harga flat:

- Host untuk infrastructure monitoring.
- Custom metric yang melewati kuota.
- Volume log yang di-ingest, diindeks, atau disimpan.
- Host APM dan volume trace.
- Produk keamanan, digital experience, CI, dan AI secara terpisah.

Tarif aktual bergantung pada kontrak, region, dan komitmen volume. Karena itu perbandingan biaya harus memakai volume nyata: jumlah host, custom metric, GB log, dan trace yang dikirim. Biaya egress dan retensi di luar kuota bisa lebih besar daripada biaya lisensi dashboard.

## Klaim vendor

Beranda dan halaman About memposisikan Datadog sebagai "AI-powered observability and security platform" dan mengklaim posisi Leader di Gartner Magic Quadrant 2026 untuk Observability Platforms. Ini klaim vendor dan atribusi pihak ketiga, bukan bukti independen yang diverifikasi di halaman ini. Klaim "thousands of customers" juga tidak diverifikasi.

Fitur Bits AI, agent observability, dan MCP server adalah produk AI yang terus berubah. Jangan menganggapnya setara dengan kemampuan observability dasar yang sudah matang.

## Kapan cocok

Datadog cocok ketika:

- Tim ingin satu platform yang langsung mengorelasikan metrik, log, trace, RUM, dan security tanpa mengoperasikan backend sendiri.
- Integrasi siap pakai dan fleet management lebih berharga daripada kontrol penuh atas penyimpanan.
- Organisasi menerima data telemetri keluar dari jaringan sendiri dan biaya per host/volume masih masuk anggaran.
- Kebutuhan mencakup lebih dari monitoring, misalnya incident, SLO, CI visibility, atau security.

Datadog kurang cocok ketika:

- Regulasi atau kebijakan melarang telemetri keluar dari lingkungan sendiri.
- Biaya per host dan volume log menjadi tidak terkendali pada skala besar.
- Tim butuh kontrol penuh atas retensi, query engine, dan format penyimpanan.
- Kebutuhan hanya dashboard sederhana di atas Prometheus atau Loki yang sudah ada; [[References/Grafana\|Grafana]] lebih murah dan lebih terbuka.

## Versi

- Datadog Agent: **7.86.0**, 23 November 2026.
- Lisensi agent: Apache 2.0.
- Datadog sendiri adalah layanan SaaS tanpa nomor versi platform tunggal; rilis fitur mengikuti produk masing-masing.

## Sumber

- `_raw/articles/datadog-homepage-2026-12-05.md` (beranda datadoghq.com, diambil 5 Desember 2026).
- https://docs.datadoghq.com/getting_started/ (definisi platform, produk, dan integrasi).
- https://docs.datadoghq.com/getting_started/agent/ (fungsi agent, metrik default, overhead, konfigurasi, dan Fleet Automation).
- https://docs.datadoghq.com/opentelemetry/ (jalur OTel, collector, dan direct OTLP).
- https://www.datadoghq.com/pricing/ (dimensi harga per produk).
- https://www.datadoghq.com/about/ (posisi dan klaim vendor).
- https://github.com/DataDog/datadog-agent/releases/tag/7.86.0 (versi agent, 23 November 2026).
