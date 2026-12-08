# EcoSort AI — Bức tranh kỹ thuật

Ứng dụng phân loại rác từ ảnh, cung cấp hướng dẫn xử lý, tài khoản người dùng, lịch sử quét và bảng xếp hạng. Backend Python/FastAPI phục vụ cả API lẫn trang HTML; mô hình ONNX được chạy cục bộ trong tiến trình backend, dữ liệu ứng dụng lưu trong MySQL.
web chạy: https://project37-production-00aee531.up.railway.app/
## 1. Công nghệ sử dụng

| Mảng | Công nghệ | Phiên bản được khai báo | Vai trò |
| --- | --- | --- | --- |
| Frontend | HTML, CSS và JavaScript thuần (inline trong `backend/index.html`) | Không áp dụng | Giao diện người dùng, gửi yêu cầu API và hiển thị kết quả. Không có React/Vue hay Node.js build step. |
| Frontend | Tailwind CSS CDN | Không ghim; dùng `https://cdn.tailwindcss.com` | Utility CSS và cấu hình giao diện. |
| Frontend | Lucide Icons CDN | Không ghim; URL dùng `lucide@latest` | Biểu tượng giao diện. |
| Frontend | Google Fonts: Inter, Plus Jakarta Sans | Không có phiên bản package | Font giao diện, tải từ Google Fonts. |
| Backend | Python | Tối thiểu 3.10 theo cú pháp; không có file khóa phiên bản | Ngôn ngữ chạy API và logic nghiệp vụ. |
| Backend | FastAPI, Uvicorn | Không ghim trong requirements | Khai báo API, phục vụ ứng dụng ASGI và trang HTML. |
| Backend | `python-multipart` | Không ghim | Đọc ảnh tải lên dạng multipart/form-data. |
| Backend | SQLAlchemy | Không ghim | ORM, định nghĩa model dữ liệu và truy vấn database. |
| Backend | `python-dotenv` | Không ghim | Đọc cấu hình từ `backend/.env`. |
| Backend | PyJWT (`pyjwt`), bcrypt | Không ghim | Tạo/kiểm tra JWT và băm/xác minh mật khẩu. |
| Backend | `cryptography` | Không ghim | Thư viện mật mã được khai báo trong requirements. |
| AI / suy luận | ONNX Runtime (`onnxruntime`) | Không ghim | Nạp và chạy model ONNX bằng CPU. |
| AI / xử lý ảnh | Pillow (`pillow`), NumPy (`numpy`) | Không ghim | Đọc, chỉnh hướng, chuyển đổi/kích thước ảnh và tạo tensor đầu vào. |
| AI / model | MobileNetV2, model ONNX | Metadata model có `imageSize: 224`; model card ghi alpha 0.35 | Phân loại các nhãn Trash, Plastic, Paper, Metal, Glass, Cardboard và None. |
| Database | MySQL + PyMySQL (`pymysql`) | Không ghim phiên bản MySQL hoặc PyMySQL | Lưu tài khoản, loại rác, hướng dẫn, lịch sử quét và điểm. |
| Hạ tầng | Cấu hình môi trường `.env`, CORS | Không có Docker Compose hoặc cấu hình deploy trong repository | Cấu hình kết nối MySQL, khóa JWT và origin được phép. |


## 2. Kiến trúc hệ thống

Đây là **dạng client-server**: một ứng dụng FastAPI định tuyến API và phục vụ `index.html`; các module Python trong cùng backend xử lý xác thực, suy luận và truy cập dữ liệu. Model chạy trong cùng backend trên CPU, không phải dịch vụ model riêng. MySQL là hệ quản trị dữ liệu ngoài tiến trình ứng dụng; không có API Gateway, microservice hay RAG pipeline trong mã nguồn.

```mermaid
flowchart TD
    U[Người dùng] --> B[Trình duyệt]
    B -->|GET /| F[FastAPI]
    F -->|FileResponse| H[backend/index.html]
    H --> B

    B -->|Yêu cầu API: BASE_URL hard-code| R[API Railway<br/>project37-production]
    R --> A[FastAPI API]
    A -->|Tiền xử lý và predict| C[classifier.py]
    C --> M[ONNX Runtime CPU<br/>waste_model.onnx]
    A -->|SQLAlchemy / PyMySQL| D[(MySQL)]
    D -->|Nhãn, hướng dẫn, lịch sử| A
    A -->|JSON response| B

    B -. tải tài nguyên giao diện .-> X[Google Fonts / Tailwind CDN / Lucide CDN]
```

### Trách nhiệm các khối

- **Trình duyệt và `index.html`:** giao diện HTML/CSS/JavaScript; hiện đặt `BASE_URL` cố định là `https://project37-production-00aee531.up.railway.app`.
- **FastAPI (`main.py`):** cung cấp các endpoint, kiểm tra đầu vào, xác thực tùy endpoint, gọi model, ghi/đọc database và trả JSON. Endpoint `/` trả file giao diện.
- **`classifier.py` và model ONNX:** chuyển ảnh thành tensor đầu vào, chạy phân loại qua ONNX Runtime CPU và ánh xạ nhãn model thành mã loại rác.
- **MySQL (`database.py`, `models.py`):** lưu người dùng, loại rác/hướng dẫn, lịch sử quét, thứ hạng và log điểm.
- **CDN/font bên ngoài:** chỉ cung cấp tài nguyên giao diện, không tham gia suy luận AI.

