#StudySpace
### Website Study Productivity untuk Mahasiswa

## 1. Deskripsi Project

StudySpace merupakan sebuah website berbasis HTML, CSS, dan JavaScript yang dirancang untuk membantu mahasiswa mengatur kegiatan belajar agar lebih terstruktur, terarah, dan produktif.

Website ini menyediakan informasi mengenai fitur-fitur pendukung kegiatan belajar, contoh jadwal belajar mingguan, serta interaksi sederhana melalui tombol Mulai Belajar dan Mode Fokus.

StudySpace dibuat dengan konsep tampilan sederhana, modern, dan responsif sehingga dapat diakses melalui perangkat desktop maupun smartphone.

## 2. Tujuan Project

Tujuan pembuatan website StudySpace adalah:

- Membantu mahasiswa mengatur kegiatan belajar secara lebih terstruktur.
- Memberikan gambaran mengenai manajemen waktu dan target belajar.
- Mendorong kebiasaan belajar yang lebih fokus dan konsisten.
- Menerapkan penggunaan HTML, CSS, dan JavaScript dalam pengembangan website.

## 3. Teknologi yang Digunakan

Project ini menggunakan beberapa teknologi dasar pengembangan web:

| Teknologi | Fungsi |
|---|---|
| HTML5 | Membuat struktur dan konten halaman website. |
| CSS3 | Mengatur desain, warna, tata letak, dan responsivitas. |
| JavaScript | Mengatur interaksi dan perilaku elemen website. |
| Git | Mengelola versi dan riwayat perubahan project. |

Project ini tidak menggunakan framework maupun database. Pengembangan dilakukan menggunakan HTML, CSS, dan Vanilla JavaScript.

## 4. Struktur Folder

```text
StudySpace/
│
├── index.html
├── style.css
├── script.js
├── README.md
│
└── .git/
```

Penjelasan file:

