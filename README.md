# Game-Runi-NET
RuriNet: Ruri si Router Kecil
Media latihan Pertemuan 2 MIKRO-NET buat anak XI TKJ. Ceritanya kamu nemenin Ruri, router kecil penjaga sekolah, nyekat lab pakai VLAN, nyambungin VLAN pakai router-on-a-stick, bagi-bagi IP pakai DHCP, motong blok alamat pakai VLSM, terus bikin dua gedung bisa saling ping pakai static route.
Bikinan Aghniya Adz-Dzikri (PTIK FKIP UNS), versi 1.0, 2026. Sumber materinya Modul Ajar MIKRO-NET Pertemuan 2 (Perancangan Topologi di Cisco Packet Tracer) dan game web simulasi-p2.
Cara buka
Buka folder media, double-click index.html. Paling enak pakai Chrome, tapi Edge juga bisa.
Tulis nama sekali (nanti dipakai di sertifikat), lalu tekan Mulai Main.
Tidak perlu internet atau server. Progres disimpan di browser (localStorage, kunci aghniya_p2), jadi kalau pindah laptop progresnya mulai dari nol.
Kenalan sama maskot
Ruri itu router biru kecil yang punya dua antena dan mata bulat. Ruri nongkrong di pojok kiri bawah tiap halaman.
Ketuk Ruri, nanti dia kasih tips buat halaman itu lewat balon kata.
Kalau jawabanmu benar, Ruri senyum dan bilang "Mantap!". Kalau salah, mukanya cemberut dan dia goyang sebentar.
Di beranda Ruri yang besar juga bisa diketuk.
Gambar Ruri digambar sendiri pakai SVG (media/res/img/ruri.svg, versi kodenya ada di Icons.ruri() di core.js).
Tujuan belajarnya
Diambil dari modul ajar:
Menjelaskan fungsi switch, router, access point, dan segmentasi jaringan.
Mengonfigurasi VLAN, router-on-a-stick, dan DHCP server.
Merancang IP planning pakai VLSM sesuai kebutuhan host.
Mengonfigurasi static route dan default route.
Menguji konektivitas bertahap dan memperbaiki penyebab gagal koneksi.
Sasaran: siswa XI TKJ (Fase F). Bisa dipakai sendiri di laptop/HP atau bareng guru di lab.
Isi game
Main
Judul
Asalnya
Isinya
Teknik
1
Lorong Bersekat
adaptasi Misi 1 web
sortir 8 kartu access/trunk, atur port SW1 + uji broadcast, 3 soal PG
seret & lepas, animasi, PG
2
Router Satu Tongkat
adaptasi Misi 2 web
rakit subinterface dot1Q, ikuti perjalanan ping antar-VLAN 5 langkah, isian CLI
animasi, PG, isian
3
Kereta Pos DORA
game baru
isi gerbong Discover-Offer-Request-Acknowledge (ada 2 kartu jebakan), tentukan pengirim, 4 PG
seret & lepas, animasi, PG
4
Petugas Kolam Alamat
adaptasi Misi 2 web
isi konfigurasi pool RUANGAN2, klinik DHCP (APIPA, IP conflict, DNS, gateway), statis vs DHCP
isian, PG, animasi
5
Tetris VLSM
game baru
pilih prefix, seret blok ke papan 192.168.x.0/24, isi gateway/broadcast, 3 ronde
seret & lepas, isian, animasi
6
Dua Kantor Akur
game baru
diagnosis ping gagal, tulis static route R1 dan default route R2, 4 soal analisis
animasi, isian, PG

