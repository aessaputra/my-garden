---
{"dg-publish":true,"dg-path":"GitHub Actions.md","permalink":"/git-hub-actions/","title":"GitHub Actions","hideInFiletree":true,"tags":["references","ci-cd","devops","deployment","testing","products"],"noteIcon":"","dg-note-properties":{"title":"GitHub Actions","aliases":["GH Actions","Actions"],"categories":["Software Systems"],"type":"reference","tags":["references","ci-cd","devops","deployment","testing","products"],"sources":["_raw/articles/octopus-github-actions-2026-12-05.md"],"created":"2026-12-05","updated":"2026-12-05","confidence":"high"}}
---

GitHub Actions adalah platform CI/CD yang menempel langsung pada repository GitHub. Workflow ditulis YAML di `.github/workflows/`, dipicu event repository, lalu dijalankan pada runner GitHub atau runner sendiri. Panduan Octopus 2026 menjelaskan model ini dengan baik, tetapi beberapa definisi dan angka harganya perlu dikoreksi.

## Model eksekusi

Urutannya: **workflow** berisi **job**, dan **job** berisi **step**.

- **Workflow** adalah satu berkas YAML. Satu repository bisa punya banyak workflow.
- **Event** adalah pemicu: `push`, `pull_request`, `schedule`, `workflow_dispatch`, `repository_dispatch`, dan event GitHub lain.
- **Job** berjalan di runner terpisah. Job paralel secara default; `needs` membuat urutan.
- **Step** menjalankan perintah shell (`run`) atau sebuah **action** (`uses`).
- **Action** adalah unit reusable: JavaScript, container Docker, atau composite. Action bukan ditulis dengan Python; Python hanya bisa dipanggil dari step `run`.

Panduan Octopus menyebut "steps, known as jobs" dan "actions can be written in JavaScript or Python". Keduanya salah. Job adalah wadah; step adalah langkah; tipe action yang didukung adalah JavaScript, Docker, dan composite.

## Pemicu

Event standar GitHub tersedia lewat `on`. Filter umum: branch, tag, path, dan tipe aktivitas.

```yaml
on:
  push:
    branches: [main]
  pull_request:
  schedule:
    - cron: "0 2 * * 1"
  workflow_dispatch:
```

Tidak ada mekanisme "custom event" bebas seperti klaim Octopus. Yang tersedia adalah `workflow_dispatch` untuk trigger manual dan `repository_dispatch` untuk trigger lewat API. Keduanya bisa membawa input, tetapi tetap bukan event baru di luar daftar GitHub.

## Runner dan isolasi

Runner hosted tersedia untuk Ubuntu, Windows, dan macOS, termasuk opsi ARM, GPU, dan larger runner. Runner sendiri (self-hosted) dipakai untuk hardware, jaringan, atau image khusus; Actions Runner Controller menjalankannya di Kubernetes.

Setiap job mendapat lingkungan bersih. Karena job tidak berbagi filesystem, hasil harus dipindahkan lewat artifact, cache, atau upload lain. Prinsip ini sama dengan [[CI jobs are isolated, so artifacts carry state\|CI jobs are isolated, so artifacts carry state]].

`ubuntu-latest` bergerak mengikuti image terbaru. Untuk build yang stabil, pin versi seperti `ubuntu-24.04`. Panduan Octopus menyarankan `ubuntu-22.04`; itu masih valid, tetapi sudah bukan image terbaru.

## Contoh workflow

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v6
      - name: Test
        run: make test
```

Contoh Octopus memakai `actions/checkout@v3`, yang sudah jauh tertinggal. Dokumentasi GitHub 2026 memakai `@v6`; rilis checkout terbaru adalah 7.0.1. Pilih tag major yang disepakati tim atau pin SHA bila kebijakan keamanan menuntutnya.

## Permission, secret, dan supply chain

`GITHUB_TOKEN` adalah token per job yang berlaku selama job dan dibatasi repository. Default permission bergantung pada setelan repository atau organisasi; jangan mengandalkannya. Tetapkan `permissions` eksplisit, biasanya `contents: read` untuk CI.

Secret disimpan di level repository, environment, atau organisasi. Secret tidak diberikan ke workflow dari fork secara default. Untuk deploy ke cloud, OIDC lebih baik daripada menyimpan kredensial jangka panjang.

Action pihak ketiga adalah dependency. Pin versi, batasi permission, dan hindari action yang tidak dirawat. Panduan Octopus menyarankan pin SHA; tag major seperti `@v6` lebih mudah dibaca dan diperbarui, tetapi bisa berubah. Trade-off ini harus menjadi kebijakan repo, bukan aturan universal.

## Matrix, cache, dan workflow reusable

- **Matrix** menjalankan kombinasi versi OS atau runtime secara paralel.
- **Cache** menyimpan dependency atau build output; kuota cache 10 GB per repository.
- **Reusable workflow** memakai `workflow_call`; **composite action** menggabungkan beberapa step.
- **Concurrency** membatalkan run lama pada grup yang sama. Hati-hati membatalkan deployment di branch utama.
- **Timeout** per job mencegah job menggantung. Default maksimum satu job adalah 6 jam.

## Harga per Desember 2026

GitHub sekarang menghitung included compute sebagai nilai dolar, bukan jumlah menit tetap. Angka panduan Octopus masih setara untuk Linux 2-core, tetapi tarif per menitnya sudah usang.

- Free: $12 compute, 500 MB artifact storage.
- Pro: $18 compute, 1 GB storage.
- Team: $18 compute, 2 GB storage.
- Enterprise Cloud: $300 compute, 50 GB storage.

Dengan tarif Linux 2-core $0,006/menit, $12 setara 2.000 menit dan $300 setara 50.000 menit. Tarif resmi: Linux 2-core $0,006, Windows 2-core $0,010, macOS 3/4-core $0,062 per menit. Octopus menulis $0,008, $0,016, dan $0,08; angka itu bukan tarif yang berlaku sekarang.

Public repository memakai runner hosted standar gratis. Self-hosted runner gratis dari sisi Actions, tetapi biaya infrastruktur tetap milik pengguna. Rencana biaya $0,002/menit untuk self-hosted yang diumumkan akhir 2025 ditunda, jadi tidak diberlakukan pada sumber ini.

## Batas dan trade-off

Kekuatan Actions adalah kedekatan dengan repository: event, issue, pull request, package, dan permission berada di satu tempat. Biayanya: workflow YAML cepat membesar, debugging lokal terbatas, dan logika deployment kompleks mudah berubah menjadi skrip yang hanya dipahami satu orang. Octopus menyebut pola ini "Shadow CD" dan memakainya untuk menjual produk CD khusus. Itu kritik yang valid untuk organisasi besar, tetapi bukan alasan otomatis membeli alat baru untuk tim kecil.

Untuk perbandingan platform, lihat [[GitHub\|GitHub]], [[References/GitLab\|GitLab]], dan [[References/CircleCI\|CircleCI]]. Octopus juga salah melabeli CircleCI sebagai MIT dengan repo `circleci-docs`; itu repo dokumentasi, bukan source produk. GitLab CE memang MIT, tetapi CI/CD berada dalam model open-core.

## Sumber

- `_raw/articles/octopus-github-actions-2026-12-05.md` (panduan Octopus, diambil 5 Desember 2026).
- https://docs.github.com/en/actions/get-started/quickstart (komponen, contoh workflow, `actions/checkout@v6`).
- https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions (included compute, tarif runner, storage, self-hosted).
- https://github.com/actions/checkout/releases (rilis checkout 7.0.1, 20 Juli 2026).
