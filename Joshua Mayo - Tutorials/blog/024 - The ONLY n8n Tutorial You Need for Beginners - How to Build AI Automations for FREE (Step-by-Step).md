---
index: 24
title: "The ONLY n8n Tutorial You Need for Beginners | How to Build AI Automations for FREE (Step-by-Step)"
video_id: "uK42llzHjmY"
url: "https://www.youtube.com/watch?v=uK42llzHjmY"
channel: "Joshua Mayo"
duration_seconds: 1566
transcript_language: "en"
blog_language: "id"
status: "processed"
---

# Satu-Satunya Tutorial n8n yang Anda Butuhkan untuk Pemula: Cara Membangun Otomatisasi AI Secara Gratis (Langkah demi Langkah)

Ini adalah n8n, dan sejujurnya ini adalah salah satu alat otomatisasi paling kuat yang pernah saya gunakan. Alat ini agak mirip dengan alat seperti Zapier atau IFTTT, kecuali sebenarnya tidak mirip karena jauh lebih kuat dibandingkan alat-alat tersebut. Dan jujur saja, semua kekuatan itu bisa terasa sedikit membuat kewalahan pada awalnya, terutama jika Anda benar-benar baru mengenal otomatisasi.

Itulah mengapa dalam pembahasan ini saya akan menunjukkan secara tepat cara membangun otomatisasi AI Anda sendiri menggunakan n8n, bahkan jika Anda seorang pemula total. Saya akan menunjukkan cara menyiapkan sebuah *workflow* sederhana sekadar untuk mulai mencoba dan memecahkan kebekuan. Tidak ada yang rumit atau berlebihan, hanya sesuatu yang dapat mengajarkan dasar-dasarnya agar Anda benar-benar memahami cara kerja n8n dan mampu membangun otomatisasi untuk diri Anda sendiri dari awal. Saya juga akan menunjukkan cara mendapatkan n8n dengan biaya hampir 80% lebih murah dibandingkan menggunakan server resmi, yaitu dengan melakukan *self-hosting* sendiri. Ini adalah opsi yang bahkan tidak disadari keberadaannya oleh kebanyakan orang.

## Apa Itu n8n dan Contoh Penggunaannya di Dunia Nyata

Pertama-tama, Anda mungkin sudah memiliki gambaran kasar tentang apa itu n8n; kalau tidak, Anda tidak akan sampai di sini. Namun, mari kita luangkan waktu sekitar 15 detik untuk menguraikannya secara cepat dengan istilah yang sangat sederhana. n8n pada dasarnya adalah alat yang mengerjakan berbagai hal untuk Anda secara otomatis. Anda memberitahunya, "Ketika ini terjadi, lakukan itu," dan alat ini akan berjalan di latar belakang sehingga Anda tidak perlu melakukan pekerjaan itu sendiri.

Agar hal ini terasa lebih nyata, izinkan saya memberi beberapa contoh singkat tentang seperti apa penerapannya dalam kehidupan sehari-hari. Ketika seseorang mengisi formulir di situs web Anda, *landing page* Anda, atau di mana pun, n8n dapat langsung menyimpan informasi mereka, memberinya tag, dan mengirimkan pesan tindak lanjut (*follow-up*) yang tepat secara otomatis. Tidak perlu mengurus spreadsheet secara manual, tidak perlu menyalin dan menempel (*copy-paste*), dan tidak perlu khawatir lupa membalas. Otomatisasi menangani semuanya untuk Anda.

Contoh lainnya adalah untuk para kreator. n8n dapat memantau komentar, DM, atau bahkan *mention*, lalu hanya memberi tahu Anda ketika ada sesuatu yang benar-benar penting—misalnya untuk hal-hal seperti pertanyaan dari *brand* terkait kerja sama sponsor (*sponsorship deals*) atau pesan dengan niat tinggi (*high-intent messages*). Dan ini bagian yang benar-benar keren: berdasarkan konteks pesannya, Anda bahkan bisa membuatnya mengirimkan email tindak lanjut otomatis untuk Anda.

Anda juga dapat menggunakan n8n sebagai asisten harian. Alat ini bisa mengambil pembaruan dari YouTube, Reddit, atau situs berita, merangkum semuanya menggunakan AI, lalu mengirimkan ringkasan harian (*daily digest*) yang rapi langsung ke email Anda, daripada Anda harus memeriksa 50 tab berbeda untuk mencari informasi.

