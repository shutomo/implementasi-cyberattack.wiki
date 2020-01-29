### Pengertian NMap
Nmap ("Network Mapper") adalah utilitas (lisensi) sumber gratis dan terbuka untuk penemuan jaringan dan audit keamanan. Banyak sistem dan administrator jaringan juga merasa berguna untuk tugas-tugas seperti inventaris jaringan, mengelola jadwal peningkatan layanan, dan memantau waktu aktif host atau layanan. Nmap menggunakan paket IP mentah dengan cara baru untuk menentukan host apa yang tersedia di jaringan, layanan apa (nama aplikasi dan versi) yang ditawarkan host tersebut, sistem operasi apa (dan versi OS) yang mereka jalankan, jenis paket filter / firewall apa sedang digunakan, dan puluhan karakteristik lainnya. Itu dirancang untuk secara cepat memindai jaringan besar, tetapi berfungsi dengan baik terhadap host tunggal. Nmap berjalan pada semua sistem operasi komputer utama, dan paket-paket biner resmi tersedia untuk Linux, Windows, dan Mac OS X. Selain garis perintah klasik yang dapat dieksekusi Nmap, paket Nmap mencakup GUI canggih dan penampil hasil (Zenmap), sebuah transfer data yang fleksibel, pengalihan, dan alat debugging (Ncat), sebuah utilitas untuk membandingkan hasil pemindaian (Ndiff), dan sebuah generasi paket dan alat analisis respons (Nping).


***

### Melakukan Percobaan Penyerangan
Pertama-tama, kita buka putty untuk mendeteksi penyerangan, lalu masukan IP 139.180.219.239 pada kolom **Host Name (or IP address)**,

Kedua, lakukan login,

Ketiga, ketikan `nmap` pada terminal linux untuk memastikan NMap terinstal dengan baik,

Keempat, langsung melakukan penyerangan `nmap –sS –v –n –A 139.180.219.239`,

Kelima, Melihat log hasil penyerangan dengan mengetikan `tail –f /var/log/suricata/fast.log`

Selesai