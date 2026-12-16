---
index: 8
title: "How to Build a Dropshipping Store With Claude AI - AutoDS"
video_id: "z55r6hmM3VY"
url: "https://www.youtube.com/watch?v=z55r6hmM3VY"
channel: "Joshua Mayo"
duration_seconds: 1173
transcript_language: "en"
blog_language: "id"
status: "processed"
---

# Cara Membangun Toko Dropshipping dengan Claude AI dan AutoDS

Sekarang Anda bisa menggunakan Claude untuk mengubah sebuah toko Shopify menjadi toko *dropshipping* kustom penuh dengan tingkat konversi tinggi hanya dalam sekali duduk. Anda cukup memberi tahu Claude apa yang Anda inginkan, dan beberapa menit kemudian toko Anda akan tampil persis seperti yang Anda deskripsikan. Anda tidak perlu menyewa *developer*, tidak perlu membeli tema premium, bahkan tidak perlu tahu cara menulis kode (*coding*). Anda hanya membutuhkan *prompt* yang tepat.

Izinkan saya menunjukkan secara persis apa yang saya maksud. Toko *dropshipping* pertama yang saya tunjukkan adalah kondisi awal yang saya mulai. Tampilannya memang lumayan—terlihat seperti kebanyakan toko *dropshipping* yang sering Anda temui di luar sana. Namun, setelah saya memproses toko yang sama melalui Claude, perbedaannya benar-benar bagaikan siang dan malam. Toko kedua memiliki jauh lebih banyak detail, terasa jauh lebih kustom, dan pasti akan menghasilkan konversi jauh lebih baik dibandingkan toko pertama.

Untuk pertama kalinya, seseorang tanpa kemampuan *coding* sama sekali kini bisa memegang kendali penuh atas tampilan dan nuansa tokonya. Dalam panduan ini, saya akan menunjukkan keseluruhan prosesnya: meluncurkan toko dengan cepat, menggunakan Claude untuk membuatnya terlihat sepenuhnya kustom, lalu mengotomatiskan sisi pemenuhan pesanan (*fulfillment*) sehingga pesanan berjalan sendiri secara otomatis.

Agar semudah mungkin untuk Anda ikuti, saya telah memecah seluruh proses ini ke dalam delapan langkah:
1. Meluncurkan toko secara cepat dalam hitungan menit menggunakan pembuat toko AI bernama **Build Your Store**.
2. Menyiapkan **Claude**.
3. Menghubungkan Claude secara langsung ke **Shopify**.
4. Menggunakan Claude untuk mengedit seluruh tema—bukan sekadar mengubah beberapa bagian di sana-sini.
5. Menyesuaikan halaman produk.
6. Melakukan perubahan di seluruh situs (*site-wide*) untuk membuktikan bahwa Claude tidak terbatas pada satu halaman saja, melainkan mampu mengedit keseluruhan situs web.
7. Memublikasikan (*push live*) seluruh toko.
8. Menghubungkan **AutoDS** ke toko tersebut agar pesanan terpenuhi secara otomatis tanpa saya harus menyentuh satu hal pun.

## Langkah 1: Meluncurkan Toko Shopify dengan Cepat Menggunakan Build Your Store

Sebelum kita bisa mengedit apa pun dengan Claude, kita tentu membutuhkan toko nyata untuk dikerjakan. Jadi, mari kita buat satu toko yang langsung aktif terlebih dahulu.

Saya akan menuju ke `buildyourstore.ai`. Ini adalah alat gratis yang langsung membangun toko Shopify aktif untuk Anda—alat ini memilihkan temanya dan mengisi toko tersebut dengan seperangkat produk *dropshipping*, sehingga Anda tidak memulai dari halaman kosong. Saya akan menyertakan tautan menuju alat ini di kolom deskripsi agar Anda bisa ikut mempraktikkannya bersama saya.

Hal lain yang saya sukai dari alat ini adalah sistemnya sudah langsung terhubung dengan sistem pengadaan produk (*sourcing*) dan *fulfillment* di bagian *back end* toko Anda. Saya akan kembali membahas hal itu nanti karena itulah yang pada akhirnya menjadi pembeda nyata antara toko yang berjalan sendiri dibandingkan toko yang justru menguras waktu dan tenaga Anda.

