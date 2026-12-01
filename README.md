# Jawaban Essay Weekly 7 Koda Batch 10

### 1. Perbedaan Linux Kernel dan Linux Distribution

Linux Kernel adalah inti dari sistem operasi yang bertugas mengatur perangkat keras, memori, proses, dan komunikasi antarperangkat. Sementara itu, Linux Distribution (distro) adalah sistem operasi lengkap yang menggunakan kernel Linux dan dilengkapi aplikasi, package manager, serta konfigurasi. Contoh distro Linux adalah Ubuntu, Debian, Fedora, dan Arch Linux.

### 2. Linux Filesystem Hierarchy Standard (FHS)

FHS adalah standar yang mengatur susunan direktori pada sistem Linux agar file tersimpan secara terstruktur. Contohnya, `/home` digunakan untuk menyimpan file pengguna, `/etc` untuk konfigurasi sistem, `/var` untuk data yang sering berubah seperti log, `/bin` untuk program penting, dan `/tmp` untuk file sementara. Dengan FHS, pengguna lebih mudah memahami dan mengelola file sistem.

### 3. Linux Permission dan Owner

Linux Permission adalah hak akses yang menentukan siapa yang boleh membaca, mengubah, atau menjalankan file. Hak akses terdiri dari read (r), write (w), dan execute (x). Sementara itu, owner adalah pemilik file atau direktori. Hak akses dibagi menjadi user, group, dan others. Contohnya, perintah `chmod 755 file.sh` digunakan untuk mengatur permission, sedangkan `chown user file.txt` digunakan untuk mengganti pemilik file.

### 4. Bash, sh, dan Shell Lainnya

Shell adalah program yang menjadi perantara antara pengguna dan sistem operasi untuk menjalankan perintah. Bash (Bourne Again Shell) merupakan shell populer yang memiliki fitur seperti command history dan scripting. `sh` merupakan shell yang mengikuti standar POSIX. Selain itu, terdapat shell lain seperti Zsh, Fish, Dash, dan KornShell. Setiap shell memiliki fitur dan keunggulan masing-masing.

### 5. Prinsip Enkripsi pada SSH

SSH (Secure Shell) adalah protokol untuk mengakses komputer atau server dari jarak jauh secara aman. SSH menggunakan proses pertukaran kunci untuk membentuk koneksi terenkripsi. Setelah koneksi terbentuk, data komunikasi dienkripsi menggunakan kunci simetris agar tidak mudah dibaca pihak lain. SSH juga menggunakan mekanisme autentikasi untuk memastikan identitas pengguna dan integritas data selama komunikasi.

### 6. Perbedaan HTTP dan HTTPS

HTTP adalah protokol yang digunakan untuk komunikasi antara browser dan web server, tetapi data yang dikirimkan tidak terenkripsi. HTTPS merupakan HTTP yang dilindungi oleh TLS sehingga komunikasi memiliki kerahasiaan, integritas, dan autentikasi server. HTTP umumnya menggunakan port 80, sedangkan HTTPS menggunakan port 443. Karena lebih aman, HTTPS digunakan untuk website yang menangani informasi penting seperti kata sandi dan data pribadi.

### 7. Docker OCI Compliance Standard

OCI (Open Container Initiative) adalah standar terbuka yang dibuat untuk menjaga kompatibilitas teknologi container. OCI memiliki standar untuk image, runtime, dan distribusi container. Docker mendukung standar OCI sehingga image dan container dapat digunakan pada berbagai teknologi container yang kompatibel. Tujuannya adalah meningkatkan interoperabilitas dan mengurangi ketergantungan pada satu platform.

### 8. Perbedaan Container dan Virtual Machine

Container adalah lingkungan terisolasi yang menjalankan aplikasi dengan berbagi kernel sistem operasi host. Sementara itu, Virtual Machine (VM) menjalankan sistem operasi sendiri di atas hypervisor. Container umumnya lebih ringan dan cepat dijalankan, sedangkan VM membutuhkan sumber daya lebih besar karena memiliki sistem operasi sendiri. Container cocok untuk menjalankan aplikasi secara efisien, sedangkan VM cocok untuk menjalankan sistem operasi yang berbeda atau membutuhkan isolasi pada tingkat mesin virtual.

### 9. Docker Image Layers

Docker Image Layers adalah lapisan-lapisan yang membentuk sebuah Docker Image. Setiap instruksi tertentu dalam Dockerfile dapat menghasilkan layer, misalnya menginstal dependensi atau menyalin file aplikasi. Layer digunakan kembali dan disimpan dalam cache sehingga proses build berikutnya dapat lebih cepat. Contohnya, image aplikasi Node.js dapat memiliki layer untuk base image, instalasi dependensi, dan source code aplikasi.

### 10. Fungsi Docker Volume dan Docker Network

Docker Volume digunakan untuk menyimpan data container agar tetap tersedia meskipun container dihapus atau dibuat ulang. Contohnya, volume dapat digunakan untuk menyimpan data database PostgreSQL. Docker Network digunakan agar container dapat berkomunikasi satu sama lain atau dengan jaringan luar. Contohnya, container aplikasi web dapat berkomunikasi dengan container database melalui jaringan Docker menggunakan nama container sebagai alamat tujuan.

### 11. Web Server dan Reverse Proxy

Web Server adalah perangkat lunak yang menerima permintaan HTTP/HTTPS dari browser dan mengirimkan respons berupa halaman web atau data. Contohnya adalah Nginx dan Apache. Reverse Proxy adalah server perantara yang menerima permintaan dari pengguna kemudian meneruskannya ke server aplikasi di belakangnya. Reverse proxy berguna untuk membagi beban trafik, meningkatkan keamanan, mengatur HTTPS, dan mengarahkan permintaan ke beberapa server aplikasi.