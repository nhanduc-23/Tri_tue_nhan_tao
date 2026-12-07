# Smart Waste Sorter & Tracker (EcoSorter AI)

Hệ thống AI hỗ trợ nhận diện và hướng dẫn phân loại rác thải tại nguồn qua camera thời gian thực, sử dụng mô hình **YOLOv8n** lượng tử hóa **ONNX INT8** kết hợp máy chủ **FastAPI** và giao diện **Web/PWA**.

* **Nhóm thực hiện:** Nguyễn Nhân Đức (24021091), Hà Sơn Tùng (24021215), Nguyễn Cao Bảo Long (24020206), Nguyễn Huy Trọng (24020332), Bùi Thái Sơn (24021195)
* **Giảng viên hướng dẫn:** Nguyễn Lưu Tú
* **Video Demo vận hành thực tế:** `https://drive.google.com/drive/folders/1tcihsHyrOOuRY_3o6mu9Mtpl1pwVsjH5?usp=sharing`

---

## Cấu trúc thư mục dự án

```text
Tri_tue_nhan_tao/
├── models/                          # Trọng số mô hình AI
│   ├── best.pt                      # Mô hình YOLOv8n PyTorch gốc (6.20 MB)
│   └── waste_yolov8_int8.onnx       # Mô hình lượng tử hóa ONNX INT8 triển khai chính thức (3.33 MB)
├── ai_core/                         # Lõi xử lý và tối ưu hóa AI
│   ├── export_onnx.py               # Script chuyển đổi best.pt sang ONNX INT8
│   ├── inference.py                 # Module suy luận ONNX Runtime & bộ lọc hậu xử lý
│   └── test_camera.py               # Script kiểm thử độc lập qua webcam (kèm Temporal Voting 3/5)
├── backend/                         # Máy chủ REST API & Luật phân loại
│   ├── main.py                      # Điểm khởi chạy FastAPI (gắn đồng thời API và giao diện tĩnh)
│   ├── mock_inference.py            # Dữ liệu giả lập phục vụ kiểm thử giao diện độc lập
│   ├── rules.json                   # Tập luật ánh xạ nhãn rác -> màu thùng & hướng dẫn sơ chế
│   ├── requirements.txt             # Danh sách thư viện môi trường
│   └── tools/                       # Các công cụ tiện ích hỗ trợ Backend
├── frontend/                        # Giao diện người dùng Web / PWA
│   ├── index.html                   # Trang giao diện chính (Camera Live & Chụp ảnh tĩnh)
│   ├── app.js                       # Xử lý luồng camera, Adaptive Frame Throttling, vẽ BBox & xuất CSV
│   ├── manifest.json                # Cấu hình Progressive Web App (PWA)
│   ├── sw.js                        # Service Worker hỗ trợ tài nguyên tĩnh
│   ├── offline.html                 # Trang thông báo khi mất kết nối mạng
│   └── icons/                       # Bộ biểu tượng ứng dụng
├── docs/                            # Tài liệu thiết kế kỹ thuật
│   └── api-contract.md              # Hợp đồng giao tiếp REST API (/health, /detect)
├── training_logs/                   # Toàn bộ kết quả, log và biểu đồ huấn luyện trên Kaggle GPU
├── requirements.txt                 # Danh sách thư viện cài đặt chuẩn
└── README.md                        # Tài liệu hướng dẫn cài đặt và sử dụng