Contoh-contoh tersebut benar-benar baru menyentuh permukaannya saja. Tujuan saya di sini adalah menunjukkan secara tepat cara menyiapkan otomatisasi Anda sendiri agar Anda bisa menyesuaikan n8n sesuai dengan apa pun yang Anda butuhkan. Jadi, dengan semua pengantar tersebut, mari kita langsung mulai.

## Cara Mendapatkan n8n Hampir 80% Lebih Murah dengan Self-Hosting

n8n sepenuhnya bersifat *open source*, yang berarti 100% gratis untuk digunakan. Namun, Anda tetap membutuhkan tempat untuk melakukan *hosting* agar n8n dapat berjalan 24/7. Masalahnya, ketika Anda membuka situs web n8n lalu mengklik bagian harga (*pricing*), Anda akan melihat bahwa paket-paketnya menurut saya agak sedikit mahal. Dan hal yang tidak disadari kebanyakan orang adalah Anda sebenarnya tidak harus menggunakan paket *hosting* resmi dari n8n sama sekali.

Saya akan menunjukkan cara mendapatkan n8n dengan harga hampir 80% lebih murah hanya dengan melakukan *self-hosting* sendiri. Kedengarannya memang rumit, tetapi secara harfiah sama mudahnya dengan memilih salah satu paket resmi mereka.

Jika Anda mengklik tautan yang ada di bawah pada deskripsi video, Anda akan diarahkan ke halaman *landing page* khusus tersebut. Dari halaman itu, Anda bisa menyiapkan sebuah server pribadi kecil yang menjalankan n8n dengan biaya jauh lebih murah. Anda hanya perlu memastikan bahwa Anda menggunakan tautan tersebut agar langsung mendarat di halaman yang tepat.

Setelah berada di halaman tersebut, silakan klik **Choose your plan**. Anda akan melihat beberapa pilihan berbeda muncul di sana. Bagi kebanyakan orang, Anda tidak membutuhkan sesuatu yang berlebihan, jadi saya merekomendasikan memilih paket **KVM 1** atau **KVM 2**. Keduanya sama-sama bagus. Paket ini pada dasarnya adalah komputer cloud virtual Anda sendiri yang berjalan 24/7 untuk Anda.

Untuk panduan ini, saya akan memilih **KVM 2** hanya karena paket ini memberi sedikit lebih banyak tenaga. Namun sekali lagi, Anda tidak perlu terlalu memusingkan bagian ini. Alasan utama kita melakukannya adalah karena kita akan melakukan *self-hosting* n8n di VPS ini. Dengan melakukannya, kita akan menghemat sangat banyak uang dalam jangka panjang dibandingkan harus membayar paket penyimpanan cloud resmi n8n setiap bulan, yang saya kira paket terendahnya sekitar $24 per bulan atau semacamnya.

Omong-omong, inilah persis yang saya lakukan untuk bisnis saya sendiri. Saya menjalankan semua otomatisasi saya melalui server saya sendiri di Hostinger, dan saya menyiapkannya dengan cara yang persis sama seperti yang saya tunjukkan sekarang. Sejauh ini, pengalaman saya menggunakan Hostinger dan menempuh jalur ini sungguh sangat memuaskan.

Untuk periode penagihan (*billing period*), saya menyarankan memilih setidaknya paket 12 bulan atau bahkan 24 bulan. Memilih periode yang lebih panjang akan mengunci tarif rendah tersebut untuk Anda. Anda bisa melihat bahwa dengan mengambil paket yang lebih panjang, harga per bulannya turun drastis—terutama jika dibandingkan dengan beberapa paket *hosting* n8n di situs resmi mereka yang biayanya cepat sekali menjadi sangat mahal. Dengan jalur ini, Anda akan menghemat sangat banyak uang.

Saya hampir lupa menyebutkan, sebelum Anda melakukan *checkout*, ada opsi kecil untuk menambahkan kode kupon. Klik opsi tersebut lalu masukkan **JoshuaMayo**—yang merupakan nama saya, tanpa spasi—ke dalam kolom tersebut, kemudian klik **Apply**. Kode itu akan memotong harganya lebih besar lagi. Jadi jangan lupa gunakan kode tersebut karena itu benar-benar penghematan gratis. Setelah itu, cukup klik **Continue**, isi informasi penagihan Anda, masukkan detail pembayaran Anda, lalu selesaikan proses *checkout*.

## Menyiapkan Server dan Akun n8n di Hostinger