Habis 6 main, Kuis Akhir kebuka: 10 PG (dari soal sumatif modul) + 5 isian, diacak tiap mulai, ada pembahasannya. Terus di halaman Skor ada rekap dan sertifikat yang bisa dicetak.
Bintang: penalti = salah + 2 × bantuan. 0–2 dapat 3 bintang, 3–5 dapat 2, lebih dari itu 1. Kalau lewat 2× waktu target, turun satu.
Teknik DMI → di mana dipakai
Teknik
Dipakai di
Kode utamanya
Seret & lepas (mouse/jari, cadangan ketuk kartu lalu ketuk kotak, keyboard Enter)
Main 1 tahap 1, Main 3 tahap 1, Main 5 semua ronde
class DragDrop di res/js/core.js baris 333; dipanggil di main-1.js baris 28, main-3.js baris 54, main-5.js baris 43
Isian singkat (tidak peduli huruf besar/kecil & spasi, ada daftar jawaban yang diterima)
Main 2 tahap 3, Main 4 tahap 1, Main 5, Main 6 tahap 2–3, kuis no. 11–15
class FillIn di core.js baris 495; main-4.js baris 8, main-6.js baris 110 dan 128, quiz.js baris 26
Pilihan ganda
Main 1, 2, 3, 4, 6 (cek paham, perjalanan paket, klinik DHCP, tantangan), kuis no. 1–10
class Choice di core.js baris 448; quiz.js baris 4
Objek animasi interaktif (amplop paket jalan dan bisa diketuk, perangkat bisa diketuk buat info, kabel nyala, lampu interface)
Materi, Main 1–6
class NetScene di core.js baris 551; main-3.js baris 33, main-6.js baris 49
Navigasi tombol yang konsisten
semua halaman: tombol rumah bundar + tombol kembali di kiri atas, menu ikon 2×3 di beranda
class Frame di core.js baris 300; index.html

Kontrol
Mouse: klik tombol, seret kartu/blok ke kotak.
HP/tablet: ketuk kartu (jadi kuning), lalu ketuk kotaknya. Bisa juga diseret pakai jari.
Keyboard: Tab buat pindah, Enter/Spasi buat milih kartu lalu kotak, Esc buat batal. Di kotak isian, Enter = cek. Tab materi bisa pindah pakai panah kiri/kanan.
Setelan: suara on/off, animasi dikurangi (otomatis juga kalau sistem minta reduce motion), ganti nama, reset progres (ada konfirmasinya).
Isi folder
media/
  index.html            beranda (menu ikon 2x3 + isi nama)
  main/
    petunjuk.html  belajar.html  peta.html
    main-1.html ... main-6.html
    kuis.html  skor.html  tentang.html  setelan.html
  res/
    css/look.css        tampilan umum (warna pastel, tombol, maskot)
    css/games.css       tampilan game (papan, kartu, terminal, peta)
    js/core.js          bagian bersama: simpan progres, suara, ikon, maskot, seret-lepas, soal, adegan jaringan, kerangka game
    js/main-1.js ...    isi tiap main
    js/home.js learn.js map.js quiz.js score.js settings.js guide.js
    img/ruri.svg        maskot (sekalian ikon tab)
Total ukuran media sekitar 200 KB.
Catatan pengembangan
Semua HTML/CSS/JS biasa, tanpa library dan tanpa font online. Font pakai bawaan Windows (Comic Sans MS buat judul, Corbel buat isi), jadi di HP Android tampilannya agak beda tapi tetap kebaca.
Suara dibikin langsung pakai Web Audio (bunyi "pop" dan arpeggio pas menang), jadi tidak ada file mp3.
Alamat IP dan perintah Cisco disamakan dengan lembar praktikum modul: VLAN 10 LAB-BAWAH dan VLAN 30 LAB-ATAS, pool RUANGAN2 (excluded .1–.5, jadi PC pertama dapat .6), link R1–R2 192.168.40.16/30, Ruang Guru 192.168.40.0/28.
Sudah dicoba otomatis di Chrome ukuran desktop 1366×800 dan HP 375×740: semua main sampai kuis dan sertifikat jalan, tidak ada error di console, tidak ada geser horizontal.
Yang masih kurang: progres cuma ada di satu browser (belum bisa dikirim ke guru), dan sertifikat tidak bisa diedit selain lewat ganti nama di Setelan.
