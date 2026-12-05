---
{"dg-publish":true,"dg-path":"GitLab.md","permalink":"/git-lab/","title":"GitLab","hideInFiletree":true,"tags":["references","git","ci-cd","devops","companies","products"],"noteIcon":"","dg-note-properties":{"title":"GitLab","aliases":["GitLab.com","GitLab Self-Managed","GitLab Dedicated","GitLab Inc"],"categories":["Software Systems"],"type":"reference","tags":["references","git","ci-cd","devops","companies","products"],"sources":["_raw/articles/gitlab-homepage-2026-12-05.md"],"created":"2026-12-05","updated":"2026-12-05","confidence":"medium"}}
---

GitLab adalah platform DevOps yang menyatukan perencanaan, source control, CI/CD, keamanan, dan operasi dalam satu aplikasi. Beranda gitlab.com adalah portal produk, jadi klaim di sana perlu dipisahkan dari dokumentasi teknis dan kebijakan rilis.

## Layanan dan edisi

GitLab tersedia dalam beberapa bentuk:

- **GitLab.com** adalah layanan SaaS multitenant yang dikelola GitLab.
- **GitLab Self-Managed** dipasang sendiri lewat Linux package atau Kubernetes.
- **GitLab Dedicated** adalah SaaS single-tenant yang dikelola GitLab.
- **GitLab Dedicated for Government** adalah varian untuk kebutuhan pemerintah.

Paket komersialnya Free, Premium, dan Ultimate. Fitur tidak sama di semua paket; sebagian fitur keamanan, governance, dan AI hanya ada di tingkat atas. Dokumentasi arsitektur menyebut Community Edition sebagai open source dan Enterprise Edition sebagai open core. Repositori EE sekarang diarsipkan dan GitLab berjalan di satu codebase, bukan dua fork terpisah.

Perusahaan di belakangnya, GitLab Inc., memulai proyek ini pada 2011, berbadan hukum pada 2014, dan tercatat di NASDAQ dengan kode GTLB sejak 2021.

## Permukaan produk

Dalam satu aplikasi, GitLab mencakup:

- **Perencanaan**: issue, epic, milestone, dan papan proyek.
- **Source control**: repository Git, merge request, protected branch, dan review kode.
- **CI/CD**: pipeline `.gitlab-ci.yml`, runner, environment, artifact, dan GitLab Pages.
- **Keamanan**: pemindaian dependency, container, secret, dan kode statis, ditambah policy serta approval di dalam pipeline.
- **Registry dan paket**: container registry dan package registry.
- **AI**: GitLab Duo untuk chat, review, dan alur agen.

Merge request adalah padanan pull request di [[GitHub\|GitHub]]. Detail pipeline, artifact, runner, dan Pages dibahas di [[References/GitLab CI CD Tutorial\|GitLab CI CD Tutorial]].

## Arsitektur

Klaim "satu data plane" di beranda adalah framing produk, bukan satu basis data fisik. Instalasi tipikal memakai beberapa komponen:

- NGINX atau Apache meneruskan request ke GitLab Workhorse dan Puma.
- Puma menjalankan aplikasi Rails untuk web dan API.
- PostgreSQL menyimpan user, permission, issue, dan metadata.
- Gitaly menangani operasi Git dan menyimpan repository bare; Praefect menambahkan replikasi.
- Redis menyimpan cache dan data job sementara; Sidekiq memproses job latar.
- Object storage menyimpan upload, artifact, image registry, dan hasil Pages.
- GitLab Runner adalah agen terpisah yang mengeksekusi job CI/CD.

Jadi integrasinya nyata di lapisan aplikasi dan identitas, tetapi backup, scaling, dan kegagalan tetap melibatkan beberapa sistem. GitLab.com adalah instance terbesar dan memakai kombinasi Helm chart serta Linux package.

## Framing agentic software engineering

Beranda memposisikan GitLab Duo dan agen sebagai pekerja yang mengubah issue menjadi merge request, memperbaiki kerentanan, dan mereview kode di dalam guardrail yang ditetapkan. Ini klaim vendor, bukan hasil benchmark independen.

Klaim arsitektural yang lebih berguna: satu control plane membuat policy, approval, dan audit trail berlaku sama untuk perubahan manusia dan agen. Manfaat dan risikonya dibahas di [[One control plane reduces handoffs but concentrates risk\|One control plane reduces handoffs but concentrates risk]].

## Versi

Beranda menampilkan "GitLab 19.5" sebagai rilis terbaru. Feed rilis resmi menunjukkan GitLab 19.6 dirilis 19 November 2026 dan patch 19.6.2 dirilis 25 November 2026. Pada 5 Desember 2026, 19.5 sudah tertinggal. Patch terjadwal keluar dua kali sebulan; GitLab.com sudah dipatch otomatis, sedangkan instalasi self-managed harus upgrade sendiri.

## Trade-off

Satu platform mengurangi integrasi antaralat dan memberi satu audit trail. Biayanya: pilihan per tahap menjadi kurang fleksibel, sebagian fitur terkunci di paket mahal, migrasi dari alat lain tidak gratis, dan self-managed menambah beban operasi. Control plane tunggal juga memperbesar dampak jika akses atau komponen intinya terganggu. Pisahkan suatu tahap hanya jika ada perbedaan siklus rilis atau kebutuhan skala yang terbukti, bukan karena ingin tampak modular.

## Sumber

- `_raw/articles/gitlab-homepage-2026-12-05.md` (beranda gitlab.com, diambil 5 Desember 2026).
- https://about.gitlab.com/company/ (sejarah perusahaan, 2011-2021).
- https://docs.gitlab.com/development/architecture/ (komponen, CE/EE, satu codebase, GitLab.com).
- https://docs.gitlab.com/subscriptions/ (paket dan penawaran GitLab).
- https://docs.gitlab.com/releases/releases.xml (GitLab 19.6, 19 November 2026).
- https://docs.gitlab.com/releases/patch-releases.xml (patch 19.6.2, 25 November 2026).
