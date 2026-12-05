---
{"dg-publish":true,"dg-path":"CircleCI.md","permalink":"/circle-ci/","title":"CircleCI","hideInFiletree":true,"tags":["references","ci-cd","devops","deployment","testing","companies","products"],"noteIcon":"","dg-note-properties":{"title":"CircleCI","aliases":["CircleCI Cloud","CircleCI Server","CircleCI CLI"],"categories":["Software Systems"],"type":"reference","tags":["references","ci-cd","devops","deployment","testing","companies","products"],"sources":["_raw/articles/circleci-homepage-2026-12-05.md"],"created":"2026-12-05","updated":"2026-12-05","confidence":"medium"}}
---

CircleCI adalah platform CI/CD yang menjalankan pipeline dari berkas `.circleci/config.yml`. Produk ini tersedia sebagai layanan cloud dan sebagai CircleCI Server untuk instalasi sendiri. Beranda 2026 memposisikannya sebagai "autonomous validation" untuk era AI; bagian berikut memisahkan model teknis dari klaim pemasaran itu.

## Model konfigurasi

Konfigurasi memakai `version: 2.1`. Di dalamnya ada `jobs`, `steps`, `executors`, `workflows`, `commands`, `parameters`, dan `orbs`.

- **Job** adalah unit eksekusi. Setiap job memilih satu executor dan menjalankan daftar `steps`.
- **Workflow** mengatur urutan job dengan `requires`, `filters`, `matrix`, `context`, dan `serial-group`. Job `approval` menahan workflow sampai ada persetujuan manual.
- **Orb** adalah paket konfigurasi reusable, misalnya orb Node atau Windows, dengan versi yang dipin.
- **Context** menyimpan kredensial yang dibagikan ke organisasi tanpa menaruhnya di repository.

Bentuk minimalnya:

```yaml
version: 2.1
jobs:
  test:
    docker:
      - image: cimg/base:current
    steps:
      - checkout
      - run: echo "test"
workflows:
  test:
    jobs: [test]
```

Batas durasi job mengikuti paket: 1 jam di Free, 3 jam di Performance, dan 5 jam di Scale.

## Lingkungan eksekusi

Setiap job berjalan di lingkungan terpisah. Executor yang tersedia:

- **Docker** untuk x86 atau Arm, memakai convenience image seperti `cimg/base`.
- **Linux VM** lewat `machine` untuk pekerjaan yang butuh VM penuh atau Docker daemon.
- **macOS** dengan image Xcode, misalnya `xcode:27.1.0`.
- **Windows** lewat Windows orb atau `machine` dengan image Windows.
- **GPU** dan **Arm VM** untuk kebutuhan khusus.

Ukuran CPU dan RAM ditentukan `resource_class`. Untuk runner sendiri tersedia Container Runner di Kubernetes dan Machine Runner di Linux, Windows, atau macOS. GPU tidak tersedia di CircleCI Server, dan macOS di Server harus lewat self-hosted runner.

## Workflow dan data antarjob

Job tidak berbagi filesystem. Data dipindahkan lewat mekanisme eksplisit:

- **Workspace** membawa file dari job awal ke job berikutnya dalam workflow yang sama.
- **Artifact** disimpan untuk diunduh atau diperiksa setelah job selesai.
- **Test results** diunggah agar tampil di UI dan dipakai analisis.
- **Cache** mempercepat pekerjaan berulang, tetapi bukan kontrak penyerahan hasil.

Pola ini sama dengan prinsip di [[CI jobs are isolated, so artifacts carry state\|CI jobs are isolated, so artifacts carry state]]: hasil harus diserahkan lewat artifact atau workspace, bukan diasumsikan tetap ada.

## Smarter Testing

Smarter Testing memakai berkas `.circleci/test-suites.yml` untuk mendefinisikan suite, perintah discover, output JUnit, dan opsi seperti dynamic test splitting. Fitur utamanya: intelligent test selection, dynamic test splitting, auto-rerun failed tests, dan dynamic parallelism. Di Cloud, eksekusi memakai `circleci testsuite`; di Server, perintahnya `circleci tests`.

