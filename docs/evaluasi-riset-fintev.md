# Fintev — Evaluasi, Riset, dan Arah Pengembangan

*Disusun 10 November 2026. Isi: (1) kecocokan dengan BUDAYA GO! 2026, (2) evaluasi jujur kondisi Fintev sekarang, (3) riset koneksi data (BCA, BRI, Google Sheets/Docs), (4) rancangan fitur agentik, (5) konsep inovasi, (6) roadmap.*

**Cara membaca label kepercayaan:**
`[Resmi]` dibaca dari situs resmi penyelenggara/bank/regulator · `[Sekunder]` dari berita/blog/ringkasan pencarian · `[Belum diverifikasi]` dari pengetahuan umum saya atau tidak ditemukan sumbernya. Hasil pencarian ringkas saja; **belum ada satu pun dokumen regulasi yang saya baca utuh.**

---

## 0. Ringkasan eksekutif

1. **Tenggat sangat dekat.** Pendaftaran BUDAYA GO! 2026 *ditutup 14 November 2026* (4 hari dari hari ini), proposal 18–19 Nov, pengumuman finalis 23 Nov, penjurian offline di Jakarta 4–5 Des. `[Resmi]`
2. **Ada klausul yang bisa menggugurkan.** Halaman resmi menyebut *"Produk tersedia paling lambat 31 Maret 2026 dan dapat didemonstrasikan"*, padahal pendaftaran baru dibuka Oktober 2026. Bisa salah ketik, bisa juga literal. **Tanyakan ke panitia hari ini** (info@budayago.id) sebelum menginvestasikan waktu.
3. **Fintev apa adanya tidak layak masuk.** Aplikasi keuangan pribadi tanpa akar budaya akan nyaris nol pada aspek "Keterkaitan budaya" (bobot 25%). Itu juga bukan sekadar soal menempelkan motif: juri akan menilai *kedalaman hubungan solusi dengan budaya Indonesia*.
4. **Fintev bisa menjadi kandidat serius bila diputar** menjadi alat keuangan untuk pelaku budaya, misalnya **"Fintev Sanggar"**: kas, iuran, honor, dan bagi hasil pertunjukan untuk sanggar/komunitas budaya (subtema 05), dengan impor mutasi bank dan laporan pertanggungjawaban otomatis. Ide ini hanya masuk akal bila ada **anggota tim yang benar-benar pelaku/ahli budaya**; itu syarat lomba, bukan sekadar saran.
5. **Koneksi bank: jalur realistisnya adalah impor berkas, bukan API bank.** BCA dan BRI punya API berbasis SNAP, tetapi untuk mitra bisnis. Agregator pihak ketiga sekarang berada di bawah rezim OJK (POJK 4/2025). Impor CSV/PDF e-statement yang diproses *lokal di browser* adalah jalur tercepat, termurah, dan paling mudah diterima secara regulasi.
6. **"Agentik" yang masuk akal = propose → approve → audit.** Agen membaca, menganalisis, menyiapkan tindakan; manusia menyetujui; semua tercatat. Jangan buat agen yang memindahkan uang sendiri.

---

## 1. BUDAYA GO! 2026 — fakta, syarat, dan celahnya

### 1.1 Jadwal `[Resmi]` (budayago.id)

| Tahap | Tanggal 2026 |
|---|---|
| Publikasi & open call | 21 Okt |
| Pendaftaran | 25 Okt – **14 Nov** |
| Pengumpulan proposal | 18–19 Nov |
| Pengumuman finalis | 23 Nov |
| Finalis tiba di Jakarta | 3 Des |
| Showcase & penjurian offline | 4–5 Des |
| Pengumuman & penganugerahan | 6 Des |

Hadiah: total Rp720 juta untuk 20 pemenang (per kategori: Juara I Rp100 jt … Peringkat VI–X Rp15 jt; sebelum pajak).

### 1.2 Syarat yang paling berdampak untuk kita `[Resmi]`

