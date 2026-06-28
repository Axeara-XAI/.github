# 🩺 AXARA — Explainable AI (XAI) for Fetal Growth Restriction (FGR) Early Detection

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue.svg?style=for-the-badge&logo=python&logoColor=white" alt="Python Badge">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C.svg?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch Badge">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00.svg?style=for-the-badge&logo=tensorflow&logoColor=white" alt="TensorFlow Badge">
  <img src="https://img.shields.io/badge/Google_Gemini_API-8E75C2.svg?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini Badge">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B.svg?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit Badge">
</p>

---

## 📌 Deskripsi Proyek / Project Overview

**AXARA** (*Explainable AI pada Arsitektur Deep Learning untuk Identifikasi Faktor Risiko Dominan Fetal Growth Restriction Berdasarkan Riwayat Klinis Maternal*) adalah sistem pendukung keputusan klinis cerdas yang dirancang untuk **mendeteksi dini risiko Fetal Growth Restriction (FGR)** secara transparan dan mudah dipahami oleh tenaga medis.

### ⚠️ Masalah Utama (The Challenge)
* **Kesenjangan Fasilitas Medis:** Angka bayi lahir dengan Berat Badan Lahir Rendah (BBLR) dan risiko stunting di daerah terpencil Indonesia masih tinggi akibat distribusi dokter spesialis Sp.OG dan alat USG yang tidak merata.
* **Paradoks "Black-Box" AI:** Model *Deep Learning* konvensional memiliki akurasi yang tinggi (hingga 96%), tetapi perilakunya sulit dijelaskan (*black-box*). Hal ini membuat tenaga kesehatan di klinik primer ragu menggunakannya untuk mengambil keputusan tanpa justifikasi medis yang rasional.

### 💡 Solusi AXARA (Our Solution)
AXARA memadukan performa tinggi dari **Deep Neural Network (DNN)** dengan transparansi dari **SHapley Additive exPlanations (SHAP)** untuk membedah kontribusi faktor risiko secara detail (*glass-box model*). Untuk menjembatani analisis angka rumit dengan pemahaman klinis praktis, AXARA mengintegrasikan **Google Gemini LLM API** untuk menerjemahkan visualisasi matematika XAI menjadi **laporan narasi medis berbahasa Indonesia** secara otomatis, berperan sebagai *virtual second opinion* bagi bidan maupun dokter di puskesmas pelosok.

---

## 🛠️ Arsitektur & Alur Kerja / System Architecture

```mermaid
flowchart LR
    A[Input Data Klinis Ibu] --> B[Model DNN Predictor]
    B -->|Prediksi Risiko FGR| C[Analisis SHAP XAI]
    C -->|Ekstraksi Kontribusi Fitur| D[Gemini LLM API]
    D -->|Generasi Laporan Naratif & Saran Medis| E[Web Dashboard Interaktif]
    E -->|Membantu| F[Pengambilan Keputusan Klinis]
    style A fill:#e1f5fe,stroke:#0288d1,stroke-width:2px
    style B fill:#ede7f6,stroke:#5e35b1,stroke-width:2px
    style C fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style D fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style E fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style F fill:#e0f2f1,stroke:#00796b,stroke-width:2px
```

1. **Input Data Klinis Maternal:** Tenaga kesehatan memasukkan parameter demografi, parity, dan riwayat klinis ibu hamil.
2. **DNN Modeling:** Model memprediksi probabilitas FGR berdasarkan pola data latih (Kaggle dataset dengan 101.400+ rekam medis).
3. **Analisis SHAP:** Mengalkulasi nilai kontribusi Shapley dari masing-masing fitur klinis ibu hamil terhadap prediksi FGR.
4. **Narasi Medis Gemini:** Model LLM membaca kontribusi numerik SHAP dan menyusun teks penjelas rasional dan rekomendasi tindakan klinis dalam Bahasa Indonesia yang alami.
5. **Interactive Dashboard:** Menyajikan hasil prediksi risiko, grafik kontribusi SHAP, dan narasi penjelasan dalam satu antarmuka pengguna yang ramah dan intuitif.

