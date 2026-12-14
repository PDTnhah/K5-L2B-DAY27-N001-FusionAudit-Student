# Báo cáo cá nhân — Trần Trọng Thái

## 1. Thông tin thành viên

- Họ tên: Trần Trọng Thái
- MSSV: 2A202604065
- Email: trantrongthai.aleri@gmail.com
- Bí danh & vai trò trong nhóm: **P3** — Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt) kiêm Điều phối

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Ngưỡng đã đề xuất và con số làm căn cứ:** ngưỡng `moving_px: 6.0` là ngưỡng tôi tham gia chốt cùng P1. Căn cứ: `median_residual_px` của 41 track trên 4 sequence nằm trong 1,4–4,8 px, nên chênh lệch xe chạy − xe đỗ do nhiễu tối đa khoảng 3,4 px. Đặt 6 px vừa nằm trên mức nhiễu đó, vừa dưới 9 px (tương đương 0,5° với fx = 1000) để không báo nhầm lỗi calibration thành lỗi đồng bộ.

- **Một cờ đã xem trên CVAT (seq / frame / track / camera, đúng hay sai, vì sao):** `sequence_03`, frame 0, track 9, **cam05**, luật `moving_only` (bao 9,7 px). Cờ **đúng**. Trên cùng một ảnh cam05: xe chạy t7–t10 lệch 9,6–18,4 px trong khi xe đỗ t1–t6 khớp 0,8–4,4 px. Vì xe đỗ khớp mà xe chạy lệch, và mức lệch tăng theo tốc độ, đây là lệch **đồng bộ thời gian** chứ không phải calibration.

- **Một lần đổi ý khi thấy số liệu mới:** ban đầu tôi định ghi `cam` để trống cho các cờ thuộc luật nhãn (`yaw_flip`, `implied_speed`) vì chúng không gắn với ảnh camera nào. Sau khi so 4 file nhật ký của cả nhóm, tôi thấy P1 dùng `lidar`, P4 dùng `cam01`, còn tôi để trống — cùng một loại cờ mà ba cách ghi khác nhau. Tôi đổi sang dùng `lidar` cho toàn bộ để cột `cam` trở thành một tập giá trị có nghĩa thống nhất thay vì tùy ý mỗi người.

- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** so **xe đỗ với xe chạy trên cùng một camera**.
  - Calibration: xe đỗ lệch **16–23 px**, xe chạy lệch **21–26 px** (sequence_01, cam03, f8–19) — hai nhóm cùng cỡ vì lỗi nằm ở ngoại tham số camera, không phụ thuộc vận tốc.
  - Đồng bộ: xe đỗ lệch **0,8–4,4 px**, xe chạy lệch **9,6–18,4 px** (sequence_03, cam05, f0–9) — chỉ xe chạy lệch, và lệch tăng theo tốc độ.

## 3. Bằng chứng

- `ket-qua/audit_log.csv`: tôi là người gộp 4 file nhật ký riêng (`audit_log_01..04.csv`) thành một file chính thức, kiểm trùng theo khóa `(seq, frame, track_id, cam)`, và theo dõi quỹ: **dùng 17/30 lượt**, không track nào vượt 3 lượt, không sequence nào vượt 10 lượt.
- `ket-qua/audit_log_03.csv`: 4 lượt của tôi trên sequence_03 (moving_only, yaw_flip, 2 × implied_speed).
- `ket-qua/check_report.md`: tôi viết bảng đúng/sai 9 luật, precision tổng **9/10**, kèm mục tách calibration/đồng bộ bằng số px.
- `ket-qua/flags_01..04.csv`: tôi điền đủ `checked`/`correct` cho cả 10 cờ, thống nhất với nhật ký (riêng `overlap` sequence_01 track 8 là `correct=no`).
- `ket-qua/flags_holdout.csv`: tôi kiểm 3 cờ của sequence_05 và xác nhận cả 3 đúng bằng số liệu (calib_step cam01 0,75°: xe đỗ cũng lệch 13–16 px ⇒ calibration; implied_speed t3/t8: vị trí và kích thước hoán đổi ở frame 15 ⇒ ID swap).
- `ket-qua/present.pdf` và `report/team/group_report.md`: phần điều phối của tôi.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Ở **đồng bộ thời gian** (timestamp giữa ảnh và nhãn lệch nhau), mã nguyên nhân **`SNS`** (chấp nhận cả `PRC`). Lý do: xe đỗ không di chuyển nên lệch thời gian không làm nó lệch; xe chạy đã đi thêm một đoạn trong khoảng lệch nên hộp trượt khỏi thân xe. Nếu là calibration thì xe đỗ cũng phải lệch cùng mức. Kiểm thêm một bước: mức lệch phải **tăng theo tốc độ** của xe; nếu mọi xe chạy đều lệch ~10 px bất kể nhanh chậm thì nên xem lại, có thể là hình chiếu sai ở vùng mép ảnh.

2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Vì sequence_05 là **hold-out** dùng để đo xem ngưỡng của nhóm có tổng quát được hay không. Nếu được xem kết quả sequence_05 rồi mới chỉnh ngưỡng, ngưỡng sẽ được tối ưu cho chính dữ liệu đó và điểm hold-out không còn ý nghĩa (giống việc học thuộc đề thi). Tag `lock-d27` tạo bằng chứng không thể sửa lại: coach chấm tại đúng commit mà tag trỏ tới, và ngưỡng sửa sau tag không được tính. Đó là lý do nhóm chốt ngưỡng ở phút 80, gắn tag, rồi mới chạy sequence_05 đúng một lần.

3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: Hai nguyên nhân: (a) **ID swap** — cuboid bị gán sang xe khác nên tâm nhảy một khoảng lớn giữa hai frame; (b) **lỗi nhãn/kích thước** — cuboid đặt sai vị trí hoặc quá dài nên tâm nhảy bất thường dù vẫn cùng một xe. Một lượt mở ảnh để phân biệt: mở đúng hai frame liền nhau quanh chỗ báo cờ, trên ảnh camera, và so **chiếc xe trong ảnh** với cuboid: nếu hộp nhảy sang một chiếc xe khác (và kích thước L/W/H cũng đổi theo) thì là ID swap; nếu vẫn là chiếc xe đó mà hộp chỉ dời hoặc dài ra thì là lỗi nhãn. Trong dữ liệu của nhóm, cả `sequence_03` t4/t6 và `sequence_05` t3/t8 đều rơi vào trường hợp đầu: vị trí **và** kích thước hoán đổi cho nhau ở đúng frame báo cờ.
