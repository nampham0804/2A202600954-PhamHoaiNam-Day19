# Lab Day 19 — Building a GraphRAG System (Tech Company Corpus)

**Họ và tên:** Phạm Hoài Nam  
**Mã số sinh viên (MSSV):** 2A202600954  

Dự án này là bài Lab Day 19 nhằm xây dựng hoàn chỉnh một hệ thống **GraphRAG** (Graph Retrieval-Augmented Generation) từ bộ dữ liệu văn bản thô (Tech Company Corpus) và so sánh hiệu quả với hệ thống **Flat RAG** truyền thống.

---

## 🛠️ Công nghệ sử dụng (Tech Stack)

Cấu hình công nghệ được thiết lập chính xác dựa trên cấu trúc mặc định trong file notebook `graph_rag.ipynb`:

1. **LLM Provider (Text Generation & Extraction):**
   * **Zenmux (Mặc định):** Sử dụng mô hình `stepfun/step-3.7-flash-free` qua cổng API tương thích OpenAI (`https://zenmux.ai/api/v1`).
   * **Ollama (Tùy chọn Offline):** Chạy cục bộ thông qua mô hình `llama3.1` (mặc định tại `http://localhost:11434`).
   * **OpenAI (Tùy chọn):** Hỗ trợ tích hợp các mô hình của OpenAI thông qua `OPENAI_API_KEY`.

2. **Embedding Provider (Vector Embedding):**
   * **Cohere (Mặc định):** Sử dụng mô hình nhúng `embed-english-v3.0` qua API Key của Cohere để chuyển đổi văn bản sang vector 1024 chiều.
   * **Ollama (Tùy chọn Offline):** Chạy cục bộ thông qua mô hình nhúng `nomic-embed-text`.
   * **OpenAI (Tùy chọn):** Sử dụng mô hình `text-embedding-3-small`.

3. **Graph Backend (Lưu trữ và Truy vấn Đồ thị):**
   * **NetworkX (Mặc định):** Thư viện Python giúp xây dựng, quản lý và duyệt đồ thị cục bộ trực tiếp trên bộ nhớ RAM (in-memory).
   * **Neo4j (Tùy chọn):** Cấu hình kết nối CSDL đồ thị Neo4j để lưu trữ bền vững và hiển thị trực quan.

4. **Extraction Backend (Trích xuất Bộ ba Tri thức):**
   * **Prompt (Mặc định):** Trích xuất thực thể và mối quan hệ trực tiếp thông qua một Prompt trích xuất JSON thô.
   * **LangExtract (Tùy chọn):** Thư viện trích xuất few-shot nguồn gốc rõ ràng (source-grounded extraction) được phát triển bởi Google.

---

## 📂 Cấu trúc dự án

```text
├── dataset/                    # Thư mục chứa dữ liệu thô
│   └── dataset/                # 70 tài liệu văn bản thô (doc_1.txt -> doc_70.txt) sau khi giải nén
├── graph_rag.ipynb             # Notebook thực thi toàn bộ pipeline (được giữ nguyên bản gốc)
├── .gitignore                  # Bỏ qua môi trường ảo và file tạm thời
├── .env                        # File cấu hình biến môi trường cục bộ (được ignore, không commit)
└── README.md                   # Tài liệu hướng dẫn dự án (file này)
```

---

## 🚀 Hướng dẫn cài đặt & Chạy trên máy cá nhân

### 1. Chuẩn bị môi trường ảo
Mở Terminal tại thư mục gốc của dự án và kích hoạt môi trường ảo:
```bash
# Trên Windows:
.\.venv\Scripts\activate

# Trên Linux/macOS:
source .venv/bin/activate
```

### 2. Cài đặt các thư viện cần thiết
Các thư viện cần thiết được cài đặt tự động ở cell đầu tiên của notebook, hoặc bạn có thể cài đặt bằng lệnh:
```bash
pip install networkx matplotlib numpy pandas requests tqdm openai neo4j langextract cohere python-dotenv
```

### 3. Cấu hình thông tin API
Do file notebook gốc không nên chứa các API key nhạy cảm khi đẩy lên GitHub, bạn hãy tạo file `.env` cục bộ trong thư mục gốc của dự án:

```env
# Cấu hình LLM qua Zenmux (Mặc định của notebook)
ZENMUX_API_KEY=YOUR_ZENMUX_API_KEY
ZENMUX_BASE_URL=https://zenmux.ai/api/v1
ZENMUX_MODEL=stepfun/step-3.7-flash-free

# Cấu hình Vector Embedding qua Cohere (Mặc định của notebook)
COHERE_API_KEY=YOUR_COHERE_API_KEY
COHERE_EMBED_MODEL=embed-english-v3.0
```

Trong cell **CONFIG** của notebook `graph_rag.ipynb`, bạn chỉ cần cập nhật API key để đọc trực tiếp từ môi trường qua `os.getenv` hoặc điền thủ công trước khi chạy:
```python
# Cập nhật trong cell CONFIG
ZENMUX_API_KEY  = os.getenv("ZENMUX_API_KEY", "YOUR_KEY_HERE")
COHERE_API_KEY  = os.getenv("COHERE_API_KEY", "YOUR_KEY_HERE")
```

### 4. Chạy dự án
Nhấn **Run All** hoặc chạy tuần tự từng cell từ trên xuống dưới trong Notebook `graph_rag.ipynb` để hoàn thành bài lab:
1. Giải nén dữ liệu mẫu và tải tài liệu (`MAX_DOCS` mặc định là `6` tài liệu để chạy thử nghiệm nhanh).
2. Định nghĩa hàm LLM Wrapper và Embedding Wrapper.
3. Chạy Smoke Test kiểm tra kết nối API.
4. Thực hiện trích xuất thực thể và quan hệ tạo đồ thị tri thức.
5. So sánh chất lượng câu trả lời giữa Flat RAG (truy hồi vector) và GraphRAG (truy hồi duyệt đồ thị).

---

## 📊 Các bước chính của hệ thống (Deliverables)

1. **Entity & Relation Extraction:** Sử dụng LLM trích xuất các thực thể và quan hệ dưới dạng bộ ba `(subject, relation, object)` từ tài liệu thô.
2. **Fuzzy Deduplication:** Chuẩn hóa tên và khử trùng lặp thực thể (gộp các thực thể tương tự như "Tesla", "Tesla Inc." thành một node duy nhất) sử dụng khoảng cách Levenshtein.
3. **Graph Construction:** Xây dựng mạng lưới đồ thị tri thức có hướng bằng NetworkX (có thể lưu trữ thêm trên Neo4j).
4. **Comparison & Evaluation:** Thực thi các câu hỏi so sánh trực tiếp Flat RAG và GraphRAG. GraphRAG chứng tỏ khả năng liên kết tri thức bắc cầu đa tầng vượt trội trong các câu hỏi logic phức tạp.
