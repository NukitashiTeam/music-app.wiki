## 1) Danh sách tính năng

- **F1. Một‑chạm “Phát theo Mood”** (Relax / Focus / Deadline / Cheerful / High‑energy)
- **F2. Tạo playlist cá nhân trong lúc trải nghiệm** (Tạo ngẫu nhiên hoặc chọn trong playlist ngẫu nhiên)
- **F3. Preset ngữ cảnh → mood** (Học bài / Deadline / Thư giãn tối / Đi lại‑Gym)
- **F4. Khởi động nhanh** (mở app → Tiếp tục mood gần nhất / mood gợi ý)
- **F5. Đăng nhập - đăng ký** 

## 2) Ma trận Ảnh hưởng–Nỗ lực (H/M/L) & ưu tiên
**4 ô**: Q1 Nhanh‑gọn (H;L) · Q2 Cược lớn (H;H) · Q3 Lấp chỗ trống (L;L) · Q4 Để sau (L;H)

| ID | Tính năng | Ảnh hưởng | Nỗ lực | Ô | Lý do (Ảnh hưởng) | Lý do (Nỗ lực) |
|----|-----------|:--------:|:-----:|:--:|-------------------|----------------|
| F1 | Một‑chạm Phát theo Mood | H | M | Q2 | Giải **quá tải lựa chọn** (Problem 1.1), khớp **Giá trị 3.2**, mục tiêu “một‑chạm” | Map mood→track + luồng phát; không cần ML nặng |
| F2 | Tạo playlist cá nhân | H | M | Q2 | **56,4% rất muốn** (Nghiên cứu 2.1.2); đặt nền cá nhân hoá | Lưu event + tái xếp hạng heuristic nhẹ |
| F3 | Preset ngữ cảnh → mood | M | L | Q1 | Phù hợp bối cảnh sinh viên | UX preset + map luật tĩnh |
| F4 | Khởi động nhanh | H | L | Q1 | Giảm **time‑to‑music**, tăng dùng lại | Lưu trạng thái cục bộ + nút “Tiếp tục” |
| F5 | Đăng nhập - Đăng ký | H | H | Q1 | Cần thiết trong mọi app hiện đại | Tăng tính cá nhân, kết nối cho người dùng |

**Ưu tiên (P1→P3):** **P1:** F1, F4, F5 · **P2:** F2 · **P3:** F3

---

## 3) Vì sao chọn cho **MVP**
- **Trúng “pain” gốc**: F1+F4→ "mở app là có nhạc đúng mood" (Problem 1.1, Giá trị 3.2)
- **Cá nhân hoá tối thiểu khả thi**: F2+F5 (dựa trên insight **56,4%**)
- **Hợp năng lực nhóm 4 SV**: F1–F4 đều **nỗ lực L–M**, không phụ thuộc dịch vụ đắt đỏ

---

## 4) Tiêu chí chấp nhận (Acceptance Criteria)
**F1 – Một‑chạm Phát theo Mood**
- [ ] Chọn ≥1 trong 5 mood mặc định → bắt đầu phát **< 1,5s**
- [ ] 10–20 bài/playlist; **10–20%** bài mới so với lần trước (tránh lặp top‑20)
- [ ] Cold start **< 3s**; không crash **> 98%** (khi demo)

**F4 – Khởi động nhanh**
- [ ] Mở app hiển thị **Tiếp tục mood gần nhất**
- [ ] 80% ca thử nghiệm phát nhạc **≤ 2** thao tác

**F2 – Thích/Không thích**
- [ ] Nút 👍/👎 một chạm trên trình phát
- [ ] Sau 5–10 tương tác → danh sách gợi ý thay đổi (skip↓, like‑rate↑)

**F3 – Preset ngữ cảnh**
- [ ] ≥ 4 preset: Study / Deadline / Evening Relax / Commute‑Gym
- [ ] Chọn preset → auto map sang mood và phát **< 1,5s**

---

## 5) Phạm vi **không** làm trong MVP (Out‑of‑scope)
- Mô hình ML phức tạp (embedding/sequence)
- Tính năng chia sẻ/hợp tác
- Bản quyền nhạc thương mại (chỉ dùng catalog demo/free)

---

## 6) Bảng điểm đơn giản (groom backlog)
**Ảnh hưởng (0–5)** = Giá trị cho người dùng (0–2) + Khác biệt so với app VN (0–2) + Nâng KPI (0–1)  
**Nỗ lực (0–5)** = Backend (0–2) + UX phía client (0–2) + Dữ liệu/Pháp lý (0–1)

| ID | Ảnh hưởng | Nỗ lực (thấp là tốt) | Gợi ý |
|----|:---------:|:--------------------:|-------|
| F1 | 5 | 2 | Làm trước |
| F4 | 4 | 1 | Làm trước |
| F5 | 4 | 1 | Làm trước |
| F2 | 5 | 3 | Tiếp theo |
| F3 | 3 | 1 | Bổ sung nhanh |

---

## 7) Kế hoạch phát hành (MVP → Demo lớp)
- **Tuần 1**: Khung F1, F4; schema tối giản; tích hợp catalog demo
- **Tuần 2**: Vòng phản hồi F2; preset F3; thu log cơ bản cho DAU/giữ chân (mức demo)
- **Tuần 3**: Hoàn thiện UI; tối ưu hiệu năng đạt **< 1,5s**; kịch bản trình bày

> Mục tiêu demo: 20–30 người dùng thử (bạn cùng lớp); đạt chỉ tiêu thời gian phát và luồng thao tác.