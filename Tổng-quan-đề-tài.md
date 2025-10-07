# **Tổng quan đề tài: Ứng dụng Nghe Nhạc Theo Mood**
### Project Slogan: *Lên mood – lên nhạc – lên năng lượng.*

## 1. Mô tả về ý tưởng – Pain Point

Trong cuộc sống hằng ngày, âm nhạc đã trở thành một phần không thể thiếu, đặc biệt với sinh viên và người trẻ. Tuy nhiên, việc chọn nhạc lại không hề đơn giản:

* Mỗi khi học tập, làm việc hoặc chạy deadline, người dùng phải mất thời gian tìm playlist phù hợp với tâm trạng.

* Có lúc muốn thư giãn, nhưng lại không biết chọn nhạc nhẹ nhàng hay sôi động để lấy lại tinh thần.

* Một số người dùng thích nghe nhạc ngẫu hứng, nhưng lại không muốn tốn công lọc bài hát.

* Tình trạng “nghe mãi một playlist quen thuộc” dễ khiến trải nghiệm nhàm chán.

Vấn đề tưởng chừng nhỏ nhưng lại ảnh hưởng lớn đến trải nghiệm nghe nhạc hằng ngày. Người dùng cần một giải pháp tự động, thông minh và cá nhân hóa để tiết kiệm thời gian mà vẫn được nghe nhạc đúng mood.

Chính vì thế, ứng dụng “Nghe nhạc theo mood” ra đời nhằm:

* Giúp người dùng tạo playlist nhanh chóng chỉ bằng một nút bấm.

* Cá nhân hóa trải nghiệm nghe nhạc dựa trên tâm trạng hoặc tình huống.

* Tiết kiệm thời gian chọn nhạc và tăng sự hứng thú trong học tập, thư giãn, giải trí.

* Tạo ra sự thoải mái, tự nhiên và giúp âm nhạc đồng hành tốt hơn trong cuộc sống hằng ngày.

# **Câu hỏi phản biện**

## **Why: Vì sao chưa có giải pháp?**

Hiện nay, đa số ứng dụng nghe nhạc (Spotify, ZingMP3, Nhaccuatui) đều có gợi ý playlist, nhưng chưa thực sự đơn giản hóa cho người dùng: vẫn cần tìm kiếm, chọn lọc thủ công, chưa có chức năng “một chạm theo mood” tối ưu cho sinh viên và nhóm người bận rộn.

## **What: Thách thức**

* Thiết kế UI/UX siêu đơn giản: người dùng chỉ cần chọn mood → có ngay playlist.

* Cá nhân hóa nhưng không rườm rà: đề xuất nhạc đúng sở thích và ngữ cảnh.

* Giữ playlist luôn mới, tránh sự lặp lại nhàm chán.

* Đảm bảo hệ thống gợi ý nhanh, không lag, trải nghiệm mượt mà.

## **How: Cách thực hiện**

* Tích hợp tính năng “Chọn mood – Tạo playlist tự động”.

* Hỗ trợ tính năng thủ công: tự chọn bài hát, like/dislike để cá nhân hóa dần.

* Đồng bộ hóa dữ liệu người dùng, giữ playlist và lịch sử nghe.

* Có thể mở rộng thêm gợi ý theo thời điểm (học tập, thư giãn, tập gym, nghỉ ngơi).

## **Who: Đối tượng sử dụng**

* Sinh viên: thường nghe nhạc khi học, làm việc nhóm hoặc chạy deadline.

* Người trẻ bận rộn: cần nhạc nhanh chóng để thư giãn, không muốn mất thời gian tìm.

* Những người thường nghe nhạc để giải tỏa cảm xúc (vui, buồn, căng thẳng).

## **When: Thời điểm áp dụng**

* Khi học tập hoặc làm việc cần tập trung.

* Khi chạy deadline, cần nhạc giữ nhịp độ làm việc.

* Khi muốn thư giãn, nghỉ ngơi, hoặc giải trí cùng bạn bè.

* Khi di chuyển, tập thể dục hoặc các hoạt động hằng ngày.

# **Core Feature chốt lại**

Ứng dụng giúp tạo playlist tự động theo mood, kết hợp cùng tính năng like/dislike để cá nhân hóa dần. Người dùng chỉ cần một thao tác đơn giản nhưng nhận lại trải nghiệm nghe nhạc phù hợp, mới mẻ và tiện lợi.

## Purpose
Giải quyết **choice overload** và thiếu **cá nhân hóa** trong nghe nhạc hằng ngày của người trẻ: chỉ cần chọn *mood/ngữ cảnh*, hệ thống tự động tạo playlist phù hợp và học dần gu cá nhân qua **like/dislike**, giúp **tiết kiệm thời gian** nhưng vẫn giữ trải nghiệm **mới mẻ, đúng gu**.

## Project Goals (SMART)
* **MVP (0–2 tháng):** Chọn mood → tạo playlist tự động; like/dislike; lưu lịch sử; UI/UX một-chạm.
* **Thí điểm người dùng (2–4 tháng):** **50–100** user thử; **DAU 20–30**; **Retention ≥ 35% (D7), ≥ 15% (D30)**.
* **Hiệu năng & độ mượt:** Tạo playlist **< 1.5s**; cold start **< 3s**; crash-free **> 98%**.
* **Cá nhân hóa & tươi mới nội dung:** ≥ **40%** user dùng like/dislike mỗi tuần; mỗi playlist có **10–20%** bài mới “đúng gu”; hạn chế lặp top-20 trong phiên.
* **Mức độ sử dụng:** **20–30 phút/phiên**, **1–2 phiên/ngày**; mỗi tài khoản **20–50** bài/tháng.
* **Kênh tăng trưởng tối thiểu khả thi:** 2 hoạt động giới thiệu tại trường; **≥ 3** bài đăng MXH/tuần; thu thập **≥ 30** phản hồi/survey.
* **Ràng buộc chi phí:** MVP **≤ $30** (domain/hosting demo); thí điểm hạ tầng **≤ $25/tháng** + marketing nhỏ **≈ $20**.


# **Kết chương**

Từ những vấn đề thực tế khi nghe nhạc – tốn thời gian chọn bài, playlist nhàm chán, chưa thực sự cá nhân hóa – đề tài đã chỉ ra sự cần thiết của một ứng dụng nghe nhạc thông minh, gọn nhẹ và hướng đến sinh viên, người trẻ.

Ứng dụng “Nghe nhạc theo mood” không chỉ giải quyết pain point phổ biến mà còn tạo ra một công cụ giúp âm nhạc trở nên gần gũi, gắn liền với tâm trạng và nhịp sống hằng ngày. Đây chính là nền tảng để các chương tiếp theo phân tích thị trường, thiết kế hệ thống và định hướng phát triển sản phẩm.
