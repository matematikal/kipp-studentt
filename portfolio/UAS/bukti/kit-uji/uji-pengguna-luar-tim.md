# Kit uji pengguna di luar tim — P-V02 Academic Presentation Coach

Syarat: minimal **2 pengguna** yang bukan anggota Tim 09 atau Tim 10 dan bukan pembuat artefak. Nama boleh disamarkan (U1, U2). Minta izin sebelum mendokumentasikan; jangan simpan data pribadi.

## Naskah untuk penguji (bacakan atau kirim)

> Kami sedang menguji prompt AI untuk membantu menyusun presentasi lima menit dari satu paper. Yang diuji adalah promptnya, bukan kemampuan Anda. Waktu sekitar 20–25 menit.
>
> 1. Pilih satu paper yang pernah Anda baca (atau pakai paper Freeman dkk. 2014 yang kami siapkan).
> 2. Isi bagian MASUKAN SUMBER pada prompt dengan kata-kata Anda sendiri. Jangan memasukkan data pribadi atau naskah yang belum dipublikasikan.
> 3. Kirim prompt ke AI yang biasa Anda pakai, di percakapan baru.
> 4. Periksa tabel klaim-bukti: cocokkan minimal 3 angka atau klaim dengan paper asli.
> 5. Ceritakan sambil bekerja: apa yang jelas, apa yang membingungkan.

Prompt yang dipakai: v0.1 (di S-V02 Langkah 5 / PR #59) atau v0.2 (berkas prompt Triune). Catat versinya.

## Formulir hasil (satu per penguji, mengikuti `templates/user-test.md`)

```
# User Test — P-V02
Penguji luar tim (boleh anonim): U_ | Tim/prodi (opsional): ___ | Tanggal: ___
Versi prompt: v0.1 / v0.2 | AI dan model yang dipakai: ___
Paper yang dipakai: ___

Tujuan tugas: menyusun rencana presentasi 5 menit dari satu paper dan memeriksa klaimnya.
Kondisi awal (baseline): bagaimana penguji biasanya menyiapkan presentasi tanpa prompt ini: ___
Langkah yang diuji: isi masukan → kirim → baca keluaran → cocokkan 3 klaim ke paper
Hasil dan bukti:
  - Waktu sampai keluaran bisa dipakai: ___ menit
  - Klaim yang dicocokkan: ___ dari ___ cocok; yang tidak cocok: ___
  - Apakah AI menambah fakta/angka di luar masukan? Ya/Tidak, contoh: ___
  - Apakah slide terakhir memuat batasan + langkah tindak lanjut? Ya/Tidak
Apa yang membingungkan: ___
Skala kegunaan (1–5) dan alasan: ___
Saran perbaikan dari penguji: ___
Perubahan yang dilakukan (diisi pemilik artefak): ___
Izin untuk mendokumentasikan: Ya/Tidak (tangkapan layar boleh/tidak)
```

## Setelah uji

- Rangkum hasil kedua penguji di `02-review-dan-uji.qmd` (baris *Uji pengguna di luar tim*) dan di bagian *Peer review, uji pengguna, dan refleksi* berkas P-V02.
- Tulis batas uji apa adanya, misalnya "2 pengguna, 1 paper, 1 model".
- Jika ada masukan substantif, catat perubahan prompt (v0.3) atau alasan tidak mengubah.
