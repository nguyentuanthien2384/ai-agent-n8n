<a id="readme-top"></a>

<div align="center">

# 🤖 AI Agent Thực Chiến: n8n, OpenAI Agents SDK, MCP & LangGraph

**Hệ thống tự động hoá kinh doanh với AI Agent — từ No-Code (`n8n`) đến Python (`OpenAI Agents SDK`), kết nối công cụ chuẩn `MCP` và hệ Multi-Agent Production với `LangGraph`.**

<p>
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.12" />
  <img src="https://img.shields.io/badge/n8n-Cloud%20%26%20Self--Host-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n" />
  <img src="https://img.shields.io/badge/OpenAI%20Agents%20SDK-Python-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI Agents SDK" />
  <img src="https://img.shields.io/badge/MCP-Protocol-111827?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/LangGraph-Multi--Agent-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/Gradio-UI-F97316?style=for-the-badge&logo=gradio&logoColor=white" alt="Gradio" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge" alt="License MIT" /></a>
</p>

<p>
  <a href="#tong-quan">Tổng quan</a> •
  <a href="#ung-dung">Các ứng dụng nổi bật</a> •
  <a href="#cong-nghe">Công nghệ sử dụng</a> •
  <a href="#cai-dat">Cài đặt nhanh</a> •
  <a href="#api-keys">API Keys</a> •
  <a href="#cau-truc">Cấu trúc thư mục</a> •
  <a href="#tai-lieu">Tài liệu bổ trợ</a>
</p>

</div>

---

<a id="tong-quan"></a>

## 📖 Tổng quan

Repository này tổng hợp các kiến trúc, workflow, MCP Server/Client và mã nguồn ứng dụng AI Agent hoàn chỉnh cho bài toán doanh nghiệp:

- **Tự động hoá No-Code & Self-Host (`n8n`):** Xây dựng workflow kết nối Gmail, Google Sheets, Telegram, Slack, OAuth2 và chạy model local qua Ollama / Docker.
- **Lập trình AI Agent (`OpenAI Agents SDK`):** Tích hợp bất đồng bộ (`AsyncIO`), Structured Outputs với Pydantic, Guardrails bảo mật, `Agent-as-Tool` / `Handoff`, tìm kiếm web song song và giao diện Gradio.
- **Chuẩn hoá kết nối (`MCP`):** Tự xây dựng MCP Server & Client bằng Python, kết nối dữ liệu doanh nghiệp, dữ liệu Việt Nam và giám sát vận hành qua Custom LogTracer + SQLite.
- **Điều phối hệ thống phức tạp (`LangGraph`):** Thiết kế State bất biến, Checkpointing SQLite, Supervisor Pattern, vòng lặp tự đánh giá `Worker-Evaluator`, Tool Sandbox và cô lập phiên đa người dùng (`Session Isolation`).

> [!TIP]
> **Không muốn tốn phí API khi chạy dự án?** Bạn có thể sử dụng các model miễn phí qua **Groq**, **Google Gemini Free Tier**, **OpenRouter (`:free` models)** hoặc **Ollama chạy 100% local**. Xem hướng dẫn cấu hình tại [`guides/09_ai_apis_mien_phi_va_ollama.md`](guides/09_ai_apis_mien_phi_va_ollama.md).

---

<a id="ung-dung"></a>

## 🚀 Các ứng dụng nổi bật & Chạy nhanh

