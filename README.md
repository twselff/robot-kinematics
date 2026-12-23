

# Project-1: Robot Kinematics (Differential Drive)



## 1. Deskripsi Proyek



Project ini merupakan implementasi dasar kinematika robot bergerak menggunakan sistem Differential Drive dengan bahasa pemrograman Python.



Robot Differential Drive merupakan robot yang menggunakan dua roda penggerak utama, yaitu roda kiri dan roda kanan. Perbedaan kecepatan antara kedua roda tersebut memungkinkan robot bergerak maju, mundur, berbelok, dan berputar di tempat.



Program ini dibuat untuk menghitung hubungan antara kecepatan kedua roda dengan kecepatan linier dan sudut robot, serta memperbarui posisi dan orientasi robot.



## 2. Tujuan Proyek



Tujuan dari proyek ini adalah:



1. Memahami konsep dasar kinematika robot Differential Drive.

2. Mengimplementasikan Forward Kinematics.

3. Mengimplementasikan Inverse Kinematics.

4. Menghitung perubahan posisi dan orientasi robot.

5. Menerapkan pembatasan kecepatan roda (Velocity Saturation).

6. Melakukan pengujian program menggunakan Pytest.

7. Memastikan kualitas kode menggunakan Ruff.



## 3. Dasar Teori



### 3.1 Robot Differential Drive



Differential Drive adalah sistem pergerakan robot yang menggunakan dua roda penggerak independen.



Gerakan robot ditentukan oleh kecepatan roda kiri dan roda kanan.



Beberapa kondisi gerakan robot:



- Kedua roda memiliki kecepatan sama: robot bergerak lurus.

- Roda kanan lebih cepat: robot berbelok ke kiri.

- Roda kiri lebih cepat: robot berbelok ke kanan.

- Kedua roda berputar dengan arah berlawanan: robot berputar di tempat.



### 3.2 Parameter yang Digunakan



| Parameter | Keterangan | Satuan |

|---|---|---|

| v_left | Kecepatan roda kiri | m/s |

| v_right | Kecepatan roda kanan | m/s |

| v | Kecepatan linier robot | m/s |

| w | Kecepatan sudut robot | rad/s |

| L | Jarak antara kedua roda | m |

| x | Posisi robot pada sumbu X | m |

| y | Posisi robot pada sumbu Y | m |

| theta | Orientasi robot | rad |

| dt | Interval waktu | s |



Jarak antar-roda yang digunakan pada pengujian adalah 0.30 meter.



## 4. Implementasi Kinematika



### 4.1 Forward Kinematics



Forward Kinematics digunakan untuk menghitung kecepatan linier dan kecepatan sudut robot berdasarkan kecepatan roda kiri dan kanan.



Rumus:



v = (v_right + v_left) / 2



w = (v_right - v_left) / L



Fungsi Python:



`forward(v_left, v_right, wheel_base)`



### 4.2 Inverse Kinematics



Inverse Kinematics digunakan untuk menghitung kecepatan masing-masing roda berdasarkan kecepatan linier dan sudut robot.



Rumus:



v_left = v - (w × L / 2)



v_right = v + (w × L / 2)



Fungsi Python:



`inverse(v, w, wheel_base)`



### 4.3 Integrasi Posisi Robot



Integrasi posisi digunakan untuk memperbarui posisi dan orientasi robot berdasarkan kecepatan serta interval waktu.



Rumus:



x_new = x + v × cos(theta) × dt



y_new = y + v × sin(theta) × dt



theta_new = theta + w × dt



Sudut kemudian dinormalisasi menggunakan fungsi atan2 agar tetap berada dalam rentang -π sampai π.



Fungsi Python:



`integrate_pose(x, y, theta, v, w, dt)`



Metode integrasi yang digunakan adalah Euler.



### 4.4 Velocity Saturation



Velocity Saturation digunakan untuk membatasi kecepatan maksimum roda agar tidak melebihi batas yang telah ditentukan.



Fitur ini juga menjaga perbandingan kecepatan kedua roda dengan menggunakan faktor skala yang sama.



Fungsi Python:



`saturate(v_left, v_right, max_speed)`



## 5. Struktur Folder Proyek



```text

robot-kinematics/

│

├── diffdrive/

│   ├── __init__.py

│   └── kinematics.py

│

├── tests/

│   └── test_kinematics.py

│

├── .github/

│   └── workflows/

│       └── ci.yml

│

├── .gitignore

├── pyproject.toml

├── requirements-dev.txt

└── README.md

```



## 6. Teknologi yang Digunakan



- Python 3.11

- Pytest: untuk pengujian program.

- Ruff: untuk pemeriksaan kualitas kode.

- Git: untuk version control.

- GitHub: untuk penyimpanan dan dokumentasi proyek.



## 7. Instalasi dan Persiapan



Pastikan Python versi 3.10 atau lebih baru sudah terpasang.



### 7.1 Clone Repository



```bash

git clone https://github.com/YannSipemalas/robot-kinematics.git

cd robot-kinematics

```



### 7.2 Membuat Virtual Environment



```bash

python -m venv .venv

```



### 7.3 Mengaktifkan Virtual Environment



Windows Git Bash:



```bash

source .venv/Scripts/activate

```



### 7.4 Menginstal Dependencies



```bash

python -m pip install -r requirements-dev.txt

```



## 8. Menjalankan Pengujian



Untuk menjalankan seluruh unit test:



```bash

python -m pytest -v

```



Untuk memeriksa kualitas kode:



```bash

python -m ruff check .

```



## 9. Hasil Pengujian



Pengujian dilakukan menggunakan Pytest dengan lima skenario pengujian.



| No. | Pengujian | Hasil |

|---|---|---|

| 1 | Gerakan maju lurus | PASSED |

| 2 | Putar di tempat | PASSED |

| 3 | Integrasi seperempat lingkaran | PASSED |

| 4 | Saturasi menjaga rasio kecepatan | PASSED |

| 5 | Inverse sebagai kebalikan Forward | PASSED |



Hasil pengujian:



- Total unit test: 5

- Berhasil: 5

- Gagal: 0

- Pemeriksaan Ruff: All checks passed!



Dengan demikian, seluruh pengujian yang tersedia berhasil dijalankan.



## 10. Kesimpulan



Berdasarkan implementasi dan pengujian yang telah dilakukan, program kinematika robot Differential Drive berhasil dibuat menggunakan Python.



Program dapat melakukan perhitungan Forward Kinematics, Inverse Kinematics, integrasi posisi dan orientasi robot, serta pembatasan kecepatan roda.



Seluruh lima unit test berhasil dijalankan tanpa kegagalan dan pemeriksaan kualitas kode menggunakan Ruff juga berhasil.



Proyek ini memberikan pemahaman dasar mengenai hubungan antara kecepatan roda dan pergerakan robot Differential Drive.



---



**Project:** Robot Kinematics - Differential Drive  

**Programming Language:** Python  

**Testing Framework:** Pytest  

**Code Quality:** Ruff



