---
{"dg-publish":true,"dg-path":"Kubernetes.md","permalink":"/kubernetes/","title":"Kubernetes","hideInFiletree":true,"tags":["references","devops","deployment","docker","architecture","networking","storage"],"noteIcon":"","dg-note-properties":{"title":"Kubernetes","aliases":["K8s"],"categories":["DevOps","Software Systems"],"type":"reference","tags":["references","devops","deployment","docker","architecture","networking","storage"],"sources":["_raw/articles/kubernetes-homepage-2026-12-06.md","_raw/articles/kubernetes-overview-2026-12-06.md","_raw/articles/kubernetes-components-2026-12-06.md","_raw/articles/kubernetes-objects-2026-12-06.md","_raw/articles/kubernetes-deployment-2026-12-06.md"],"created":"2026-12-06","updated":"2026-12-06","confidence":"high"}}
---

Kubernetes (K8s) adalah platform open source yang portabel dan dapat diperluas untuk mengelola workload serta service container dengan konfigurasi deklaratif dan otomasi. Ia bukan runtime container dan bukan alat build: [[References/Docker\|Docker]] menjalankan container pada satu host, sedangkan Kubernetes menempatkan Pod ke node, mereplikasi, dan terus merekonsiliasi keadaan cluster. Pola dasarnya dijelaskan di [[Kubernetes treats desired state as a control loop, not a workflow\|Kubernetes treats desired state as a control loop, not a workflow]].

## Posisi dalam stack

Kubernetes tidak membangun image, tidak men-deploy source code, dan tidak menggantikan CI/CD. Pipeline tetap membangun artifact; controller seperti [[References/Argo CD\|Argo CD]] dapat menerapkan manifest dari Git. Kubernetes adalah lapisan yang membuat objek yang dideklarasikan tetap ada dan sesuai keinginan, bukan lapisan yang memutuskan cara membangun aplikasi.

Kubernetes juga bukan PaaS lengkap. Ia menyediakan building block untuk platform internal, tetapi logging, monitoring, alerting, middleware, database, cache, dan cluster storage tidak disediakan sebagai layanan bawaan. Komponen tersebut dapat berjalan di atas Kubernetes atau diakses dari luar.

## Arsitektur

Cluster terdiri dari control plane dan satu atau lebih worker node.

| Lapisan | Komponen | Tanggung jawab |
|---|---|---|
| Control plane | `kube-apiserver` | Menyediakan HTTP API Kubernetes, titik masuk semua operasi. |
| Control plane | `etcd` | Key-value store konsisten dan highly available untuk data API server. |
| Control plane | `kube-scheduler` | Memilih node untuk Pod yang belum terikat. |
| Control plane | `kube-controller-manager` | Menjalankan controller yang mewujudkan perilaku API. |
| Control plane | `cloud-controller-manager` | Opsional; integrasi dengan penyedia cloud. |
| Node | `kubelet` | Memastikan Pod dan container-nya berjalan. |
| Node | `kube-proxy` | Opsional; aturan jaringan untuk Service. |
| Node | Container runtime | Perangkat lunak yang menjalankan container. |

Addon memperluas fungsi cluster: DNS cluster-wide, dashboard web, monitoring resource container, dan logging tingkat cluster. Penempatan komponen fleksibel, dari lingkungan pengembangan kecil sampai produksi besar; detail operasionalnya ada di halaman Cluster Architecture.

## Model objek

Objek Kubernetes adalah entitas persisten yang merepresentasikan keadaan cluster. Setiap objek adalah "record of intent": setelah dibuat, sistem terus bekerja agar objek itu ada. Manifest biasanya YAML atau JSON dan dikirim melalui API, baik langsung maupun lewat `kubectl apply`.

Field wajibnya adalah `apiVersion`, `kind`, `metadata`, dan `spec`. Hampir semua objek memisahkan `spec` yang diinginkan operator dari `status` yang diisi dan diperbarui sistem. Ketika status berubah, control plane membandingkannya dengan spec lalu melakukan koreksi. Contohnya, Deployment dengan `replicas: 3` akan dibuatkan tiga instance; jika satu gagal, controller membuat pengganti.

Sejak v1.25 API server menyediakan validasi field sisi server. `kubectl` memakai `--validate=true` secara default; nilai lain adalah `strict`, `warn`, dan `ignore`. Ini menangkap field yang tidak dikenal atau duplikat, tetapi tidak membuktikan bahwa konfigurasi aplikasi benar.

## Workload dan Deployment

Pod adalah unit dasar yang membungkus satu atau lebih container. Deployment mengelola Pod untuk workload yang biasanya tidak menyimpan state, dan melakukannya lewat ReplicaSet. Operator mendeklarasikan desired state pada Pod template; Deployment controller mengubah keadaan aktual menuju keadaan itu dengan laju terkendali.

