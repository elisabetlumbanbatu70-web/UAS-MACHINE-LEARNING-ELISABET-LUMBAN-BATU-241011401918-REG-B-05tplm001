# UAS Machine Learning — K-Means, PCA, & Q-Learning

Repositori ini berisi pengerjaan tugas Ujian Akhir Semester (UAS) mata kuliah **Machine Learning** menggunakan implementasi **NumPy murni** (tanpa bergantung pada estimator siap pakai untuk inti algoritma) serta perbandingan dengan **`scikit-learn`** (bagian bonus).

## Identitas Mahasiswa
- **Nama:** Elisabet Lumban Batu
- **NIM:** 241011401918
- **Program Studi / Kelas:** Teknik Informatika — Reguler B (`05TPLM001`)
- **Random State:** `18`

## Struktur Repositori
```text
.
├── README.md
├── tugas_UAS-elisabet lumban batu-05TPLM001.ipynb
├── Kopi_Data.csv
├── Smartphone_Data.csv
└── Maze_Map.csv
```

## Ringkasan Pengerjaan

### Bagian A — K-Means Clustering (`Kopi_Data.csv`)
Implementasi K-Means berbasis NumPy meliputi:
- Eksplorasi awal data, pengecekan nilai kosong/tipe fitur, dan standarisasi fitur.
- Inisialisasi centroid dengan `RANDOM_STATE = 18`, perhitungan jarak Euclidean, penetapan cluster, dan pembaruan centroid hingga konvergen.
- Evaluasi jumlah cluster (`K`) menggunakan *inertia* / *elbow method* dan *silhouette score*.
- Interpretasi profil tiap segmen berdasarkan rata-rata fitur.

**Hasil Utama (isi sesuai output notebook terakhir):**
- **Jumlah cluster (`K`) terpilih:** `[isi dari output Bagian A]`
- **Inertia terbaik:** `[isi dari output Bagian A]`
- **Silhouette Score:** `[isi dari output Bagian A]`

### Bagian B — PCA + K-Means (`Smartphone_Data.csv`)
Reduksi dimensi dan clustering berbasis NumPy meliputi:
- Standarisasi Z-score pada fitur numerik.
- Perhitungan matriks kovarians serta dekomposisi nilai eigen dan vektor eigen.
- Penentuan *explained variance ratio*, plot kumulatif varians, proyeksi 2D/komponen terpilih, dan K-Means pada ruang hasil reduksi.
- Penanganan konsistensi kolom/profil saat menyusun ringkasan cluster.

**Hasil Utama (isi sesuai output notebook terakhir):**
- **Explained variance (2 komponen pertama):** `[isi % dari output Bagian B]`
- **Jumlah komponen untuk mencapai >= 80% varians:** `[isi dari output Bagian B]`
- **Jumlah cluster (`K`) terpilih:** `[isi dari output Bagian B]`
- **Silhouette Score:** `[isi dari output Bagian B]`

### Bagian C — Q-Learning (`Maze_Map.csv`)
Implementasi *Reinforcement Learning* pada peta labirin 7×9 dengan aturan reward:
- `S` / `.` (start / sel kosong): reward `-1`, episode tidak berakhir.
- `M` (lumpur): reward `-10`, episode tidak berakhir.
- `W` (tembok / batas): tetap di tempat, reward `-1`, episode tidak berakhir.
- `H` (lubang): reward `-20`, episode berakhir.
- `G` (goal): reward `+20`, episode berakhir.

**Rincian Sub-bagian:**
- **C1 (Load & Visualisasi):** Memeriksa dimensi `Maze_Map.csv`, jumlah tiap simbol, dan visualisasi peta dengan `draw_grid`.
- **C2 (Environment & Random Agent):** Modifikasi `GridWorld` untuk sel lumpur `M`, uji transisi dari `(2, 4)` ke aksi `down`, dan simulasi 1.000 episode acak (`RANDOM_STATE = 18`, maks. 100 langkah):
  - `goal`: `44` episode
  - `hole`: `634` episode
  - `time out`: `322` episode
  - Rata-rata langkah: `68.05`
  - Rata-rata total reward: `-101.08`
- **C3 (Training Q-Learning):** Pelatihan 500 episode (`alpha=0.1`, `gamma=0.9`, `epsilon=1.0`, `epsilon_decay=0.99`, `epsilon_min=0.05`) beserta grafik reward/MA(20), langkah, epsilon, dan rekap hasil per 50 episode.
- **C4 (Value, Policy & Jalur Greedy):** Visualisasi nilai state, arah kebijakan, Q-values pada `S` dan `(2, 4)`, serta jalur greedy optimal (jalur terpendek tanpa lumpur: `12` langkah, total reward `9.0`).
- **C5 (Eksperimen Reward Lumpur):** Perbandingan perilaku agen pada variasi `mud_reward` (`-1.0`, `-2.0`, `-5.0`, `-10.0`).
- **C6 (Eksperimen Hyperparameter):** Perbandingan variasi `alpha` (`0.01`, `0.1`, `0.5`) dan `epsilon_decay` (`0.9`, `0.99`, `0.999`).

### Bagian D — Analisis & Kesimpulan
- Perbandingan karakteristik dataset (`Kopi_Data.csv`, `Smartphone_Data.csv`, `Maze_Map.csv`).
- Trade-off antara interpretabilitas dan reduksi dimensi pada clustering.
- Pengaruh penalti lumpur dan jadwal eksplorasi (`epsilon_decay`) terhadap kebijakan akhir agen Q-Learning.

### Bonus — Perbandingan dengan `scikit-learn`
- Membandingkan hasil K-Means dan PCA NumPy murni dengan `sklearn.cluster.KMeans` serta `sklearn.decomposition.PCA`.
- Catatan teknis: nilai varians yang dijelaskan dan pola pengelompokan sejalan, sementara tanda (*sign*) komponen utama PCA dapat berbalik karena arah vektor eigen bersifat simetris.

## Cara Menjalankan
1. Pastikan `tugas_UAS-elisabet lumban batu-05TPLM001.ipynb` berada satu folder dengan `Kopi_Data.csv`, `Smartphone_Data.csv`, dan `Maze_Map.csv`.
2. Buka notebook di **Google Colab** atau **Jupyter Notebook**.
3. Jalankan seluruh sel secara berurutan (**Run All**) agar tidak terjadi `NameError` atau `KeyError`.
4. Simpan notebook setelah seluruh output dan grafik tampil sebelum di-*commit*.

## Checklist Pengumpulan
- [ ] Repositori GitHub berstatus **Public**
- [ ] Seluruh file dataset CSV dan notebook sudah terunggah
- [ ] Placeholder `[isi dari output notebook ...]` sudah diganti sesuai hasil *Run All* terakhir
- [ ] `README.md` sudah di-*commit* di branch `main`
