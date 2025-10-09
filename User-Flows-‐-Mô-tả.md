# F1 — One-tap "Play by Mood"

<img width="743" height="1400" alt="image" src="https://github.com/user-attachments/assets/2777c611-642b-45a6-aaa2-b713e9799a3c" />

## Description 

| Mục | Nội dung |
|-----|----------|
| **Tên chức năng** | Một-chạm “Phát theo Mood” |
| **Mô tả (Description)** | Hiển thị 5 mood → chọn 1 mood → tạo hàng đợi 10–20 bài (novelty 10–20%, loại recently played) → mở Player và phát ngay (TTFP < 1.5s, cold start < 3s). |
| **Tác nhân (Actors)** | Người dùng (User) |
| **Tiền điều kiện (Preconditions)** | App đã cài & mở; có Internet; có catalog demo/free; có/không có lịch sử nghe. |
| **Luồng sự kiện (Flow)** | Người dùng mở app và chọn một Mood ở Home. |
| **Hậu điều kiện (Postconditions)** | Nhạc phát theo mood; ghi log cục bộ start/skip; hết hàng đợi → về Home. |
| **Kích hoạt (Trigger)** | Lỗi phát → gợi ý thử lại/đổi bài; không crash (>98% khi demo). |

## Luồng chính (Main Flow)

1. Mở app → kiểm tra `last_mood`.
2. Nếu có `last_mood`:
   - Nhấn **Tiếp tục** → chuẩn bị ngữ cảnh → tạo playlist 10–20 bài (novelty 10–20%) → phát (<1.5s).
3. Nếu không có `last_mood`:
   - Vào Home chọn **Mood** hoặc **Preset**  
     - Nếu chọn Preset → map → xác nhận mood nếu cần  
     - Chuẩn bị ngữ cảnh → tạo playlist → phát.
4. Khi đang phát:
   - Người dùng 👍/👎 → re-rank danh sách kế tiếp → phát track kế tiếp.

## Luồng ngoại lệ (Alternate / Error Flow)

- Bỏ qua **Tiếp tục** hoặc không có `last_mood` → về Home chọn Mood/Preset.
- Preset không map được → thông báo lỗi → chọn lại.
- Không tạo được playlist / mất mạng → báo lỗi → Retry hoặc chọn Mood/Preset khác.
- Track lỗi → auto skip; lỗi liên tiếp → báo lỗi ngắn gọn.
- Lưu 👍/👎 hoặc log thất bại → hiển thị toast “sẽ thử lại”; không chặn phát nhạc.

---

# F2 — Tạo Playlist cá nhân 

<img width="578" height="1400" alt="image" src="https://github.com/user-attachments/assets/e2138cb3-1cd4-4c84-ba58-f98dcd3f0ec4" />

## Description 

| Mục | Nội dung |
|-----|----------|
| **Tên chức năng** | Tạo playlist cá nhân |
| **Mô tả (Description)** | Người dùng có thể sử dụng chức năng One-tap "Play by Mood" để hiện playlist. Người dùng có thể chọn playlist được tạo làm playlist cá nhân hoặc chọn các bài hát trong playlist để tự thêm vào playlist sẵn có hoặc tạo playlist mới |
| **Tác nhân (Actors)** | Người dùng (User) |
| **Tiền điều kiện (Preconditions)** | App đã cài & mở; có Internet; có catalog demo/free; có/không có lịch sử nghe. |
| **Luồng sự kiện (Flow)** | Người dùng chọn Mood (hoặc Preset), hệ thống hiển thị Playlist gợi ý. Người dùng Bắt đầu phát hoặc Tạo/Thêm vào Playlist cá nhân từ danh sách này. |
| **Hậu điều kiện (Postconditions)** | Nhạc phát theo Mood đã chọn. Playlist cá nhân (mới/cập nhật) được lưu vào thư viện. Ghi nhận log cục bộ cho các hành động nghe. |
| **Kích hoạt (Trigger)** | Kích hoạt bởi: Chọn Mood (tạo playlist/phát nhạc), Hành động 👍/👎 (re-rank, ghi log), hoặc Lỗi phát/Mất mạng (auto-skip/báo lỗi). |

## Luồng chính (Main Flow)

