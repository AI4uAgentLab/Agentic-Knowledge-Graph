# 🤖 Agentic Knowledge Graph Construction

Chào mừng bạn đến với khóa học xây dựng hệ thống **Multi-Agent** để tự động hóa quy trình tạo lập **Knowledge Graph**. Chúng ta sẽ sử dụng sức mạnh của **Google ADK**, **Neo4j** và **OpenAI** để biến dữ liệu thô thành tri thức thông minh.

---

## 🛠 Hướng dẫn cài đặt

### 1. Khởi tạo môi trường ảo (Virtual Environment)

Đảm bảo bạn đã cài đặt Python (phiên bản 3.9 trở lên). Chạy các lệnh sau:

```bash
# Tạo môi trường ảo
python -m venv venv

# Kích hoạt môi trường ảo
# Windows:
venv\Scripts\activate
# macOS/Linux:
source venv/bin/activate

# Cài đặt thư viện từ requirements.txt
pip install -r requirements.txt
```

### 2. Chạy Neo4j bằng Docker

Khóa học sử dụng Neo4j làm cơ sở dữ liệu đồ thị. Khởi chạy nhanh bằng Docker:

```bash
docker run \
    --name neo4j-knowledge-graph \
    -p 7474:7474 -p 7687:7687 \
    -e NEO4J_AUTH=neo4j/your_password \
    -e NEO4J_URI=bolt://localhost:7687 \
    -e NEO4J_USERNAME=neo4j \
    -e NEO4J_PASSWORD='your_password' \
    -e NEO4J_DATABASE=neo4j \
    -d neo4j:latest
```


### 3. Cấu hình biến môi trường (.env)

Tạo file `.env` tại thư mục gốc của dự án với nội dung sau:

```env
# OpenAI API Key
OPENAI_API_KEY="nhập_api_key_của_bạn_vào_đây"

# Lấy từ lệnh docker run
NEO4J_URI=bolt://localhost:7687
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD='your_password'

# Giá trị này nên giống với tên database mặc định là "neo4j"
NEO4J_DATABASE=neo4j
```

> **Lưu ý quan trọng:**
>
> - Điền chính xác `OPENAI_API_KEY` để Agent có thể hoạt động.
> - `NEO4J_PASSWORD` phải trùng với mật khẩu đã thiết lập ở bước Docker.
> - Không chia sẻ file `.env` lên các nền tảng công khai để bảo mật tài khoản.

### 4. Chọn Kernel cho Jupyter Notebook

Khóa học sử dụng các file `.ipynb`. Sau khi tạo môi trường ảo, bạn cần đăng ký nó làm kernel:

```bash
pip install ipykernel
python -m ipykernel install --user --name=venv --display-name "Python (venv)"
```

Khi mở file notebook, chọn kernel **Python (venv)** để đảm bảo sử dụng đúng môi trường đã cài đặt thư viện:

- **VS Code:** Nhấn vào tên kernel ở góc trên bên phải → chọn `Python (venv)`.
- **Jupyter Lab / Notebook:** Vào menu **Kernel** → **Change Kernel** → chọn `Python (venv)`.

---

## 🚀 Nội dung chính

- **Xác định ý định người dùng (User Intent):** Hiểu yêu cầu để lập kế hoạch dữ liệu.
- **Thiết kế Graph Schema:** Tự động hóa cấu trúc đồ thị từ file CSV.
- **Xử lý dữ liệu phi cấu trúc:** Trích xuất thực thể và quan hệ từ file Markdown.
- **Graph RAG:** Truy xuất thông tin thông minh từ đồ thị đã xây dựng.

---

Chúc bạn có một trải nghiệm học tập đầy thú vị và chinh phục được công nghệ Agentic AI! 🎉
