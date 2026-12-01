# Kode paper: pengenalan aktivitas harian dan interaksi tangan–benda dari kamera ZED 2

> **EN:** Code used in the paper *Hierarchical Skeleton-Based Recognition of Daily Activities and Hand–Object Interaction from a Wall-Mounted Stereo Camera for Assistive Smart Homes*: floor frame, posture (rules, ST-GCN, BiLSTM), step counting and distance (rule, TCN, BiLSTM), hand–object interaction (MGRU, LSTM) and the trigger-based hierarchy running on an NVIDIA Jetson Orin Nano. The complete code of the thesis (including fall detection and room transitions) will be released in a separate repository. Project page: https://pertiwiar.github.io/daily-activity-hoi/

Folder `code/` dari repository [daily-activity-hoi](https://github.com/pertiwiar/daily-activity-hoi). Hanya kode yang dipakai di paper yang disertakan.

**Penulis:** Pertiwi Susliani Arnoldus, Mohamad Yani, Eka Sari Oktarina, Sisilia Nona Tamara, Aprilia Inasensia Moruk (Telkom University Surabaya)

## Yang dikerjakan kode ini
- Skeleton 3D BODY_38 dari ZED 2 → **kerangka lantai** (sumbu y = tinggi dari lantai).
- **Pose** (8 aktivitas): aturan geometri, ST-GCN, BiLSTM.
- **Langkah, jarak, panjang langkah:** aturan kaki bergantian, TCN, BiLSTM, dengan gerbang berjalan.
- **Interaksi tangan–benda (HOI)** empat tahap: MGRU dan LSTM (mengikuti Besari dkk., 2023), kappa label.
- **Hierarki pemicu** (interaksi benda > berjalan > pose) dan penerbitan hasil lewat **ROS 2**.

## Perangkat
NVIDIA Jetson Orin Nano, ZED 2 (dinding, 2,24 m, menunduk ±38°), ZED SDK 5.4.1, ROS 2 Humble, Python 3.10, PyTorch 2.11.0 (CUDA 12.6).

## Isi folder
| File | Fungsi |
|---|---|
| `floor_frame.py`, `tes_floor_frame.py` | Kerangka lantai dan arah hadap; 31 uji unit |
| `pose_auto.py`, `pose_2m4.py` | Fitur pose dan metode aturan |
| `aktivitas_gnn.py`, `model_bilstm.py` | Pose: ST-GCN dan BiLSTM |
| `step_detection.py`, `nilai_langkah.py` | Langkah: aturan, pemicu berjalan, jarak; penilai |
| `langkah_tcn.py`, `langkah_tcn_gabung.py` | Langkah: TCN dan BiLSTM; TCN gabungan |
| `hoi_lembar.py`, `hoi_dataset.py`, `hoi_model.py`, `hoi_kappa.py` | HOI: lembar label, data, MGRU/LSTM, kappa |
| `model_live.py`, `ss2_human_ros.py`, `layar_live.py`, `pemilih_orang.py` | Hierarki, program utama ROS 2, tampilan, pemilih orang |
| `uji_gerak_live.py`, `ekstrak_skeleton_svo.py` | Perekaman data dan ekstraksi skeleton dari rekaman |
| `nilai_aktivitas.py`, `alat_evaluasi/` | Penilai pose dan skrip evaluasi |
| `models/` | Bobot terlatih (lihat `models/README.md`) |
| `jatuh_gnn.py`, `ruang_zona.py`, `ruang_model.py`, `phase3_zed_full_system.py` | **Modul pendukung** (jatuh dan perpindahan ruangan): bukan bagian paper, hanya disertakan karena diimpor oleh program utama. Kode lengkapnya akan dirilis di repository terpisah. |

## Instalasi
```bash
pip install -r requirements.txt
# ZED SDK 5.4.1 + pyzed dan ROS 2 Humble dipasang terpisah (lihat catatan di requirements.txt)
```

## Cara menjalankan
```bash
source /opt/ros/humble/setup.bash
cd daily-activity-hoi/code

python3 ss2_human_ros.py --model --tampil                                   # kamera live, semua model terpilih
python3 ss2_human_ros.py --model --tanpa-ros --svo data_uji/<sesi>/sesi.svo2  # putar ulang rekaman

python3 tes_floor_frame.py                                                  # uji kecil tanpa kamera
python3 pose_2m4.py
python3 aktivitas_gnn.py --skema V                                          # latih/nilai ST-GCN (butuh data)
python3 hoi_model.py                                                        # MGRU + LSTM (butuh data)
python3 hoi_kappa.py hitung
```
Opsi `--peta` memakai pemeta objek SS1 yang tidak termasuk di sini. Rekaman dan video tidak disertakan (ukuran dan privasi peraga); lihat `data_uji/README.md`.

## Data yang diterbitkan (ROS 2)
| Topik | Isi |
|---|---|
| `/human_state` | pose, posisi (titik panggul), arah hadap, jumlah dan panjang langkah (TCN) |
| `/hoi` | interaksi tangan–benda (MGRU): tahap, benda, jarak tangan (cm) |
| `/kamera/rgb/compressed` | gambar kamera (JPEG) |
| `/kamera/anotasi/compressed` | gambar kamera dengan kerangka tubuh |

`/human_state` dan `/hoi` berupa JSON (`std_msgs/String`, ±10 Hz). `/hoi` dan topik kamera diaktifkan di salinan integrasi tim.

## Hasil utama paper
Peraga validasi tidak dipakai melatih; rentang = 3 seed.
| Ukuran | Hasil |
|---|---|
| Pose, 6 pose sebanding aturan (ST-GCN / BiLSTM / aturan) | 87,6% / 83,4% / 68,7% |
| Pose, 8 kelas (ST-GCN / BiLSTM) | 84,5 ± 0,7% / 83,0 ± 1,8% |
| Selisih langkah per segmen, TCN (aturan) | 0,70–0,85 dan 1,15 pada dua uji (1,80 dan 1,95) |
| HOI, interaksi vs bukan (MGRU / LSTM) | 80,0% / 75,9% |
| HOI, 4 tahap (MGRU) | akurasi 65,9%, macro F1 0,44 |
| Kesepakatan label HOI (κ) | 0,72 (kontak) dan 0,66 (4 tahap) |
| Kecepatan di Jetson (rekaman diputar) | 9,4–9,9 fps; median 9–19 ms per frame |

## Lisensi
Belum ditetapkan. Tanpa lisensi, semua hak dilindungi oleh penulis.