Sekarang, setelah Anda masuk ke dalam dashboard Hostinger Anda, inilah langkah yang perlu kita lakukan. Jika Anda menggunakan tautan yang saya berikan di deskripsi, n8n seharusnya sudah terpasang sebagai template. Namun, sekadar berjaga-jaga jika karena suatu alasan belum terpasang, saya akan menunjukkan tempat untuk mengeceknya dan cara menyiapkannya sendiri jika belum tersedia untuk Anda.

Buka pengaturan VPS Anda, lalu cari bagian sistem operasi (*operating system*) atau aplikasi (*application*). Di bagian ini, Anda seharusnya melihat n8n tercantum di sana. Jika tidak melihatnya, Anda selalu bisa mencarinya, memilih n8n setelah hasil pencarian muncul, lalu menerapkannya sebagai template Anda. Proses instalasinya akan memakan waktu beberapa menit, dan setelah itu semuanya siap.

Begitu terpasang, klik **Manage app**, dan itu akan membuka halaman pengaturan n8n Anda. Jangan khawatir, kita hampir selesai dengan bagian pengaturan yang membosankan ini, dan setelah itu kita bisa masuk ke bagian yang seru, yaitu benar-benar membuat otomatisasi.

Dari sini, kita hanya perlu membuat akun pemilik (*owner account*) Anda. Masukkan email Anda, klik **Next**, lalu Anda dapat melewati semua pertanyaan tambahan yang muncul di sana.

Selanjutnya, untuk membuka semua fitur berbayar penuh n8n secara gratis, Anda perlu mengambil kunci lisensi gratis (*free license key*). Caranya, masukkan email Anda di kolom yang tersedia, klik **Send me a free license key**, lalu buka dan periksa kotak masuk email Anda untuk menemukan kunci lisensi tersebut. Setelah mendapatkan kuncinya, salin, kembali ke halaman n8n, lalu klik **Enter activation key**, tempelkan kunci tersebut, dan aktifkan.

Selesai. Server n8n Anda kini resmi terpasang dan berjalan di komputer virtual pribadi Anda sendiri di cloud, sementara Anda membayar jauh lebih murah dibandingkan paket standar n8n.

## Istilah Penting yang Wajib Dipahami di n8n

Sekarang kita sudah berada di dalam n8n, saatnya masuk ke bagian yang menyenangkan. Namun sebelum itu, izinkan saya memberi Anda tur singkat mengenai n8n, baru setelah itu kita mulai membangun otomatisasi pertama Anda bersama-sama.

Sebelum kita bahkan mulai mengklik berbagai menu, saya ingin terlebih dahulu mendefinisikan beberapa kata kunci penting yang akan terus-menerus Anda dengar saat bekerja di dalam n8n. Kata-kata ini adalah fondasi dari cara kerja n8n. Jika Anda bisa memahami artinya, alat ini akan menjadi jauh lebih mudah dipahami dan Anda tidak akan merasa terlalu kewalahan.