Tautan di deskripsi akan membawa Anda ke halaman utama. Di sana, klik **Build my free store**, lalu daftar menggunakan Google agar tidak perlu mengetik banyak hal. Sistem akan memandu Anda melalui beberapa pertanyaan singkat: cukup pilih *niche* Anda—atau klik **I'm not sure** jika Anda belum memutuskan—lalu pilih beberapa gambar *banner* untuk beranda (*homepage*) toko Anda.

Dari sana, sistem akan memandu Anda membuat akun Shopify. Dengan jalur ini, Anda mendapatkan uji coba gratis selama 3 hari, dan setelah itu biayanya hanya $1 per bulan untuk 3 bulan pertama. Artinya, pada dasarnya tidak ada risiko finansial hanya untuk mencoba hal ini. Untuk tahap ini, pilih saja paket **Basic** karena itu sudah lebih dari cukup untuk memulai, dan Anda bisa melewati pengisian alamat bisnis untuk sementara waktu.

Setelah akun Shopify Anda terbentuk, Anda akan menghubungkannya kembali ke Build Your Store, lalu berlangganan untuk mengklaim diskon Shopify tersebut dan memasang aplikasi Build Your Store di toko Anda. Setelah itu, sistem akan menanyakan jenis toko mana yang Anda inginkan: toko pemula gratis dengan tema dasar (*starter theme*) dan 10 produk yang sudah dimuat sebelumnya, atau pengaturan berbayar satu produk yang lebih kustom. Untuk panduan ini, kita akan memilih opsi gratis—sebagian karena tidak memerlukan biaya apa pun, tetapi sejujurnya juga karena saya ingin menunjukkan sejauh mana Claude mampu mengubah bahkan titik awal yang paling dasar sekalipun.

Nah, inilah bagian yang benar-benar penting. Agar produk bisa dimuat ke dalam toko Anda, Anda harus mendaftar **AutoDS** langsung di dalam alur ini. Untuk AutoDS, Anda juga mendapatkan uji coba gratis 3 hari di awal, yang sejujurnya sudah sangat cukup untuk menguji fitur-fitur utamanya dan memutuskan apakah alat ini cocok sebelum Anda membayar apa pun. Jadi, lanjutkan menghubungkannya ke toko yang baru saja Anda buat—dan selesai. Sistem *fulfillment* kini sudah terpasang bahkan sebelum kita menyentuh desain tokonya.

Klik kembali ke Build Your Store, tekan **Done**, lalu buka toko Anda. Hanya dalam beberapa menit, kita sudah memiliki toko yang aktif lengkap dengan beranda, halaman produk, dan produk yang sudah terisi di dalamnya. Ini adalah titik awal yang solid, tetapi tampilannya belum seperti toko kustom yang kita inginkan—masih terlihat persis seperti puluhan toko *dropshipping* lain yang pasti sudah pernah Anda lihat sebelumnya. Dan itulah persisnya yang akan kita perbaiki selanjutnya.

## Langkah 2: Menyiapkan Claude Code dan Visual Studio Code

Sekarang kita masuk ke langkah berikutnya, yaitu menyiapkan **Claude**. Jika Anda belum pernah menggunakan Claude sebelumnya, bayangkan saja ia seperti *chatbot* AI yang mirip dengan ChatGPT, kecuali ia jauh lebih mumpuni ketika diminta benar-benar mengerjakan sesuatu untuk Anda—seperti mengedit kode situs web sungguhan atau terhubung ke alat lain dan langsung melakukan perubahan untuk Anda.

Fitur yang kita fokuskan hari ini secara spesifik bernama **Claude Code**. Bagian inilah yang nantinya benar-benar masuk dan mengedit toko Anda. Untuk menggunakannya, Anda memang perlu memiliki paket berbayar di Claude—versi gratisnya tidak menyertakan Claude Code—jadi silakan lakukan *upgrade* jika Anda belum berlangganan.

Selanjutnya, kita membutuhkan tempat agar Claude Code bisa bekerja; ia tidak bisa sekadar berjalan di *cloud*. Untuk itu, kita akan memasang aplikasi bernama **Visual Studio Code**. Aplikasi ini sepenuhnya gratis, dan inilah yang memungkinkan Claude terhubung langsung ke toko Shopify kita sehingga kita dapat mengedit situs web hanya dengan mengobrol bersama Claude. Silakan unduh dan pasang aplikasi tersebut sekarang (saya juga akan meninggalkan tautannya di bawah), lalu kita akan menghubungkan Claude di dalamnya.

