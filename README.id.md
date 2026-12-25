# Smart Farm

[English](README.md) | **Bahasa Indonesia**

Smart Farm adalah aplikasi Android berbasis Flutter yang membantu petani membaca kondisi lahannya. Aplikasi ini menampilkan suhu, kelembapan tanah, dan cahaya dari kotak sensor secara langsung, menggambar riwayatnya, dan memberi tahu dengan bahasa sederhana saat ada yang perlu diperhatikan.

Aplikasi ini saya buat untuk tugas akhir di Universitas Islam Indonesia. Sepuluh petani mencobanya, dan skornya 86 dari 100 pada System Usability Scale. Penelitiannya terbit di [International Journal of Informatics and Computation](https://ijicom.respati.ac.id/index.php/ijicom/article/view/173) pada Maret 2026.

<p align="center">
  <img src="docs/images/field.webp" width="720" alt="Aplikasi di HP di samping kotak sensor putih di sawah, menampilkan suhu udara 35,2 °C">
</p>

## Fungsi aplikasi

- **Data langsung.** Suhu dan kelembapan udara, kelembapan tanah, dan cahaya. Angkanya berubah saat data di database berubah.
- **Riwayat.** Selama terbuka, aplikasi menyimpan data sekali setiap menit dan menampilkan suhu, kelembapan tanah, dan cahaya sebagai grafik garis.
- **Tips.** Sebuah kartu mengubah angka menjadi kalimat, misalnya tanah kering dan perlu disiram.
- **Peringatan.** Nilai di luar batas aman masuk ke daftar di dalam aplikasi, dan jumlahnya terlihat di beranda.
- **Prediksi lima hari.** Suhu dan kelembapan tanah untuk setiap hari.
- **Sakelar sensor.** Setiap sensor bisa dimatikan lewat aplikasi. Beranda lalu menandainya mati dan tidak menampilkan nilainya.

Tampilan aplikasinya berbahasa Indonesia.

<p align="center">
  <img src="docs/images/home.webp" width="280" align="top" hspace="8" vspace="8" alt="Beranda dengan kartu tips berisi suhu, kelembapan tanah, dan cahaya, serta kalimat bahwa semua kondisi normal dan stabil">
  <img src="docs/images/forecast.webp" width="280" align="top" hspace="8" vspace="8" alt="Prediksi lima hari dengan nilai suhu dan kelembapan tanah untuk setiap hari">
</p>

<p align="center">Beranda dengan kartu tips, dan prediksi lima hari. Keduanya dari Desember 2025.</p>

## Cara kerja

1. Kotak sensor menulis data terbarunya ke Firebase Realtime Database.
2. Aplikasi memantau data itu, lalu memperbarui angka, grafik, dan kartu tips.
3. Setiap data baru dibandingkan dengan batas di bawah ini. Kalau nilainya di luar batas, aplikasi menyimpan peringatan.

| Data | Terlalu rendah | Terlalu tinggi |
| --- | --- | --- |
| Suhu udara | di bawah 20 °C | di atas 35 °C |
| Kelembapan tanah | di bawah 30% | di atas 80% |
| Cahaya | di bawah 5.000 lux | di atas 50.000 lux |

Kartu tips juga memakai aturan tetap, bukan model yang dilatih. Tipsnya ada untuk tanah kering, udara panas, serta cahaya yang terlalu lemah atau terlalu kuat. Udara dingin dan tanah yang sangat basah memunculkan peringatan, tetapi belum ada tipsnya.

Data terbaru disimpan di `SmartFarm/Data_Terbaru` dan dipakai bersama oleh semua akun. Sisanya disimpan per akun, di bawah `SmartFarm/User/<id>`:

| Node | Isi |
| --- | --- |
| `History` | Data tersimpan untuk grafik |
| `Notifikasi` | Peringatan |
| `Sensor_Control` | Sensor mana yang menyala |
| `Forecast` | Prediksi lima hari. Aplikasi hanya membacanya |

Dibuat dengan Flutter dan Dart, Firebase Realtime Database, [fl_chart](https://pub.dev/packages/fl_chart) untuk grafik, dan [video_player](https://pub.dev/packages/video_player) untuk klip di beranda.

## Menjalankan aplikasi

Yang dibutuhkan: Flutter 3.35 atau lebih baru, Android SDK dengan HP atau emulator, dan project Firebase Anda sendiri.

1. Ambil kode dan paketnya.

   ```sh
   git clone https://github.com/nrandran/smartfarm1.git
   cd smartfarm1
   flutter pub get
   ```

2. Di [Firebase console](https://console.firebase.google.com/), buat project, lalu buat Realtime Database. Test mode cukup untuk mencoba, tetapi siapa pun bisa membaca dan mengubah datanya, jadi pakai data buatan saja.

3. Tambahkan aplikasi Android dengan nama paket `com.example.app_smart_farm`. Unduh berkas `google-services.json` dan pakai untuk mengganti berkas yang ada di `android/app/`, karena berkas itu milik project aslinya.

4. Tanpa kotak sensor, beri aplikasi data untuk ditampilkan. Simpan contoh ini sebagai berkas `.json`, lalu impor di tab Data pada database.

   ```json
   {
     "SmartFarm": {
       "Data_Terbaru": {
         "suhu": 36.5,
         "suhu_status": "Panas",
         "kelembapan_udara": 62,
         "persentase_kelembapan_tanah": 25,
         "kelembapan_tanah_status": "Kering",
         "intensitas_cahaya": 12000,
         "intensitas_cahaya_status": "Normal",
         "waktu": "2026-01-08 12:00:00"
       }
     }
   }
   ```

   Pada contoh ini tanahnya kering dan udaranya panas, jadi aplikasi menampilkan tips dan menambah peringatan.

5. Jalankan aplikasi, lalu buat akun di layar pertama.

   ```sh
   flutter run
   ```

Kartu prediksi menampilkan keterangan belum tersedia sampai ada data prediksi di database.

## Struktur folder

```text
lib/
  main.dart                            awal aplikasi dan layar sambutan
  daftar_page.dart                     pendaftaran
  LoginPage.dart                       login
  HomePage.dart                        data, grafik, riwayat, prediksi
  AITipsCard.dart                      tips berbasis aturan
  NotificationPage.dart                daftar peringatan
  DeviceControlPage.dart               sakelar sensor
  ProfilPage.dart                      profil dan keluar
  data_logger_service.dart             tidak dipakai aplikasi
  services/notification_service.dart   batas dan peringatan
assets/                                gambar, ikon, dan klip beranda
android/                               project Android
test/                                  satu widget test untuk layar sambutan
```

## Penelitiannya

Saya mulai dengan wawancara untuk mengetahui apa yang perlu dilihat petani di lahan. Suhu, kelembapan, dan peringatan kondisi ekstrem ada di urutan pertama. Aplikasinya lalu berkembang dengan metode prototyping: buat satu versi, biarkan petani mencobanya, lalu perbaiki.

- **Black box testing.** Kelima fitur utama lulus: pendaftaran, login, pemantauan, penyimpanan data dan grafik, serta notifikasi.
- **Kemudahan pakai.** Sepuluh petani berusia 23 sampai 70 tahun, dari beberapa desa, mencoba fitur utamanya dan mengisi System Usability Scale. Skornya 86. Rata-rata umumnya 68.

> Adhi, N. S., dan Irianto, K. D. (2026). Evaluation of Smart Agriculture Prototype using SUS Method. *International Journal of Informatics and Computation*, 8(1), 209–218. [Baca artikelnya](https://ijicom.respati.ac.id/index.php/ijicom/article/view/173)

## Keterbatasan

- Sepuluh orang adalah kelompok kecil, dan yang diukur adalah kemudahan pemakaian, bukan pengaruhnya pada hasil panen.
- Semua akun membaca kotak sensor yang sama.
- Peringatan hanya muncul di dalam aplikasi selama aplikasi berjalan. Tidak ada push notification.
- Program pada kotak sensor dan perhitungan prediksinya tidak ada di repo ini.
- Hanya Android yang sudah disiapkan. iOS, web, dan desktop belum punya konfigurasi Firebase.
- Ini prototipe penelitian dan belum diperkuat untuk dirilis ke publik.

## Pembuat

Nurandra Satya Adhi. Riset, desain, aplikasi, dan pengujiannya saya kerjakan sendiri, dengan bimbingan Kurniawan D. Irianto. Karya saya yang lain ada di [portofolio saya](https://portofolio-nurandra-satya-adhi.vercel.app).
