# TV5 - Demo So sánh Phân đoạn Ảnh (Segmentation Comparison)

Ứng dụng web xây dựng bằng **Streamlit** phục vụ trực quan hóa và so sánh kết quả phân đoạn ảnh (image segmentation) giữa mô hình **U-Net** (baseline / cải tiến) và các mô hình **SAM**.

## Cấu trúc thư mục

```text
tv5_demo_comparison/
├── .gitignore      # Loại trừ môi trường ảo (.venv), dữ liệu (data/) và file weights nặng
├── app.py          # Giao diện chính của ứng dụng Streamlit
└── src/
    └── model.py    # Kiến trúc mô hình U-Net và các hàm xử lý liên quan
```
## Hướng dẫn cài đặt và chạy local
Clone repository:
git clone https://github.com/nguyenducphong310706-ctrl/tv5_demo_comparison.git
cd tv5_demo_comparison

Tạo và kích hoạt môi trường ảo:
python -m venv .venv
.venv\Scripts\Activate.ps1

Cài đặt thư viện:
pip install streamlit torch torchvision pillow numpy

Chuẩn bị weights:
Tạo thư mục models/ ở thư mục gốc và chép các file .pth / .pt vào trước khi chạy.

Chạy ứng dụng:
streamlit run app.py