* Khởi động & Phát lại nhanh: Mở app, kiểm tra last_mood. Nếu có và người dùng nhấn "Tiếp tục" → Phát nhạc (tạo playlist 10–20 bài).
* Lựa chọn Mood mới: Không có last_mood hoặc bỏ qua "Tiếp tục" → Chọn Mood/Preset trên Home → Tạo playlist và phát nhạc.
* Tương tác: Người dùng 👍/👎 bài hát → Hệ thống re-rank danh sách kế tiếp và phát track tiếp theo.
- Lựa chọn tạo Playlist:
  - Chọn 'Tạo Playlist' → Nhập tên → Hệ thống tạo playlist với TẤT CẢ bài hát và lưu vào thư viện.
  - Chọn Bắt đầu Playlist → Chọn từng bài hát → Nhấn '+' → Chọn playlist có sẵn hoặc Tạo mới → Thêm bài hát.

## Luồng ngoại lệ (Alternate / Error Flow)

* Không có Mood: Bỏ qua "Tiếp tục" hoặc không có last_mood → Về Home, yêu cầu chọn Mood/Preset.
* Lỗi tạo Playlist / Mất mạng: Báo lỗi → Gợi ý Retry hoặc chọn Mood/Preset khác.
* Lỗi phát Track: Hệ thống auto skip; lỗi liên tiếp → báo lỗi ngắn gọn.
* Lỗi lưu log/feedback: Hiển thị toast "sẽ thử lại" (không chặn phát nhạc).
* Kích hoạt (Trigger): Lỗi phát → gợi ý thử lại/đổi bài.

# F3 — Preset ngữ cảnh → mood

<img width="779" height="1400" alt="image" src="https://github.com/user-attachments/assets/167ff6c2-bd7e-4e97-a84c-b347f1c0ed80" />

## Description 

| Mục | Nội dung |
|---|---|
| **Tên chức năng** | **Nghe nhạc theo Mood** |
| **Mô tả (Description)** | Mở ứng dụng, nếu có mood gần nhất thì chọn Tiếp tục. Nếu không, người dùng chọn Mood hoặc Preset (Preset sẽ được map sang Mood tương ứng). Ứng dụng chuẩn bị ngữ cảnh, tạo và phát playlist 10–20 bài. Người dùng có thể sử dụng 👍/👎 để tinh chỉnh gợi ý. |
| **Tác nhân (Actors)** | Người dùng (User) |
| **Tiền điều kiện (Preconditions)** | App đã cài & có mạng; có thể có `last_mood` và lịch sử gần đây (không bắt buộc). |
| **Kích hoạt (Trigger)** | Nhạc phát `< 1,5s`; lưu `last_mood` & tương tác; danh sách kế tiếp được re-rank nhẹ; ghi log start/skip/like. |
| **Hậu điều kiện (Postconditions)** | 1) Mở app → 2) Nếu có `last_mood` → nhấn Tiếp tục; nếu không → 3) Chọn Mood/Preset → 4) App chuẩn bị ngữ cảnh & tạo playlist (novelty 10–20%) → 5) Bắt đầu phát; người dùng 👍/👎 để re-rank bài kế tiếp. |

## Luồng Chính (Main Flow)

Luồng chính mô tả kịch bản người dùng thành công khi sử dụng chức năng nghe nhạc theo tâm trạng.

* **Mở app:** Ứng dụng kiểm tra sự tồn tại của `last_mood`.
* **Phát lại nhanh (Quick Play):**
    * **Có** `last_mood` → Người dùng nhấn **Tiếp tục** → Hệ thống chuẩn bị ngữ cảnh → **Tạo playlist 10–20 bài** (novelty 10–20%) → **Phát nhạc** (`< 1,5s`).
* **Chọn Mood mới:**
    * **Không có** `last_mood` → Người dùng vào Home, chọn **Mood** hoặc **Preset**.
    * (Nếu chọn Preset: Hệ thống map sang Mood, xác nhận nếu cần) → Hệ thống chuẩn bị ngữ cảnh → **Tạo playlist** → **Phát nhạc**.
* **Tương tác khi đang phát:**
    * Người dùng nhấn **👍** (Like) hoặc **👎** (Dislike) → Hệ thống **re-rank** danh sách kế tiếp → **Phát track kế tiếp**.

## Luồng Ngoại Lệ / Lỗi (Alternate / Error Flow)

Luồng ngoại lệ mô tả cách hệ thống xử lý các tình huống không mong muốn hoặc các lỗi phát sinh.