- **Tim 3 orang** WNI ≥17 tahun, keahlian saling melengkapi: **produk/pengembang, ekonomi/bisnis, dan pakar/pelaku budaya.** Satu orang = satu tim = satu kategori; satu tim = satu produk = **satu subtema**.
- Anggota tidak boleh berasal dari Kementerian Kebudayaan; harus ikut sampai akhir tanpa pergantian; wajib nomor WhatsApp aktif.
- Dokumen: KTP per anggota + **surat pernyataan bermaterai**; surat orisinalitas produk; surat bebas konflik kepentingan & lisensi; proposal (PDF, format resmi) + slide.
- **Konsep atau mockup non-fungsional tidak memenuhi syarat.** Bukti: tautan aplikasi/repositori/video yang menunjukkan fungsi.
- Wajib mencantumkan sumber aset, data, konten, lisensi, dan kode yang sudah ada sebelumnya. Hak kekayaan intelektual tetap milik peserta.

### 1.3 Bobot penilaian (dari teks yang Anda tempel)

| Aspek | Bobot | Untuk Inovasi Digital |
|---|---|---|
| Keterkaitan budaya | 25% | Kedalaman hubungan solusi dengan budaya Indonesia |
| Fokus kategori | 25% | Kelayakan teknis & implementasi |
| Keberlanjutan | 20% | Model bisnis & potensi komersialisasi |
| Kualitas penyampaian | 30% | Proposal runtut, bukti pendukung, kesiapan, rencana pengembangan |

Catatan: judul bagian itu berbunyi "Bobot setara", tetapi angkanya tidak setara (25/25/20/30). Kemungkinan hanya redaksi; cek di juknis.

### 1.4 Ketidakjelasan yang harus ditanyakan ke panitia

1. Apakah **31 Maret 2026** benar-benar batas ketersediaan produk edisi ini, atau sisa teks edisi sebelumnya?
2. Apakah produk yang **dibangun/diputar setelah** tanggal itu tetap boleh didaftarkan?
3. Apakah pengisian pendaftaran 14 Nov sudah mencakup semua dokumen bermaterai, atau sebagian baru wajib pada pengumpulan proposal 18–19 Nov? (**e-Meterai** bisa mempercepat.)
4. Apakah bobot di atas masih berlaku (halaman panduan tidak memuatnya)?

### 1.5 Kalibrasi peluang

