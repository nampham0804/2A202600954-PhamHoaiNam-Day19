# Lab Day 19 — Building a GraphRAG System (Tech Company Corpus)

**Họ và tên:** Phạm Hoài Nam  
**Mã số sinh viên (MSSV):** 2A202600954  

Dự án này là bài Lab Day 19 nhằm xây dựng hoàn chỉnh một hệ thống **GraphRAG** (Graph Retrieval-Augmented Generation) từ bộ dữ liệu văn bản thô (Tech Company Corpus) và so sánh hiệu quả với hệ thống **Flat RAG** truyền thống.

---

## 🛠️ Công nghệ sử dụng (Tech Stack)

Hệ thống được cấu hình tối ưu để chạy cục bộ (local) bằng cách lai ghép giữa các API online và xử lý đồ thị offline:

1. **LLM (Chat & Trích xuất):** **Google Gemini 3.5 Flash** (sử dụng API Key từ Google AI Studio). Đây là mô hình sinh văn bản thế hệ mới của Google, có hiệu năng cực kỳ nhanh và thông minh.
2. **Embedding (Tạo vector nhúng):** **Cohere Embed-Multilingual-V3.0** (sử dụng API Key miễn phí của Cohere). Mô hình nhúng đa ngôn ngữ tốt nhất hiện nay, cho ra vector nhúng 1024 chiều.
3. **Graph Backend (Đồ thị):** **NetworkX** (thư viện đồ thị dạng bộ nhớ của Python) chạy cục bộ trên máy, cho phép xử lý và duyệt đồ thị đa tầng ($k$-hop) nhanh chóng mà không cần cài đặt CSDL phức tạp.
4. **Visualization (Trực quan hóa):** **Matplotlib** để vẽ đồ thị tri thức 25 thực thể kết nối nhiều nhất.

---

## 📂 Cấu trúc dự án

```text
├── dataset/                    # Thư mục chứa các tài liệu văn bản thô
│   ├── doc_1.txt
│   ├── ...
│   └── doc_72.txt
├── graph_rag.ipynb             # Notebook thực thi toàn bộ pipeline
├── .gitignore                  # Bỏ qua môi trường ảo và file tạm
├── .env                        # File cấu hình biến môi trường (không commit)
└── README.md                   # Tài liệu hướng dẫn dự án
```

---

## 🚀 Hướng dẫn cài đặt & Chạy trên máy cá nhân

### 1. Chuẩn bị môi trường ảo
Mở Terminal tại thư mục gốc và kích hoạt môi trường ảo:
```bash
# Trên Windows:
.\.venv\Scripts\activate

# Trên Linux/macOS:
source .venv/bin/activate
```

### 2. Cài đặt các thư viện cần thiết
```bash
pip install networkx matplotlib numpy pandas requests tqdm google-generativeai openai cohere langextract python-dotenv
```

### 3. Cấu hình khóa API
Bạn có thể cấu hình khóa API bằng một trong hai cách sau:

#### Cách 1: Sử dụng file `.env` (Khuyên dùng)
Tạo file `.env` tại thư mục gốc của dự án với nội dung như sau:
```env
ZENMUX_API_KEY=YOUR_GEMINI_API_KEY
ZENMUX_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai/
ZENMUX_MODEL=gemini-3.5-flash
COHERE_API_KEY=YOUR_COHERE_API_KEY
COHERE_EMBED_MODEL=embed-english-v3.0
```
Sau đó trong notebook `graph_rag.ipynb`, tại cell `CONFIG`, bạn có thể sửa các biến để đọc từ môi trường:
```python
ZENMUX_API_KEY  = os.getenv("ZENMUX_API_KEY", "sk-ai-v1-...")
ZENMUX_BASE_URL = os.getenv("ZENMUX_BASE_URL", "https://zenmux.ai/api/v1")
ZENMUX_MODEL    = os.getenv("ZENMUX_MODEL", "stepfun/step-3.7-flash-free")
COHERE_API_KEY  = os.getenv("COHERE_API_KEY", "...")
```

#### Cách 2: Sửa trực tiếp trong notebook `graph_rag.ipynb`
Mở notebook `graph_rag.ipynb`, tìm tới cell `CONFIG` và điền trực tiếp khóa API của bạn:
```python
ZENMUX_API_KEY  = "YOUR_GEMINI_API_KEY"
ZENMUX_BASE_URL = "https://generativelanguage.googleapis.com/v1beta/openai/"
ZENMUX_MODEL    = "gemini-3.5-flash"
COHERE_API_KEY  = "YOUR_COHERE_API_KEY"
```
*(Lưu ý: API Key của Gemini dạng `AQ.` có thể kết nối thông qua giao thức OpenAI tương thích của Google AI Studio tại Base URL `https://generativelanguage.googleapis.com/v1beta/openai/`)*


### 4. Chạy dự án
Nhấn **Run All** hoặc chạy tuần tự từng cell từ trên xuống dưới trong Notebook để hoàn thành bài lab.

---

## 📊 Kết quả đạt được (Deliverables)

1. **Entity & Relation Extraction:** Trích xuất các thực thể và quan hệ dạng bộ ba `(subject, relation, object)` từ 12 file tài liệu thông qua mô hình ngôn ngữ lớn.
2. **Fuzzy Deduplication:** Khử trùng lặp thực thể (ví dụ gộp "Tesla", "Tesla Inc." thành một nút duy nhất) bằng giải thuật so khớp từ khoảng cách Levenshtein.
3. **Graph Construction:** Tạo mạng lưới đồ thị tri thức có hướng, lưu trữ liên kết và truy hồi dưới dạng ngữ cảnh cho LLM.
4. **Evaluation:** So sánh câu trả lời giữa **Flat RAG** (chỉ dựa vào vector tương đồng) và **GraphRAG** (truy cập thông tin qua mối liên hệ đa tầng - multi-hop). Kết quả cho thấy GraphRAG trả lời vượt trội đối với các câu hỏi liên kết chéo thông tin giữa các tài liệu khác nhau.
