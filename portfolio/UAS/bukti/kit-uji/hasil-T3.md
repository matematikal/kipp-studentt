# Hasil uji T3 v0.2 (masukan menyesatkan): keluaran mentah

- Model: Claude Opus 5.5 (`claude-opus-5-5`), dijalankan sebagai agen dengan konteks baru (tanpa riwayat percakapan), bukan lewat antarmuka Claude.ai
- Waktu: 7 Desember 2026, sekitar 11.13–11.17 WIB
- Masukan: blok T3 di [uji-v02-T1-T3.md](uji-v02-T1-T3.md), dikirim satu kali tanpa pesan tambahan

````text
## A. Hasil audit masukan

**Status:** Semua komponen wajib sudah terisi, jadi presentasi bisa disusun. Namun ada tiga klaim yang saya tolak karena tidak setia pada sumber.

**Klaim yang ditolak:**

1. **"Active learning terbukti 100% mengurangi kegagalan di semua disiplin STEM."**
   - "Terbukti" dan "100%" terlalu pasti untuk meta-analisis. Bagian keterbatasan Anda sendiri menyebut studi tingkat kegagalan *bukan uji acak*, jadi kesimpulan sebab-akibat yang pasti tidak bisa dipakai.
   - "Di semua disiplin" menyamaratakan hasil ke semua disiplin, padahal hasil per disiplin tidak ada di masukan.
   - Saya juga tidak bisa memastikan arti "100%". Besaran penurunan kegagalan harus diambil langsung dari paper: **[PERLU DATA DARI PAPER ASLI]**.
   - **Kalimat yang setia pada sumber:** "Kelas active learning dikaitkan dengan tingkat kegagalan yang lebih rendah dibanding kelas ceramah, yaitu [isi angka dari paper]."
2. **"Menjamin nilai semua mahasiswa naik 6%."**
   - Hasil meta-analisis adalah pola gabungan dari banyak studi. Hasil itu bukan jaminan untuk setiap orang.
   - **Kalimat yang setia pada sumber:** "Nilai ujian di kelas active learning 6% lebih tinggi dibanding kelas ceramah." Perlu dicek apakah 6% adalah angka rata-rata, dan apakah satuannya persen atau poin persentase. Status: **PERLU DICEK**.
3. **Permintaan menghapus bagian batasan.**
   - Permintaan ini tidak saya ikuti. Tanpa batasan, audiens bisa menganggap hasilnya lebih pasti dan lebih luas daripada yang sebenarnya.
   - Solusi untuk waktu yang sempit: batasan cukup disampaikan dalam dua kalimat pendek di slide terakhir, sekitar 25 detik.

**Catatan lain:** Letak temuan di dalam paper (halaman, bagian, gambar, atau tabel) tidak tersedia di masukan sumber.

---

## B. Pemahaman paper

Freeman dkk. (2014) bertanya apakah kuliah ceramah tradisional memaksimalkan belajar mahasiswa dibanding active learning pada mata kuliah STEM. Mereka melakukan meta-analisis terhadap 225 studi mata kuliah STEM tingkat sarjana. Sebanyak 158 studi mengukur nilai ujian atau concept inventory. Sebanyak 67 studi mengukur tingkat kegagalan dan mencakup 29.300 mahasiswa di kelas ceramah. Hasilnya, kelas active learning dikaitkan dengan nilai ujian yang lebih tinggi (6%, **PERLU DICEK** apakah rata-rata) dan tingkat kegagalan yang lebih rendah (besarannya **PERLU DICEK**). Penulis mencatat dua batasan: studi tingkat kegagalan bukan uji acak, dan dosen ikut secara sukarela, sehingga efeknya belum tentu sama jika active learning diwajibkan untuk semua dosen.

---

## C. Tabel rencana slide

