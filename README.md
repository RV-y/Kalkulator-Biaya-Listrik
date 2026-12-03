# KALKULATOR BIAYA LISTRIK
Program Java sederhana untuk menghitung estimasi konsumsi energi dan biaya listrik perangkat elektronik rumah tangga berdasarkan daya, waktu pemakaian, jumlah perangkat, dan tarif listrik.
# Studi Kasus

Penggunaan perangkat elektronik dalam kehidupan rumah tangga membutuhkan energi listrik yang berbeda-beda, tergantung pada daya perangkat, lama pemakaian, dan jumlah perangkat yang digunakan. Banyak pengguna listrik belum mengetahui secara pasti berapa besar energi yang dikonsumsi oleh perangkat elektronik serta perkiraan biaya yang harus dikeluarkan setiap bulannya.

Sebagai contoh, sebuah rumah menggunakan beberapa perangkat elektronik seperti lampu LED, televisi, kipas angin, dan laptop. Setiap perangkat memiliki daya dan waktu penggunaan yang berbeda. Untuk mengetahui total konsumsi energi dan perkiraan biaya listrik, diperlukan perhitungan berdasarkan daya perangkat, waktu pemakaian, jumlah perangkat, dan tarif listrik.

Berdasarkan permasalahan tersebut, dibuat program Kalkulator Biaya Listrik Rumah Tangga menggunakan bahasa pemrograman Java. Program ini memungkinkan pengguna memasukkan data setiap perangkat elektronik, kemudian sistem menghitung konsumsi energi dalam satuan kilowatt-hour (kWh) dan estimasi biaya listrik. Hasil dari setiap perhitungan akan dijumlahkan sehingga pengguna dapat mengetahui total konsumsi energi dan perkiraan biaya listrik selama periode penggunaan.

# Latar Belakang

Energi listrik merupakan salah satu kebutuhan penting dalam kehidupan sehari-hari. Hampir seluruh aktivitas rumah tangga memanfaatkan energi listrik melalui berbagai perangkat elektronik, seperti lampu, televisi, kipas angin, kulkas, dan peralatan lainnya. Penggunaan perangkat tersebut tentunya membutuhkan energi listrik dengan jumlah yang berbeda-beda sesuai dengan daya dan lama pemakaiannya.

Besarnya penggunaan energi listrik dapat memengaruhi biaya yang harus dibayarkan oleh pelanggan. Namun, tidak semua pengguna mengetahui cara menghitung konsumsi energi listrik dan memperkirakan biaya pemakaiannya secara mandiri. Oleh karena itu, diperlukan suatu cara yang dapat membantu proses perhitungan agar lebih mudah, cepat, dan terstruktur.

Perkembangan teknologi pemrograman dapat dimanfaatkan untuk membuat sebuah aplikasi sederhana yang membantu menyelesaikan permasalahan tersebut. Salah satunya adalah menggunakan bahasa pemrograman Java untuk membangun program Kalkulator Biaya Listrik Rumah Tangga. Program ini dirancang agar pengguna dapat memasukkan data perangkat elektronik, seperti daya, lama pemakaian, jumlah perangkat, dan jumlah hari penggunaan.

Melalui program ini, perhitungan konsumsi energi listrik dan estimasi biaya dapat dilakukan secara otomatis menggunakan rumus yang telah ditentukan. Selain membantu pengguna memahami penggunaan energi listrik, pembuatan program ini juga menjadi penerapan konsep dasar pemrograman Java, seperti variabel, input dan output, operator aritmatika, percabangan, serta perulangan dalam menyelesaikan permasalahan sederhana di bidang Teknik Elektro.

# Algoritma Program Kalkulator Biaya Listrik
1. Mulai

2. Inisialisasi variabel:
    - Tarif listrik = Rp1.444,70/kWh.
    - Total energi = 0.
    - Total biaya = 0.
3. Tampilkan menu utama:
    - Menu 1: Hitung Biaya Listrik.
    - Menu 2: Informasi Rumus.
    - Menu 3: Keluar.
4. Masukkan pilihan menu dari pengguna.

5. Periksa pilihan menu:

    - Jika memilih menu 1:
        1. Masukkan nama perangkat elektronik.
        2. Masukkan daya perangkat dalam Watt.
        3. Masukkan lama pemakaian per hari dalam jam.
        4. Masukkan jumlah perangkat.
        5. Masukkan jumlah hari penggunaan.
        6. Periksa apakah data yang dimasukkan valid.
        7. Jika tidak valid, tampilkan pesan kesalahan.
        8. Jika valid, hitung energi listrik menggunakan rumus:
           E = (P x t x n x h) / 1000

        9. Hitung biaya listrik:
            B = E x Tarif

        10. Tambahkan energi dan biaya ke total keseluruhan.
        11. Tampilkan hasil perhitungan.
    - Jika memilih menu 2:
        1. Tampilkan informasi rumus energi listrik.
        2. Tampilkan rumus perhitungan biaya listrik.
    - Jika memilih menu 3:
        1. Tampilkan total energi listrik.
        2. Tampilkan total biaya listrik.
        3. Akhiri program.
    - Jika memilih menu selain 1, 2, dan 3:
        1. Tampilkan pesan bahwa pilihan tidak tersedia.
6. Ulangi tampilan menu selama pengguna belum memilih menu keluar.

7. Selesai.

<img width="3460" height="6772" alt="image" src="https://github.com/user-attachments/assets/0e7e64d5-978b-40f0-908e-63d9c17b08d2" />