* **Bỏ qua Khôi phục Mood:** Người dùng bỏ qua **Tiếp tục** hoặc không có `last_mood` → Hệ thống **về Home** để chọn Mood/Preset.
* **Lỗi Map Preset:** Preset không map được sang Mood → Hệ thống **thông báo lỗi** → Người dùng phải **chọn lại**.
* **Lỗi tạo Playlist/Kết nối:** Không tạo được playlist hoặc mất mạng → Hệ thống **báo lỗi** → Gợi ý **Retry** hoặc yêu cầu **chọn Mood/Preset khác**.
* **Lỗi Phát Track:** Track lỗi → Hệ thống **auto skip** (tự động bỏ qua).
    * Lỗi liên tiếp → Hệ thống **báo lỗi ngắn gọn**.
* **Lỗi Lưu Log/Feedback:** Lưu **👍/👎** hoặc log thất bại → Hệ thống **hiển thị toast “sẽ thử lại”** (thông báo không chặn) → **Không chặn** phát nhạc.

# F4 — Khởi động nhanh

<img width="1000" height="1400" alt="image" src="https://github.com/user-attachments/assets/a24fef22-8c1b-43ec-b733-fc302537f818" />

## Description

| Mục | Nội dung |
|---|---|
| **Tên chức năng** | **Phát tiếp playlist đang nghe** |
| **Mô tả (Description)** | Mở ứng dụng. Nếu có playlist đang nghe gần nhất, ứng dụng hiển thị gợi ý **"Tiếp tục"** playlist đó. Nếu không, ứng dụng gợi ý **"Best next Mood"** (một playlist mới theo tâm trạng tiếp theo). |
| **Tác nhân (Actors)** | Người dùng (User) |
| **Tác nhân** | Người dùng đang nghe nhạc mà tắt và thoát khỏi ứng dụng, sau đó vô lại. |
| **Tiền điều kiện (Preconditions)** | App đã cài & mở; có Internet; có lịch sử nghe. |
| **Kích hoạt (Trigger)** | Người dùng vô lại ứng dụng nghe nhạc. hoặc sau khi khởi động app từ nền. hoặc thao tác “Continue listening”. |
| **Hậu điều kiện (Postconditions)** | Bắt đầu phát playlist tương ứng. hệ thống ghi lại lịch sử phát. cập nhật trạng thái nghe dở để dùng cho lần mở sau. |

## Luồng Chính (Main Flow)

Luồng chính mô tả kịch bản người dùng sử dụng tính năng "Phát tiếp playlist đang nghe" thành công.

* Người dùng mở ứng dụng nghe nhạc.
* Hệ thống kiểm tra dữ liệu playlist mà người dùng đang nghe dở gần nhất.
* Nếu có dữ liệu playlist trước đó, ứng dụng hiển thị gợi ý gồm hai lựa chọn: **Tiếp tục mood gần nhất** và **Best next mood**.
* Người dùng chọn **“Tiếp tục”** → Hệ thống phát tiếp **playlist đang nghe dở**.
* Người dùng chọn **“Best next mood”** → Hệ thống mở **playlist tiếp theo** trong danh sách gợi ý.
* Nếu không có dữ liệu playlist trước đó, người dùng được yêu cầu **chọn một playlist mới** để bắt đầu nghe.
* Sau khi phát nhạc, hệ thống **lưu lại lịch sử nghe** (bao gồm thời gian, playlist, trạng thái phát).
* Kết thúc luồng.

## Luồng Ngoại Lệ / Lỗi (Alternate / Error Flow)

Luồng ngoại lệ mô tả cách hệ thống xử lý các vấn đề kết nối, dữ liệu, hoặc lỗi phát sinh.

* **Không có kết nối Internet:** Ứng dụng hiển thị thông báo **“Không có kết nối mạng”**. Người dùng có thể **thử lại**, **mở chế độ offline** (nếu có dữ liệu cục bộ), hoặc **thoát ứng dụng**.
* **Không tìm thấy dữ liệu playlist trước đó:** Ứng dụng thông báo **“Không tìm thấy playlist đang nghe”**. Người dùng phải **chọn playlist mới** từ danh sách gợi ý hoặc **tạo playlist cá nhân**.
* **Lỗi khi tải hoặc phát playlist:** Ứng dụng hiển thị thông báo **“Lỗi khi phát nhạc, vui lòng thử lại”**. Người dùng có thể chọn: **Thử lại phát playlist hiện tại**, hoặc **Chuyển sang playlist khác / Best next mood**.
* **Lỗi lưu lịch sử:** Nếu hệ thống không lưu được lịch sử, ứng dụng hiển thị cảnh báo nhẹ **“Không thể lưu lịch sử nghe”**. Khi có lại kết nối, hệ thống **tự động đồng bộ** lịch sử phát lại.

