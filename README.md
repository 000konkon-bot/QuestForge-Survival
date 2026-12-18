# Quest Forge - Survival (`v1.0`)
**Phát triển Quest Forge: hệ thống phân phối nhiệm vụ động cho game 2D dựa trên luật suy diễn từ dữ liệu telemetry**

**Đồ án chuyên ngành CMP436 · Khoa Công nghệ thông tin · HUTECH · HK1 2026–2027**

## Câu định vị
Đồ án giải quyết tình trạng người chơi từ bỏ game do nhiệm vụ mất cân bằng độ khó cho nhóm người chơi game 2D sinh tồn, đo bằng tỉ lệ hoàn thành nhiệm vụ và số chuỗi chết liên tiếp.

## Vấn đề nghiên cứu
Trong các game 2D sinh tồn, hệ thống nhiệm vụ cố định thường không theo kịp sức mạnh thực tế của người chơi. Đồ án xây dựng một hệ chuyên gia (Rule-based Engine) liên tục đọc dữ liệu telemetry để tự động chọn nhiệm vụ vừa sức. Người thiết kế game có thể tinh chỉnh các bộ luật này qua file cấu hình (Google Sheets).

## Câu hỏi nghiên cứu và giả thuyết
- **CH1:** Phân phối nhiệm vụ theo luật đọc từ telemetry có đưa tỉ lệ hoàn thành nhiệm vụ vào vùng 60–80% tốt hơn danh sách nhiệm vụ cố định không?
- **CH2:** Cách phân phối đó có giảm số lần chết liên tiếp (≥3 lần trong 5 phút) không?
- **H1:** Tỉ lệ hoàn thành nhiệm vụ của nhóm B nằm trong 60–80%, nhóm A lệch khỏi vùng này ít nhất 15 điểm %. *(Kết quả: **ĐẠT** — Nhóm B đạt 72,5%, cao hơn Nhóm A 26,7 điểm %).*
- **H2:** Số chuỗi chết liên tiếp trung bình mỗi người ở nhóm B thấp hơn nhóm A ít nhất 30%. *(Kết quả: **ĐẠT** — giảm 62,5%).*

## Thiết kế thí nghiệm
- **Nhóm A:** Nhận danh sách nhiệm vụ cố định (Hard-coded) — `n = 8`.
- **Nhóm B:** Nhận nhiệm vụ phân phối động dựa trên bộ luật (Rule-based) — `n = 12`.
- **Biến thay đổi duy nhất:** Cơ chế giao nhiệm vụ (đổi qua cờ cấu hình).
- **Tổng mẫu Pilot:** 20 người chơi (cộng đồng "Nhóm test game").

## Bảng trước – sau (Kết quả thực nghiệm)

| Chỉ số | Cách đo | Trước (Baseline) | Nhóm A (Tĩnh, `n=8`) | Nhóm B (Động, `n=12`) | Đánh giá | Bằng chứng |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| **1. Tỉ lệ hoàn thành nhiệm vụ** | (Số Quest hoàn thành / Tổng Quest nhận) × 100% | 33,3% – 40,0% | 45,8% | **72,5%** *(vùng 60–80%)* | +26,7 điểm % → **ĐẠT** | Telemetry (Google Sheets) |
| **2. Số chuỗi chết liên tiếp** | Đếm số chuỗi HP=0 (≥3 lần/5 phút) của mỗi user | 1,0 – 1,2 chuỗi/người | 0,88 chuỗi/người | **0,33 chuỗi/người** | Giảm 62,5% → **ĐẠT** | Telemetry (Google Sheets) |

## Link Demo & Tài nguyên
- **Repository:** https://github.com/000konkon-bot/QuestForge-Survival
- **Video Demo:** https://drive.google.com/drive/folders/1f0lzQiSc618GQsF1ClMUFPCPhphXkjoI?usp=sharing
- **Google Sheets:** https://docs.google.com/spreadsheets/d/1nUzFkfK0MeO4Y60VqEml9_IVbMtLA7y7rCfZR4zGkYs/edit?usp=sharing

## Cách chạy hệ thống

### 1. Server (`FastAPI Rule Engine`)
```bash
cd QuestForge-Survival/server
python -m venv .venv
.venv\Scripts\activate      # Windows (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```
*(Cấu hình biến môi trường `.env`: `GOOGLE_SHEETS_ID`, `SERVICE_ACCOUNT_JSON`, `DISCORD_WEBHOOK_URL`, `API_KEY`)*

**Hoặc chạy bằng Docker:**
```bash
cd QuestForge-Survival/server
docker build -t questforge-server:v1.0 .
docker run -d -p 8000:8000 --env-file .env questforge-server:v1.0
```

### 2. Client (`Unity 2D`)
- **Bản build `v1.0`:** Tải gói phát hành ở mục Releases, giải nén và chạy trực tiếp.
- **Mã nguồn:** Mở thư mục `client/` bằng Unity Hub (Unity Engine 6) rồi nhấn **Play**.

### 3. Kiểm thử tự động (`pytest`)
```bash
cd QuestForge-Survival/server
python -m pytest -v
```

## Công nghệ sử dụng
- **Client:** Unity 2D (C#)
- **Server:** Python FastAPI
- **DB/Log:** Google Sheets API, Discord Webhook
- **DevSecOps:** Docker, GitHub Actions, Render

## Tiến độ 10 Tuần (Đã hoàn thành)
- **W1:** Đề cương, Repo, Chốt Pilot
- **W4:** Must #1 (Core game, gửi sự kiện telemetry)
- **W5:** Must #2 (Máy luật A/B, Google Sheets)
- **W6:** Must #3 (Bảng tổng hợp chỉ số)
- **W7:** Docker + CI/CD, 5 NFRs, đóng băng tính năng
- **W8–W9:** Pilot thật, bảng trước–sau, slide 12 trang & báo cáo nháp 4 chương
- **W10:** Bản v1.0, Video demo, Báo cáo cuối

## Dữ liệu người chơi
Dữ liệu Telemetry chỉ được thu thập khi người chơi đồng ý và hoàn toàn ẩn danh bằng mã băm `SHA-256`.

## Nguồn tham khảo
- Brown, S. (2018). *The C4 model for visualising software architecture*.
- Chen, J. (2007). Flow in games (and everything else). *Communications of the ACM*, 50(4), 31–34.
- Csikszentmihalyi, M. (1990). *Flow: The Psychology of Optimal Experience*.
- Fitzpatrick, R. (2013). *The Mom Test*.
- Hunicke, R., LeBlanc, M., & Zubek, R. (2004). *MDA: A Formal Approach to Game Design and Game Research*.
- Nygard, M. (2011). *Documenting Architecture Decisions*.
- OWASP Foundation (2021). *OWASP Top Ten Web Application Security Risks*.
- Amazon Web Services (2024). *AWS Well-Architected Framework*.

## Thông tin sinh viên
- **Sinh viên:** Ngô Thành Tiến · MSSV 2380602230 · Lớp 23DTHC7
- **GVHD:** TS. Nguyễn Quang Trung
