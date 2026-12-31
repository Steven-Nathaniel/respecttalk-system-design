# Analisis dan Perancangan Sistem Pelaporan Bullying RespectTalk

Analisis proses bisnis dan perancangan sistem dengan UML untuk RespectTalk, aplikasi pelaporan dan monitoring kasus bullying di sekolah.

Proyek individu, mata kuliah **Information Systems Analysis and Design**, Universitas Multimedia Nusantara, 2025.

## Latar belakang

Sekolah membutuhkan cara yang aman dan terstruktur bagi siswa untuk melaporkan kasus bullying, serta bagi guru dan admin untuk menindaklanjuti laporan tersebut secara transparan dan terdokumentasi.

## Pengguna sistem

| Peran | Hak akses |
|---|---|
| Siswa | Membuat laporan bullying, melihat status laporan, menambahkan komentar |
| Guru | Menerima laporan, menindaklanjuti laporan, menambahkan komentar |
| Admin | Menerima dan menindaklanjuti laporan, mengelola data laporan, mengelola data pengguna |

## Diagram

### Use Case Diagram

![Use Case Diagram](images/use-case-diagram.png)

### Activity Diagram

Tiga alur utama sistem:

1. **Melaporkan kasus**: siswa mengisi laporan, sistem memvalidasi data, lalu mengirim notifikasi ke guru dan admin.
2. **Menindaklanjuti laporan**: guru melakukan investigasi awal dan menentukan tindakan (mediasi, peringatan, atau hukuman) atau mencatat laporan sebagai informasi.
3. **Mengelola laporan**: admin meninjau laporan dan memperbarui statusnya menjadi Resolved atau Done.

![Activity Diagram Melaporkan Kasus](images/activity-melaporkan-kasus.png)

![Activity Diagram Menindaklanjuti Laporan](images/activity-menindaklanjuti-laporan.png)

![Activity Diagram Mengelola Laporan](images/activity-mengelola-laporan.png)

### Class Diagram

Struktur objek utama sistem: User (dengan subclass Student, Teacher, dan Admin), Report, Evidence, Comment, Notification, dan FollowUp.

![Class Diagram](images/class-diagram.png)

## Tools

UML · Use Case Diagram · Activity Diagram · Class Diagram
