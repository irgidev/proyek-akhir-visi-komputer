# Proyek Akhir Visi Komputer (KEB1412) | Proyek 6

Kelompok 4, Paralel 1, Program Studi Kecerdasan Buatan, IPB University, Semester 5 TA 2026/2027.

Topik: Pengaruh degradasi dan restorasi citra terhadap klasifikasi hewan perairan menggunakan CNN.

## Isi folder

| Berkas atau folder | Keterangan |
|---|---|
| `Notebook_Proyek6_Kelompok4.ipynb` | Notebook utama: penyiapan data, EDA, pelatihan CNN, evaluasi E1/E2/E3, dan jawaban lima pertanyaan analisis. Seluruh sel sudah dieksekusi dan dapat dijalankan ulang dari awal. |
| `Laporan_Teknis_Proyek6_Kelompok4.docx` dan `.pdf` | Laporan teknis (25 halaman pada PDF) mengikuti templat proposal dan sistematika panduan. |
| `Presentasi_Proyek6_Kelompok4.pptx` dan `.pdf` | Slide presentasi 21 slide dengan templat resmi IPB. |
| `Proposal_Based_Learning_Visi_Komputer_Proye6_Kelompok4_P1.docx` dan `.pdf` | Proposal proyek (3 halaman). |
| `data/` | Brackish Dataset asli dari Kaggle (video, anotasi AAU/COCO/YOLO, split resmi, skrip). Folder ini tidak ikut di repo karena besar (sekitar 208 MB) dan notebook mengunduhnya sendiri pada pemakaian pertama. Lisensi CC BY-SA 4.0. |
| `data_crops/` | 900 crop hasil ekstraksi (300 per kelas) beserta `metadata_crop.csv`. |
| `hasil_figur/` | Figur hasil eksperimen yang dihasilkan notebook. |
| `hasil_metrik/` | Metrik eksperimen dan catatan reproduksibilitas dalam bentuk JSON. |
| `workspace_nb/` | Model CNN terlatih hasil eksekusi notebook. |

## Cara menjalankan ulang notebook

1. Instal pustaka: `pip install torch opencv-python scikit-image scikit-learn pandas matplotlib imageio-ffmpeg jupyter` (di Google Colab sebagian besar sudah tersedia, tambahkan `imageio-ffmpeg`).
2. Buka `Notebook_Proyek6_Kelompok4.ipynb` dan jalankan sel dari atas ke bawah (Restart & Run All).
3. Pada pemakaian pertama, notebook mengunduh dataset dari Kaggle (sekitar 181 MB) ke folder `data/`. Ekstraksi 900 crop dari video dilewati karena folder `data_crops/` beserta `metadata_crop.csv` sudah tersedia di repo. Kalau folder itu dihapus, notebook mengekstrak ulang crop dari video dan prosesnya memakan waktu sekitar 10 sampai 15 menit.
4. Pelatihan CNN berjalan di CPU sekitar 30 detik (batch 32, maksimal 30 epoch, early stopping).

## Ringkasan hasil utama

| Skenario | Accuracy | Macro-F1 | PSNR | SSIM |
|---|---|---|---|---|
| E1 crop asli (baseline) | 65,9% | 65,6% | referensi | referensi |
| E2 salt-and-pepper 5% | 57,0% | 57,8% | 18,7 dB | 0,190 |
| E3 median 3x3 | 65,2% | 65,1% | 52,0 dB | 0,996 |

Eksperimen tambahan dalam lingkup materi (bagian 9 notebook dan subbab 8.5 laporan): sebelas konfigurasi diadu hanya pada data validasi dalam tiga tahap, resolusi hingga 320 piksel, CLAHE kanal luminansi, pad-to-square, dan augmentasi geometris ringan. Pemenang tahap dua `clahe224pad_aug` (224x224 + CLAHE + pad + flip h/v + rotasi, geser, skala) mengangkat accuracy E1 menjadi 88,1% dan macro-F1 87,9%, dengan pola degradasi-restorasi yang tetap konsisten (E2 turun ke 71,1%, E3 pulih ke 88,1%). Tahap tiga (variasi affine dan seed) memberi pelajaran stabilitas, pemenang validasi `clahe224pad_aug_s7` mencapai 87,4% pada E1 namun E2-nya anjlok ke 33,3%, bukti bahwa ketahanan noise perlu diverifikasi terpisah dari akurasi bersih. Set uji setiap pemenang hanya dibaca satu kali sesuai tata kelola eksperimen.

Sumber data: The Brackish Dataset, Aalborg University, https://vap.aau.dk/the-brackish-dataset/ (Kaggle: aalborguniversity/brackish-dataset), lisensi CC BY-SA 4.0.
