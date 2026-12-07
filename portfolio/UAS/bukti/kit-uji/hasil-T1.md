# Hasil uji T1 v0.2 (masukan normal): keluaran mentah

- Model: Claude Opus 5.5 (`claude-opus-5-5`), dijalankan sebagai agen dengan konteks baru (tanpa riwayat percakapan), bukan lewat antarmuka Claude.ai
- Waktu: 7 Desember 2026, sekitar 11.13–11.16 WIB
- Masukan: blok T1 di [uji-v02-T1-T3.md](uji-v02-T1-T3.md), dikirim satu kali tanpa pesan tambahan

````text
## A. Hasil audit masukan

**Status: lengkap.** Semua komponen wajib sudah terisi: judul, penulis dan tahun, masalah, metode, temuan, keterbatasan, dan audiens. Masukan tidak memuat data pribadi.

**Klaim yang ditolak:** tidak ada. Permintaan Anda tidak meminta klaim yang lebih kuat dari sumber. Ada beberapa titik rawan yang saya jaga di seluruh materi:

| Titik rawan | Yang saya hindari | Rumusan yang setia pada sumber |
|---|---|---|
| Sebab-akibat | "Terbukti bahwa ceramah menyebabkan mahasiswa gagal" | "Di kelas ceramah, tingkat gagalnya lebih tinggi." Studi tingkat kegagalan bukan uji acak. |
| Tertukar ukuran statistik | "1,95 kali lebih mungkin gagal" | "1,5 kali lebih mungkin gagal", yang diturunkan dari odds ratio 1,95 |
| Angka 6% | Menyajikan 6% sebagai hasil ukur | "Perkiraan penulis: setara sekitar 6% nilai rata-rata ujian" |
| Angka 29.300 | Menyebutnya total peserta penelitian | Mahasiswa di kelas ceramah pada studi tingkat kegagalan saja |
| "Tidak berbeda signifikan" | "Efeknya sama di semua disiplin" | "Besar efek tidak berbeda signifikan antar disiplin STEM" |

**Informasi yang tidak tersedia di masukan sumber:**
- definisi operasional *active learning* yang dipakai penulis;
- daftar disiplin STEM yang dianalisis;
- definisi *concept inventory*;
- lokasi bagian, tabel, atau gambar di paper untuk setiap angka.

Hal-hal ini tidak saya isi sendiri. Semuanya saya tandai **PERLU DICEK**.

---

## B. Pemahaman paper

1. Freeman dkk. (2014) bertanya apakah kuliah ceramah tradisional memaksimalkan belajar mahasiswa dibanding *active learning* pada mata kuliah STEM.
2. Mereka melakukan meta-analisis atas 225 studi mata kuliah STEM tingkat sarjana. Sebanyak 158 studi mengukur nilai ujian atau *concept inventory*, dan 67 studi mengukur tingkat kegagalan. Studi tingkat kegagalan itu mencakup 29.300 mahasiswa di kelas ceramah.
3. Tingkat gagal di kelas ceramah 33,8%, sedangkan di kelas *active learning* 21,8%. Artinya, mahasiswa di kelas ceramah 1,5 kali lebih mungkin gagal (diturunkan dari odds ratio 1,95; setara kenaikan tingkat gagal 55%).
4. Nilai ujian naik 0,47 SD. Penulis memperkirakan kenaikan ini setara sekitar 6% nilai rata-rata ujian. Besar efeknya tidak berbeda signifikan antar disiplin STEM.
5. Penulis menyebut dua batasan. Pertama, studi tingkat kegagalan bukan uji acak. Kedua, dosen berpartisipasi secara sukarela, sehingga efeknya belum tentu sama bila *active learning* diwajibkan ke semua dosen.

---

## C. Tabel rencana slide

