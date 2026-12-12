# Analisis Risiko Kebakaran Trafo Distribusi 20 kV akibat Beban Lebih

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/USERNAME/analisis-risiko-kebakaran-trafo-distribusi/blob/main/Analisis_Risiko_Kebakaran_Trafo_Distribusi.ipynb)

**Model termal IEC 60076-7 + pemodelan konsekuensi *pool fire* + penilaian risiko (event tree, probit, LOPA) + *surrogate model* Machine Learning**

Proyek ini adalah tugas pengganti UAS mata kuliah ADKP dengan domain **keselamatan proses (*process safety*) pada jaringan distribusi tenaga listrik**. Gardu distribusi PLN 20/0,4 kV dengan trafo terendam minyak diperlakukan sebagai unit proses yang menyimpan **bahan mudah terbakar** (minyak trafo) di dekat permukiman. Notebook menelusuri rantai kejadian dari *deviasi proses* (beban lebih) sampai *konsekuensi* (kebakaran dan radiasi termal ke rumah warga), lalu menilai risikonya dengan metode standar keselamatan proses.

> ⚠️ Prototipe untuk keperluan akademik. Data beban bersifat sintetis dan parameter probabilistik bersifat ilustratif. Model ini tidak dimaksudkan untuk keputusan teknis tanpa kalibrasi dengan data lapangan.

---

