# ATS-502 PJ1 – Arsitektur Robot

## Deskripsi Proyek

Proyek ini merupakan simulasi robot bergerak (*mobile robot*) menggunakan ROS 2 Jazzy dan Gazebo Sim. Robot menggunakan sistem penggerak diferensial (*differential drive*) untuk bergerak secara otomatis mengikuti jalur yang telah ditentukan (*waypoints*) menggunakan algoritma Pure Pursuit.

Selain navigasi otomatis, proyek ini juga menerapkan deteksi objek berwarna menggunakan kamera dan OpenCV. RViz2 digunakan untuk menampilkan visualisasi robot dan lingkungan simulasi.

## Fitur dan Cara Kerja

Beberapa fitur utama dalam proyek ini adalah:

- **Navigasi Otomatis:** Robot bergerak mengikuti jalur yang telah ditentukan menggunakan algoritma Pure Pursuit.
- **Visualisasi Robot:** Menampilkan robot dan lingkungan simulasi menggunakan RViz2.
- **Deteksi Objek:** Mendeteksi objek berwarna biru dan hijau menggunakan kamera dan OpenCV.
- **Pengambilan Gambar:** Menyimpan gambar objek ketika robot mencapai waypoint tertentu dan objek berhasil terdeteksi.
- **Sistem Keamanan Navigasi:** Mempertimbangkan posisi objek penghalang statis yang telah ditentukan dalam konfigurasi arena.

## Struktur Folder

Berikut struktur utama repository:

```text
ATS-502-PJ1-ARSITEKTUR-ROBOT/
│
├── captured_images/       # Hasil gambar deteksi objek
│   ├── blue_box/
│   └── green_box/
│
├── config/                # Konfigurasi arena dan RViz2
│
├── models/                # Model robot untuk Gazebo
│
├── scripts/               # Program navigasi, kamera, dan visualisasi
│
├── tools/                 # Tools pendukung model dan visualisasi
│
├── urdf/                  # Deskripsi robot untuk RViz2
│
├── worlds/                # Lingkungan simulasi Gazebo
│
├── generate_arena.py      # Membuat arena simulasi
├── run_all.sh             # Menjalankan seluruh sistem
├── run_camera.sh          # Menjalankan sistem kamera
├── run_nav.sh             # Menjalankan navigasi robot
├── run_rviz.sh            # Menjalankan visualisasi RViz2
├── run_sim.sh             # Menjalankan simulasi Gazebo
├── waypoint_map.png       # Peta waypoint
├── .gitignore
└── README.md
```

## Perangkat Lunak yang Digunakan

- **Ubuntu 24.04 LTS** – Sistem operasi.
- **ROS 2 Jazzy** – Komunikasi dan pengendalian sistem robot.
- **Gazebo Sim** – Menjalankan simulasi robot dan lingkungan.
- **RViz2** – Menampilkan visualisasi robot.
- **Python** – Menjalankan program navigasi dan pengolahan data.
- **OpenCV** – Mengolah gambar dan mendeteksi objek.

## Instalasi dan Persiapan

Pastikan Ubuntu 24.04 LTS dan ROS 2 Jazzy sudah tersedia. Selanjutnya, instal beberapa dependensi berikut:

```bash
sudo apt update

sudo apt install -y \
  ros-jazzy-desktop \
  ros-jazzy-ros-gz \
  ros-jazzy-ros-gz-sim \
  ros-jazzy-ros-gz-bridge \
  ros-jazzy-cv-bridge \
  ros-jazzy-rqt-image-view \
  python3-opencv \
  python3-numpy \
  gnome-terminal
```

## Cara Menjalankan

1. Buka terminal dan masuk ke folder proyek.
2. Aktifkan lingkungan ROS 2 Jazzy:

```bash
source /opt/ros/jazzy/setup.bash
```

3. Jalankan seluruh sistem simulasi:

```bash
bash run_all.sh
```

Jika ingin menjalankan setiap bagian secara terpisah, gunakan terminal berbeda:

| Program | Perintah |
|---|---|
| Gazebo Sim | `bash run_sim.sh` |
| RViz2 | `bash run_rviz.sh` |
| Kamera | `bash run_camera.sh` |
| Navigasi | `bash run_nav.sh` |

Pastikan hanya menjalankan satu instance untuk setiap komponen sistem.

## Hasil Simulasi

Peta waypoint yang digunakan dalam simulasi:

![Peta Waypoint](waypoint_map.png)

Hasil pengambilan gambar objek disimpan secara otomatis pada folder:

- `captured_images/blue_box/`
- `captured_images/green_box/`

Setiap hasil pengambilan gambar dilengkapi dengan file JSON yang berisi informasi terkait proses deteksi dan pengambilan gambar.

## Pengembang

**Mata Kuliah:** Arsitektur Sistem Robot Cerdas  
**Tugas:** Project 1  
**Nama:** Faris Ahmad Fahrezi  
**NIM:** 4222401076  
**Repository:** ATS-502-PJ1-ARSITEKTUR-ROBOT