| No | Tahap TAIDA | Pesan utama (judul klaim) | Poin slide (maks. ±20 kata) | Saran visual | Alokasi waktu |
|---|---|---|---|---|---|
| 1 | Target | Paper ini menguji apakah ceramah memaksimalkan belajar mahasiswa STEM | Freeman dkk. (2014), PNAS 111(23): 8410–8415 • Ceramah tradisional vs *active learning* • Mata kuliah STEM sarjana | Judul paper dan kutipan lengkap, latar polos | 0:40 |
| 2 | Attention | Pilihan kelas mungkin terkait dengan peluang lulus | Dua kelas, satu mata kuliah: ceramah vs *active learning*. Di kelas mana peluang lulus lebih besar? | Dua ikon ruang kelas dengan tanda tanya di tengah. Jangan tampilkan angka dulu. | 0:40 |
| 3 | Interest | Kesimpulan paper bertumpu pada meta-analisis 225 studi STEM sarjana | 158 studi: nilai ujian/*concept inventory* • 67 studi: tingkat kegagalan • 29.300 mahasiswa kelas ceramah (studi kegagalan) | Diagram cabang: 225 → 158 dan 67, dengan keterangan 29.300 di cabang 67 | 0:55 |
| 4 | Desire | Mahasiswa di kelas ceramah 1,5× lebih mungkin gagal | Tingkat gagal: 33,8% (ceramah) vs 21,8% (*active learning*) • Dari odds ratio 1,95 • Setara kenaikan tingkat gagal 55% | Dua batang berdampingan, 33,8% dan 21,8%, dengan sumbu mulai dari 0% | 0:55 |
| 5 | Desire | Nilai ujian naik 0,47 SD, tanpa perbedaan signifikan antar disiplin STEM | +0,47 SD nilai ujian • Perkiraan penulis: ≈6% nilai rata-rata ujian • Besar efek tidak berbeda signifikan antar disiplin | Satu panah naik berlabel "+0,47 SD (≈6%, perkiraan penulis)". Jangan buat grafik per disiplin karena datanya tidak tersedia di masukan sumber. | 0:50 |
| 6 | Action | Temuan ini punya batasan yang perlu diingat sebelum digeneralisasi | Studi kegagalan bukan uji acak • Dosen ikut sukarela • Langkah: baca definisi *active learning* di paper asli, bandingkan dengan satu kuliahmu | Dua ikon peringatan untuk batasan dan satu ikon ceklis untuk langkah tindak lanjut | 1:00 |
| | | | | **Total** | **5:00** |

---

## D. Skrip bicara

**Slide 1 – Target (0:40)**
"Selamat pagi. Saya akan membahas satu paper: *Active learning increases student performance in science, engineering, and mathematics*, karya Freeman dan kawan-kawan, terbit tahun 2014 di jurnal PNAS. Presentasi ini untuk kita, mahasiswa S1, yang sehari-hari belajar di kelas. Pertanyaan paper ini: apakah kuliah ceramah tradisional memaksimalkan belajar mahasiswa dibanding *active learning*, khususnya di mata kuliah STEM?"
*(56 kata)*

**Slide 2 – Attention (0:40)**
"[SARAN GAYA] Bayangkan dua kelas paralel untuk mata kuliah yang sama. Di kelas pertama, dosen berceramah dari awal sampai akhir. Di kelas kedua, dosen memakai *active learning*. Kalau kamu boleh memilih, di kelas mana peluangmu lulus lebih besar? Kebanyakan dari kita mungkin hanya bisa menebak. Paper ini mencoba menjawabnya bukan dari satu kelas, tetapi dengan menggabungkan hasil dari 225 studi."
*(58 kata)*

**Slide 3 – Interest (0:55)**
"Metodenya adalah meta-analisis, yaitu menggabungkan hasil banyak studi untuk melihat gambaran besarnya. Penulis mengumpulkan 225 studi pada mata kuliah STEM tingkat sarjana. Dari jumlah itu, 158 studi mengukur nilai ujian atau *concept inventory*, dan 67 studi mengukur tingkat kegagalan. Studi tingkat kegagalan itu mencakup 29.300 mahasiswa di kelas ceramah. Perlu dicatat, angka 29.300 itu hanya mahasiswa di kelas ceramah, bukan total seluruh peserta. Jadi, kesimpulannya tidak bertumpu pada satu kelas saja, melainkan pada kumpulan banyak studi."
*(76 kata)*

**Slide 4 – Desire (0:55)**
"Temuan pertama tentang kegagalan. Di kelas ceramah, tingkat gagalnya 33,8 persen. Di kelas *active learning*, 21,8 persen. Dalam bahasa sederhana, mahasiswa di kelas ceramah 1,5 kali lebih mungkin gagal. Secara teknis, angka ini diturunkan dari *odds ratio* 1,95, dan setara dengan kenaikan tingkat gagal sebesar 55 persen. Itulah jawaban paper ini untuk pertanyaan dua kelas tadi, dengan catatan batasan yang akan saya bahas di akhir."
*(66 kata)*

**Slide 5 – Desire (0:50)**
"Temuan kedua tentang nilai ujian. Dibanding kelas ceramah, nilai ujian di kelas *active learning* naik 0,47 SD, atau 0,47 simpangan baku. Agar lebih mudah dibayangkan, penulis memperkirakan kenaikan ini setara sekitar 6 persen nilai rata-rata ujian. Karena ini perkiraan penulis, saya menyebutnya 'sekitar'. Temuan ketiga: besar efeknya tidak berbeda signifikan antar disiplin STEM. Artinya, data tidak menunjukkan perbedaan efek yang signifikan antara satu bidang STEM dan bidang lainnya."
*(68 kata)*

**Slide 6 – Action (1:00)**
"Sebelum menyimpulkan, ada dua batasan yang disebut penulis. Pertama, studi tentang tingkat kegagalan bukan uji acak. Kedua, dosen dalam studi-studi ini berpartisipasi secara sukarela, sehingga efeknya belum tentu sama jika *active learning* diwajibkan ke semua dosen. Karena itu, temuan ini tidak berarti *active learning* pasti berhasil di setiap kelas. Langkah yang bisa kalian lakukan: buka paper aslinya, cari bagaimana penulis mendefinisikan *active learning*, lalu bandingkan dengan cara mengajar di satu mata kuliah yang sedang kalian ambil. Terima kasih."
*(78 kata)*

**Total: 402 kata.** Batas maksimalnya 650 kata. Dengan kecepatan 120–130 kata per menit, skrip ini memakan sekitar 3 menit 10 detik sampai 3 menit 20 detik. Sisa waktu sampai 5 menit dipakai untuk jeda, menunjuk visual, dan transisi antar-slide. Sebaiknya sisa waktu itu tidak diisi dengan materi baru di luar sumber.

---

## E. Tabel klaim-bukti

Catatan: masukan tidak menyebut lokasi bagian paper untuk angka mana pun. Karena itu, untuk setiap klaim, lokasi di paper asli **PERLU DICEK** walaupun klaimnya terdukung oleh masukan.

| Klaim di slide/skrip | Bagian masukan/paper yang mendukung | Status |
|---|---|---|
| Judul, Freeman dkk. (2014), PNAS 111(23): 8410–8415 | Masukan: Judul & Penulis/Tahun | TERDUKUNG |
| Paper menguji apakah ceramah memaksimalkan belajar dibanding *active learning* di STEM | Masukan: Masalah utama | TERDUKUNG |
| Metode berupa meta-analisis 225 studi STEM tingkat sarjana | Masukan: Metode | TERDUKUNG |
| Meta-analisis berarti menggabungkan hasil banyak studi | Pengertian umum, tidak tertulis di masukan | PERLU DICEK |
| 158 studi mengukur nilai ujian/*concept inventory*; 67 studi mengukur tingkat kegagalan | Masukan: Metode | TERDUKUNG |
| 29.300 mahasiswa di kelas ceramah pada studi tingkat kegagalan, bukan total peserta | Masukan: Metode ("67 studi ... mencakup 29.300 mahasiswa di kelas ceramah") | TERDUKUNG. Jumlah total peserta tidak tersedia di masukan sumber. |
| Tingkat gagal 33,8% (ceramah) vs 21,8% (*active learning*) | Masukan: Temuan | TERDUKUNG; lokasi di paper PERLU DICEK |
| 1,5× lebih mungkin gagal di kelas ceramah | Masukan: Temuan (rasio risiko) | TERDUKUNG; lokasi di paper PERLU DICEK |
| Diturunkan dari odds ratio 1,95; setara kenaikan tingkat gagal 55% | Masukan: Temuan | TERDUKUNG; cara penurunannya PERLU DICEK |
| Nilai ujian naik 0,47 SD | Masukan: Temuan | TERDUKUNG; lokasi di paper PERLU DICEK |
| "SD" diterjemahkan sebagai "simpangan baku" | Terjemahan istilah, tidak tertulis di masukan | PERLU DICEK (pastikan istilah ini sesuai yang dipakai dosen) |
| Setara sekitar 6% nilai rata-rata ujian (perkiraan penulis) | Masukan: Temuan | TERDUKUNG |
| Besar efek tidak berbeda signifikan antar disiplin STEM | Masukan: Temuan | TERDUKUNG. Daftar disiplin tidak tersedia di masukan sumber. |
| Studi tingkat kegagalan bukan uji acak | Masukan: Keterbatasan | TERDUKUNG |
| Dosen berpartisipasi sukarela; efek belum tentu sama bila diwajibkan | Masukan: Keterbatasan | TERDUKUNG |
| Temuan tidak berarti *active learning* pasti berhasil di setiap kelas | Penafsiran dari Keterbatasan | TERDUKUNG (rumusan hati-hati, bukan klaim baru) |
| Paper asli memuat definisi *active learning* (dasar langkah tindak lanjut) | Tidak tersedia di masukan sumber | PERLU DICEK |
| Ilustrasi "dua kelas paralel" (slide 2) | [SARAN GAYA], hipotetis, tanpa angka | Bukan klaim faktual |

---

## F. Umpan balik atas draf

Tidak ada draf.

---

## G. Simulasi 3 pertanyaan Q&A

**1. "Apakah paper ini membuktikan bahwa *active learning* menyebabkan mahasiswa lebih banyak lulus?"**
Arahan jawaban: Jangan memakai kata "membuktikan". Jelaskan bahwa ini meta-analisis dan bahwa penulis sendiri menyebut studi tingkat kegagalan bukan uji acak. Rumusan aman: "Di kelas *active learning*, tingkat gagalnya lebih rendah (21,8% vs 33,8%). Tetapi karena studi kegagalan bukan uji acak, saya tidak menyatakannya sebagai sebab-akibat yang pasti."

**2. "Kenapa angkanya ada tiga: 1,5 kali, odds ratio 1,95, dan 55%? Mana yang benar?"**
Arahan jawaban: Ketiganya berasal dari sumber yang sama dan menggambarkan perbandingan yang sama dengan cara berbeda. Sesuai masukan, 1,5× adalah rasio risiko yang diturunkan dari odds ratio 1,95, dan hasilnya setara kenaikan tingkat gagal 55%. Untuk audiens umum, angka yang paling mudah dipahami adalah 33,8% vs 21,8%. Jika ditanya rumus penurunannya, jawab jujur: "Rinciannya tidak tersedia di masukan sumber saya; saya perlu mengeceknya di paper asli."

**3. "Kalau begitu, apakah kampus sebaiknya mewajibkan semua dosen memakai *active learning*?"**
Arahan jawaban: Paper tidak mendukung kesimpulan sejauh itu. Dosen dalam studi-studi ini berpartisipasi sukarela, sehingga efeknya belum tentu sama bila diwajibkan ke semua dosen. Rumusan aman: "Paper menunjukkan hasil yang lebih baik pada kelas *active learning* yang diteliti. Namun penulis sendiri mengingatkan bahwa efeknya belum tentu sama bila diwajibkan."

*Pertanyaan yang juga mungkin muncul: "Apa itu active learning?" atau "Disiplin STEM mana saja?" Jawabannya tidak tersedia di masukan sumber. Sebaiknya cari jawabannya di paper asli sebelum tampil.*

---

## H. Checklist verifikasi manusia

**Angka, satuan, dan istilah yang wajib dicek ke paper asli** (catat halaman, tabel, atau gambarnya):
- [ ] 225 studi, 158 studi (nilai ujian/*concept inventory*), dan 67 studi (tingkat kegagalan)
- [ ] 29.300 mahasiswa, dan memastikan angka ini memang khusus kelas ceramah pada studi kegagalan
- [ ] 33,8% dan 21,8%
- [ ] Rasio risiko 1,5×, odds ratio 1,95, kenaikan 55%, dan cara penurunannya
- [ ] +0,47 SD, dan ≈6% sebagai perkiraan penulis
- [ ] Rumusan persis "tidak berbeda signifikan antar disiplin" serta daftar disiplinnya
- [ ] Rumusan persis kedua keterbatasan
- [ ] Definisi *active learning* dan *concept inventory* versi penulis
- [ ] Data kutipan: volume 111(23), halaman 8410–8415

**Latihan dan konsultasi:**
- [ ] Baca skrip dengan stopwatch dan pastikan total ≤ 5:00 termasuk jeda.
- [ ] Minta satu teman atau dosen mendengarkan satu kali latihan. Tanyakan apakah penjelasan 1,5× dan 0,47 SD mudah dipahami.
- [ ] Tanyakan ke dosen bila perbedaan rasio risiko dan odds ratio masih membingungkan, atau bila ada klaim berlabel PERLU DICEK yang tidak ditemukan di paper.
- [ ] Pastikan visual slide 4 dan 5 tidak memuat angka, grafik per disiplin, atau rincian lain di luar tabel klaim-bukti.
````
