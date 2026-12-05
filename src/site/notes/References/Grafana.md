---
{"dg-publish":true,"dg-path":"Grafana.md","permalink":"/grafana/","title":"Grafana","hideInFiletree":true,"tags":["references","monitoring","devops","products","architecture"],"noteIcon":"","dg-note-properties":{"title":"Grafana","aliases":["Grafana OSS","Grafana Enterprise","Grafana Cloud"],"categories":["DevOps","Software Systems"],"type":"reference","tags":["references","monitoring","devops","products","architecture"],"sources":["_raw/articles/grafana-homepage-2026-12-05.md"],"created":"2026-12-05","updated":"2026-12-05","confidence":"high"}}
---

Grafana adalah lapisan query, visualisasi, dan alerting open source untuk metrik, log, dan trace. Data telemetri tetap berada di sumbernya; Grafana mengambilnya lewat plugin data source, menampilkannya di dashboard, dan mengevaluasi alert dari query yang sama. Posisi ini membuat Grafana berguna saat organisasi sudah punya beberapa backend, tetapi tidak menjadikannya tempat penyimpanan telemetri. Sebagai kontras, [[References/Datadog\|Datadog]] menyatukan backend analitik dan antarmuka dalam satu layanan SaaS, sehingga korelasi lintas sinyal lebih siap pakai tetapi data keluar dari lingkungan sendiri.

## Arsitektur query, bukan ingestion

Grafana tidak menggantikan Prometheus, Loki, Tempo, Elasticsearch, atau database lain. Ia menyediakan satu antarmuka untuk query ke banyak sumber:

- **Data source plugin** menghubungkan Prometheus, Loki, Tempo, Mimir, Elasticsearch, SQL/NoSQL, layanan ticketing seperti Jira dan ServiceNow, serta tooling CI/CD seperti GitLab.
- **Dashboard** menyusun panel, variabel template, annotation, dan playlist. Variabel membuat satu dashboard dapat dipakai untuk beberapa environment.
- **Explore** melakukan query ad-hoc dan membandingkan time range atau data source secara berdampingan.
- **Provisioning** memuat dashboard dan data source dari file agar konfigurasi dapat direproduksi.
- **Autentikasi dan izin** mendukung LDAP, OAuth, organisasi, tim, serta permission pada folder dan dashboard. Grafana Enterprise menambahkan pemetaan tim dari sistem identitas eksternal dan kontrol akses yang lebih rinci.

Grafana tetap menyimpan konfigurasi dan state, bukan data telemetri: dashboard, user, organisasi, alert rule, annotation, dan pengaturan SSO. SQLite adalah database internal default; pemasangan produksi biasanya memakai database relasional terpisah. Karena data telemetri tidak dipindahkan, kinerja panel ditentukan oleh backend dan query, bukan oleh Grafana. Trade-off ini dibahas di [[A dashboard is a query layer, not a telemetry store\|A dashboard is a query layer, not a telemetry store]].

## Dashboard dan alerting

Grafana Alerting memisahkan tiga hal yang sering tercampur: aturan, evaluasi, dan pengiriman notifikasi.

- **Alert rule** menjalankan query dan expression dari satu atau beberapa data source. Aturan dapat berbasis metrik maupun log, lalu menggabungkan hasilnya sebelum menentukan kondisi.
- **Contact point** menentukan kanal pengiriman seperti email, Slack, PagerDuty, atau webhook.
- **Notification policy** mengatur routing, grouping, dan timing; silence dan mute timing menahan notifikasi yang diketahui.
- **State alert** dapat dilihat dan ditindaklanjuti dari satu tampilan.

Karena evaluasi bergantung pada query ke data source, backend yang tidak tersedia dapat menghasilkan kegagalan evaluasi, bukan nilai nol. Ini alasan penting untuk memantau kesehatan data source dan membedakan "tidak ada data" dari "nilainya nol".

## Edisi

Tiga edisi memakai core Grafana yang sama dengan model operasi berbeda:

| Edisi | Hosting | Isi |
|---|---|---|
| Grafana OSS | Self-managed, gratis | Core dashboard, Explore, alerting, plugin data source, dan autentikasi dasar |
| Grafana Enterprise | Self-managed, komersial | Fitur enterprise seperti plugin data source komersial, reporting, kontrol akses lanjutan, dan dukungan resmi |
| Grafana Cloud | Dikelola Grafana Labs | Grafana plus backend metrik, log, dan trace terkelola; tersedia free tier |

Grafana OSS cocok ketika tim mampu mengoperasikan server, database internal, upgrade, dan backend telemetri sendiri. Grafana Cloud memindahkan operasi stack ke vendor dengan biaya dan batas paket yang perlu dihitung. Grafana Enterprise berada di antaranya: infra tetap milik organisasi, tetapi sebagian fitur dan dukungan dibeli.