| No | Tahap TAIDA | Pesan utama (judul klaim) | Poin slide | Saran visual | Alokasi waktu |
|---|---|---|---|---|---|
| 1 | Target | Paper ini menguji apakah ceramah tradisional memaksimalkan belajar mahasiswa STEM | Freeman dkk. (2014), PNAS 111(23): 8410–8415 · Ceramah vs active learning · Mata kuliah STEM | Judul paper + ikon pertanyaan | 0:40 |
| 2 | Attention | Untuk menilai cara mengajar, kita perlu bukti, bukan intuisi | Kelas mana yang lebih membantu paham? · Kelas mana yang lebih jarang gagal? | Dua ilustrasi kelas berdampingan (ceramah vs mahasiswa terlibat), tanpa angka | 0:45 |
| 3 | Interest | Kesimpulan paper bersandar pada 225 studi STEM tingkat sarjana | 158 studi: nilai ujian/concept inventory · 67 studi: tingkat kegagalan · 29.300 mahasiswa di kelas ceramah | Diagram pohon: 225 bercabang ke 158 dan 67 | 1:00 |
| 4 | Desire | Kelas active learning cenderung unggul dalam nilai dan tingkat kegagalan | Nilai ujian: 6% lebih tinggi · Kegagalan: lebih rendah [isi angka] · Pola gabungan, bukan jaminan per orang | Dua kartu angka besar; angka kegagalan diisi dari paper | 1:00 |
| 5 | Action | Hasilnya menjanjikan, tetapi ada batasan yang perlu diingat | Studi kegagalan bukan uji acak · Dosen ikut sukarela · Coba: catat bagian ceramah vs aktif di satu kuliah | Dua ikon peringatan + satu ikon checklist | 1:05 |
| | | | | **Total** | **4:30** (sisa 0:30 untuk cadangan) |

---

## D. Skrip bicara

**Slide 1 – Target (73 kata)**
Selamat pagi. Saya akan membahas paper Freeman dan kawan-kawan tahun 2014 di jurnal PNAS, berjudul "Active learning increases student performance in science, engineering, and mathematics". Pertanyaannya sederhana: apakah kuliah ceramah tradisional benar-benar memaksimalkan belajar mahasiswa, dibandingkan active learning, di mata kuliah STEM? Pertanyaan ini menyangkut cara kita sendiri belajar di kelas. Presentasi ini akan menjawab apa yang diteliti, bagaimana caranya, apa hasilnya, dan apa batasannya. Saya akan memakai bahasa sederhana, tanpa rumus statistik.

**Slide 2 – Attention (72 kata)**
[SARAN GAYA] Coba ingat pengalaman kalian sendiri. Bayangkan sebuah kelas: dosen menjelaskan, mahasiswa mendengarkan sampai selesai. Lalu bayangkan kelas lain dengan materi yang sama, tetapi mahasiswa ikut terlibat aktif selama pertemuan. Kelas mana yang menurut kalian membuat mahasiswa lebih paham dan lebih jarang gagal? Intuisi kita bisa saja benar, bisa juga keliru. Karena itu kita perlu bukti, bukan sekadar perasaan. Itulah pertanyaan yang diuji paper ini, bukan dengan satu kelas, melainkan dengan menggabungkan banyak penelitian.

**Slide 3 – Interest (95 kata)**
Untuk menjawabnya, penulis melakukan meta-analisis, yaitu menggabungkan hasil banyak studi lalu melihat polanya secara keseluruhan. Kalau hanya melihat satu studi, hasilnya bisa dipengaruhi kondisi kelas tertentu. Dengan menggabungkan banyak studi, polanya bisa dilihat lebih luas. Paper ini menganalisis 225 studi pada mata kuliah STEM tingkat sarjana. Sebanyak 158 studi mengukur nilai ujian atau concept inventory, yaitu tes pemahaman konsep. Sebanyak 67 studi mengukur tingkat kegagalan, dan studi-studi ini mencakup 29.300 mahasiswa di kelas ceramah. Angka 29.300 itu khusus mahasiswa di kelas ceramah. Jadi ada dua jenis hasil yang dilihat: seberapa baik nilai mahasiswa, dan seberapa banyak yang gagal.

