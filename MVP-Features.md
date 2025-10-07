# MVP Features

## 1) Shortlist of candidate features
- **F1. One‑tap “Play by Mood”** (Relax / Focus / Deadline / Cheerful / High‑energy)
- **F2. Like / Dislike feedback loop** (học gu; re‑rank bài kế tiếp)
- **F3. Context presets** (Study / Deadline / Evening Relax / Commute–Gym) → auto map sang mood
- **F4. Quick Start** (mở app → Continue last mood / best next mood)
- **F5. History & simple persistence** (recent moods, last 3 playlists)
- **F6. Small‑group share (basic link)** *(nice‑to‑have; có thể trượt sang pilot)*

> Scope guard: dùng catalog demo/miễn phí; ưu tiên **UX + vòng phản hồi** phù hợp **Costs 8.1–8.2**.

---

## 2) Impact–Effort Matrix (H/M/L) & priority

**Quadrants**: Q1 Quick Wins (H,I; L,E) · Q2 Big Bets (H,H) · Q3 Fill‑ins (L,L) · Q4 Later (L,H)

| ID | Feature | Impact | Effort | Quadrant | Why (Impact) | Why (Effort) |
|----|---------|:------:|:------:|:--------:|--------------|--------------|
| F1 | One‑tap Play by Mood | H | M | Q2 | Giải **choice overload** (Problem 1.1), khớp **Value 3.2**, SMART “UI/UX một‑chạm”, gap của app Việt | Map mood→tracks + luồng phát; không cần ML nặng ở MVP |
| F2 | Like/Dislike feedback | H | M | Q2 | 56.4% **rất muốn** (Research 2.1.2); nền tảng **cá nhân hóa** (Value 3.1; Goal ≥40% dùng/tuần) | Lưu event + heuristic re‑rank nhẹ |
| F3 | Context presets→mood | M | L | Q1 | Phù hợp **Solution 2.4** (ngữ cảnh sinh viên) | UX preset + rule map tĩnh |
| F4 | Quick Start (resume/auto) | H | L | Q1 | Tối ưu **time‑to‑music**; hỗ trợ DAU/Retention | Lưu trạng thái + nút resume |
| F5 | History & persistence | M | L | Q1 | Quay lại playlist hợp mood → tăng D7/D30 | Lưu 3–5 bản ghi gần nhất |
| F6 | Share playlist (link) | M | M/H | Q2/Q4 | Có ích cho viral nhưng **không cốt lõi** (2.1.3) | Hạ tầng link/share + rủi ro bản quyền |

**Priority (P1→P4):** **P1:** F1, F4 · **P2:** F2, F3 · **P3:** F5 · **P4 (nice‑to‑have):** F6

---

## 3) Why these for **MVP**
- **Đánh đúng Pain gốc**: F1+F4 → "mở app là có nhạc đúng mood" (Problem 1.1, Value 3.2)
- **Cá nhân hóa tối thiểu khả thi**: F2 theo insight **56.4%** (Solution 2.2; Value 3.1)
- **Bám bối cảnh sinh viên**: F3 (Study/Deadline/Evening/Commute) liên kết Channel 7.x
- **Khả thi trong chi phí/thời gian**: F1–F5 **L–M effort**, khớp **Costs 8.1–8.2** & **SMART**

---

## 4) Acceptance Criteria
**F1 – One‑tap Play by Mood**
- [ ] Chọn ≥1 trong 5 mood mặc định → phát **< 1.5s**
- [ ] 10–20 bài/playlist; **10–20%** bài mới so với lần trước (tránh lặp top‑20)
- [ ] Cold start **< 3s**; crash‑free **> 98%**

**F4 – Quick Start**
- [ ] Mở app hiển thị **Continue last mood**
- [ ] 80% luồng thử nghiệm bắt đầu phát **≤ 2** thao tác

**F2 – Like/Dislike**
- [ ] Nút 👍/👎 1 chạm trên player
- [ ] Sau 5–10 tương tác → re‑rank thay đổi (skip↓, like‑rate↑)
- [ ] ≥ 40% user dùng ≥1 lần/tuần (pilot)

**F3 – Context presets**
- [ ] ≥ 4 preset: Study / Deadline / Evening Relax / Commute‑Gym
- [ ] Chọn preset → auto map sang mood và phát **< 1.5s**

**F5 – History**
- [ ] Lưu ≥ 3 playlist/mood gần nhất
- [ ] Resume mục lịch sử **≤ 2** thao tác

---

## 5) Out‑of‑scope (MVP)
- ML phức tạp (embedding/sequence)
- Share/collab nâng cao (Blend‑style)
- License nhạc thương mại (dùng demo/free catalog)

---

## 6) Simple scoring sheet (backlog grooming)
**Impact (0–5)** = Value to user (0–2) + Differentiation vs VN apps (0–2) + Metric lift (0–1)  
**Effort (0–5)** = Backend (0–2) + Client UX (0–2) + Data/Legal (0–1)

| ID | Impact | Effort (lower better) | Hint |
|----|:------:|:---------------------:|------|
| F1 | 5 | 2 | Do first |
| F4 | 4 | 1 | Do first |
| F2 | 5 | 3 | Next |
| F3 | 3 | 1 | Quick add |
| F5 | 3 | 1 | Quick add |
| F6 | 3 | 4 | Later if buffer |

---

## 7) Release plan (MVP → Pilot)
- **Sprint 1**: F1, F4 skeleton, schema, demo catalog
- **Sprint 2**: F2 feedback loop, F3 presets, telemetry DAU/Retention
- **Sprint 3**: F5 history, polish, tối ưu hiệu năng đạt **< 1.5s**

> Gate Pilot (50–100 users): đạt chỉ tiêu SMART; chạy 2 hoạt động tại trường + ≥ 3 bài MXH/tuần.