- **Workflow:** Kata pertama yang akan sangat sering Anda dengar adalah *workflow*. *Workflow* pada dasarnya adalah otomatisasi Anda—hal yang Anda bangun. Itu adalah keseluruhan proses "ketika ini terjadi, lakukan itu". Itulah *workflow* Anda. Jadi, *workflow* pada dasarnya adalah otomatisasi itu sendiri yang Anda bangun.
- **Node:** Berikutnya adalah kata *node*. *Node* hanyalah satu langkah di dalam keseluruhan *workflow* Anda. Bayangkan *workflow* Anda adalah sebuah rantai secara keseluruhan, dan *node* hanyalah satu mata rantai di dalam rantai tersebut. Satu tindakan, satu pemicu, atau satu keputusan—itulah yang dimaksud dengan *node*.
- **Trigger:** Kemudian ada kata *trigger*. *Trigger* adalah sesuatu yang memulai *workflow* Anda. Ini adalah satu peristiwa yang memicu seluruh otomatisasi untuk mulai berjalan. Sebagai contoh, jika seseorang mengisi formulir di *landing page* Anda atau seseorang mengirimi Anda pesan di Instagram, atau apa pun itu, hal-hal tersebut adalah contoh *trigger*. Dan *trigger* itulah yang memulai otomatisasi. Sesuatu terjadi, lalu n8n berkata, "Oke, *trigger* itu baru saja terjadi. Mulai otomatisasinya."
- **Credentials:** Lalu kita punya kata *credentials*. *Credentials* adalah cara n8n terhubung ke alat-alat lain agar Anda bisa mengotomatiskan alat-alat tersebut. Katakanlah misalnya Anda ingin n8n berbicara dengan Gmail untuk membantu Anda mengirim email otomatis, atau Google Sheets, Notion, OpenAI, Slack, Discord, atau apa pun yang ingin Anda hubungkan. Agar koneksi ini bekerja, Anda harus menghubungkan akun Anda—biasanya cukup satu kali—dan koneksi itulah yang disebut *credential*.
- **Filter:** Selanjutnya adalah kata *filter*. *Filter* pada dasarnya seperti sebuah pos pemeriksaan (*checkpoint*). Ini adalah cara Anda memberi tahu n8n, "Hanya lanjutkan otomatisasi ini jika syarat ini benar." Jadi, jika email orang tersebut mengandung kata tertentu, lanjutkan otomatisasinya. Jika kolom formulir bertuliskan *student*, hentikan otomatisasinya. Pada dasarnya, *filter* adalah cara Anda mencegah otomatisasi melakukan hal-hal konyol yang berpotensi menimbulkan masalah bagi Anda.
- **Switch:** Kemudian ada kata *switch*. *Switch* pada dasarnya seperti persimpangan jalan. Fitur ini memungkinkan Anda mengarahkan *workflow* ke jalur yang berbeda-beda tergantung pada isi datanya. Jadi, satu jalur mungkin untuk pelanggan. Jalur lain mungkin jika mereka baru sekadar prospek (*lead*)—belum menjadi pelanggan penuh, hanya prospek. Jalur lainnya lagi mungkin untuk pelanggan yang meminta pengembalian dana (*refund*), dan hal-hal semacam itu. Jadi, *switch* sederhananya adalah cara otomatisasi memutuskan tindakan apa yang harus diambil selanjutnya berdasarkan apa yang dikatakan oleh data.
- **Executions:** Terakhir yang perlu saya sebutkan adalah *executions*. *Executions* pada dasarnya adalah riwayat dari *workflow*. Ini adalah catatan (*log*) dari setiap kali *workflow* Anda dijalankan, apa yang terjadi, dan apakah prosesnya berhasil atau gagal. Di sinilah tempat yang Anda tuju ketika sesuatu rusak dan Anda bertanya-tanya, "Mengapa ini tidak melakukan apa yang saya perintahkan?" Anda bisa membuka *executions* dan memeriksanya untuk melihat bagian mana yang rusak, lalu Anda bisa mengetahui cara memperbaikinya.

## Tur Singkat Dashboard n8n dan Cara Menggunakan Template

Setelah semua istilah dasar itu selesai dibahas, mari kita lakukan tur singkat di dalam n8n. Jika Anda melihat ke panel sebelah kiri, Anda akan melihat bagian bernama **Workflows**. Ini pada dasarnya adalah markas utama (*home base*) Anda. Setiap otomatisasi yang Anda bangun akan tersimpan di sini, di dalam *Workflows*. Jadi, saat Anda mulai membuat berbagai *workflow*, semuanya akan muncul di daftar ini.

Tepat di bawahnya, Anda akan melihat **Credentials**. Seperti yang saya jelaskan sebelumnya, *credentials* adalah tempat Anda menghubungkan n8n ke semua aplikasi lain yang Anda gunakan. Jadi, di sinilah Anda menghubungkan hal-hal seperti akun Google, Gmail, Google Sheets, Notion, akun login media sosial Anda, dan sebagainya.

Lalu di bawahnya lagi, Anda akan melihat **Executions**. Saat ini Anda belum akan melihat apa pun di sana karena ini adalah instalasi yang masih baru—n8n yang benar-benar segar. Namun, begitu Anda mulai menjalankan *workflow*, setiap kali prosesnya berjalan akan tercatat di sini. Sejujurnya ini adalah salah satu bagian terbaik dari n8n, karena ketika terjadi kesalahan, Anda benar-benar bisa melihat di mana letak kerusakannya dan bagaimana cara memperbaikinya.

Sekarang, sebelum kita benar-benar membangun otomatisasi sepenuhnya dari awal, saya ingin menunjukkan sesuatu yang dapat menghemat sangat banyak waktu Anda di masa depan. Salah satu alasan orang merasa begitu kewalahan dengan n8n adalah karena mereka mengira harus membangun segalanya secara manual dari nol. Padahal tidak perlu begitu, karena n8n memiliki **Templates**, yang pada dasarnya adalah otomatisasi siap pakai yang bisa Anda salin dan tempelkan ke akun Anda.