## 3. Cấu trúc thư mục dự án

```text
project_37/
├── README.md                         # Tài liệu kỹ thuật dự án
└── backend/
    ├── .env.example                  # Mẫu DB_*, JWT_SECRET và CORS_ORIGINS
    ├── .gitignore                    # Bỏ qua venv, .env, cache Python và waste.db
    ├── requirements.txt              # Dependencies backend và model; không ghim phiên bản
    ├── requirements-model.txt        # Nhóm ONNX Runtime, Pillow, NumPy; cũng không ghim phiên bản
    ├── main.py                       # FastAPI app, endpoints và phục vụ giao diện
    ├── auth.py                       # Băm mật khẩu, JWT và dependency xác thực
    ├── classifier.py                 # Tiền xử lý ảnh và gọi ONNX Runtime
    ├── database.py                   # Cấu hình MySQL, SQLAlchemy engine/session
    ├── models.py                     # ORM models cho user, waste, scan, rank và points
    ├── seed.py                       # Tạo bảng và nạp/cập nhật dữ liệu mẫu ban đầu
    ├── index.html                    # Frontend HTML/CSS/JavaScript; BASE_URL hiện trỏ Railway
    └── models/
        ├── metadata.json             # Nhãn, kích thước ảnh và metadata xuất model
        └── waste_model.onnx          # Model phân loại rác được nạp khi import classifier
```


## 4. Luồng chạy của hệ thống

### Khởi động

1. Cấu hình `backend/.env` theo `.env.example` và khởi động MySQL.
2. Từ `backend`, chạy `python seed.py` để tạo bảng và nạp/cập nhật dữ liệu loại rác cùng các hạng điểm.
3. Chạy `uvicorn main:app --reload`. Khi nạp ứng dụng, `classifier.py` đọc metadata và khởi tạo ONNX Runtime session; `main.py` tạo các bảng SQLAlchemy nếu chưa có.
4. FastAPI phục vụ giao diện tại `/`, tài liệu API tại `/docs`, và health check tại `/api/health`.

### Luồng phân loại ảnh end-to-end

```mermaid
sequenceDiagram
    actor User as Người dùng
    participant UI as Trình duyệt / index.html
    participant API as FastAPI API
    participant Auth as Xác thực tùy chọn
    participant Classifier as classifier.py
    participant Model as ONNX Runtime CPU
    participant DB as MySQL

    User->>UI: Chọn và gửi ảnh
    Note over UI,API: BASE_URL hiện trỏ đến API Railway
    UI->>API: POST /api/classify (multipart file, có thể kèm Bearer token)
    API->>API: Kiểm tra file rỗng, kích thước ≤ 5 MB và JPEG/PNG/WEBP
    API->>Auth: Đọc token nếu được gửi
    Auth-->>API: User hoặc None
    API->>Classifier: predict(bytes) trong thread pool
    Classifier->>Classifier: Pillow: EXIF, RGB, crop 224×224, chuẩn hóa [-1, 1]
    Classifier->>Model: Suy luận tensor
    Model-->>Classifier: Xác suất theo nhãn
    Classifier-->>API: Nhãn và confidence
    API->>API: Nếu confidence < 0.8 thì gán unknown
    API->>DB: Tra waste_type, ghi ScanHistory và commit
    DB-->>API: Bản ghi và dữ liệu hướng dẫn
    API-->>UI: JSON gồm scan_id, predicted_class, confidence, guide
    UI-->>User: Hiển thị kết quả phân loại
```

1. Giao diện gửi ảnh multipart đến `POST /api/classify`; đăng nhập là tùy chọn cho lần phân loại.
2. API từ chối file rỗng, lớn hơn 5 MB hoặc không có chữ ký JPEG/PNG/WEBP hợp lệ.
3. Nếu có Bearer token, backend xác minh JWT và liên kết lần quét với tài khoản; không có token thì lần quét được lưu không gắn user.
4. `classifier.py` dùng Pillow chỉnh hướng EXIF, chuyển RGB, crop/resize 224×224; NumPy chuẩn hóa pixel về `[-1, 1]`.
5. ONNX Runtime CPU trả điểm dự đoán; API đổi kết quả thành `unknown` nếu confidence dưới `0.8`.
6. API tìm hướng dẫn tương ứng và lưu `ScanHistory` vào MySQL.
7. Client nhận JSON chứa mã loại rác, confidence, scan ID và hướng dẫn nếu tìm thấy loại rác tương ứng.

Các endpoint khác bao gồm đăng ký/đăng nhập, hồ sơ, xác nhận xử lý để cộng điểm, bảng xếp hạng, thư viện rác và lịch sử cá nhân. API `/api/confirm-disposal`, `/api/me`, `/api/history` yêu cầu đăng nhập; chi tiết endpoint có trong tài liệu tương tác `/docs`.