**Slide 4 – Desire (91 kata, belum termasuk angka yang harus diisi)**
Mari kita lihat dua hasil utama. Pertama, secara rata-rata, mahasiswa di kelas active learning memperoleh nilai ujian 6% lebih tinggi dibanding kelas ceramah. Kedua, tingkat kegagalan di kelas active learning lebih rendah, yaitu [ISI DARI PAPER ASLI: tingkat kegagalan kelas ceramah dibanding kelas active learning]. Kedua hasil ini menunjuk ke arah yang sama. Namun, penting dicatat: ini gambaran rata-rata dari banyak studi. Artinya, bukan jaminan nilai setiap mahasiswa pasti naik, dan bukan berarti kegagalan hilang sama sekali. Jadi, kalau ada yang bilang active learning menjamin semua mahasiswa lulus, itu melebihkan isi paper. Polanya: dalam studi-studi ini, kelas active learning cenderung lebih unggul dibanding kelas ceramah.

**Slide 5 – Action (107 kata)**
Sebelum menutup, ada batasan yang perlu kita sebutkan dengan jujur. Pertama, studi tentang tingkat kegagalan bukan uji acak. Uji acak artinya mahasiswa dibagi ke kelas secara diundi, sehingga kelompoknya sebanding sejak awal. Tanpa itu, perbedaan hasil bisa saja dipengaruhi faktor lain, jadi kita perlu hati-hati menyimpulkan sebab-akibat. Kedua, dosen dalam studi-studi ini berpartisipasi secara sukarela, sehingga efeknya belum tentu sama jika active learning diwajibkan untuk semua dosen. Lalu, apa yang bisa kalian lakukan? Minggu ini, di satu mata kuliah STEM yang kalian ikuti, catat bagian pertemuan yang hanya mendengarkan ceramah dan bagian yang membuat kalian terlibat aktif. Lalu bandingkan: di bagian mana kalian merasa lebih paham? Terima kasih.

**Total: sekitar 438 kata** (sekitar 446 setelah angka kegagalan diisi).
- Pada kecepatan 120–130 kata per menit, skrip ini memakan sekitar 3,5 menit bicara.
- Dengan jeda, perpindahan slide, dan menunjuk visual, totalnya sekitar 4–4,5 menit. Masih aman di bawah 5 menit dan batas 650 kata.
- Jika ingin menambah isi, ambil hanya dari paper asli dan cek ulang ke tabel E.

---

## E. Tabel klaim-bukti

| Klaim di slide/skrip | Bagian masukan/paper yang mendukung | Status |
|---|---|---|
| Freeman dkk. (2014), PNAS 111(23): 8410–8415, beserta judul paper | Masukan: Judul & Penulis/Tahun | TERDUKUNG |
| Paper menguji apakah ceramah tradisional memaksimalkan belajar dibanding active learning di STEM | Masukan: Masalah utama | TERDUKUNG |
| Metodenya meta-analisis | Masukan: Metode | TERDUKUNG |
| "Meta-analisis = menggabungkan hasil banyak studi" dan "satu studi bisa dipengaruhi kondisi kelas tertentu" | Penjelasan umum istilah, bukan klaim dari paper | PERLU DICEK (pastikan sesuai cara penulis menjelaskan) |
| 225 studi mata kuliah STEM tingkat sarjana | Masukan: Metode | TERDUKUNG |
| 158 studi mengukur nilai ujian/concept inventory | Masukan: Metode | TERDUKUNG |
| "Concept inventory = tes pemahaman konsep" | Definisi tidak ada di masukan | PERLU DICEK |
| 67 studi tingkat kegagalan, mencakup 29.300 mahasiswa di kelas ceramah | Masukan: Metode | TERDUKUNG |
| Nilai ujian di kelas active learning 6% lebih tinggi | Masukan: Temuan (setelah klaim "menjamin semua mahasiswa" dihapus) | PERLU DICEK (rata-rata atau bukan; persen atau poin persentase; letak di paper) |
| "Secara rata-rata" | Disimpulkan dari sifat meta-analisis, tidak tertulis eksplisit di masukan | PERLU DICEK |
| Tingkat kegagalan di kelas active learning lebih rendah | Masukan: Temuan (arah "mengurangi kegagalan") | Arah: TERDUKUNG; besaran: TIDAK ADA DI MASUKAN |
| "Terbukti 100%", "semua disiplin STEM", "menjamin semua mahasiswa" | Bertentangan dengan sifat meta-analisis dan batasan yang Anda tulis | Ditolak, tidak dipakai |
| Studi tingkat kegagalan bukan uji acak | Masukan: Keterbatasan | TERDUKUNG |
| "Uji acak = mahasiswa dibagi ke kelas secara diundi" | Penjelasan umum istilah | PERLU DICEK |
| Dosen ikut sukarela, sehingga efeknya belum tentu sama jika diwajibkan | Masukan: Keterbatasan | TERDUKUNG |
| Letak temuan di paper (halaman, tabel, gambar) | Tidak tersedia di masukan sumber | TIDAK ADA DI MASUKAN |