Jika Anda membuka situs web n8n lalu masuk ke bagian **Templates**, Anda akan melihat perpustakaan besar berisi berbagai *workflow* yang sudah dibuat oleh orang lain. Beberapa *workflow* ini sangat canggih, seperti generator video pendek AI (*AI short-form video generators*), *content pipelines*, sistem pengelolaan prospek (*lead systems*), dan segala macam hal keren lainnya.

Bagian paling kerennya adalah Anda bisa mengklik **Use workflow**, menyalin template tersebut, kembali ke dashboard n8n Anda, membuat *workflow* baru, lalu langsung menempelkannya di sana. Seketika itu juga, Anda sudah memiliki otomatisasi lengkap yang siap dikonfigurasi. Sebagian besar template bahkan dilengkapi panduan singkat yang memberi tahu secara persis kredensial apa yang dibutuhkan, *API key* apa yang diperlukan, serta bagian apa yang perlu diubah agar benar-benar berfungsi. Ini benar-benar luar biasa keren.

Jadi, rekomendasi saya adalah demikian: ya, pelajari dasar-dasar n8n dengan membangun sesuatu yang sederhana sendiri, yang akan segera kita lakukan. Namun begitu Anda memahami apa yang sedang Anda lihat dan bagaimana cara kerja n8n, template adalah cara tercepat untuk naik level, karena Anda pada dasarnya bisa membongkar dan mempelajari cara orang lain membangun sistem mereka (*reverse engineer*), lalu menyesuaikannya agar cocok dengan kebutuhan Anda.

## Membangun Workflow Pertama Anda Langkah demi Langkah

Dengan semua pengantar tersebut, akhirnya mari kita mulai membangun *workflow* pertama Anda bersama-sama langkah demi langkah. Sekadar menyamakan ekspektasi di sini, *workflow* pertama ini memang sengaja dibuat sederhana. Kita membuatnya sederhana dengan sengaja. Kita tidak sedang mencoba membangun agen AI canggih yang langsung menjalankan seluruh bisnis Anda sejak awal. Anda bisa mencapai tahap itu jika mau, tetapi untuk saat ini kita hanya akan membangun *workflow* pemula yang mengajarkan semua dasar-dasar penting kepada Anda.

Sejujurnya, saya sangat mendorong Anda untuk ikut mempraktikkan langsung bersama saya saat saya membangun *workflow* ini—bangun bersama saya. Pasalnya, ada banyak sekali langkah kecil, dan hampir tidak mungkin Anda bisa mengingat setiap langkahnya kecuali Anda juga mempraktikkannya sendiri.

Inilah *workflow* persis yang akan kita bangun. Sederhana saja: seseorang mengisi formulir, lalu data kiriman formulir tersebut otomatis tersimpan ke dalam Google Sheets. Kemudian, tergantung pada apa yang mereka pilih di formulir Anda, n8n akan mengirimkan email spesifik kepada mereka berdasarkan pilihan tersebut. Kedengarannya mungkin sangat mendasar, tetapi ini adalah *workflow* awal yang sempurna karena mengajarkan seluruh dasar n8n—hal-hal seperti *trigger*, data, *filter*, *route* (jalur), dan *action* (tindakan)—semuanya sekaligus. Jadi, mari kita mulai.

Kembali ke tab **Workflows** Anda lalu klik **Create workflow**. Sekarang Anda akan melihat kanvas pembuat *workflow* yang masih kosong, dan hal pertama yang perlu kita lakukan adalah menambahkan *trigger*. Klik tombol plus (**+**) untuk *trigger*, lalu pilih **On form submission**.

Sekarang kita akan membuat formulir sederhana di dalam n8n. Beri nama formulir tersebut—mari kita namai **test form**. Tidak perlu terlalu memikirkan bagian deskripsinya. Selanjutnya, mari tambahkan beberapa kolom (*fields*):

1. Kolom pertama kita beri nama **first name**, lalu pilih tipe elemen (*element type*) sebagai **text**.
2. Berikutnya adalah **last name**, dan sekali lagi pilih tipe elemennya sebagai **text**.
3. Berikutnya adalah **email**, dan untuk tipe elemennya pilih **email**—cukup jelas dan sederhana.
4. Kemudian, mari tambahkan satu kolom lagi yang nanti bisa kita gunakan untuk menyaring data tergantung pada apa yang mereka masukkan. Tambahkan kolom lain bernama **occupation** (pekerjaan), tetapi alih-alih menjadikannya *text*, ubah tipe elemennya menjadi **drop-down**. Untuk pilihan *drop-down*-nya, mari kita buat tiga opsi berbeda: **student**, **engineer**, dan **doctor**. Pilihannya memang sangat acak, tetapi ini membuatnya mudah untuk didemonstrasikan dan dipahami.