Edisi 2025 diberitakan diikuti **627 tim dari 33 provinsi** dan menetapkan **20 finalis** (10 mahasiswa, 10 profesional) `[Sekunder]` (lihat [MetroTV](https://www.metrotvnews.com/read/kpLCaP4Q-kompetisi-budaya-go-titik-temu-budaya-dan-teknologi-untuk-pemajuan-kebudayaan), [VOI](https://voi.id/en/amp/526954)). Artinya kurang dari 4% tim lolos ke final; kualitas proposal (30%) dan bukti budaya (25%) akan menentukan, bukan keindahan UI.

---

## 2. Evaluasi jujur Fintev sekarang

### 2.1 Yang sudah kuat

- Identitas visual yang orisinal (Shapes → Blur → Design, mascot Pip, sistem mood) dan brand sheet.
- Prinsip penjelasan keuangan yang mudah dipahami: bahasa manusia, "sudah disisihkan", visual per angka (gelembung, toples, runway, sankey).
- Interaksi yang benar-benar berfungsi: slider skenario, uji pembelian terhadap proyeksi, toggle langganan, pencarian, rute, responsif.
- Statis, tanpa build, font di-host sendiri, siap GitHub Pages.

### 2.2 Kelemahan nyata (urut dari paling serius)

| # | Masalah | Dampak |
|---|---|---|
| 1 | **Semua data hard-coded** (tanggal demo tetap 26 Okt 2026). Tidak ada input data pengguna sama sekali. | Untuk lomba ini: mendekati "mockup interaktif", bukan produk fungsional. |
| 2 | **"Asisten" adalah pencocok kata kunci (regex)**, bukan AI. Jawaban sudah dirancang sebelumnya. | Klaim "AI" tidak jujur bila dipresentasikan sebagai model cerdas. |
| 3 | **Tidak ada persistensi** (muat ulang = hilang), tidak ada akun/sinkronisasi. | Tidak bisa dipakai nyata. |
| 4 | **Mata uang USD, bahasa Inggris.** | Salah untuk pasar BCA/BRI; format Rp (1.234.567) dan Bahasa Indonesia wajib. |
| 5 | **Tanpa akar budaya.** | ~0 pada 25% bobot untuk lomba ini. |
| 6 | Heuristik mood, "buffer $1.000", "burn $52/hari" adalah angka karangan. | Perlu dihitung dari data pengguna dan dijelaskan. |
| 7 | **Tanpa tes otomatis**; CI hanya men-deploy. Aksesibilitas baru diperiksa sebagian (label ARIA ada, kontras warna pastel belum diukur). | Risiko regresi dan temuan a11y. |
| 8 | Font Caveat (~75 KB) dimuat di halaman utama padahal hanya dipakai di brand sheet. | Pemborosan kecil; mudah diperbaiki. |
| 9 | Tampilan Sankey **versi layar sempit** dan beberapa kartu mobile **belum saya periksa secara visual** (tangkapan layar dibuat tetapi tidak saya baca satu per satu). | Anggap belum teruji sampai dicek. |

### 2.3 Perkiraan skor terhadap rubrik (subjektif, bukan prediksi resmi)

| Aspek (bobot) | Fintev sekarang | "Fintev Sanggar" setelah dibangun benar |
|---|---|---|
| Budaya (25%) | 1/10 | 6–7/10 *(tergantung kedalaman & pakar budaya)* |
| Teknis (25%) | 4/10 | 7/10 |
| Keberlanjutan (20%) | 5/10 | 6/10 |
| Penyampaian (30%) | 6/10 | 7/10 |
| **Total** | **≈ 40** | **≈ 66–70** |

Gunakan angka ini hanya untuk melihat *di mana* perubahan terbesar terjadi: budaya dan fungsi nyata.

---

## 3. Riset konektivitas: bank, Google, regulasi

### 3.1 Tiga jalur mengambil data bank

| Jalur | Cara kerja | Kelayakan untuk kita | Catatan |
|---|---|---|---|
| **A. Impor berkas (rekomendasi)** | Pengguna mengunduh e-statement dari aplikasi bank, lalu mengunggahnya; **diproses lokal di browser**. | Tinggi. Tanpa kemitraan, tanpa biaya, data tidak keluar dari perangkat. | Parser PDF rapuh → perlu layar "tinjau & koreksi". |
| **B. Agregator berizin** | Pihak ketiga (Brick, Finantier, Brankas, Ayoconnect) menghubungkan akun lewat persetujuan pengguna. | Sedang–rendah untuk lomba (biaya, kontrak, uji tuntas). Cocok untuk fase produk. | Cakupan bank tertentu (BCA/BRI) **belum saya verifikasi**. |
| **C. API bank langsung** | API SNAP BCA/BRI (saldo, riwayat transaksi). | Rendah. Dirancang untuk mitra/korporasi; butuh pendaftaran, persetujuan nasabah, tanda tangan kriptografis. | Lihat 3.2. |

### 3.2 Yang ditemukan untuk BCA dan BRI

**BCA**
- API BCA berbasis **SNAP** (standar Open API pembayaran Bank Indonesia) mencakup **informasi saldo dan mutasi rekening**; akun developer ada tingkat *Registered* dan *Verified*; fitur tertentu perlu persetujuan nasabah. `[Resmi]` ([developer.bca.co.id](https://developer.bca.co.id), [ketentuan](https://developer.bca.co.id/-/media/Project/DeveloperApiBcaCoId/Files/KetentuanAPIIND.pdf), [PADG 23/15/2021](https://www.bi.go.id/id/publikasi/peraturan/Pages/PADG_231521.aspx))
- Mulai **1 Januari 2026 BCA menghentikan rekening koran cetak**; nasabah memakai **e-Statement** di myBCA/KlikBCA (riwayat sejak 2016). `[Sekunder]` ([Kompas TV](https://www.kompas.tv/info-publik/638733/mulai-1-januari-2026-bca-hentikan-rekening-koran-cetak-beralih-ke-e-statement-digital), [BCA e-Statement](https://www.bca.co.id/id/Individu/layanan/e-banking/mybca/e-statement))
- Format: untuk perorangan hampir semua sumber menyebut **PDF**. Manual KlikBCA *Bisnis* menyebut HTML/CSV (dan MT940 untuk layanan tertentu). Klaim tentang pola password PDF hanya dari blog → **jangan diandalkan**; tampilkan kolom password ke pengguna.

**BRI**
- **BRIAPI** punya produk *Account Inquiry* dan *Account Statement* di bagian SNAP BI; autentikasi OAuth dengan tanda tangan; ada host sandbox. `[Resmi/Sekunder]` ([BRI Developers](https://developers.bri.co.id/en/news/standar-nasional-open-api-pembayaran-snap-urgensi-standar-api-bagi-perkembangan-open-finance)). Detail endpoint tidak saya temukan.
- **BRImo**: menu Mutasi → e-Statement; pilih rentang waktu dan **tipe dokumen PDF atau CSV**; sampai 5 tahun. `[Sekunder]` ([Fortune IDN](https://www.fortuneidn.com/finance/desy/cara-cetak-rekening-koran-bri-mudah-tanpa-repot))

**Kesimpulan praktis:** BRI (CSV) mudah dimulai; BCA perorangan hampir pasti PDF → butuh `pdf.js` + penanganan password + parser per-bank + layar peninjauan.

### 3.3 Regulasi yang perlu dipetakan lebih dulu

- **POJK 4/2025 — Penyelenggara Agregasi Jasa Keuangan**: mengatur penyelenggara yang mengagregasi layanan keuangan lewat sistem elektronik (transparan, tidak menyesatkan, melindungi data pribadi). `[Resmi, ringkasan]` ([OJK](https://ojk.go.id/id/regulasi/Pages/POJK-4-2025-Penyelenggara-Agregasi-Jasa-Keuangan.aspx)). Di bawah kerangka ITSK (POJK 3/2024) ([FAQ OJK](https://ojk.go.id/id/regulasi/Documents/Pages/POJK-3-2024-Penyelenggaraan-Inovasi-Teknologi-Sektor-Keuangan/FAQ%20POJK%203%20Tahun%202024%20Penyelenggaraan%20Inovasi%20Teknologi%20Sektor%20Keuangan.pdf)). **Saya belum membaca isinya**: tanyakan ke penasihat hukum apakah impor berkas oleh pengguna sendiri termasuk "agregasi".
- **SNAP (Bank Indonesia)** adalah standar *pembayaran*; perluasan ke berbagi data keuangan masih dibahas `[Sekunder]` ([Fiskil](https://www.fiskil.com/open-finance-tracker/indonesia)).
- **UU 27/2022 tentang Pelindungan Data Pribadi** `[Belum diverifikasi di sesi ini]`: persetujuan eksplisit, minimisasi data, hak penghapusan. Data keuangan pribadi tergolong data spesifik.
- **Jangan memegang dana pengguna.** Bila aplikasi hanya *mencatat* (ledger) dan tidak menyimpan/mentransfer dana, jauh lebih kecil risiko perizinan pembayaran. Ini penting untuk fitur arisan/iuran.

### 3.4 Google Sheets, Docs, Drive

- Scope **`drive.file`**: hanya berkas yang dipilih/dibuat aplikasi; dicatat Google sebagai opsi yang direkomendasikan dan tidak sensitif. Tidak bisa dipersempit sampai satu *tab*. `[Resmi]` ([Choose Sheets API scopes](https://developers.google.com/workspace/sheets/api/scopes))
- **Google Identity Services (token client)** cocok untuk situs statis tanpa backend; token berumur pendek sehingga pengguna perlu otorisasi ulang. `[Sekunder, verifikasi di dokumentasi Google]`
- Rancangan: pengguna memilih/menciptakan **"Buku Kas" (Google Sheet)** lewat Google Picker; Fintev membaca/menulis di situ. Laporan bulanan atau **laporan pertanggungjawaban** dibuat sebagai Google Docs. Sheet menjadi *sumber kebenaran yang bisa dilihat bendahara dan anggota*, selaras dengan budaya transparansi kas RT/komunitas.
- Hal teknis: daftarkan origin `https://ardelyo.github.io`; tampilkan layar persetujuan OAuth yang jujur.

### 3.5 Sumber data lain yang masuk akal

| Sumber | Nilai | Biaya/Risiko |
|---|---|---|
| Tempel teks notifikasi/WhatsApp ("Transfer berhasil Rp…") | Cepat untuk e-wallet & QRIS | Parser per format; mudah |
| Foto struk (OCR/vision) | Catat belanja tunai | Butuh model visi; sensitif privasi |
| CSV/Excel dari Sheets bendahara | Sudah ada di komunitas | Skema bebas → butuh pemetaan kolom |
| Export e-wallet (GoPay/OVO/DANA) | Melengkapi bank | Format berubah-ubah `[Belum diverifikasi]` |

---

## 4. Membuat Fintev benar-benar agentik

### 4.1 Definisi kerja

Agen = model yang memanggil **alat** (query, hitung, simpan, buat dokumen) untuk mencapai tujuan pengguna, dengan **batas otonomi** yang jelas.

| Level | Perilaku | Contoh | Batas |
|---|---|---|---|
| L0 Menjelaskan | Menjawab dari data | "Kenapa belanja naik?" | Aman |
| L1 Menyarankan | Menyusun rencana | "Sisihkan Rp180 rb/bulan" | Aman |
| L2 **Bertindak dengan persetujuan** | Menyiapkan tindakan, menunggu "Setujui" | Buat laporan, kirim pengingat, ubah anggaran | **Batas atas untuk fitur uang** |
| L3 Otonom | Bertindak sendiri dalam batas | Kategorisasi otomatis | Hanya untuk aksi yang bisa dibatalkan & tidak menyentuh dana |

### 4.2 Kemampuan agentik konkret (urut dari paling bernilai)

1. **Impor cerdas:** unggah e-statement → agen mengenali bank, memetakan kolom, menormalkan, membuang duplikat, dan menandai baris yang ragu untuk ditinjau.
2. **Kategorisasi yang belajar:** aturan lebih dulu (murah, cepat), model bahasa untuk sisanya; setiap koreksi pengguna menjadi aturan baru.
3. **Deteksi berulang:** tagihan/langganan/iuran yang berulang, perubahan harga, dan yang tidak terpakai.
4. **Penyusun laporan:** laporan bulanan dan **laporan pertanggungjawaban** ke Google Docs/Sheets dengan kutipan baris sumbernya.
5. **Pemantau dengan antrian persetujuan:** "iuran Oktober belum masuk dari 4 anggota → draf pengingat siap, setujui?"
6. **Perencana skenario** (yang sekarang sudah ada visualnya): ditenagai data nyata, bukan angka demo.
7. **Antarmuka percakapan multimoda:** teks, suara berbahasa Indonesia, foto struk.

### 4.3 Pola keselamatan yang wajib

- **Read-only secara default**; semua tulis lewat *antrian persetujuan* dengan pratinjau perubahan.
- **Log audit** yang bisa dilihat pengguna (apa dibaca, apa diubah, siapa menyetujui).
- **Minimisasi & penyamaran**: sebelum ke model awan, samarkan nomor rekening/nama; kirim agregat bila cukup.
- **Jujur soal "privat"**: label *"data tetap di perangkat"* hanya boleh dipasang bila benar. Begitu memakai model awan, ubah menjadi penjelasan yang akurat.
- **Verifikasi angka**: angka dalam jawaban dihitung kode (deterministik), bukan "dikarang" model; model hanya merangkai kalimat dan memilih alat.

### 4.4 Pilihan tempat model berjalan

| Opsi | Kelebihan | Kekurangan |
|---|---|---|
| **Aturan + template (sekarang)** | Gratis, instan, deterministik | Bukan AI sungguhan; tak fleksibel |
| **Di perangkat**: Chrome Prompt API (Gemini Nano) | Privat, offline | Hanya Chrome desktop; unduhan model ±4 GB; mutu bahasa Indonesia perlu diuji `[Sekunder]` |
| **Di perangkat**: WebLLM (WebGPU) | Pilih model sendiri | Berat di HP; unduhan besar ([web.dev](https://web.dev/articles/ai-chatbot-webllm)) |
| **Awan lewat proksi kecil** (mis. Cloudflare Worker) | Kualitas tinggi, tool-calling matang | Butuh backend tipis, biaya, dan perlindungan data |
| **Kunci API milik pengguna** | Tanpa backend | Kunci terekspos ke halaman; hanya untuk pengguna mahir |

Rekomendasi: **hibrida** — aturan & perhitungan lokal untuk semua yang deterministik, model hanya untuk pemahaman bahasa dan penulisan, dengan model awan sebagai opsi yang *dipilih sadar* oleh pengguna.

### 4.5 Protokol "agentic commerce"

Google **AP2 (Agent Payments Protocol)** diumumkan September 2025 untuk otorisasi pembelian oleh agen lewat "mandat" bertanda tangan; pada 2026 dilaporkan disumbangkan ke FIDO Alliance `[Sekunder]` ([TechCrunch](https://techcrunch.com/2025/09/16/google-launches-new-protocol-for-agent-driven-purchases/)). Berpusat pada kartu/pembayaran internasional; **relevansi ke QRIS/BI-FAST belum saya verifikasi**. Untuk saat ini: *amati, jangan bangun.*

---

## 5. Inovasi untuk BUDAYA GO! — tiga konsep

### 5.1 Prinsip memilih

- Akar budaya harus **nyata dan spesifik**, bukan dekorasi. Gunakan praktik ekonomi komunitas yang memang hidup: **arisan, jimpitan, gotong royong, kas RT, iuran sanggar, tradisi sumbangan/buwuh** (kebiasaan saling memberi saat hajatan, sebutannya berbeda di tiap daerah).
- Yang *menang* adalah yang bisa **ditunjukkan berfungsi**, dengan pengguna nyata dan pakar budaya di tim.
- Jangan masuk wilayah yang menuntut izin pembayaran: **catat, jangan pegang uang.**

### 5.2 Konsep

| | **A. Fintev Sanggar** (rekomendasi) | B. Harga Jujur Kriya | C. Lumbung (arisan/jimpitan digital) |
|---|---|---|---|
| Subtema | **05 Platform Digital untuk Komunitas Budaya** | 02 Digital Commerce & Ekonomi Budaya | 05 |
| Pengguna | Sanggar, kelompok seni, paguyuban, komunitas adat | Pengrajin batik/tenun/kriya, UMKM budaya | Warga, RT, kelompok ibu-ibu, komunitas |
| Inti | Kas & iuran anggota, honor & bagi hasil pertunjukan, anggaran per acara, laporan pertanggungjawaban otomatis, impor mutasi bank | Hitung harga pokok dengan bahan lokal, margin, penjelasan motif/cerita, ekspor ke lapak | Pencatatan arisan/jimpitan transparan, kocokan, pengingat |
| Kedalaman budaya | Tinggi bila bendahara & pelaku sanggar ada di tim | Sedang (risiko menjadi kalkulator biasa) | Tinggi secara tradisi, **tapi pasar ramai** |
| Pesaing | Hampir tidak ada yang spesifik sanggar | Banyak marketplace/ERP UMKM | **Mapan** (arisan online), **Jago Kantong Arisan**, RTPINTAR, eRT, Kentongan, JakErte `[Sekunder]` |
| Risiko | Cakupan luas; butuh uji ke sanggar nyata | Sulit dibedakan dari alat UMKM umum | Persaingan kuat; potensi isu perizinan bila memegang dana |
| Kecocokan dengan Fintev | **Tinggi**: visual, impor data, laporan, agen semuanya dipakai ulang | Sedang | Sedang |

Sumber pesaing: [Bisnis.com (Mapan)](https://finansial.bisnis.com/read/20220629/563/1549288/entitas-astra-asii-sampai-bri-ventures-suntik-mapan-rp222-miliar-ini-rencananya), [Liputan6 (Jago)](https://www.liputan6.com/bisnis/read/5057361/ibu-ibu-arisan-tak-perlu-pusing-atur-keuangan-bank-jago-beri-solusi), [Katadata (arisan)](https://katadata.co.id/amp/ekonopedia/istilah-ekonomi/646db3dcc3f12/viral-arisan-rp2-5-miliar-arisan-di-indonesia-populer-sejak-1970-an). Status terkini tiap pesaing perlu dicek ulang.

### 5.3 Rancangan "Fintev Sanggar" (ringkas)

**Masalah nyata:** keuangan sanggar sering di buku tulis/WhatsApp; honor dan bagi hasil pertunjukan tidak transparan; laporan untuk hibah/bantuan disusun manual; iuran telat. *(Perlu dibuktikan lewat wawancara 3–5 sanggar; jangan diklaim dari saya.)*

**Fitur inti (berfungsi, bukan mockup):**
1. **Buku kas komunitas** — iuran anggota (gaya jimpitan/arisan), kas masuk/keluar, saldo, transparan untuk anggota.
2. **Pertunjukan sebagai unit usaha** — anggaran (RAB), pemasukan, honor per peran, **aturan bagi hasil yang disepakati**, hasil akhir per acara.
3. **Impor mutasi** — BRI CSV, BCA PDF; agen memetakan transaksi ke acara/program.
4. **Laporan pertanggungjawaban otomatis** — ke Google Docs/Sheets dengan rujukan ke baris bukti.
5. **Agen pengingat & penyusun** — "iuran Oktober belum masuk dari 4 anggota → draf pengingat, setujui?"
6. **Penandaan unsur budaya** — tiap kegiatan terhubung ke bentuk budaya (mis. tari, karawitan, wastra) sehingga data juga menjadi *dokumentasi* aktivitas budaya.
7. **Offline-first (PWA)** — sanggar di daerah dengan sinyal lemah tetap bisa mencatat.
8. **Bahasa Indonesia, format Rp**, kelak bahasa daerah.

**Catatan integritas:** setiap klaim budaya (istilah, tradisi, peran) **harus divalidasi pakar budaya di tim**. Keliru atau dangkal di sini lebih merugikan daripada tidak mengklaim.

**Model keberlanjutan (20%):** gratis untuk kelompok kecil; berbayar untuk fitur laporan hibah, multi-sanggar/dinas/pengelola; kemitraan dengan dinas kebudayaan, bank penyalur, atau lembaga pendanaan budaya. *(Perlu validasi harga nyata.)*

---

## 6. Roadmap

### 6.1 Jika memutuskan ikut tahun ini (sampai 14 November)

| Hari | Kerja |
|---|---|
| **Hari ini** | Email panitia soal klausul 31 Maret 2026 dan dokumen bermaterai. **Putuskan go/no-go berdasarkan jawabannya.** Cari 2 anggota tim: ekonomi/bisnis dan **pakar/pelaku budaya** (mis. bendahara atau ketua sanggar). |
| 11 Nov | Pilih subtema 05. Siapkan dokumen anggota (KTP, e-Meterai), surat orisinalitas, bebas konflik. Wawancara singkat 1–2 sanggar. |
| 12–13 Nov | **MVP fungsional**: lokalisasi Rp/Bahasa Indonesia, penyimpanan lokal (IndexedDB), impor CSV (BRI + CSV generik), buku kas & pertunjukan, ekspor ke Sheets. |
| 14 Nov | Kirim pendaftaran. Rekam video demo menunjukkan fungsi nyata. |
| 18–19 Nov | Proposal: masalah, **akar budaya**, teknologi, manfaat, sumber & lisensi aset, rencana pengembangan. |

Jujur: ini sangat padat. Jika klausul 31 Maret benar-benar berlaku, atau tim belum terbentuk, lebih baik **tidak memaksakan** dan memakai waktu itu untuk membangun versi yang benar (6.2) dan membidik edisi berikutnya, bila ada (belum ada informasi resmi).

### 6.2 Roadmap produk (tidak bergantung lomba)

| Fase | Fokus | Hasil |
|---|---|---|
| **0–30 hari** | Lokalisasi Rp/ID, penyimpanan lokal, impor CSV/PDF dengan layar tinjau, kategorisasi aturan + pembelajaran koreksi, Sheets (drive.file + Picker), PWA offline, tes otomatis + CI | Dapat dipakai sungguhan oleh 3 pengguna |
| **30–60 hari** | Lapisan agen (alat + antrian persetujuan + log audit), Docs laporan, pengingat (Telegram/WhatsApp), model hibrida | Fitur "agentik" yang jujur |
| **60–90 hari** | Uji ke 3 sanggar/komunitas nyata, tinjauan hukum (UU PDP, POJK 4/2025), pilot agregator berizin untuk rekening organisasi, ulasan keamanan | Bukti pengguna & kepatuhan |

### 6.3 Arsitektur target (tetap statis di GitHub Pages)

```
Browser (PWA) ── IndexedDB (ledger lokal, terenkripsi opsional)
   ├─ Importer: CSV (PapaParse) · PDF (pdf.js + password) · Sheets (GIS + Picker)
   ├─ Normalizer → skema transaksi kanonik (jumlah integer rupiah, hash untuk dedupe)
   ├─ Kategorisasi: aturan → model (opsional) → koreksi pengguna
   ├─ Agen: alat {query, forecast, propose, report, remind} → antrian persetujuan → log audit
   └─ (Opsional) Worker tipis: proksi LLM tanpa menyimpan data keuangan
```

---

## 7. Yang belum terverifikasi (jangan dianggap fakta)

- Apakah klausul **31 Maret 2026** berlaku untuk edisi ini.
- Isi lengkap juknis dan bobot final.
- Apakah **Brick/Finantier/Brankas** menjangkau BCA dan BRI untuk akun perorangan, dan syarat komersialnya.
- Apakah impor berkas oleh pengguna sendiri termasuk "agregasi" menurut POJK 4/2025.
- Detail endpoint dan syarat kemitraan API BCA/BRI.
- Perilaku persis token Google di browser (durasi) dan status Chrome Prompt API yang saya baca dari sumber sekunder.
- Status terkini pesaing (Mapan, Jago, RTPINTAR, dst.).
- Kebenaran dan kelayakan klaim budaya apa pun (butuh pakar).

---

## 8. Sumber utama

- BUDAYA GO! 2026: [budayago.id](https://budayago.id), [panduan](https://budayago.id/panduan)
- BCA: [developer.bca.co.id](https://developer.bca.co.id), [e-Statement myBCA](https://www.bca.co.id/id/Individu/layanan/e-banking/mybca/e-statement), [Kompas TV](https://www.kompas.tv/info-publik/638733/mulai-1-januari-2026-bca-hentikan-rekening-koran-cetak-beralih-ke-e-statement-digital)
- BRI: [BRI Developers](https://developers.bri.co.id/en/news/standar-nasional-open-api-pembayaran-snap-urgensi-standar-api-bagi-perkembangan-open-finance), [Fortune IDN](https://www.fortuneidn.com/finance/desy/cara-cetak-rekening-koran-bri-mudah-tanpa-repot)
- Bank Indonesia: [PADG 23/15/2021](https://www.bi.go.id/id/publikasi/peraturan/Pages/PADG_231521.aspx)
- OJK: [POJK 4/2025](https://ojk.go.id/id/regulasi/Pages/POJK-4-2025-Penyelenggara-Agregasi-Jasa-Keuangan.aspx), [FAQ POJK 3/2024](https://ojk.go.id/id/regulasi/Documents/Pages/POJK-3-2024-Penyelenggaraan-Inovasi-Teknologi-Sektor-Keuangan/FAQ%20POJK%203%20Tahun%202024%20Penyelenggaraan%20Inovasi%20Teknologi%20Sektor%20Keuangan.pdf)
- Agregator & open finance: [Brick](https://onebrick.io/about), [IBS Intelligence](https://ibsintelligence.com/ibsi-news/4-fintechs-offering-open-banking-solutions-in-indonesia/), [Fiskil](https://www.fiskil.com/open-finance-tracker/indonesia)
- Google: [Sheets API scopes](https://developers.google.com/workspace/sheets/api/scopes)
- AI di browser: [web.dev WebLLM](https://web.dev/articles/ai-chatbot-webllm); AP2: [TechCrunch](https://techcrunch.com/2025/09/16/google-launches-new-protocol-for-agent-driven-purchases/)
- Arisan & kas komunitas: [Bisnis.com](https://finansial.bisnis.com/read/20220629/563/1549288/entitas-astra-asii-sampai-bri-ventures-suntik-mapan-rp222-miliar-ini-rencananya), [Liputan6](https://www.liputan6.com/bisnis/read/5057361/ibu-ibu-arisan-tak-perlu-pusing-atur-keuangan-bank-jago-beri-solusi), [Katadata](https://katadata.co.id/amp/ekonopedia/istilah-ekonomi/646db3dcc3f12/viral-arisan-rp2-5-miliar-arisan-di-indonesia-populer-sejak-1970-an)