## Daftar isi
1. [Latar belakang](#1-latar-belakang)
2. [Rantai kejadian yang dimodelkan](#2-rantai-kejadian-yang-dimodelkan)
3. [Cara menjalankan](#3-cara-menjalankan)
4. [Struktur repositori](#4-struktur-repositori)
5. [Metode dan persamaan](#5-metode-dan-persamaan)
6. [Hasil utama](#6-hasil-utama)
7. [Mengubah parameter dan memakai data sendiri](#7-mengubah-parameter-dan-memakai-data-sendiri)
8. [Asumsi dan keterbatasan](#8-asumsi-dan-keterbatasan)
9. [Referensi](#9-referensi)

---

## 1. Latar belakang

Sebagian besar trafo distribusi memakai **minyak mineral** sebagai isolasi dan pendingin. Minyak ini mudah terbakar (titik nyala ±145 °C). Saat terjadi gangguan internal, minyak yang terurai menghasilkan gas yang menaikkan tekanan tangki sampai tangki bisa pecah, lalu minyak yang tumpah dapat menyala menjadi *pool fire* (El-Harbawi & Al-Mubaddel, 2020). Di Indonesia, kebakaran atau ledakan gardu yang diduga dipicu **beban lebih** pernah terjadi, misalnya di Pasar Minggu, Jakarta (2022) dan Kuta, Bali (2016). Gardu sering berdiri menempel dengan rumah warga.

Padanan konsep keselamatan proses dalam proyek ini:

| Konsep keselamatan proses | Padanan pada gardu distribusi |
|---|---|
| Bahan berbahaya | Minyak trafo, gas dekomposisi (H₂, C₂H₂, CH₄) |
| Deviasi proses (HAZOP) | Beban lebih, beban tak seimbang, suhu lingkungan tinggi |
| *Runaway* / tekanan berlebih | Degradasi isolasi → gas → tekanan tangki naik |
| *Loss of containment* | Tangki pecah, minyak tumpah |
| Konsekuensi | *Pool fire*, radiasi termal |
| *Layers of protection* | Pembatasan beban, fuse TM / NH fuse, bak penampung minyak, jarak aman |

## 2. Rantai kejadian yang dimodelkan

![Bow-tie](gambar/01_bowtie.png)

| Tahap | Metode | Bagian notebook |
|---|---|---|
| Identifikasi bahaya | HAZOP (IEC 61882) dan diagram *bow-tie* | 3 |
| Penyebab: beban lebih → suhu hot-spot | Model termal **IEC 60076-7** (persamaan beda hingga), laju penuaan isolasi | 5-8 |
| Variasi operasi setahun | Simulasi **Monte Carlo** 2.000 hari × 3 kondisi pembebanan | 9 |
| Frekuensi kebakaran | ***Event tree*** | 10 |
| Konsekuensi | ***Pool fire***: laju pembakaran (Babrauskas), tinggi nyala (Heskestad), radiasi model *solid flame* (Mudan) dengan faktor pandang numerik, pembanding *point source* | 11 |
| Risiko | **Probit** Eisenberg, risiko individu vs jarak, **LOPA** | 12 |
| Penapisan cepat | ***Surrogate model*** Random Forest (regresi + klasifikasi zona) | 13 |

## 3. Cara menjalankan

### Google Colab (disarankan)
1. Klik tombol **Open in Colab** di atas, atau buka [colab.research.google.com](https://colab.research.google.com) → **GitHub** → tempel URL repositori ini → pilih `Analisis_Risiko_Kebakaran_Trafo_Distribusi.ipynb`.
2. Pilih **Runtime → Run all**.
3. Seluruh notebook selesai dalam kurang dari 1 menit. Grafik tersimpan di folder `gambar/` dan tabel di folder `hasil/` pada sesi Colab.

Notebook tidak membutuhkan instalasi tambahan, file lokal, maupun GPU. Semua data dibangkitkan di dalam notebook dengan *seed* tetap (`SEED = 42`), sehingga hasilnya *reproducible*.

### Lokal (opsional)
```bash
git clone https://github.com/USERNAME/analisis-risiko-kebakaran-trafo-distribusi.git
cd analisis-risiko-kebakaran-trafo-distribusi
pip install -r requirements.txt
jupyter notebook Analisis_Risiko_Kebakaran_Trafo_Distribusi.ipynb
```

## 4. Struktur repositori

```
analisis-risiko-kebakaran-trafo-distribusi/
├── Analisis_Risiko_Kebakaran_Trafo_Distribusi.ipynb   # notebook utama (Run All di Colab)
├── README.md
├── requirements.txt
├── LICENSE
├── data/
│   └── contoh_profil_beban_harian.csv   # contoh format input profil beban & suhu per jam
├── gambar/                               # grafik hasil (dibuat ulang saat notebook dijalankan)
└── hasil/                                # tabel hasil CSV (dibuat ulang saat notebook dijalankan)
    ├── hazop_gardu_distribusi.csv
    ├── ringkasan_skenario_beban.csv
    ├── beban_aman_vs_suhu.csv
    ├── monte_carlo_tahunan.csv
    ├── event_tree_frekuensi.csv
    ├── karakteristik_pool_fire.csv
    ├── jarak_ambang_radiasi.csv
    ├── lopa_rumah_3m.csv
    ├── dataset_surrogate.csv
    └── contoh_penapisan_gardu.csv
```

## 5. Metode dan persamaan

### 5.1 Model termal trafo (IEC 60076-7)
Persamaan beda hingga untuk suhu minyak atas $\theta_o$ dan suhu hot-spot belitan $\theta_h$ (langkah waktu 1 menit):

$$D\theta_o = \frac{Dt}{k_{11}\tau_o}\left[\left(\frac{1+K^2R}{1+R}\right)^x \Delta\theta_{or} - (\theta_o - \theta_a)\right]$$

$$D\Delta\theta_{h1} = \frac{Dt}{k_{22}\tau_w}\left[k_{21}K^y \Delta\theta_{hr} - \Delta\theta_{h1}\right],\quad
D\Delta\theta_{h2} = \frac{Dt}{(1/k_{22})\tau_o}\left[(k_{21}-1)K^y \Delta\theta_{hr} - \Delta\theta_{h2}\right]$$

$$\theta_h = \theta_o + \Delta\theta_{h1} - \Delta\theta_{h2}$$

Parameter trafo distribusi ONAN: $x$ = 0,8; $y$ = 1,6; $R$ = 5; $k_{11}$ = 1; $k_{21}$ = 1; $k_{22}$ = 2; $\tau_o$ = 180 menit; $\tau_w$ = 4 menit; $\Delta\theta_{or}$ = 55 K; $Hg_r$ = 23 K.

Laju penuaan relatif isolasi kertas: $V = 2^{(\theta_h-98)/6}$.
Batas suhu hot-spot: **120 °C** (siklik normal) dan **140 °C** (darurat, risiko gelembung gas).

**Verifikasi:** kondisi tunak tepat sama dengan nilai analitik (85 °C / 108 °C pada K = 1, θa = 30 °C). Untuk respons tangga beban 0,5 → 1,0 p.u., galat maksimum terhadap solusi analitik eksponensial adalah 0,03 K (top-oil) dan 0,38 K (hot-spot).

![Verifikasi](gambar/03_verifikasi_model.png)

### 5.2 Event tree
$f_{IE} = \lambda_{dasar}\,\bar V$ (kegagalan isolasi sebanding dengan laju penuaan), lalu cabang: proteksi gagal memutus (PFD 0,1) → tangki pecah (0,3) → penyalaan (0,5) → *pool fire*.

### 5.3 Pool fire
| Besaran | Persamaan / nilai |
|---|---|
| Luas kolam | tanpa bak: $A = V/h_{min}$ dengan $h_{min}$ = 1 cm; dengan bak: luas bak (2×2 m) |
| Laju pembakaran | $\dot m'' = 0{,}039\,(1-e^{-0{,}7D})$ kg/m²·s (minyak trafo, Babrauskas) |
| Laju pelepasan kalor | $\dot Q = \dot m'' A \Delta H_c$, dengan $\Delta H_c$ = 46,4 MJ/kg |
| Tinggi nyala | $L = 0{,}235\dot Q^{2/5} - 1{,}02D$ (Heskestad) |
| Daya emisi permukaan | $SEP = 140e^{-0{,}12D} + 20(1-e^{-0{,}12D})$ kW/m² (Mudan) |
| Fluks ke target | $q'' = SEP \cdot F_{12}$, dengan $F_{12}$ dihitung **numerik** dari silinder nyala (diverifikasi terhadap pendekatan medan jauh) |

### 5.4 Probit dan risiko individu
$Y = -14{,}9 + 2{,}56\ln(t I^{4/3}/10^4)$, $P_{fatal} = \Phi(Y-5)$, $t$ = 30 s.
$IR(d) = f_{pool\,fire}\,P_{fatal}(d)$, dibandingkan dengan kriteria 10⁻⁴ /tahun (tidak dapat ditoleransi) dan 10⁻⁶ /tahun (dapat diterima) untuk masyarakat umum.

### 5.5 Surrogate model ML
4.000 skenario acak disimulasikan dengan model IEC 60076-7. Fiturnya beban puncak, suhu maksimum, durasi puncak, dan rasio beban dasar. Dua model Random Forest dilatih: regresi untuk θh maksimum dan klasifikasi zona (Aman ≤ 120 °C, Waspada 120-140 °C, Bahaya > 140 °C), dengan pembagian data latih/uji 75/25.

## 6. Hasil utama

Angka di bawah berasal dari *run* dengan parameter bawaan (`SEED = 42`).

**Skenario beban harian (θa maks 32 °C):**

| Beban puncak | θh maks | Menit θh > 120 °C | Penuaan (hari ekuivalen/hari) |
|---|---|---|---|
| 80 % | 76,0 °C | 0 | 0,02 |
| 100 % | 91,3 °C | 0 | 0,06 |
| 120 % | 108,8 °C | 0 | 0,33 |
| 150 % | 138,6 °C | 172 | 7,78 |

![Skenario](gambar/04_skenario_hotspot.png)

![Sensitivitas](gambar/05_sensitivitas.png)

**Monte Carlo satu tahun dan event tree:**

| Kondisi pembebanan | Umur isolasi terpakai per tahun | P(θh > 120 °C) per hari | Frekuensi *pool fire* |
|---|---|---|---|
| A. Normal (puncak rata-rata 0,85 p.u.) | 0,03 tahun | 0,0 % | 1,9 × 10⁻⁶ /tahun |
| B. Berat (1,05 p.u.) | 0,13 tahun | 0,2 % | 9,8 × 10⁻⁶ /tahun |
| C. Beban lebih kronis (1,25 p.u.) | 0,98 tahun | 23 % | 7,3 × 10⁻⁵ /tahun |

![Event tree](gambar/07_event_tree.png)

**Konsekuensi pool fire (minyak 400 L):**

| Kasus | Diameter | Laju kalor | Tinggi nyala | Durasi | Jarak sampai < 4 kW/m² |
|---|---|---|---|---|---|
| Tanpa bak penampung | 7,1 m | 71,9 MW | 13,3 m | 3,8 menit | 22,2 m |
| Dengan bak penampung 2×2 m | 2,3 m | 5,7 MW | 5,2 m | 47,4 menit | 10,0 m |

![Radiasi](gambar/08_radiasi_pool_fire.png)

**Risiko individu dan LOPA (rumah pada jarak 3 m, target 10⁻⁵ /tahun):**

| Opsi | Frekuensi fatalitas | Memenuhi target |
|---|---|---|
| Beban lebih, tanpa tambahan | 3,7 × 10⁻⁵ /tahun | Tidak |
| + Bak penampung | 2,7 × 10⁻⁵ /tahun | Tidak |
| + Manajemen beban (ke kondisi normal) | 9,4 × 10⁻⁷ /tahun | Ya |
| + Manajemen beban + bak penampung | 6,8 × 10⁻⁷ /tahun | Ya |

![Risiko individu](gambar/09_risiko_individu.png)

**Surrogate model ML:** regresi R² = 0,997 (MAE 1,26 °C); klasifikasi zona akurasi 94,7 %.

![ML](gambar/10_surrogate_ml.png)

### Kesimpulan singkat
1. Beban lebih adalah deviasi proses yang dominan. Trafo masih tahan terhadap puncak singkat ±120-130 % (berkat inersia termal minyak), tetapi pada puncak 150 % hot-spot melewati 120 °C hampir 3 jam dan penuaan satu hari setara ±8 hari operasi normal.
2. Beban lebih kronis menaikkan umur isolasi yang terpakai per tahun dan frekuensi kebakaran puluhan kali lipat dibanding pembebanan normal.
3. Bak penampung memperkecil kolam api dan jarak bahaya radiasi, tetapi rumah yang menempel dengan gardu (3 m) tetap berada di zona berbahaya. **Pencegahan (manajemen beban) adalah lapisan pelindung paling efektif**, dan kombinasi pencegahan + mitigasi memberi risiko terendah.
4. *Surrogate model* ML meniru model fisika dengan sangat baik, sehingga bisa dipakai untuk penapisan cepat ribuan gardu dari data pengukuran beban rutin.

## 7. Mengubah parameter dan memakai data sendiri
- **Data trafo:** ubah kamus `TRAFO`, `TERMAL`, dan `BATAS` di bagian 4 notebook (daya, volume minyak, parameter termal dari *heat-run test*).
- **Profil beban terukur:** siapkan CSV per jam dengan kolom `jam`, `faktor_beban_pu`, `suhu_lingkungan_C` (lihat `data/contoh_profil_beban_harian.csv`), unggah ke Colab, lalu set `PAKAI_CSV = True` di bagian 5. Jika berkas tidak ditemukan, notebook otomatis kembali ke data sintetis.
- **Probabilitas event tree dan LOPA:** ubah kamus `ET`, `P_HADIR`, `TARGET` (bagian 10 dan 12), idealnya dari statistik gangguan trafo unit PLN setempat.
- **Kebakaran:** ubah kamus `KEBAKARAN` (luas bak penampung, ketebalan tumpahan, tinggi target).

## 8. Asumsi dan keterbatasan
- Profil beban dan suhu lingkungan **sintetis**; perlu kalibrasi dengan data gardu nyata.
- Parameter termal tipikal IEC 60076-7 untuk trafo distribusi ONAN, bukan hasil uji trafo tertentu. Radiasi matahari, angin, dan gardu tertutup tidak dimodelkan secara eksplisit.
- Hubungan $f_{IE} = \lambda_{dasar}\bar V$ adalah penyederhanaan. Kegagalan trafo juga dipicu petir, hubung singkat eksternal, dan kualitas pemeliharaan.
- Probabilitas event tree dan LOPA **ilustratif**.
- Model pool fire mengabaikan kemiringan nyala oleh angin, *fireball*/ledakan tangki, dan penjalaran api ke bangunan. Transmisivitas atmosfer = 1 (konservatif), dan tumpahan tanpa bak diasumsikan menyebar sampai tebal 1 cm (konservatif).
- *Surrogate model* hanya valid di rentang data latih (K 0,6-1,7 p.u.; T 27-38 °C).

## 9. Referensi
1. IEC 60076-7:2018. *Power transformers - Part 7: Loading guide for mineral-oil-immersed power transformers.*
2. IEC 61882:2016. *Hazard and operability studies (HAZOP studies) - Application guide.*
3. CCPS (2000). *Guidelines for Chemical Process Quantitative Risk Analysis*, 2nd ed. AIChE.
4. CCPS (2001). *Layer of Protection Analysis: Simplified Process Risk Assessment.* AIChE.
5. Babrauskas, V. (2016). Heat release rates. *SFPE Handbook of Fire Protection Engineering*, 5th ed. Springer.
6. Heskestad, G. (2016). Fire plumes, flame height, and air entrainment. *SFPE Handbook of Fire Protection Engineering*, 5th ed. Springer.
7. Mudan, K. S. (1984). Thermal radiation hazards from hydrocarbon pool fires. *Progress in Energy and Combustion Science*, 10(1), 59-80.
8. Eisenberg, N. A., Lynch, C. J., & Breeding, R. J. (1975). *Vulnerability Model: A Simulation System for Assessing Damage Resulting from Marine Spills.* U.S. Coast Guard, CG-D-136-75.
9. McGrattan, K. B., Baum, H. R., & Hamins, A. (2000). *Thermal Radiation from Large Pool Fires.* NISTIR 6546.
10. API Standard 521. *Pressure-relieving and Depressuring Systems.*
11. FM Global. *Property Loss Prevention Data Sheet 5-4: Transformers.*
12. IEEE Std 979. *IEEE Guide for Substation Fire Protection.*
13. HSE (2001). *Reducing Risks, Protecting People (R2P2).*
14. El-Harbawi, M., & Al-Mubaddel, F. (2020). Risk of fire and explosion in electrical substations due to the formation of flammable mixtures. *Scientific Reports*, 10, 6295. https://doi.org/10.1038/s41598-020-63354-4
15. Alliander. *transformer-thermal-model* (implementasi Python IEC 60076-7). https://github.com/alliander-opensource/transformer-thermal-model
16. Republika (5 September 2022). *Gardu PLN di Jalan Ketapang Pasar Minggu Terbakar.*
17. Liputan6 (25 Oktober 2016). *Ledakan di Kuta Square Bali, Ini Penjelasan PLN.*
18. Dokumentasi pustaka: [NumPy](https://numpy.org/doc/), [SciPy](https://docs.scipy.org/doc/scipy/), [pandas](https://pandas.pydata.org/docs/), [Matplotlib](https://matplotlib.org/stable/), [scikit-learn](https://scikit-learn.org/stable/).
19. Contoh struktur repositori: [riezqa/3DGasDispersionModel](https://github.com/riezqa/3DGasDispersionModel).

---

**Penyusun:** NAMA_MAHASISWA (NIM) · Mata kuliah ADKP · 2026
**Lisensi:** MIT (lihat `LICENSE`)