Setelah Visual Studio Code terpasang, tampilannya akan terlihat kurang lebih seperti editor kode pada umumnya. Sebelum Claude dapat menyentuh apa pun, kita perlu menyiapkan sebuah ruang kerja (*workspace*)—pada dasarnya hanya memberinya sebuah folder tempat bekerja agar ia dapat terhubung baik ke komputer kita maupun ke toko kita. Untuk melakukannya, klik **File**, **New**, lalu **Open Folder**, dan buat sebuah folder khusus untuk proyek ini. Saya menamai folder saya `drop ship store editor`. Buka folder tersebut, dan folder inilah yang akan menjadi ruang kerja Claude untuk mengedit toko kita.

Berikutnya, klik ikon **Extensions** di sisi kiri, cari **Claude**, lalu pasang ekstensi yang diterbitkan oleh **Anthropic**. Setelah terpasang, Anda akan melihat ikon Claude muncul di sudut kanan atas. Klik ikon tersebut, dan panel obrolan akan terbuka tepat di dalam editor Anda. Ini adalah Claude yang persis sama dengan yang biasa Anda ajak berbicara, hanya saja sekarang ia berada di dalam alat yang benar-benar bisa menyentuh dan mengedit berkas-berkas kita.

## Langkah 3: Menghubungkan Claude Langsung ke Shopify

Di sinilah semuanya menjadi sangat menarik, karena kita akan menghubungkan Claude secara langsung ke Shopify. Rasanya luar biasa bahwa kita bahkan bisa melakukan ini, dan kita akan melakukan seluruh prosesnya hanya dengan berbicara kepadanya.

Pertama, saya cukup meminta Claude untuk memasang **Shopify CLI**. Itu hanyalah alat baris perintah (*command line tool*) yang memungkinkan Claude berkomunikasi langsung dengan toko kita. Claude akan memeriksa apa yang saat ini sudah terpasang di komputer, lalu memandu proses penyiapan dan meminta Anda menyetujui beberapa langkah di sepanjang proses. Ikuti saja dan setujui langkah-langkah tersebut saat muncul.

Setelah selesai, beri tahu Claude untuk terhubung ke toko Anda dan menampilkan daftar tema Anda. Ia kemungkinan akan meminta Anda melakukan autentikasi, jadi ambil URL toko Anda dari Shopify lalu tempelkan saat diminta, dan itu akan membuat Anda masuk (*login*). Setelah itu, kembali ke Claude dan beri tahu bahwa Anda sudah terautentikasi, lalu minta ia menarik daftar tema. Anda akan melihat setiap tema yang saat ini terpasang di toko Anda, termasuk tema yang sedang aktif (*live*). Dalam kasus kita, itulah tema yang baru saja dibuatkan oleh `buildyourstore.ai`.

Namun, sebelum kita menyentuh apa pun, **jangan pernah mengedit tema yang sedang aktif (*live theme*) secara langsung**, karena jika ada sesuatu yang rusak, itu akan langsung merusak toko nyata Anda yang sedang beroperasi. Sebagai gantinya, cukup perintahkan Claude untuk menggandakan (*duplicate*) tema yang sedang aktif terlebih dahulu, lalu minta ia bekerja hanya pada salinannya mulai dari sekarang dan seterusnya. Salinan itulah yang akan kita ubah menjadi sesuatu yang sepenuhnya kustom.

Jika Anda berpindah sejenak ke halaman admin Shopify dan memeriksa bagian tema, Anda akan melihat salinan baru tersebut sudah ada di sana. Dan kembali di VS Code, seluruh berkas temanya kini sudah ditarik ke dalam folder kita dan siap diedit. Sekarang semuanya resmi siap digunakan.

## Langkah 4: Merombak Seluruh Tema Toko dengan Claude

Hal pertama yang akan saya lakukan adalah langsung memberi tahu Claude bahwa saya ingin merombak tema ini sepenuhnya. Saya tidak ingin toko ini terasa seperti tema Shopify generik yang hanya diedit sedikit—saya ingin tampilannya terasa sepenuhnya kustom dan unik.

Saya mengetikkan perintah:

> *"Can you completely rework this theme to be a premium Shopify dropshipping store?"* (Bisakah kamu merombak tema ini sepenuhnya menjadi toko *dropshipping* Shopify yang premium?)