# F5 — Đăng nhập - Đăng ký

<img width="659" height="1400" alt="image" src="https://github.com/user-attachments/assets/d6640a9a-5c6b-481e-a60b-b0e38961e2aa" />

## Description

| Mục | Nội dung |
|---|---|
| **Tên chức năng** | **Đăng nhập và Đăng ký** |
| **Mô tả (Description)** | Người dùng mở ứng dụng và có thể chọn **đăng nhập** vào tài khoản đã tạo hoặc **đăng ký** một tài khoản mới. Tính năng hỗ trợ thêm **xác thực bằng OTP qua email** khi tạo tài khoản mới, quên mật khẩu. |
| **Tác nhân (Actors)** | Người dùng (User) |
| **Tiền điều kiện (Preconditions)** | App đã cài & mở; có Internet; đăng nhập nếu có tài khoản, đăng ký nếu chưa đăng nhập. |
| **Kích hoạt (Trigger)** | Người dùng mở ứng dụng và chọn chức năng đăng ký hoặc đăng nhập. |
| **Hậu điều kiện (Postconditions)** | **Thành công:** Người dùng đăng nhập vào ứng dụng thành công, truy cập được trang chủ. **Thất bại:** Hệ thống thông báo lỗi và yêu cầu nhập lại thông tin. |

## Luồng Chính (Main Flow)

Luồng chính mô tả quá trình đăng ký tài khoản mới và đăng nhập thành công.

- Người dùng mở ứng dụng và được chuyển đến màn hình đăng nhập/đăng ký.
- **Đăng nhập:** Người dùng nhập thông tin tài khoản (email/số điện thoại).
- **Đăng ký (Nếu chưa có tài khoản):**
    - Người dùng chọn Đăng ký và nhập thông tin cá nhân (email, mật khẩu, v.v.).
    - Hệ thống **gửi mã OTP qua email**.
    - Người dùng **nhập mã OTP** nhận được.
    - **OTP hợp lệ:** Xác thực thành công.
- **Hiển thị:** Sau khi xác thực thành công (Đăng nhập hoặc Đăng ký), ứng dụng chuyển đến **màn hình chính**.

## Luồng Ngoại Lệ / Lỗi (Alternate / Error Flow)

Luồng ngoại lệ mô tả cách hệ thống xử lý các lỗi trong quá trình Đăng ký, Đăng nhập và Quên mật khẩu.

- **Lỗi Đăng Ký:**
    - Thông tin nhập không hợp lệ → Hiển thị thông báo lỗi, quay lại bước nhập thông tin cần thiết.
    - OTP không hợp lệ hoặc hết hạn → Hiển thị thông báo lỗi, cho phép gửi lại OTP hoặc thử lại, quay về bước xác thực email bằng OTP.
    - Người dùng hủy thao tác → Quay về màn hình chọn đăng nhập hoặc đăng ký.
- **Lỗi Đăng Nhập:**
    - Thông tin đăng nhập không hợp lệ → Hiển thị thông báo lỗi, quay lại màn hình đăng nhập.
    - Xác thực tài khoản thất bại → Hiển thị lỗi, quay về màn hình đăng nhập để thử lại.
- **Lỗi Quên Mật Khẩu:**
    - Người dùng chọn **Quên mật khẩu**.
    - Nhập email/số điện thoại không hợp lệ → Hiển thị lỗi, quay lại bước nhập email/số điện thoại.
    - Hệ thống gửi OTP thất bại → Hiển thị thông báo lỗi tạm thời, cho phép thử lại sau.
    - Người dùng nhập OTP.
    - OTP hợp lệ → Chuyển đến bước tạo mật khẩu mới, sau đó quay về màn hình đăng nhập.
    - OTP không hợp lệ → Hiển thị thông báo lỗi, cho phép gửi lại OTP hoặc thử lại, quay về bước lấy OTP và nhập OTP.

---
