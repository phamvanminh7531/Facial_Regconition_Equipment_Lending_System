<div align="center">

# 🔧 Equipment Lending System Using Facial Recognition

**Automated Lab/Equipment Lending & Return System with MTCNN, FaceNet, SVM & QR Codes on Raspberry Pi 4**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.0.1-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Channels](https://img.shields.io/badge/Channels-Redis_WebSocket-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://channels.readthedocs.io/)
[![FaceNet](https://img.shields.io/badge/AI-MTCNN_%2B_FaceNet_%2B_SVM-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://github.com/phamvanminh7531/Facial_Regconition_Equipment_Lending_System)
[![Raspberry Pi](https://img.shields.io/badge/Edge-Raspberry_Pi_4-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/)

<p>
  <strong>🌐 Language / Ngôn ngữ:</strong>
  <a href="./readme.md">Tiếng Việt</a> | <strong>English</strong>
</p>

</div>

---

## 📖 Overview

This system automates **student equipment borrowing and returns** by combining **edge facial recognition on Raspberry Pi 4**, **UUID-based QR codes** for equipment tracking, and a **real-time Django + Redis WebSocket management portal**.

### 3 Core Modules
1. **`model_training/`:** Face alignment with **MTCNN**, embedding extraction using **FaceNet (`20180402-114759.pb`)**, and **SVM classifier training (`classifier.py`)**.
2. **`Raspberry_camera_core/`:** Edge camera worker for **Raspberry Pi 4** (`picamera2` / OpenCV) performing live student identification and calling backend lending APIs.
3. **`student_management_sys/`:** **Django 5.0.1 + DRF + Channels + Redis** portal that auto-generates PNG QR codes (`UUID`) for every item, manages courses/schedules, and pushes live borrow/return updates over WebSocket (`/ws/`).

---

## 🧠 Face Recognition Model Diagram

**MTCNN** detects and aligns faces in each frame, **FaceNet** extracts deep feature embeddings, and an **SVM classifier** identifies the student:

<div align="center">
  <img width="765" alt="Face Recognition Model Diagram" src="https://github.com/user-attachments/assets/d75b4aab-6770-4f54-b43c-b040be83e4e8">
</div>

---

## 🏗️ Context & Hardware Wiring Diagrams

| Context Diagram | Wiring Diagram |
| :---: | :---: |
| <img width="763" alt="Context Diagram" src="https://github.com/user-attachments/assets/ebde4d17-2731-4e6b-8975-36a58080dc50"> | <img width="747" alt="Wiring Diagram" src="https://github.com/user-attachments/assets/0783b7df-d9b0-4d27-a986-35fdd754db02"> |

---

## ✨ Hardware Demo & Results

| Demo #1 | Demo #2 |
| :---: | :---: |
| ![result2](https://github.com/user-attachments/assets/1d7cf880-d93a-4639-8f3c-2f12631947e7) | ![hardware prototype](https://github.com/user-attachments/assets/64007c7c-f6ab-4560-b387-4b9dab327aed) |

---

## 🔌 API & Routes (`student_management_sys/api/`)

| Protocol | Endpoint | Description |
| :-: | --- | --- |
| `HTTP` | `/student-borrow/<code>` | Record equipment borrowing by student code |
| `HTTP` | `/item-return/<item_id>` | Process item return by UUID (scanned from QR code) |
| `HTTP` | `/item-borrow-list/` | Real-time borrow/return log dashboard |
| `HTTP` | `/student-list/`, `/add-student/`, `/delete-student/<pk>` | Student CRUD management |
| `HTTP` | `/item-list/`, `/add-item/`, `/add-item-category/` | Equipment & category management *(auto-generates UUID QR PNGs)* |
| `HTTP` | `/subject-list/`, `/subject-detail/<pk>` | Subjects, enrolled students, and class schedules |
| `REST` | `/post/` | DRF ViewSet for `ItemBorrow` records |
| `WebSocket` | `/ws/` | Live borrow/return event stream (`ItemBorrowConsumer`) |

---

## 📁 Project Structure

```text
Facial_Regconition_Equipment_Lending_System/
├── model_training/
│   ├── models/                    # FaceNet pretrained weights (20180402-114759.pb)
│   ├── src/                       # align_dataset_mtcnn.py, facenet.py, classifier.py...
│   └── requirements.txt
├── Raspberry_camera_core/
│   ├── align/                     # MTCNN weights (det1/2/3.npy)
│   ├── models/                    # FaceNet .pb & trained SVM facemodel.pkl
│   ├── facenet.py
│   ├── face_rec_cam.py            # Live camera recognition & API client
│   └── requirements.txt
├── student_management_sys/
│   ├── api/                       # Models, Views, Serializers, WebSocket consumer
│   ├── student_management_sys/    # Django & ASGI config
│   ├── templates/api/             # Management web templates
│   ├── requirements.txt
│   └── manage.py
└── huong_dan_cai_dat.txt
```

---

## 🚀 Setup & Run

### 1. Prerequisites
- **Redis Server** running locally (required by Django Channels).
- Python 3.x (virtual environment recommended).

### 2. Install Dependencies

```bash
git clone https://github.com/phamvanminh7531/Facial_Regconition_Equipment_Lending_System.git
cd Facial_Regconition_Equipment_Lending_System

python -m venv env
# Windows: env\Scripts\activate
# macOS / Linux: source env/bin/activate

pip install -r ./Raspberry_camera_core/requirements.txt
pip install -r ./student_management_sys/requirements.txt
```

### 3. Run Both Services (2 Terminals)

```bash
# Terminal 1: Django web & WebSocket server
python ./student_management_sys/manage.py runserver

# Terminal 2: Edge facial recognition camera loop
python ./Raspberry_camera_core/face_rec_cam.py
```

---

## ⚠️ Security Note
- The repository includes demo artifacts (`student_management_sys/account.txt`, `db.sqlite3`, `dump.rdb`). Remove test data, set `DEBUG = False`, and load `SECRET_KEY` from environment variables before production deployment.

---

<div align="center">
  Made with ❤️ by <strong>Pham Van Minh</strong>
</div>