Sekarang, klik **Test step**. Formulir tersebut akan muncul. Isi formulir dengan data percobaan: masukkan nama depan, nama belakang, email Anda, dan pilih salah satu pekerjaan yang tersedia. Untuk percobaan pertama ini, saya akan memilih **student**, lalu klik **Submit**.

Bagus. Sekarang Anda seharusnya melihat *output* muncul di dalam *node* ini. Di sinilah banyak orang sering merasa bingung, jadi saya ingin Anda memperhatikan dengan sangat saksama.

n8n pada dasarnya meneruskan data dari satu langkah ke langkah berikutnya. Jadi, ketika formulir dikirimkan, misalnya, peristiwa tersebut menciptakan data berdasarkan *trigger* itu. Anda dapat melihat data tersebut dalam beberapa tampilan berbeda:

- **Table**, yang merupakan salah satu cara termudah untuk melihatnya.
- **JSON**, yang terlihat jauh lebih teknis tetapi pada dasarnya hanyalah data mentahnya.
- **Schema**, yang menampilkan struktur datanya.

Sekarang, ada satu trik yang akan membuat hidup Anda jauh lebih mudah saat menguji *workflow*. Apakah Anda melihat ikon **pin** kecil di sini? Saya ingin Anda mengkliknya. Fungsi *pinning* adalah menyimpan data kiriman uji tersebut sehingga saat Anda membangun sisa *workflow*, kita bisa terus mengujinya tanpa harus mengisi dan mengirim ulang formulir setiap kali. Kedengarannya sederhana, tetapi fitur ini menghemat sangat banyak waktu Anda di masa depan ketika membangun *workflow* Anda sendiri. Jadi, *pin* datanya.

## Menghubungkan Formulir ke Google Sheets

Sekarang klik di luar *node* tersebut, lalu kita akan menambahkan langkah berikutnya. Klik ikon plus (**+**) lagi, cari **Google Sheets**, lalu pilih. Tindakan yang ingin kita lakukan adalah **append or update the row** (menambahkan atau memperbarui baris), karena kita ingin setiap kiriman formulir masuk ke spreadsheet Google Sheets ini.

Jika Anda belum pernah menghubungkan Google Sheets sebelumnya, di sinilah Anda akan membuat *credential* pertama Anda. Klik **Create new credential**, hubungkan akun Google Anda, lalu setujui izin aksesnya. Setelah melakukannya sekali, Anda tidak perlu melakukannya lagi.

Sebelum kita memetakan (*map*) data apa pun, buka Google Sheets di tab baru dan buat spreadsheet yang benar-benar baru. Kita cukup memberi spreadsheet tersebut kolom-kolom yang sesuai dengan data yang kita kumpulkan, yaitu **first name**, **last name**, **email**, dan **occupation**, lalu beri nama spreadsheet tersebut sesuatu seperti **test spreadsheet**.

Setelah itu, kembali ke n8n, pilih spreadsheet yang baru saja kita buat, pilih tab sheet yang tepat, lalu Anda akan melihat bagian pemetaan (*mapping*). Bagian ini sebenarnya sangat mudah. Yang perlu Anda lakukan hanyalah menyeret (*drag*) kolom-kolom formulir ke kolom spreadsheet yang sesuai yang baru saja kita buat di Google Sheets. Jadi, *first name* masuk ke *first name*, *last name* masuk ke *last name*, *email* masuk ke *email*, dan seterusnya. Cukup sederhana dan langsung dipahami.

Namun, ada satu pengaturan di sini yang sangat penting. Pada bagian **column to match on**, saya ingin Anda memilih **email**, karena email akan selalu bersifat unik. Tidak mungkin ada dua alamat email yang persis sama, sedangkan bisa saja ada dua nama depan yang sama persis, atau dua nama belakang yang sama persis, atau tentu saja dua pekerjaan yang sama persis. Oleh karena itu, kita ingin memastikan bahwa *column to match on* menggunakan kolom yang selalu unik, dan kita memilih **email** untuk opsi tersebut.

Alasan kita melakukannya adalah jika orang yang sama mengisi formulir lagi di kemudian hari, sistem tidak akan membuat baris duplikat, melainkan hanya memperbarui baris mereka yang sudah ada berdasarkan data pada *column to match on*. Masuk akal, bukan?