Lalu saya menekan Enter. Claude kemudian mengajukan beberapa pertanyaan untuk memastikan ia memahami apa yang saya cari:
1. Pertama, ia menanyakan *niche* atau kategori produk apa yang dijual toko ini. Untuk ini, saya memilih **general lifestyle gadgets** (gawai gaya hidup umum).
2. Selanjutnya, ia menanyakan gaya visual seperti apa yang harus dimiliki toko tersebut.
3. Terakhir, ia menanyakan fitur konversi mana saja yang ingin ditanamkan di dalamnya, dan saya langsung memilih semuanya.

Setelah itu, Claude mulai bekerja membangun toko baru tersebut. Saya akan bersikap 100% jujur kepada Anda di sini: bagian ini bisa memakan waktu sedikit lebih lama, terutama jika Anda harus melakukan beberapa kali revisi. Sebagai contoh, pertama kali saya mencoba ini di luar rekaman, toko yang dibangun Claude untuk saya pada dasarnya hanyalah versi modifikasi dari tema dasar dengan beberapa penyesuaian kecil. Itu bukan yang kita inginkan, karena kita mencari perombakan total (*complete makeover*), sehingga kita harus memastikan untuk menjelaskan hal tersebut dengan tegas kepada Claude.

Setelah beberapa putaran revisi, saya akhirnya mendapatkan hasil akhir berupa toko baru yang sepenuhnya dibangun Claude dari tema awal tadi. Toko ini terlihat benar-benar fenomenal—terlihat sepenuhnya kustom dan sama sekali tidak tampak seperti tema Shopify generik, padahal sebenarnya masih menggunakan kerangka dasar (*bones*) yang persis sama dari tema asli. Claude mampu menyusun ulang kodenya serta menambahkan banyak kode gaya (*styling code*) untuk membuatnya terlihat jauh lebih premium.

## Langkah 5: Menyesuaikan Halaman Produk Secara Spesifik

Sekarang Anda mungkin berpikir, "Oke, itu memang keren, Joshua, tapi apakah Claude benar-benar bisa mengedit elemen-elemen individual di situs web?" Sebagai contoh, katakanlah kita ingin mengedit deskripsi semua produk agar terasa sedikit lebih kustom dan tidak seperti disalin mentah-mentah dari katalog *dropshipping*.

Saya kembali ke Claude dan mengetik:

> *"On this product page, replace the plain description text with a benefit-driven layout. An icon next to each key benefit, short and scannable, not paragraph."* (Pada halaman produk ini, ganti teks deskripsi polos dengan tata letak berbasis manfaat. Beri ikon di samping setiap manfaat utama, singkat dan mudah dipindai, bukan berupa paragraf.)

Sama seperti sebelumnya, cukup setujui perubahan saat muncul dan beri waktu beberapa menit untuk diproses. Setelah selesai, segarkan (*refresh*) halaman tersebut—dan lihatlah hasilnya. Alih-alih tembok teks yang membosankan, kini kita memiliki deretan ikon yang rapi, di mana setiap ikon dipasangkan dengan poin manfaat yang singkat dan kuat. Hasilnya terlihat luar biasa.

Inilah perbedaan antara halaman yang terlihat seperti *template* siap pakai dibandingkan halaman yang benar-benar mampu menahan perhatian pengunjung cukup lama hingga mereka membeli. Halaman ini terlihat seperti tema kustom, dan memang itulah kenyataannya—ini adalah tema kustom. Dan sekali lagi, semua yang baru saja dibuat Claude sepenuhnya dapat diedit di dalam editor tema Shopify: ikonnya, teksnya, tata letaknya, semuanya bisa Anda ubah sewaktu-waktu.

## Langkah 6: Melakukan Perubahan di Seluruh Situs (Site-Wide)

Sebagai contoh perubahan menyeluruh, saya ingin mengubah ikon keranjang belanja (*cart icon*). Saat ini ikon yang tampil adalah ikon tas bawaan (*default bag icon*), dan saya ingin memiliki opsi untuk menggantinya ke ikon lain sekaligus memolesnya sedikit—misalnya menambahkan animasi kecil saat seseorang menambahkan barang ke keranjang, serta memiliki kendali atas warna angka notifikasi kecil pada keranjang tersebut.

Saya kembali ke Claude dan mengetikkan perintah:

> *"Change the shopping cart icon site-wide. Give me a few preset options to choose from, a cart, a bag, a shopping cart, and let me control the color of the cart count notification."* (Ubah ikon keranjang belanja di seluruh situs. Beri saya beberapa opsi prasetel untuk dipilih—keranjang, tas, troli belanja—dan izinkan saya mengatur warna notifikasi jumlah isi keranjang.)

