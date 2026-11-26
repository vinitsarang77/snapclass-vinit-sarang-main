# 📸 SnapClass — AI-Powered Smart Attendance System
**SnapClass** is a full-stack, AI-powered smart attendance web application designed to automate classroom attendance tracking. By combining **computer vision (facial recognition)** and **audio processing (voice recognition)** with a cloud-backed **Supabase** database, SnapClass eliminates manual roll calls and proxy attendance while providing dedicated dashboards for teachers and students.

---

## 🚀 Live Demo

👉 **[Launch SnapClass Live App](https://snapclass-landing-page-sable.vercel.app/)**

*(Note: Because the app runs heavy AI models on a free cloud tier, it may take a few seconds to wake up on the first visit.)*

---

## ✨ Key Features

* **🧠 Automated Face Recognition Attendance:** Uses `dlib` 128-dimensional facial embeddings and a `scikit-learn` Support Vector Machine (SVM) classifier to identify multiple students from a single classroom photo.
* **🎙️ Voice Biometric Verification:** Extracts voice embeddings using `Resemblyzer` and `Librosa` for multi-modal student verification.
* **👨‍🏫 Teacher Dashboard:** Create subjects, generate shareable join links and QR codes (`segno`), upload classroom photos to mark attendance automatically, and view attendance records.
* **👨‍🎓 Student Dashboard:** Register biometric profiles (face & voice), enroll in subjects via join codes (`?join-code=CS101`), and track personal attendance history.
* **🔐 Secure Authentication & Cloud Storage:** Password hashing via `bcrypt` and real-time relational data management powered by **Supabase**.

---

## 🛠️ Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Frontend / Web Framework** | Streamlit, Custom CSS |
| **Backend & Database** | Python 3.11, Supabase (PostgreSQL), Bcrypt |
| **Computer Vision (Face AI)** | `dlib`, `face_recognition`, Scikit-learn (SVM), Pillow, NumPy |
| **Audio Processing (Voice AI)** | `Resemblyzer`, `Librosa`, PyTorch |
| **Utilities** | Pandas, Segno (QR Code Generation) |

---

## 📂 Project Structure

```text
Snap_Class/
├── app.py                          # Main application entry point & routing
├── requirements.txt                # Project dependencies
└── src/
    ├── components/                 # Reusable UI components & dialogs
    │   ├── dialog_auto_enroll.py   # Auto-enrollment via ?join-code URL
    │   ├── dialog_enroll.py        # Manual subject enrollment modal
    │   ├── footer.py
    │   ├── header.py
    │   └── subject_card.py
    ├── database/                   # Supabase client & CRUD operations
    │   ├── config.py
    │   └── dp.py
    ├── pipelines/                  # AI/ML inference & training pipelines
    │   ├── face_pipeline.py        # dlib embeddings + SVM classifier
    │   └── voice_pipeline.py       # Resemblyzer voice embeddings
    ├── screens/                    # Role-based application views
    │   ├── home_screen.py
    │   ├── student_screen.py
    │   └── teacher_screen.py
    └── ui/
        └── base_layout.py          # Global styling & dashboard themes
```

---
## 👤 Author

**Vinit Sarang**  
* M.Tech in Computer Science — SVNIT Surat  
* Full-Stack & AI/ML Developer