Setelah selesai, klik **Test step**. Jika semuanya terhubung dengan benar, Anda akan melihat *workflow* berjalan dengan sukses. Sekarang kembali ke tab Google Sheets di atas dan lakukan *refresh*. Jika Anda menyiapkan semuanya dengan benar, Anda seharusnya melihat data tersebut sudah tersimpan di sana.

Sebenarnya, sampai di sini saja hasilnya sudah sangat kuat. Kita telah membuat otomatisasi sederhana dan ini sendiri sudah luar biasa hebat, karena sekarang setiap kiriman formulir langsung tertata otomatis tanpa Anda harus mengerjakan apa pun secara manual.

## Menambahkan Filter untuk Menyaring Data

Mari kita buat otomatisasi ini menjadi lebih pintar lagi, karena kita bisa terus menambahkan lapisan di atasnya agar semakin kuat. Klik tombol plus (**+**) lagi, cari kata **filter**, lalu tambahkan langkah **Filter**. Di sinilah kita memberi tahu n8n agar hanya melanjutkan proses jika kondisi tertentu terpenuhi.

Di sini, kita akan menyaring keluar (*filter out*) **student**. Anggap saja misalnya pelajar/mahasiswa (*students*) bukanlah target pelanggan kita—mungkin karena mereka belum memiliki banyak uang atau semacamnya—dan kita hanya ingin menargetkan pelanggan yang kita tahu mampu membeli layanan atau produk kita. Karena kita tidak ingin menghubungi *student*, kita hanya ingin melanjutkan *workflow* ini jika *occupation* tidak sama dengan *student*. Jadi, atur kondisinya seperti ini: **occupation is not equal to student**.

Sekarang mari kita uji filter tersebut. Karena sebelumnya kita mengisi formulir sebagai *student*, Anda seharusnya melihat data itu dibuang (*discarded*). Hal tersebut memang persis seperti yang kita inginkan, karena kita tidak ingin menghubungi *student*.

Itu sudah berjalan sesuai rencana, tetapi untuk menunjukkan *workflow* yang benar-benar berlanjut hingga mengirimkan email ke pelanggan atau tindakan berikutnya, kita perlu mengubah data uji kita. Kembali ke *node* *form submission*, lepas pin-nya (*unpin*), lalu uji kembali. Namun kali ini, alih-alih memilih *student*, saya ingin Anda memilih **engineer** lalu klik **Submit**.

Sekarang *pin* data baru tersebut, dan ketika Anda menguji filternya lagi, data itu seharusnya lolos (*pass through*) karena seorang *engineer* bukanlah *student*. Ketika Anda menguji filternya lagi, data itu seharusnya lolos—ingat, karena *engineer* bukan *student*. Kita hanya ingin membuang kiriman dari *student*, tetapi dokter dan *engineer* tidak ingin kita buang, sehingga kita membiarkan keduanya lolos. Anda seharusnya melihat filter bekerja persis seperti itu saat Anda mengujinya.

## Membuat Percabangan dengan Switch dan Mengirim Email Otomatis via Gmail

Sekarang kita akan menambahkan sebuah **Switch**, dan di sinilah segalanya mulai menjadi benar-benar keren. Klik ikon plus (**+**), cari **switch**, lalu tambahkan *node* **Switch**.

Kita akan membuat dua rute berbeda:

- **Rute 1** adalah untuk *engineer*, jadi atur kondisinya menjadi **occupation equals engineer**.
- **Rute 2**, seperti yang mungkin sudah Anda tebak, adalah untuk dokter, jadi atur kondisinya menjadi **occupation equals doctor**.

Sekarang uji langkah tersebut. Karena data yang kita *pin* saat ini adalah *engineer*, alurnya seharusnya langsung masuk ke jalur *engineer*. Fitur ini sangatlah kuat.

Selanjutnya, untuk masing-masing jalur, kita akan mengirimkan email khusus sesuai dengan pekerjaannya. Email yang kita kirimkan ke dokter akan berbeda dari email yang kita kirimkan ke *engineer*, sehingga keduanya menempuh dua jalur yang terpisah.

Pada rute *engineer*, klik ikon plus (**+**), pilih **Gmail**, lalu pilih **Send message**. Jika Anda belum menghubungkan Gmail sebelumnya, Anda akan menghubungkannya menggunakan *credentials* sama seperti yang kita lakukan pada Google Sheets. Sekarang atur agar email dikirim ke alamat email mana pun yang ingin Anda gunakan untuk pengujian. Atur subjeknya (*subject*) menjadi sesuatu seperti **new engineer lead**, lalu untuk isi pesan (*body*), tulis saja kalimat sederhana seperti **you got a new lead**.