Saya kirimkan perintah itu dan menunggu beberapa menit. Setelah selesai, Claude akan memberi tahu secara persis di mana saya bisa menemukan pengaturan baru tersebut. Saat saya menyegarkan halaman dan masuk ke bagian pengaturan itu, pilihan-pilihannya langsung muncul: ada tas (*bag*), keranjang (*basket*), dan troli belanja (*shopping cart*). Saya langsung beralih ke troli belanja, dan di bagian bawahnya saya juga bisa mengubah warna latar belakang penghitung keranjang beserta warna angkanya—misalnya hijau dan hitam, atau warna apa pun yang Anda inginkan.

Ini benar-benar sangat keren, dan itu hanyalah satu contoh perubahan *site-wide*, karena kini perubahan tersebut aktif di setiap halaman tempat ikon keranjang muncul di seluruh situs web. Bagian terbaiknya, kita tidak pernah harus menyentuh satu baris kode pun.

## Langkah 7: Memublikasikan Toko yang Sudah Dimodifikasi

Sekarang saatnya memublikasikan toko ini agar benar-benar aktif (*push live*). Bagian ini sangat mudah karena yang perlu kita lakukan hanyalah memberi tahu Shopify tema mana yang harus menjadi versi aktif.

Masuk ke daftar tema Anda, temukan versi salinan yang selama ini kita edit, lalu klik **Publish**. Hanya itu saja. Toko yang dilihat oleh para pelanggan sekarang adalah toko yang baru saja kita bangun bersama Claude, sementara tema lama Anda otomatis turun ke daftar tema yang tidak dipublikasikan (*unpublished list*) dan tetap aman tersimpan di sana jika suatu saat Anda membutuhkannya.

Ke depannya, alur kerjanya akan selalu sama setiap kali Anda ingin melakukan perubahan: gandakan tema yang saat ini sedang aktif, edit salinannya, lalu publikasikan begitu Anda puas dengan perubahannya. Jangan pernah, sekali pun, mengedit tema yang sedang aktif secara langsung—selalu buat salinan duplikatnya terlebih dahulu, edit salinan tersebut, lalu publikasikan salinan itu sebagai versi aktif terbaru toko Anda.

## Langkah 8: Mengotomatiskan Pengadaan Produk dan Fulfillment dengan AutoDS

Sekarang toko sudah aktif, produk sudah terisi, dan setiap pesanan yang masuk mulai saat ini akan langsung mengalir ke sistem otomatis yang saya singgung sebelumnya. Mari kita lihat bagian tersebut sekarang.

Inilah bagian yang terus saya singgung sepanjang pembahasan: sisi *fulfillment*. Inilah bagian yang benar-benar menentukan apakah Anda yang mengendalikan toko ini atau toko ini yang mengendalikan hidup Anda. Masih ingat ketika saya mengatakan bahwa toko yang dibuatkan `buildyourstore.ai` sebelumnya sudah langsung terhubung untuk *fulfillment*? Nah, itulah **AutoDS** yang berjalan di latar belakang.

AutoDS adalah perangkat lunak *fulfillment* kita—alat inilah yang sejak awal mencarikan produk-produk yang dimuat ke toko Anda. Jadi, aturan penetapan harga (*pricing rules*), koneksi ke pemasok (*supplier*), semuanya sudah terpasang di sana. Kita tidak perlu mengatur apa pun dari nol karena AutoDS sudah mengerjakannya untuk kita.

Mari kita buka AutoDS secara singkat untuk melihat apa yang sebenarnya terjadi di *back end*. Di sana terlihat produk-produk yang sudah diimpor ketika pertama kali kita menyiapkan toko. Jika saya ingin menambahkan lebih banyak produk, tersedia sebuah *marketplace* di dalamnya dengan jumlah produk yang sangat besar dan sudah siap dipilih. Saya bisa menyaring berdasarkan kategori, mengurutkan berdasarkan produk terlaris (*best sellers*) atau pengiriman tercepat (*fastest shipping*), atau langsung mencari produk tertentu jika saya sudah tahu barang apa yang ingin dijual.

### Memilih Produk Tambahan dan Mengimpor dengan Satu Klik

Katakanlah saya ingin menjual sesuatu yang spesifik—misalnya saya melihat sebuah produk *dropshipping* yang sedang viral di TikTok Shop atau platform lain dan ingin mulai menjualnya di toko saya. Saya mencari contoh produk tersebut, dan setiap daftar produk akan menampilkan biaya barang, biaya pengiriman, serta waktu pengiriman dan pemrosesan (*shipping and processing time*).