## Ekosistem

Grafana Labs memelihara beberapa proyek yang sering dipakai bersama Grafana, tetapi masing-masing berdiri sendiri:

- **Grafana Loki** untuk agregasi log; hanya label yang diindeks dan isi log disimpan sebagai chunk. Lihat [[References/Grafana Loki\|Grafana Loki]].
- **Grafana Tempo** untuk backend distributed tracing berbiaya operasional rendah.
- **Grafana Mimir** untuk penyimpanan metrik Prometheus jangka panjang yang skalabel.
- **Grafana Pyroscope** untuk continuous profiling sampai tingkat baris kode.
- **Grafana Alloy** sebagai distribusi OpenTelemetry Collector yang kompatibel dengan OTel dan Prometheus; ini pengganti Promtail.
- **Grafana Beyla** untuk auto-instrumentasi eBPF pada layanan HTTP/S dan gRPC tanpa mengubah kode aplikasi.
- **Grafana Faro** untuk real user monitoring aplikasi web lewat agen JavaScript.
- **Grafana k6** untuk load testing dengan skrip JavaScript.

Prometheus bukan proyek Grafana Labs, tetapi merupakan data source utama dan tetangga dekat dalam arsitektur metrik. Lihat [[References/Prometheus\|Prometheus]] untuk model pull dan PromQL.

## Lisensi dan versi

Grafana OSS memakai **AGPLv3** sejak 20 April 2021; versi sebelumnya memakai Apache 2.0. Grafana Enterprise dan Grafana Cloud adalah produk komersial dengan ketentuan berbeda, jadi klaim "Grafana open source" harus dibaca per edisi dan per komponen.

- Rilis Grafana terbaru: **13.3.2**, 24 November 2026.
- Versi Grafana Cloud tidak selalu sama dengan rilis OSS; jangan samakan nomor versi Cloud dengan versi self-hosted.
- Grafana Labs didirikan pada 2014 di sekitar proyek Grafana.

## Klaim beranda

Beranda Grafana 2026 memposisikan Grafana Cloud untuk "agentic era" dan menawarkan fitur Cloud seperti Grafana Assistant, Investigations, Agent Observability, Adaptive Telemetry, dan Knowledge Graph. Dua klaim yang perlu ditandai:

- "Setengah belanja telemetri terbuang" dan "Adaptive Telemetry memotong biaya 30-50% rata-rata" adalah klaim vendor tanpa baseline, metodologi, atau rincian biaya yang dipublikasikan. Jangan memakainya sebagai angka perencanaan tanpa pilot.
- "Knowledge Graph di setiap stack" dan fitur agen adalah penawaran Grafana Cloud, bukan fitur Grafana OSS.

Klaim "OpenTelemetry-native" juga merupakan positioning produk. Komponen OSS memang mendukung OTel, terutama lewat Alloy, tetapi tingkat dukungan bergantung pada sinyal dan backend yang dipakai.

## Kapan cocok

Grafana cocok ketika:

- Data sudah tersebar di beberapa backend dan tim butuh satu tempat untuk query, dashboard, dan alert.
- Organisasi ingin mempertahankan retensi dan model biaya backend yang sudah ada.
- Dashboard perlu diprovisioning sebagai kode dan diakses banyak tim dengan kontrol izin.
- Alert lintas data source lebih penting daripada alert yang terikat pada satu vendor.

Grafana kurang cocok ketika:

- Tim belum punya backend telemetri; Grafana tidak menyediakan penyimpanan metrik, log, atau trace sendiri.
- Kebutuhan utamanya ingestion dan pengiriman data; itu tugas collector seperti Alloy atau OpenTelemetry Collector.
- Kebutuhan utamanya pencarian log skala besar dengan indeks penuh; backend seperti Elastic Stack lebih tepat.
- Anggaran operasi sangat kecil dan satu stack vendor sudah menyediakan dashboard yang cukup.

## Sumber

- `_raw/articles/grafana-homepage-2026-12-05.md` (beranda grafana.com, diambil 5 Desember 2026).
- https://grafana.com/docs/grafana/latest/introduction/ (fungsi Grafana, fitur, edisi, dan proyek OSS).
- https://grafana.com/docs/grafana/latest/setup-grafana/configure-grafana/ (konfigurasi, database internal, SSO yang tersimpan di database).
- https://grafana.com/docs/grafana/latest/alerting/ (alert rule, notifikasi, dan query lintas data source).
- https://grafana.com/oss/ (sejarah, proyek OSS, dan deskripsi ekosistem).
- https://grafana.com/licensing/ (perpindahan lisensi ke AGPLv3 pada 20 April 2021).
- https://github.com/grafana/grafana/releases/tag/v13.3.2 (rilis 13.3.2, 24 November 2026).
