# 🦾 Inverse Kinematics Planar Robot 3-DOF
### Perbandingan Pendekatan Machine Learning, Deep Learning, dan Reinforcement Learning

---

[![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.x-EE4C2C?logo=pytorch)](https://pytorch.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.7-F7931E?logo=scikit-learn)](https://scikit-learn.org/)
[![Gymnasium](https://img.shields.io/badge/Gymnasium-1.2-4B8BBE)](https://gymnasium.farama.org/)
[![StableBaselines3](https://img.shields.io/badge/StableBaselines3-2.8-success)](https://stable-baselines3.readthedocs.io/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## 📌 Deskripsi Proyek

Proyek ini mengeksplorasi solusi **Inverse Kinematics (IK)** untuk robot planar **3-DOF** (3 Degrees of Freedom) menggunakan tiga pendekatan berbasis data:

| Pendekatan | Metode | Library |
|---|---|---|
| 🤖 Machine Learning | SVR (RBF), Gradient Boosting | `scikit-learn` |
| 🧠 Deep Learning | MLP dengan FK Loss (Cartesian Space) | `PyTorch` |
| 🕹️ Reinforcement Learning | PPO Agent | `Gymnasium` + `Stable-Baselines3` |

Robot memiliki konfigurasi:
- **L1 = 0.5 m** (shoulder)
- **L2 = 0.4 m** (elbow)
- **L3 = 0.3 m** (wrist)
- Total reach: **1.2 m**

---

## 📊 Hasil Perbandingan Akurasi

Grafik berikut menunjukkan perbandingan **Mean End-Effector Error (cm)** dari keempat metode:

![Perbandingan Akurasi IK — ML vs DL vs RL](images/perbandingan_akurasi_ik.png)

| Metode | Mean EE Error | Dataset? | Waktu Training |
|---|---|---|---|
| SVR (RBF) | **15.31 cm** | ✅ Ya | ~338 detik |
| Gradient Boosting | **16.91 cm** | ✅ Ya | ~176 detik |
| Deep Learning (MLP) | **2.45 cm** ⭐ | ✅ Ya | ~100 epoch |
| RL (PPO) | **5.98 cm** | ❌ Tidak perlu | 1.8M timesteps |

> ⭐ **Deep Learning (MLP)** mencapai akurasi terbaik dengan mean error hanya **2.45 cm**, unggul jauh dari metode ML klasik.

---

## 📈 Visualisasi Hasil

### Distribusi Error — Semua Metode
![Distribusi Error End-Effector](images/output_7.png)

### Training Curve — Deep Learning
![Training Curve DL](images/output_4.png)

### Learning Curve — Reinforcement Learning (PPO)
![Learning Curve RL](images/output_5.png)

### Visualisasi Robot 3-DOF
![Visualisasi Robot](images/output_0.png)

---

## 🗂️ Struktur Proyek

```
4DOF/
├── inverse_kinematics_robot_3dof.ipynb   # Notebook utama
├── images/                                # Semua grafik & visualisasi
│   ├── perbandingan_akurasi_ik.png        # Bar chart perbandingan akurasi
│   ├── output_0.png                       # Visualisasi robot 3-DOF
│   ├── output_1.png                       # Robot reachability workspace
│   ├── output_2.png                       # Dataset distribution
│   ├── output_3.png                       # ML error distribution
│   ├── output_4.png                       # DL training curve
│   ├── output_5.png                       # RL learning curve & reward
│   ├── output_6.png                       # Bar chart akurasi (alt)
│   └── output_7.png                       # Distribusi error semua metode
├── rl_best/
│   └── best_model.zip                     # Model PPO terbaik (checkpoint)
└── README.md
```

---

## 🚀 Cara Menjalankan

### 1. Clone Repository
```bash
git clone https://github.com/BesliPakpahan/inverse_kinematics_robot_3dof.git
cd inverse_kinematics_robot_3dof
```

### 2. Install Dependencies
```bash
pip install gymnasium stable-baselines3 scikit-learn torch matplotlib numpy tqdm pandas
```

### 3. Jalankan Notebook
```bash
jupyter notebook inverse_kinematics_robot_3dof.ipynb
```

> **Catatan:** Jalankan cell secara berurutan dari atas ke bawah. Cell training (SVR, DL, RL) membutuhkan waktu yang cukup lama (~15-30 menit total).

---

## 🧩 Penjelasan Metode

### 🤖 Machine Learning (Supervised)
- **Input:** Posisi target `(x, y)` dengan encoding `sin/cos`
- **Output:** Sudut sendi `(θ1, θ2, θ3)` dalam radian
- Model dilatih dengan 13.500 sampel dari FK sampling
- **SVR (RBF):** Mean Error = **15.31 cm**
- **Gradient Boosting:** Mean Error = **16.91 cm**

### 🧠 Deep Learning (PyTorch MLP)
- **Arsitektur:** Input(2) → 256 → 256 → 128 → 64 → Output(3)
- **Loss function:** Dihitung di **ruang Cartesian** (bukan angle space) melalui differentiable FK
- **Optimizer:** Adam dengan scheduler ReduceLROnPlateau
- **Hasil:** Mean Error = **2.45 cm** ✅

### 🕹️ Reinforcement Learning (PPO via Gymnasium)
- **Environment:** Custom `PlanarRobot3DOFEnv` dengan reward berbasis jarak ke target
- **Joint limits realistis:**
  - θ1 (shoulder): [-180°, +180°]
  - θ2 (elbow): [-120°, +120°]
  - θ3 (wrist): [-90°, +90°]
- **Training:** 1.8 juta timesteps dengan `EvalCallback`
- **Hasil:** Success rate **46.5%**, Mean Error = **5.98 cm**

---

## 📝 Dataset

Dataset dibangkitkan menggunakan **Forward Kinematics (FK) Sampling**:
- **Total sampel:** 18.000
- **Reachable:** 16.876 (93.8%) — digunakan untuk training
- **Unreachable:** 1.124 (6.2%) — dibuang
- **Train/Test split:** 80% / 20%

---

## 📖 Kesimpulan

1. **Deep Learning (MLP)** adalah pendekatan terbaik dengan error terendah (**2.45 cm**)
2. **ML klasik (SVR, GBR)** cukup cepat dilatih tetapi akurasi rendah untuk masalah non-linear ini
3. **RL (PPO)** tidak memerlukan dataset dan dapat menggeneralisasi lebih baik, namun memerlukan waktu training jauh lebih lama
4. Validasi **reachability** sebelum prediksi sangat penting untuk menghindari solusi yang tidak valid

---

## 👤 Author

**Besli Pakpahan**  
Proyek ini dikembangkan sebagai bagian dari studi **Legged Robot** — Semester 6  
📧 besli@robot.local | 🔗 [GitHub](https://github.com/BesliPakpahan)

---

*© 2026 Besli Pakpahan. All rights reserved.*