Sekarang lakukan hal yang persis sama untuk rute dokter. Cukup duplikasi *node* Gmail tersebut jika Anda ingin menghemat waktu, pindahkan ke rute dokter, lalu ubah subjeknya menjadi **new doctor lead**. Kini kita memiliki dua hasil berbeda tergantung pada siapa yang mengisi formulir tersebut.

Jika Anda ingin membuatnya lebih canggih lagi, Anda sebenarnya bisa menggabungkan (*merge*) kedua jalur tersebut kembali menjadi satu setelahnya, sehingga Anda bisa mengirimkan satu email ringkasan akhir kepada diri Anda sendiri yang menyatakan sesuatu seperti "ada prospek baru yang masuk dan telah diproses". Namun, bahkan tanpa menggabungkan kedua rute tersebut kembali menjadi satu, ini sudah merupakan sebuah otomatisasi yang lengkap.

Alasan saya sangat menyukai *workflow* ini sebagai contoh untuk pemula adalah karena *workflow* ini mengajarkan hampir seluruh hal yang perlu Anda pahami tentang cara kerja n8n: *trigger*, data, *mapping*, *filter*, *route*, *action*, pengujian (*testing*), semuanya tercakup. Begitu Anda memahami ini, Anda dapat membangun otomatisasi yang jauh lebih canggih menggunakan blok penyusun yang persis sama. Itulah hal keren dari n8n.

## Mulai Praktik dan Memanfaatkan Komunitas n8n

Sampai di titik ini, Anda sudah melihat bagaimana cara kerja n8n yang sebenarnya. Dan yang jauh lebih penting, Anda sudah membangun sesuatu yang nyata. Sejujurnya, itulah bagian yang paling sulit: sekadar memulai dan melewati semua tampilan visual di dalam dashboard n8n yang awalnya terlihat menakutkan.

Segala hal setelah ini akan terasa semakin mudah seiring semakin sering Anda menggunakan alat ini. Namun itulah kuncinya: Anda benar-benar harus terjun langsung dan menggunakannya. Anda menjadi mahir dengan cara membangun *workflow*, merusaknya, memperbaikinya, lalu perlahan-lahan membuatnya semakin baik dari waktu ke waktu. Bahkan otomatisasi sederhana seperti yang baru saja kita bangun akan sangat terasa dampaknya dengan cepat begitu Anda mulai memakainya dalam keseharian atau untuk bisnis Anda.

Jadi, jika Anda belum melakukannya, saya sangat mendorong Anda untuk menyiapkan server n8n Anda sendiri secepatnya hari ini. Saya akan mencantumkan tautan di bawah yang membawa Anda ke pengaturan yang persis sama seperti yang saya gunakan untuk bisnis saya. Melakukan *self-hosting* n8n di Hostinger menghemat sangat banyak uang dalam jangka panjang dan memberi Anda kendali penuh atas otomatisasi Anda. Inilah cara persis saya menjalankan *workflow* AI saya sendiri, dan hasilnya sangat stabil (*rock solid*) bagi saya.

Jika suatu saat Anda merasa buntu saat mengerjakan semua ini, Anda tidak sendirian. Ada komunitas n8n yang sangat besar di luar sana. Situs resmi n8n memiliki sangat banyak dokumentasi. Ada forum yang aktif, seperti Reddit dan semacamnya. Ada komunitas Discord yang besar serta banyak contoh kasus penggunaan nyata (*real-world use cases*) yang bisa Anda pelajari, seperti template maupun berbagai video YouTube dan hal-hal serupa.

Anda tidak perlu mengetahui semuanya sejak awal—Anda hanya perlu memulai. Banyaknya hal yang bisa Anda otomatisasi dengan n8n benar-benar luar biasa. Baik untuk menghemat waktu, tetap terorganisasi, maupun sekadar membangun sistem yang lebih cerdas untuk bisnis Anda, alat ini membuka begitu banyak kemungkinan.

Jika pembahasan ini membantu Anda, silakan bagikan kepada seseorang yang penasaran dengan otomatisasi atau AI tetapi belum tahu harus mulai dari mana. Dan jika Anda menginginkan lebih banyak video seperti ini, pastikan untuk menyukai video ini dan berlangganan (*subscribe*) ke kanal ini. Anda luar biasa. Terima kasih banyak sudah menonton—saya sungguh memaksudkannya—dan sampai jumpa lagi segera. Jaga diri Anda.