Deployment mendukung pembuatan ReplicaSet, update bergulir, rollback ke revisi sebelumnya, scaling, pause/resume rollout, pembacaan status rollout, dan pembersihan ReplicaSet lama. Jangan mengelola ReplicaSet yang dimiliki Deployment secara langsung.

| Pengaturan | Default | Arti |
|---|---|---|
| `.spec.strategy.type` | `RollingUpdate` | Mengganti Pod lama secara bertahap. `Recreate` mematikan semua Pod lama sebelum membuat yang baru. |
| `.spec.strategy.rollingUpdate.maxUnavailable` | `25%` | Pod yang boleh tidak tersedia saat rollout. |
| `.spec.strategy.rollingUpdate.maxSurge` | `25%` | Pod tambahan yang boleh dibuat di atas jumlah desired. |
| `.spec.revisionHistoryLimit` | `10` | Jumlah ReplicaSet lama yang disimpan sebelum di-garbage-collect. |

`progressDeadlineSeconds` dapat diatur agar controller menandai rollout yang macet; contoh dokumentasi memakai 600 detik. Rollback dijalankan dengan `kubectl rollout undo`, tetapi riwayat rollback bergantung pada ReplicaSet lama yang masih disimpan. Deployment yang gagal bisa berhenti tanpa otomatis kembali ke versi sehat.

## Yang tidak dilakukan Kubernetes

- Tidak membatasi jenis aplikasi: stateless, stateful, dan data-processing semuanya bisa berjalan selama dapat dikemas sebagai container.
- Tidak membangun aplikasi dan tidak men-deploy source code. CI/CD adalah keputusan organisasi dan pipeline, bukan fungsi inti Kubernetes.
- Tidak menyediakan middleware, framework data-processing, database, cache, atau cluster storage sebagai layanan bawaan.
- Tidak memaksakan solusi logging, monitoring, atau alerting.
- Tidak menyediakan atau mewajibkan bahasa konfigurasi seperti Jsonnet; yang disediakan adalah API deklaratif.
- Bukan "sekadar orkestrasi" dalam arti menjalankan urutan A lalu B lalu C. Kubernetes terdiri dari proses kontrol independen yang terus mendorong keadaan aktual ke desired state; urutan pencapaiannya tidak ditentukan.

## Versi dan adopsi

Rilis stabil terbaru per 6 Desember 2026 adalah **v1.37.3**, dirilis 25 November 2026. Saluran pengembangan saat itu adalah **v1.39.0-alpha.0**. Dokumentasi di `kubernetes.io` menampilkan v1.37 sebagai versi utama.

Repository `kubernetes/kubernetes` memakai lisensi **Apache-2.0**, dibuat 6 Juni 2014, dan memiliki 128.927 bintang serta 45.055 fork pada 6 Desember 2026. Angka ini snapshot, bukan ukuran adopsi produksi. Kubernetes adalah proyek CNCF graduated.

Beranda Kubernetes mengklaim Kubernetes dapat scale tanpa menambah tim operasi dan menjalankan miliaran container per minggu. Itu klaim vendor, bukan hasil pengukuran independen; biaya operasi tetap bergantung pada ukuran cluster, beban kerja, dan tim yang menjalankannya.

## Kapan cocok

Kubernetes cocok ketika ada banyak container yang perlu ditempatkan di beberapa node, replikasi dan self-healing dibutuhkan, rollout harus terkontrol, dan ada tim atau penyedia terkelola yang mampu mengoperasikan cluster. Ia juga masuk akal ketika beberapa tim membutuhkan batas namespace dan kebijakan resource bersama.

Kubernetes berlebihan untuk satu container atau aplikasi kecil yang cukup dengan Docker Compose, satu VM, atau platform PaaS. Ia juga bukan pengganti build pipeline, secret manager, database, atau observability backend. Jika tidak ada orang yang siap menangani control plane, upgrade, dan kegagalan cluster, layanan Kubernetes terkelola lebih masuk akal daripada memasang sendiri.

## Sumber

- `_raw/articles/kubernetes-homepage-2026-12-06.md` — beranda resmi; posisi produk, fitur, dan klaim skala vendor.
- `_raw/articles/kubernetes-overview-2026-12-06.md` — overview; definisi, fitur, batas, dan konteks historis.
- `_raw/articles/kubernetes-components-2026-12-06.md` — control plane, node, dan addon.
- `_raw/articles/kubernetes-objects-2026-12-06.md` — objek, `spec`/`status`, manifest, dan validasi field.
- `_raw/articles/kubernetes-deployment-2026-12-06.md` — Deployment, ReplicaSet, rollout, rollback, dan default.
- https://dl.k8s.io/release/stable.txt dan https://dl.k8s.io/release/latest.txt — versi stabil dan pengembangan, diakses 6 Desember 2026.
- https://api.github.com/repos/kubernetes/kubernetes/releases/latest dan repos/kubernetes/kubernetes — tanggal rilis, lisensi, bintang, dan fork, diakses 6 Desember 2026.
