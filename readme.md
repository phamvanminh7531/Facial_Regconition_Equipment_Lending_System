<div align="center">

# 🔧 Equipment Lending System Using Facial Recognition

**Hệ thống Quản lý Mượn/Trả Thiết bị Bằng Nhận diện Khuôn mặt (MTCNN + FaceNet + SVM) & Mã QR trên Raspberry Pi 4**

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.0.1-092E20?style=for-the-badge&logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Channels](https://img.shields.io/badge/Channels-Redis_WebSocket-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://channels.readthedocs.io/)
[![FaceNet](https://img.shields.io/badge/AI-MTCNN_%2B_FaceNet_%2B_SVM-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://github.com/phamvanminh7531/Facial_Regconition_Equipment_Lending_System)
[![Raspberry Pi](https://img.shields.io/badge/Edge-Raspberry_Pi_4-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white)](https://www.raspberrypi.com/)

<p>
  <strong>🌐 Ngôn ngữ / Language:</strong>
  <strong>Tiếng Việt</strong> | <a href="./README.en.md">English</a>
</p>

</div>

---

## 📖 Giới thiệu

Hệ thống hỗ trợ tự động hóa quy trình **mượn và trả thiết bị học tập / phòng lab** cho sinh viên thông qua kết hợp giữa **nhận diện khuôn mặt chạy tại biên (Raspberry Pi 4)**, **mã QR định danh thiết bị** và **hệ thống web quản lý thời gian thực (Django + Redis WebSocket)**.

### 3 thành phần chính của dự án
1. **`model_training/`:** Pipeline căn chỉnh khuôn mặt bằng **MTCNN**, trích xuất đặc trưng bằng **FaceNet (`20180402-114759.pb`)** và huấn luyện bộ phân loại **SVM (`classifier.py`)**.
2. **`Raspberry_camera_core/`:** Module camera chạy trên **Raspberry Pi 4** (`picamera2` / OpenCV) để nhận diện sinh viên trực tiếp tại quầy và gọi API mượn/trả thiết bị.
3. **`student_management_sys/`:** Hệ thống web **Django 5.0.1 + DRF + Django Channels + Redis**, tự động sinh mã QR (`UUID`) cho từng thiết bị, quản lý môn học/lịch học và cập nhật trạng thái mượn/trả theo thời gian thực qua WebSocket (`/ws/`).

---

## 🧠 Sơ đồ mô hình nhận diện khuôn mặt

Sử dụng **MTCNN** để phát hiện và căn chỉnh vùng khuôn mặt trong khung hình, đưa qua mạng **FaceNet** để trích xuất vector đặc trưng (embedding), sau đó phân loại danh tính sinh viên bằng **SVM**:

<div align="center">
  <img width="765" alt="Face Recognition Model Diagram" src="https://github.com/user-attachments/assets/d75b4aab-6770-4f54-b43c-b040be83e4e8">
</div>

---

## 🏗️ Sơ đồ ngữ cảnh & Đấu nối phần cứng

| Sơ đồ ngữ cảnh (Context Diagram) | Sơ đồ đấu nối (Wiring Diagram) |
| :---: | :---: |
| <img width="763" alt="Context Diagram" src="https://github.com/user-attachments/assets/ebde4d17-2731-4e6b-8975-36a58080dc50"> | <img width="747" alt="Wiring Diagram" src="https://github.com/user-attachments/assets/0783b7df-d9b0-4d27-a986-35fdd754db02"> |

---

## ✨ Kết quả & Hình ảnh Demo thực tế

| Demo #1 | Demo #2 |
| :---: | :---: |
| ![result2](https://github.com/user-attachments/assets/1d7cf880-d93a-4639-8f3c-2f12631947e7) | ![hardware prototype](https://github.com/user-attachments/assets/64007c7c-f6ab-4560-b387-4b9dab327aed) |

---

## 🔌 API & Routes chính (`student_management_sys/api/`)

| Giao thức | Endpoint | Mô tả |
| :-: | --- | --- |
| `HTTP` | `/student-borrow/<code>` | Ghi nhận sinh viên mượn thiết bị theo mã sinh viên |
| `HTTP` | `/item-return/<item_id>` | Xử lý trả thiết bị theo mã UUID (quét từ QR code) |
| `HTTP` | `/item-borrow-list/` | Danh sách lịch sử mượn/trả thiết bị (cập nhật real-time) |
| `HTTP` | `/student-list/`, `/add-student/`, `/delete-student/<pk>` | Quản lý danh sách sinh viên |
| `HTTP` | `/item-list/`, `/add-item/`, `/add-item-category/` | Quản lý danh mục & thiết bị *(tự động sinh ảnh QR PNG theo UUID)* |
| `HTTP` | `/subject-list/`, `/subject-detail/<pk>` | Quản lý môn học, danh sách sinh viên & lịch học |
| `REST` | `/post/` | DRF ViewSet quản lý bản ghi `ItemBorrow` |
| `WebSocket` | `/ws/` | Stream cập nhật bảng mượn/trả real-time (`ItemBorrowConsumer`) |

---

## 📁 Cấu trúc thư mục

```text
Facial_Regconition_Equipment_Lending_System/
├── model_training/
│   ├── models/                    # Trọng số FaceNet (20180402-114759.pb & checkpoint)
│   ├── src/                       # align_dataset_mtcnn.py, facenet.py, classifier.py, face_rec_cam.py...
│   └── requirements.txt
├── Raspberry_camera_core/
│   ├── align/                     # Trọng số MTCNN (det1/2/3.npy)
│   ├── models/                    # FaceNet .pb & SVM facemodel.pkl
│   ├── facenet.py
│   ├── face_rec_cam.py            # Nhận diện khuôn mặt real-time & giao tiếp backend
│   └── requirements.txt
├── student_management_sys/
│   ├── api/                       # Models (Student, Item, ItemBorrow, Subject), Views, WebSocket
│   ├── student_management_sys/    # Cấu hình Django & ASGI
│   ├── templates/api/             # Giao diện quản lý web
│   ├── requirements.txt
│   └── manage.py
└── huong_dan_cai_dat.txt
```

---

## 🚀 Hướng dẫn cài đặt & chạy

### 1. Yêu cầu
- Đã cài đặt và khởi chạy **Redis Server** (cho Django Channels).
- Python 3.x (khuyến nghị tạo virtual environment).

### 2. Cài đặt

```bash
git clone https://github.com/phamvanminh7531/Facial_Regconition_Equipment_Lending_System.git
cd Facial_Regconition_Equipment_Lending_System

python -m venv env
# Windows: env\Scripts\activate
# macOS / Linux: source env/bin/activate

pip install -r ./Raspberry_camera_core/requirements.txt
pip install -r ./student_management_sys/requirements.txt
```

### 3. Khởi chạy (2 terminal song song)

```bash
# Terminal 1: Web quản lý & WebSocket server
python ./student_management_sys/manage.py runserver

# Terminal 2: Camera nhận diện khuôn mặt
python ./Raspberry_camera_core/face_rec_cam.py
```

---

## ⚠️ Lưu ý bảo mật
- Repository hiện có kèm tệp thử nghiệm `student_management_sys/account.txt`, `db.sqlite3` và `dump.rdb`; khi triển khai thực tế hãy gỡ bỏ dữ liệu mẫu, đặt `DEBUG = False` và đưa `SECRET_KEY` vào biến môi trường.

---

<div align="center">
  Made with ❤️ by <strong>Phạm Văn Minh</strong>
</div>