Faktor terakhir—waktu pengiriman dan pemrosesan—adalah hal yang sangat krusial. Jika suatu barang membutuhkan waktu pengiriman terlalu lama, katakanlah lebih dari seminggu, saya akan melewatinya tidak peduli sebagus apa pun produknya. Sebab, di situlah Anda akan mulai menerima keluhan dan permintaan pengembalian dana (*refund*) dari pelanggan karena barang terlalu lama sampai ke tangan mereka. Jadi, saya selalu mencari produk dengan harga yang sangat bagus sekaligus waktu pengiriman yang singkat.

Hal hebat lainnya tentang AutoDS adalah foto produk yang bagus dan deskripsi tertulisnya juga sudah disiapkan untuk saya. Begitu saya menemukan produk yang saya sukai, cukup satu klik impor langsung masuk ke toko, dan tampilannya sudah otomatis menyesuaikan dengan *template* yang baru saja kita bangun menggunakan Claude.

Selain itu, jika ada produk yang ingin saya jual di toko tetapi belum tersedia di dalam *marketplace*, ada pula opsi **Sourcing Request**. Dengan fitur ini, saya cukup memberi tahu AutoDS barang apa yang sedang saya cari, lalu tim mereka akan turun tangan mencarikan pemasoknya—biasanya dengan harga yang lebih baik dan pengiriman lebih cepat dibandingkan jika saya mencarinya sendiri.

Bahkan, Anda sebenarnya tidak perlu meninggalkan Claude untuk melakukan semua ini, karena AutoDS kini terhubung langsung di dalam Claude. Anda tinggal meminta Claude mencari produk pemenang (*winning products*) untuk Anda, dan Claude akan menarik hasilnya langsung dari AutoDS tanpa Anda perlu membuka tab baru. Alat yang sama yang kita gunakan sepanjang panduan ini kini juga bisa dipakai untuk mencarikan produk bagi kita. Ini benar-benar revolusioner.

### Menguji Otomatisasi Pesanan Secara Nyata

Namun, ujian yang sesungguhnya adalah apa yang terjadi setelah seseorang benar-benar membeli sesuatu. Jadi, saya akan melakukan pemesanan di toko tersebut layaknya seorang pelanggan sungguhan. Saya memilih satu produk yang terlihat menarik, menuju *checkout*, dan membelinya.

Perhatikan apa yang terjadi: pesanan tersebut langsung muncul di dalam AutoDS dan dikirim langsung ke pemasok secara otomatis. Anda tidak perlu menyalin detail pesanan ke situs web pemasok, tidak perlu memasukkan alamat pelanggan secara manual, atau melakukan pekerjaan manual semacam itu—semuanya sudah dikerjakan secara otomatis untuk Anda.

Itulah hasilnya. Kita baru saja meluncurkan sebuah toko sungguhan dalam hitungan menit, bukan berminggu-minggu, dan tampilannya luar biasa. Kita menggunakan Claude untuk mengubahnya dari toko yang terlihat seperti kebanyakan toko buatan AI lainnya menjadi sesuatu yang benar-benar terlihat kustom. Sementara di sisi *back end*, setiap pesanan yang masuk langsung diproses pengadaan dan pengirimannya secara otomatis melalui AutoDS tanpa Anda harus duduk di depan layar memprosesnya satu per satu secara manual.

Jika Anda serius ingin memulai bisnis seperti ini sendiri, jangan terlalu banyak berpikir (*overthinking*). Langsung saja bangun tokonya, aktifkan satu produk terlebih dahulu, lalu kembangkan dari sana. Anda akan belajar jauh lebih banyak dalam satu akhir pekan saat benar-benar mempraktikkannya dibandingkan dengan menonton 10 video lagi seperti ini.

Jika panduan ini bermanfaat bagi Anda, silakan tekan tombol *like* di bawah karena hal itu sungguh membantu video ini menjangkau lebih banyak orang. Beri tahu saya di kolom komentar apa yang sedang Anda bangun atau jika Anda mengalami kendala di bagian mana pun, saya akan dengan senang hati membantu. Jangan lupa untuk *subscribe* untuk video-video lainnya seputar membangun dan menjalankan bisnis *online*. Terima kasih banyak sudah menyimak, saya sangat menghargainya, dan seperti biasa, sampai jumpa lagi di video berikutnya. Jaga diri baik-baik.
