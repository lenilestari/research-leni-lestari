# AISFormer — Implementasi Lengkap
## Replikasi Yu et al. (2025) Ocean Engineering 340, 122098
## Studi Kasus: Pelabuhan Boom Baru, Palembang

---

## Cara Pakai

### 1. Install dependencies
```bash
pip install torch numpy pandas scikit-learn matplotlib tqdm requests
```

### 2. Download Data DMA (GRATIS)
Jalankan script download:
```bash
python 00_download_data.py
```

### 3. Preprocessing (7 langkah persis jurnal)
```bash
python 01_preprocessing.py
```

### 4. Training AISFormer
```bash
python 02_train_aisformer.py
```

### 5. Evaluasi & Visualisasi
```bash
python 03_evaluate.py
```

---

## Struktur File
```
aisformer_boombaru/
├── README.md
├── 00_download_data.py       ← Download dataset DMA
├── 01_preprocessing.py       ← 7-step preprocessing (persis jurnal)
├── 02_train_aisformer.py     ← Model + Training loop
├── 03_evaluate.py            ← Evaluasi ADE + visualisasi
├── model/
│   ├── four_hot_encoder.py   ← Four-hot encoding (Section 3.2 jurnal)
│   ├── fsa_attention.py      ← Frequency-aware Self-Attention (Section 3.3)
│   └── aisformer.py          ← Full AISFormer architecture
└── data/
    └── (dataset disimpan di sini)
```

---

## Referensi
Yu, Q., Yin, X., Geng, X., Chen, S., Yang, J. (2025).
AISFormer for long-term vessel trajectory prediction.
Ocean Engineering, 340, 122098.
https://doi.org/10.1016/j.oceaneng.2025.122098