---

## 📂 Struktur Repositori Organisasi / Organization Repositories

Repositori utama di bawah organisasi **Axeara XAI** dikelompokkan sebagai berikut:

* [**`site-app`**](https://github.com/Axeara-XAI/site-app) — Portal utama dan landing page interaktif sistem AXARA.
* [**`demo-dashboard-app`**](https://github.com/Axeara-XAI/demo-dashboard-app) — Purwarupa dashboard web (Streamlit/Flask) untuk uji coba model prediksi, visualisasi SHAP, dan integrasi narasi Gemini.
* [**.github**](https://github.com/Axeara-XAI/.github) — Konfigurasi profil organisasi serta template dokumentasi publik.

---

## 📋 Variabel Klinis Maternal yang Dianalisis / Analyzed Variables

AXARA menganalisis variabel komprehensif untuk memetakan potensi hambatan pertumbuhan janin:

| Kategori Variabel | Nama Parameter & Kode Fitur |
| :--- | :--- |
| **Demografi & Kebiasaan** | Usia Ibu (`MAGE`), Usia Ayah (`FAGE`), Pendidikan (`MEDUC`, `FEDUC`), Status Pernikahan (`MARITAL`), Ras/Etnis (`RACEMOM`, `RACEDAD`, dll), Konsumsi Rokok (`CIGNUM`), Konsumsi Alkohol (`DRINKNUM`) |
| **Klinis & Riwayat Medis** | Kenaikan Berat Badan Ibu (`GAINED`), Riwayat Penyakit (Anemia, Jantung, Paru, Diabetes, Herpes, Ginjal), Masalah Kehamilan (Hipertensi Kronis/Gestasional, Eklamsia, Masalah Serviks/Rahim), Kondisi Ketuban (`HYDRAM`), Hemoglobin (`HEMOGLOB`) |
| **Faktor Paritas** | Jumlah Kunjungan Antenatal (`VISITS`), Usia Kehamilan (`WEEKS`), Total Kehamilan (`TOTALP`), Riwayat Kelahiran Mati (`BDEAD`), Riwayat Cukup Bulan (`TERMS`), Riwayat Prematur (`PRETERM`), Riwayat Bayi Bermasalah (`PINFANT`) |

---

## 👥 Anggota Tim Pengusul / The Development Team

Proyek ini dikembangkan oleh Tim Riset **Universitas Teknologi Yogyakarta** untuk **Program Kreativitas Mahasiswa Riset Eksakta (PKM-RE) 2026**:

1. **Sherlly Briliant Saputri** (Informatika) — *Ketua Tim (Koordinasi Akademik, Manajemen Proyek & Dokumen)*
2. **Syafiqka Emalinda Aflikha** (Informatika) — *Anggota (Studi Literatur, Standardisasi & Komunikasi Publik)*
3. **Risang Haryo Pamungkas Bimani Sakti** (Informatika) — *Anggota (Arsitektur DNN, Pemodelan XAI & Integrasi API Gemini)*
4. **Ica Nurcahya** (Informatika Medis) — *Anggota (Validasi Klinis, Analisis Laporan & Interoperabilitas Data)*
5. **Hartono Adji Susanto** (Sains Data) — *Anggota (Akuisisi Data, Pre-processing, Pengujian Metrik & Evaluasi Model)*

👨‍🏫 **Dosen Pendamping:** Ledy Elsera Astrianty, S.Kom., M.Kom.

---

## 🎓 Kemitraan & Afiliasi

* **Laboratorium Komputasi Kampus 1, Universitas Teknologi Yogyakarta**
* Ditjen Diktiristek, Kementerian Pendidikan, Kebudayaan, Riset, dan Teknologi Republik Indonesia (Hibah PKM-RE 2026).