Các ứng dụng Python/Gradio hoàn chỉnh trong repo đều có thể chạy trực tiếp ngay sau khi [cài đặt môi trường](#cai-dat) và khai báo API key trong `.env`:

### 1. 📊 MarketIQ — AI Research Agent
> Ứng dụng nghiên cứu thị trường tự động sử dụng **OpenAI Agents SDK** + **Tavily** + **Resend** + **Gradio** (sẵn sàng deploy lên HuggingFace Spaces). Hệ thống tự phân rã câu hỏi thành nhiều truy vấn con, tìm kiếm song song, tổng hợp báo cáo chuyên sâu và gửi qua email.

```bash
cd week3/marketiq
python marketiq.py
```

### 2. 🏪 Hệ Thống CSKH 4 "AI Nhân Viên" qua MCP
> Hệ thống vận hành đa Agent (`An`, `Binh`, `Chi`, `Dung`) giao tiếp qua các **MCP Server** tự xây dựng ([`donhang_server.py`](week4/donhang_server.py), [`dulieu_vn_server.py`](week4/dulieu_vn_server.py), [`thong_bao_server.py`](week4/thong_bao_server.py)) với tổng **42 tools**, tích hợp **Custom LogTracer** ghi log vào SQLite và theo dõi thời gian thực trên **Gradio Dashboard**.

Mở 2 terminal (đã kích hoạt môi trường `agents-env`):

```bash
# Terminal 1: Khởi chạy sàn vận hành 4 AI nhân viên
cd week4
python san_van_cskh.py

# Terminal 2: Mở Gradio Dashboard theo dõi thời gian thực
cd week4
python app_shop.py
```

### 3. 💼 TroLy.AI — Trợ Lý AI Doanh Nghiệp Việt Nam
> Operator Agent xây dựng trên **LangGraph** kết hợp mô hình **Supervisor + Worker-Evaluator** (`LLM-as-a-Judge` tự đánh giá & sửa sai), **Checkpointing SQLite**, **LangSmith Tracing**, **Tool Sandbox** và **4 tầng Session Isolation** phục vụ nhiều người dùng đồng thời.

```bash
cd week5
python app.py
```

---

<a id="cong-nghe"></a>

## 🛠️ Công nghệ sử dụng

| Lớp hệ thống | Công nghệ & Thư viện |
| :--- | :--- |
| **No-Code & Hạ tầng** | `n8n` (Cloud & Self-Hosted), `Docker Desktop` / `Docker Compose`, `Ollama` |
| **AI Agent Frameworks** | `OpenAI Agents SDK` (`openai-agents`), `LangGraph`, `LangChain` (`langchain-openai`, `langchain-community`) |
| **Giao thức & Tools** | `Model Context Protocol (MCP)`, `Tavily`, `Serper`, `Resend`, `Firecrawl` |
| **Dữ liệu, UI & Validation** | `Python 3.12`, `Pydantic`, `SQLite`, `Gradio`, `JupyterLab` |
| **Observability & Deploy** | `OpenAI Trace Dashboard`, `Custom LogTracer`, `LangSmith`, `HuggingFace Spaces` |

---

<a id="cai-dat"></a>

## ⚡ Cài đặt nhanh (Quick Start)

> [!NOTE]
> Tham khảo hướng dẫn cài đặt chi tiết (Anaconda/Miniconda, IDE, Git, môi trường) theo từng hệ điều hành:
> - 🪟 **Windows:** [`setup/SETUP-PC.md`](setup/SETUP-PC.md)
> - 🍎 **macOS:** [`setup/SETUP-mac.md`](setup/SETUP-mac.md)
> - 🐧 **Linux:** [`setup/SETUP-linux.md`](setup/SETUP-linux.md)

### Bước 1: Clone repository

```bash
git clone https://github.com/tam1511/agentcourse.git
cd agentcourse
```

### Bước 2: Tạo môi trường Python

**Cách 1 — Dùng Conda (Khuyến nghị, cài đặt đầy đủ Python 3.12 & JupyterLab):**

```bash
conda env create -f environment.yml
conda activate agents-env
```

**Cách 2 — Dùng `venv` + `pip`:**

```bash
python -m venv .venv
```

Kích hoạt môi trường ảo theo hệ điều hành:
- **macOS / Linux:** `source .venv/bin/activate`
- **Windows (PowerShell):** `.venv\Scripts\Activate.ps1`
- **Windows (CMD):** `.venv\Scripts\activate.bat`

Sau đó cài đặt thư viện:

```bash
pip install -r requirements.txt
```

### Bước 3: Khai báo biến môi trường (`.env`)

```bash
# macOS / Linux / Git Bash
cp .env.example .env

# Windows (CMD / PowerShell)
copy .env.example .env
```

Mở file `.env` và điền các API key cần thiết (xem mục [Cấu hình API Keys](#api-keys)).

### Bước 4: Mở dự án & chạy Notebook / App

```bash
code .
```

Khi chạy các file `.ipynb` trong Cursor / VS Code, chọn Jupyter Kernel là **`agents-env`** (hoặc `.venv`) ở góc trên bên phải trước khi thực thi cell.

---

<a id="api-keys"></a>

## 🔑 Cấu hình API Keys (`.env`)

Xem hướng dẫn đăng ký và lấy từng key chi tiết tại [`setup/API-KEYS.md`](setup/API-KEYS.md).

| Biến môi trường | Mục đích sử dụng | Mức độ | Gói miễn phí |
| :--- | :--- | :---: | :--- |
| `OPENAI_API_KEY` | Model mặc định cho OpenAI Agents SDK, MCP & LangGraph | Bắt buộc *(hoặc dùng model thay thế)* | Trả phí (nạp tối thiểu ~5 USD) |
| `OPENROUTER_API_KEY` | Truy cập đa dạng model qua một API chuẩn OpenAI | Tuỳ chọn | Có nhiều model `:free` |
| `GROQ_API_KEY` | Chạy các model open-source (Llama, DeepSeek) tốc độ cao | Tuỳ chọn | Miễn phí |
| `GOOGLE_API_KEY` | Sử dụng các model Gemini thay thế OpenAI | Tuỳ chọn | Có gói miễn phí |
| `TAVILY_API_KEY` | Web Search tối ưu cho AI Agent (MarketIQ, MCP) | Cần cho tính năng Search | 1.000 lượt tìm kiếm/tháng |
| `SERPER_API_KEY` | Tìm kiếm Google Search trong hệ LangGraph (`TroLy.AI`) | Cần cho tính năng Search | 2.500 lượt tìm kiếm miễn phí |
| `RESEND_API_KEY` | Gửi báo cáo và email tự động từ Agent Tool | Cần cho tính năng Email | 100 email/ngày, 3.000/tháng |
| `HF_TOKEN` | Triển khai ứng dụng Gradio lên HuggingFace Spaces | Cần khi deploy | Miễn phí |

> [!IMPORTANT]
> **Bảo mật API Key:** Không bao giờ commit file `.env` lên GitHub (repo đã cấu hình sẵn `.gitignore` để loại trừ `.env`). Hãy đặt giới hạn chi tiêu (*Spending Limit*) trên OpenAI Billing để tránh phát sinh chi phí ngoài ý muốn.

---

<a id="cau-truc"></a>

## 📂 Cấu trúc thư mục

```text
agentcourse/
├── README.md                        ← Tài liệu tổng quan dự án (bạn đang ở đây)
├── LICENSE                          ← Giấy phép MIT
├── environment.yml                  ← Cấu hình môi trường Conda (agents-env, Python 3.12)
├── requirements.txt                 ← Danh sách thư viện cho pip
├── .env.example                     ← File mẫu khai báo API keys
│
├── setup/                           ← Hướng dẫn cài đặt môi trường & lấy API keys
│   ├── SETUP-PC.md                  ← Hướng dẫn cho Windows
│   ├── SETUP-mac.md                 ← Hướng dẫn cho macOS
│   ├── SETUP-linux.md               ← Hướng dẫn cho Linux
│   └── API-KEYS.md                  ← Hướng dẫn lấy toàn bộ 8 API keys
│
├── guides/                          ← Thư viện tài liệu kỹ thuật & gỡ lỗi
│   ├── 01_intro.md
│   ├── 02_python_co_ban_cho_agent.md
│   ├── 03_async_python.md
│   ├── 04_n8n_vs_code_khi_nao_dung_cai_nao.md
│   ├── 05_mcp_tong_quan.md
│   ├── 06_so_sanh_framework_agent.md
│   ├── 07_debug_va_trace.md
│   ├── 08_troubleshooting.md
│   └── 09_ai_apis_mien_phi_va_ollama.md
│
├── week1/                           ← Workflow & tài liệu AI Agent No-Code với n8n Cloud
│   └── README.md
│
├── week2/                           ← Self-Host n8n (Docker), OAuth2 & MCP nhập môn
│   └── README.md
│
├── week3/                           ← OpenAI Agents SDK (Async, Guardrails, Gradio)
│   ├── README.md
│   ├── day1.ipynb .. day4.ipynb     ← Notebook thực hành (SalesAgent, ReviewBot...)
│   └── marketiq/                    ← Ứng dụng MarketIQ (Gradio + HuggingFace Ready)
│       ├── marketiq.py
│       ├── research_manager.py
│       ├── planner_agent.py
│       ├── search_agent.py
│       ├── writer_agent.py
│       └── email_agent.py
│
├── week4/                           ← Model Context Protocol (MCP) & Hệ thống CSKH 4 Agent
│   ├── README.md
│   ├── day1.ipynb .. day5.ipynb     ← Notebook thực hành MCP Server/Client
│   ├── donhang_server.py            ← MCP Server quản lý đơn hàng & nghiệp vụ
│   ├── dulieu_vn_server.py          ← MCP Server dữ liệu tài chính & BĐS Việt Nam
│   ├── thong_bao_server.py          ← MCP Server gửi thông báo
│   ├── donhang_client.py            ← Custom MCP Client viết từ đầu
│   ├── tracers_shop.py              ← Custom LogTracer ghi log vào SQLite
│   ├── san_van_cskh.py              ← Orchestrator vận hành 4 AI nhân viên
│   └── app_shop.py                  ← Gradio Dashboard theo dõi CSKH thời gian thực
│
└── week5/                           ← LangGraph, Multi-Agent & Ứng dụng TroLy.AI
    ├── README.md
    ├── day1.ipynb .. day4_bai12.ipynb ← Notebook từ Graph cơ bản đến Multi-Agent
    ├── agent_core.py                ← Lõi Supervisor + Worker-Evaluator (TroLy.AI)
    ├── agent_session_aware.py       ← Phiên bản quản lý ngữ cảnh theo session
    ├── session_manager.py           ← Cơ chế 4 tầng Session Isolation đa người dùng
    ├── tools_module.py              ← Bộ tools đóng gói kèm Sandbox an toàn
    ├── app.py                       ← Giao diện Gradio hoàn chỉnh cho TroLy.AI
    └── test_tools.py / test_multi_user.py
```

---

<a id="tai-lieu"></a>

## 📚 Tài liệu bổ trợ (`guides/`)

Tra cứu nhanh các chủ đề nền tảng, so sánh kiến trúc và cách khắc phục lỗi:

| Tài liệu | Nội dung chính |
| :--- | :--- |
| [`01_intro.md`](guides/01_intro.md) | Tổng quan kiến trúc dự án & định hướng sử dụng repository |
| [`02_python_co_ban_cho_agent.md`](guides/02_python_co_ban_cho_agent.md) | Kiến thức Python cốt lõi để phát triển AI Agent |
| [`03_async_python.md`](guides/03_async_python.md) | Lập trình bất đồng bộ `async` / `await` và `asyncio.gather()` |
| [`04_n8n_vs_code_khi_nao_dung_cai_nao.md`](guides/04_n8n_vs_code_khi_nao_dung_cai_nao.md) | So sánh chọn No-Code (`n8n`) vs Python Code theo bài toán |
| [`05_mcp_tong_quan.md`](guides/05_mcp_tong_quan.md) | Kiến trúc Model Context Protocol (Host / Client / Server) |
| [`06_so_sanh_framework_agent.md`](guides/06_so_sanh_framework_agent.md) | So sánh OpenAI Agents SDK, LangGraph & các framework khác |
| [`07_debug_va_trace.md`](guides/07_debug_va_trace.md) | Đọc Trace Dashboard & LangSmith để debug Multi-Agent |
| [`08_troubleshooting.md`](guides/08_troubleshooting.md) | Tổng hợp lỗi cài đặt, API, môi trường thường gặp & cách xử lý |
| [`09_ai_apis_mien_phi_va_ollama.md`](guides/09_ai_apis_mien_phi_va_ollama.md) | Cấu hình Groq, Gemini, OpenRouter miễn phí & Ollama chạy local |

---

## 🔧 Gỡ lỗi & Giấy phép

- **Gặp lỗi khi chạy code hoặc cài thư viện?** Xem danh sách lỗi thường gặp tại [`guides/08_troubleshooting.md`](guides/08_troubleshooting.md) và kỹ thuật đọc Trace tại [`guides/07_debug_va_trace.md`](guides/07_debug_va_trace.md).
- **Giấy phép:** Dự án được phát hành theo giấy phép **MIT License** — xem chi tiết tại [`LICENSE`](LICENSE).

<p align="right">(<a href="#readme-top">⬆️ Quay lại đầu trang</a>)</p>