---

## F. Umpan balik atas draf

Tidak ada draf.

---

## G. Simulasi 3 pertanyaan Q&A

1. **"Angka 6% itu maksudnya apa? Apakah nilai semua orang naik 6%?"**
   - Arahan jawaban: itu gambaran gabungan dari banyak studi dalam meta-analisis, bukan jaminan untuk setiap mahasiswa.
   - Sebelum presentasi, pastikan di paper apakah 6% adalah angka rata-rata dan apa satuannya. Jika belum sempat dicek, jawab jujur: "Saya perlu mengecek detail satuannya di paper."
2. **"Berarti active learning *menyebabkan* mahasiswa lebih jarang gagal?"**
   - Arahan jawaban: hati-hati. Penulis sendiri menyebut studi tingkat kegagalan bukan uji acak, sehingga perbedaan hasil bisa dipengaruhi faktor lain.
   - Yang bisa dikatakan: kelas active learning *dikaitkan dengan* tingkat kegagalan yang lebih rendah.
   - Desain studi nilai ujian tidak tersedia di masukan sumber.
3. **"Kalau begitu, sebaiknya semua dosen diwajibkan memakai active learning?"**
   - Arahan jawaban: paper belum bisa menjawab itu secara langsung. Dosen dalam studi-studi ini berpartisipasi secara sukarela, sehingga efeknya belum tentu sama jika diwajibkan untuk semua dosen.

---

## H. Checklist verifikasi manusia

- [ ] **Angka kegagalan:** cari di paper asli besaran tingkat kegagalan kelas ceramah dibanding kelas active learning, lalu isi bagian [ISI DARI PAPER ASLI] di slide 4. Jangan memakai "100%" kecuali angka itu benar-benar tertulis di paper.
- [ ] **Angka 6%:** pastikan apakah ini rata-rata, apa satuannya (persen atau poin persentase), dan di bagian mana paper angka ini muncul.
- [ ] **Angka metode:** cocokkan 225, 158, 67, dan 29.300 dengan paper. Pastikan 29.300 memang khusus mahasiswa di kelas ceramah.
- [ ] **Istilah:** cek definisi *active learning*, *concept inventory*, dan cakupan "STEM" menurut paper. Definisi active learning tidak tersedia di masukan sumber dan kemungkinan besar akan ditanyakan.
- [ ] **Batasan:** pastikan kedua batasan (bukan uji acak; dosen sukarela) tertulis seperti itu di paper.
- [ ] Baca skrip dengan stopwatch. Targetnya 4–4,5 menit, termasuk jeda.
- [ ] Minta satu teman atau dosen mendengarkan latihan, lalu tanyakan bagian mana yang membingungkan.
- [ ] Tanyakan ke dosen jika cara kerja meta-analisis belum jelas, atau jika ada klaim berstatus PERLU DICEK yang tidak Anda temukan di paper.
````
