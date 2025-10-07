## F1 — One-tap "Play by Mood"

<img width="980" height="1368" alt="image" src="https://github.com/user-attachments/assets/0b8beeed-8388-4b06-aad0-87963bbb942d" />

### Mục tiêu
- Giảm **time-to-first-play (TTFP)** xuống < **1.5s** sau một lần chạm.
- Tạo **playlist 10–20 bài** từ **demo/free catalog**, đảm bảo **10–20% novelty** so với session trước.

### Trigger & Tiền điều kiện
- User mở app (Home).
- Hạ tầng backend có sẵn catalog demo/free, endpoint tạo playlist theo mood.

### Happy Path (rút gọn)
1. **User** chạm 1 mood (Relax / Focus / Deadline / Cheerful / High-energy).
2. **Client**: start timer `T0`, dựng request `{mood, device, locale, recent_history_ids, novelty_target=10–20%}`.
3. **Backend**:
   - Lấy candidate theo mood từ **demo/free catalog**.
   - Lọc theo khả dụng/độ dài; loại `recent_history_ids`.
   - Áp dụng **novelty 10–20%**; assemble 10–20 tracks.
   - Trả về playlist + **URL playable đầu tiên**.
4. **Client**: preload buffer, nếu **ready < 1.5s** → bắt đầu phát + hiển thị player.
   - Nền: queue phần còn lại, warm-up buffer kế tiếp.
   - Gửi telemetry `{mood, TTFP, device}`.
5. Ghi session vào **History (tối đa 3 gần nhất)**.

### Fallbacks & Lỗi
- **Timeout / chưa sẵn sàng**:
  - Nếu có **cached playlist theo mood** → phát ngay, hiển thị toast *“Playing cached list”*.
  - Nếu không có → non-blocking error toast + gợi ý **Quick Start (last mood)**.
- **Giới hạn phạm vi**: chỉ dùng **demo/free catalog**.

### Dữ liệu vào/ra (Data Contract)
- **Request**: `{mood, device_info, locale, recent_history_ids[], novelty_target%}`.
- **Response**: `{playlist_id, tracks[ {track_id, title, artist, duration, url} ], first_playable_url}`.

### Telemetry/KPIs
- **TTFP** p50/p90, **success rate** phát trong <1.5s.
- **Crash-free rate** > 98%.
- **Novelty%** thực tế so với session trước.

### Acceptance (để kiểm)
- Chọn 1 trong 5 mood → phát < **1.5s**.
- **10–20 tracks**; **10–20%** nội dung mới.
- **Cold start** < **3s**; crash-free > **98%**.

---

## F4 — Quick Start (Resume / Best Next Mood)

<img width="612" height="1280" alt="image" src="https://github.com/user-attachments/assets/36fb50b0-71b8-45ae-ba6d-7f30db6bd598" />

### Mục tiêu
- Cho phép **phát trong ≤ 2 thao tác** với đa số người dùng (≥ 80% test flows).
- Hỗ trợ **Resume offline** từ cache.

### Trigger & Tiền điều kiện
- User mở app.
- Client có thể đọc local state `{last_mood, last_playlist_ids}`.

### Happy Path (rút gọn)
1. **Client** tải state cục bộ:
   - Nếu có session trước → render CTA **“Continue last mood”**.
   - Tính **“Best next mood”** (rule-based: time-of-day, weekday, 3 session gần nhất, device context).
   - Hiển thị 2 CTA: **[Continue last mood]** và **[Try best next mood]**.
2. **User** chọn:
   - **Continue** → Client phát từ **last_playlist_ids** (validate URL; refill nếu hết hạn).
   - **Best next** → Client gọi **Backend** để tạo playlist cho mood gợi ý.
3. **Backend**: tạo playlist dựa demo/free + **novelty 10–20%**, trả **playlist**.
4. **Client**: phát track đầu (**target <1.5s**), cập nhật History.

### Fallbacks
- **Offline**: ẩn CTA “Best next”; **Resume** vẫn chạy từ cache nếu URL còn dùng được.
- **Hết hạn URL**: tự động refill bài tương đương từ catalog demo/free.

### Telemetry/KPIs
- **% flows ≤ 2 thao tác** đi vào trạng thái playing.
- **Resume success rate** (online/offline).
- **TTFP** khi Resume vs Best next.

### Acceptance (để kiểm)
- Khi mở app, nếu có lịch sử thì phải thấy **“Continue last mood”**.
- **≥ 80%** test flows phát trong **≤ 2** thao tác.
- Resume **offline** hoạt động nhờ **cached items**.

---

## F2 — Like/Dislike Feedback Loop

<img width="600" height="1432" alt="image" src="https://github.com/user-attachments/assets/bbbc633b-003a-47b3-a8bc-0a981a308596" />

### Mục tiêu
- Thu feedback **1-tap** ngay trên player.
- Sau **5–10 tương tác** tạo **re-rank thấy được** ở hàng đợi tiếp theo.

### Trigger & Tiền điều kiện
- User đang nghe trong Player.
- UI có nút 👍/👎 hoạt động offline (queue sự kiện, sync sau).

### Happy Path (rút gọn)
1. **User** nhấn **👍/👎** (hoặc bỏ qua, tự kết thúc/skip).
2. **Client/Player UI**:
   - Cập nhật UI tức thời (heart/dislike).
   - Ghi local event `{track_id, artist, mood, ts, action}`.
   - Nếu **👎** → **skip** ngay.
   - Gửi event lên **Backend** (async).
3. **Backend**:
   - Append-only event store.
   - Cập nhật **lightweight profile counters**: `like_count[track|artist|mood]`, `skip_rate[mood]`, `recent_positives`.
   - Nếu **interactions ≥ 5–10** → **re-rank queue**: boost liked, down-weight cluster có skip cao; nếu chưa đủ → áp dụng heuristic nhẹ.
   - Trả **re-rank deltas** cho N bài sắp tới.
4. **Client** áp dụng re-rank, log weekly usage metric.

### Fallbacks
- **Offline**: xếp hàng sự kiện; sync khi online.
- **Phạm vi pháp lý/dữ liệu**: chỉ trên **demo/free catalog**.

### Dữ liệu & Telemetry
- **Event schema**: `{user_id, track_id, artist_id, mood, action(Like|Dislike|Skip), ts, device}`.
- **Chỉ số**: CTR Like/Dislike, **skip-rate**, **delta chất lượng queue** sau re-rank (offline A/B), tần suất tương tác/tuần.

### Acceptance (để kiểm)
- **1-tap** 👍/👎 ngay trong player.
- Sau **5–10 interactions** → **hàng đợi thay đổi có thể quan sát**.
- **≥ 40%** người dùng có ≥ 1 tương tác/tuần (pilot).

---

## Ghi chú triển khai chung

- **Scope guard**: toàn bộ F1/F4/F2 chỉ sử dụng **demo/free catalog**.
- **Hiệu năng client**: preload buffer track đầu; warm-up track kế tiếp.
- **Lưu lịch sử**: tối đa **3 session** gần nhất để giữ gọn footprint.
- **Quan sát**: log `TTFP`, lỗi URL, timeout backend, % fallback cache, tỷ lệ re-rank áp dụng.