- **index.html**: File utama yang berisi struktur halaman website, seperti navbar, beranda, fitur, jadwal belajar, tentang, dan footer.
- **style.css**: Berisi seluruh pengaturan tampilan website, termasuk warna, ukuran elemen, Flexbox, hover effect, dan responsive design.
- **script.js**: Berisi logika JavaScript untuk mengatur interaksi tombol Mulai Belajar dan Mode Fokus.
- **README.md**: Berisi dokumentasi mengenai project StudySpace.
- **.git/**: Direktori internal Git yang menyimpan informasi version control.

## 5. Fitur Website

### A. Beranda
Merupakan halaman utama yang memperkenalkan StudySpace melalui judul, deskripsi, ilustrasi, dan tombol Mulai Belajar.

Tombol Mulai Belajar memiliki interaksi yang dapat mengubah deskripsi dan tulisan tombol sesuai status kegiatan belajar.

### B. Informasi Fitur
Menampilkan tiga fitur utama yang ditawarkan StudySpace:

1. Manajemen Waktu: Memberikan informasi mengenai pengaturan waktu belajar agar lebih terarah.
2. Catatan: Memberikan gambaran mengenai pencatatan materi penting agar mudah dipelajari kembali.
3. Target Belajar: Mengajak pengguna menentukan target dan menyelesaikan tugas secara bertahap.

### C. Jadwal Belajar
Menampilkan contoh jadwal kegiatan belajar selama satu minggu dalam bentuk tabel yang terdiri dari hari, kegiatan, dan waktu.

Jadwal yang ditampilkan meliputi:
- Senin: PWEB pukul 19.00.
- Selasa: PBO pukul 19.00.
- Rabu: Kecerdasan Buatan pukul 19.30.
- Kamis: ADPL pukul 19.00.

### D. Mode Fokus
Menyediakan tombol interaktif untuk mengaktifkan dan menonaktifkan mode fokus.

Ketika tombol ditekan, JavaScript akan mengubah teks, warna tombol, dan menampilkan pemberitahuan kepada pengguna.

### E. Tentang StudySpace
Menampilkan informasi singkat mengenai identitas dan tujuan pembuatan website.

### F. Responsive Design
Website dirancang agar dapat menyesuaikan tampilan berdasarkan ukuran layar perangkat menggunakan CSS Flexbox dan Media Query.

## 6. Implementasi JavaScript

JavaScript digunakan untuk memberikan interaksi pada website melalui beberapa konsep berikut:

- **DOM Manipulation**: Mengakses dan mengubah elemen HTML menggunakan `document.getElementById()` dan `textContent`.
- **Event Listener**: Mendeteksi tindakan pengguna menggunakan `addEventListener("click", ...)`.
- **Variabel**: Menggunakan `let` untuk menyimpan status kegiatan belajar dan mode fokus.
- **Boolean**: Menggunakan nilai `true` dan `false` untuk menentukan kondisi fitur.
- **Conditional Statement**: Menggunakan `if-else` untuk menentukan tindakan berdasarkan status fitur.
- **Alert**: Menampilkan pesan pemberitahuan kepada pengguna.

## 7. Implementasi CSS

CSS digunakan untuk membangun tampilan website dengan beberapa teknik:

- **Flexbox**: Mengatur tata letak elemen agar fleksibel.
- **Hover Effect**: Memberikan efek visual ketika kursor diarahkan ke elemen.
- **Transition**: Membuat perubahan tampilan menjadi lebih halus.
- **Border Radius**: Membuat sudut elemen menjadi melengkung.
- **Media Query**: Menyesuaikan tampilan website pada perangkat dengan ukuran layar berbeda.
- **Box Sizing**: Mengatur perhitungan ukuran elemen menggunakan `border-box`.

## 8. Cara Menjalankan Project

1. Download atau clone repository StudySpace.
2. Ekstrak folder project jika menggunakan file ZIP.
3. Buka folder StudySpace menggunakan Visual Studio Code.
4. Pastikan file `index.html`, `style.css`, dan `script.js` berada dalam satu direktori.
5. Buka file `index.html` melalui browser atau menggunakan ekstensi Live Server pada Visual Studio Code.

Website dapat langsung dijalankan tanpa konfigurasi database maupun server backend.

## 9. Batasan Sistem

StudySpace saat ini masih merupakan website berbasis front-end dengan beberapa batasan:

- Belum memiliki sistem autentikasi atau login.
- Belum menggunakan database untuk menyimpan data.
- Jadwal belajar masih bersifat statis.
- Fitur catatan dan target belajar belum memiliki fungsi pengelolaan data.
- Mode Fokus hanya mengubah tampilan dan memberikan pemberitahuan, belum mengontrol gangguan dari perangkat pengguna.
- Status interaksi tidak tersimpan secara permanen.

## 10. Pengembangan Selanjutnya

Beberapa pengembangan yang dapat dilakukan untuk meningkatkan fungsionalitas StudySpace antara lain:

- Menambahkan timer belajar menggunakan metode Pomodoro.
- Menambahkan fitur pengelolaan jadwal belajar.
- Mengembangkan fitur catatan digital.
- Menambahkan pengelolaan target dan progres belajar.
- Mengintegrasikan database untuk penyimpanan data pengguna.
- Menambahkan sistem login dan registrasi.

## 11. Penutup

StudySpace merupakan project pengembangan website sederhana yang menerapkan dasar-dasar pemrograman web menggunakan HTML, CSS, dan JavaScript. Melalui project ini, konsep pembuatan struktur halaman, pengaturan desain, responsive design, serta manipulasi DOM dan event handling diterapkan dalam sebuah website bertema produktivitas belajar mahasiswa.
<img width="943" height="497" alt="Screenshot 2026-12-10 041736" src="https://github.com/user-attachments/assets/c17ea44b-b74e-492e-bd7e-eb1bab797659" />
Beranda
<img width="935" height="499" alt="Screenshot 2026-12-10 041758" src="https://github.com/user-attachments/assets/d51bb78f-4172-4378-9808-ede555e45c97" />
Fitur
<img width="938" height="495" alt="Screenshot 2026-12-10 041816" src="https://github.com/user-attachments/assets/a90bfe65-6d4c-4858-b4d7-ec95cf4dcf57" />
Jadwal
<img width="936" height="496" alt="Screenshot 2026-12-10 041830" src="https://github.com/user-attachments/assets/d8360e8c-eaad-4917-af6b-f608795148ac" />
Tentang