Idenya adalah menjalankan hanya test yang terdampak perubahan. Trade-off antara kecepatan feedback dan cakupan dibahas di [[Affected-test selection trades coverage for feedback speed\|Affected-test selection trades coverage for feedback speed]]. Angka "4x faster test runs" di beranda adalah klaim vendor tanpa metodologi yang dirinci.

## Fitur AI dan CLI

Beranda mengumumkan beberapa hal yang perlu dibedakan statusnya:

- **Smarter Testing** sudah generally available.
- **CircleCI CLI 1.0** memberi output JSON di setiap perintah dan MCP server untuk coding agent.
- **Chunk CLI** untuk inisialisasi proyek, prompt review AI, validasi, dan sidecar.
- **GitHub Actions YAML** baru open preview di Linux, belum tersedia umum.

Klaim "5x fewer tokens" dan "30x more compute efficient" adalah perbandingan vendor terhadap full pipeline run, bukan hasil uji independen. Perlakukan sebagai indikasi arah produk, bukan angka yang bisa dipakai untuk kapasitas.

## Harga dan batas

CircleCI memakai kredit. Paket yang terlihat di halaman harga:

- **Free**: 30.000 kredit per bulan, 5 active user, 30 job bersamaan, 5 self-hosted runner, job maksimal 1 jam.
- **Performance**: 80 job bersamaan, 20 self-hosted runner, job maksimal 3 jam.
- **Scale**: concurrency tidak terbatas, runner tidak terbatas, job maksimal 5 jam, dan resource GPU.

macOS dibatasi 1 job bersamaan di Free dan 15 di Performance. Proyek open source di Free bisa mendapat hingga 400.000 kredit per bulan untuk Linux, Arm, dan Docker. Network dan storage di atas kuota ditagih 420 kredit per GB. Docker layer caching menambah 200 kredit per job run.

## Posisi dan trade-off

CircleCI adalah layanan khusus CI/CD, bukan suite source control. Integrasinya mencakup GitHub, GitLab, dan Bitbucket, jadi ia bisa dipakai tanpa memindahkan repository. Dibanding [[GitHub\|GitHub]] Actions atau [[References/GitLab\|GitLab]], ia menukar kontrol penuh di dalam platform dengan konfigurasi pipeline yang lebih terpusat dan orbs yang bisa dipakai ulang.

Biayanya: satu vendor, satu set kredensial, dan satu model tagihan tambahan. Self-hosted runner mengurangi pemakaian compute cloud, tetapi control plane dan orkestrasi tetap milik CircleCI. Untuk tim kecil yang sudah memakai GitHub atau GitLab, CI bawaan sering cukup sampai kebutuhan konkurensi, macOS, GPU, atau test selection terbukti.

## Status sumber

CircleCI tidak punya nomor versi cloud tunggal seperti GitLab. Yang bisa diverifikasi per 5 Desember 2026: konfigurasi 2.1, CLI 1.0, Runner 3.1.13, Machine Runner Orchestrator 1.0.1, dan Xcode 27.1 RC 1. Angka pengguna "2mil+ devs" dan logo pelanggan adalah klaim pemasaran.

## Sumber

- `_raw/articles/circleci-homepage-2026-12-05.md` (beranda circleci.com, diambil 5 Desember 2026).
- https://circleci.com/docs/configuration-reference/ (config 2.x, jobs, workflows, executor, orbs, batas durasi).
- https://circleci.com/docs/guides/execute/executor-intro/ (Docker, Linux VM, macOS, Windows, GPU, Arm, self-hosted runner).
- https://circleci.com/pricing/ (Free/Performance/Scale, kredit, concurrency, Smarter Testing).
- https://circleci.com/about/ (berdiri 2011 di San Francisco).
