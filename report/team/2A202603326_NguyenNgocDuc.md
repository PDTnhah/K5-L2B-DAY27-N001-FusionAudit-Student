# Báo cáo cá nhân — NguyenNgocDuc-2A202603326

## 1. Thông tin thành viên

- Họ tên: Nguyễn Ngọc Đức
- MSSV: 2A202603326
- Email: nnduc1520@gmail.com
- Bí danh & vai trò trong nhóm: **P1 — Trưởng guideline**: chốt `ket-qua/thresholds.yaml`, mỗi ngưỡng có lý do lấy từ phân bố `track_health_0N.csv`; xác nhận cờ sequence_01 trên CVAT.

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Ngưỡng đã đề xuất và con số làm căn cứ** (gộp 41 track của sequence_01–04):
  - `moving_speed_ms: 1.0`: phân bố tốc độ có hai cụm tách rõ: 25 track từ 0 đến 0,75 m/s (nhiễu vị trí của xe đỗ) và 16 track từ 6,77 đến 13,36 m/s. Ngưỡng 1,0 nằm trong khoảng trống 0,75–6,77.
  - `size_cv: 0.05`: 38/41 track có size_cv = 0, 2 track bằng 0,021 (seq03 t4 và t6), 1 track bằng 0,111 (seq01 t3). Luật `size_drift` gắn cờ khi kích thước lệch quá 2 × 0,05 = 10%, nên tách được seq01 t3.
  - `yaw_jump_deg: 120`: 40/41 track có max_yaw_jump = 0°, 1 track bằng 180° (seq03 t2, yaw bị lật).
  - `v_max_car_ms: 30`: xe nhanh nhất chạy 13,36 m/s (seq01 t10); 30 m/s gấp khoảng 2,2 lần mức đó.
  - `moving_px: 6.0`: chênh lệch trung vị residual giữa xe chạy và xe đỗ chỉ 0,1–0,8 px ở cả 4 sequence, p95 residual = 4,9 px.
  - `calib_min_frames: 3`, `no_support_frames: 3`: loại nhiễu kéo dài 1–2 frame; lỗi thật kéo dài từ 8 frame trở lên
- **Một cờ đã xem trên CVAT:** `calib_step`, sequence_01, cam03, frame 8–19, giá trị 1,10°. **Kết luận: cờ đúng.**
  - Frame 7: hình chiếu khớp với xe trong ảnh, lệch 1–4 px.
  - Từ frame 8: xe đỗ t2 vẫn đứng yên trong ảnh (mép trái ở 1039 px cả hai frame), nhưng hình chiếu dịch trái 16–18 px; xe đỗ t5 lệch khoảng 23 px.
  - Xe chạy t9 lệch 21–26 px, cùng hướng và cùng độ lớn với xe đỗ.
  - Mức 1,10° × 1000 px × π/180 ≈ 19 px, khớp với độ lệch đo được.
  - Cờ ngược lại: `overlap` t8/t10 bị đánh giá sai. Điểm LiDAR (728 điểm, đúng bằng phần hợp của hai box) và ảnh cam01 đều cho thấy hai vật thể chồng lên nhau. Nhãn khớp với dữ liệu cảm biến,không phải lỗi gán nhãn.
- **Một lần đổi ý khi thấy số liệu mới:** ban đầu tôi định hạ `size_cv` xuống 0,01 để bắt thêm hai track 0,021 ở seq03, vì dữ liệu sạch có cv bằng đúng 0. Khi chạy bộ kiểm tra, tôi thấy chính t4 và t6 cùng bị `implied_speed` báo 84 m/s ở frame 11–12. Lỗi này đã có luật khác bắt, nên tôi **giữ `size_cv: 0.05`** để không tạo cờ trùng.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** xem **xe đỗ**.
  - Xe đỗ cũng lệch, lệch xuất hiện như một bước nhảy từ một frame rồi giữ nguyên, và xe chạy lệch bằng xe đỗ → **calibration**. Ví dụ seq01 cam03: xe đỗ lệch 16–23 px, xe chạy lệch 21–26 px.
  - Xe đỗ khớp, chỉ xe chạy lệch, và độ lệch tăng theo tốc độ → **đồng bộ thời gian**. Ví dụ seq03 cam05: cờ `moving_only` báo chênh chạy − đỗ là 9,7 px.

## 3. Bằng chứng

- `ket-qua/thresholds.yaml`: toàn bộ dòng `# lý do:` của 8 ngưỡng nhánh A (giữ nguyên `calib_deg: 0.5`)
- `ket-qua/audit_log.csv`: 7 dòng của sequence_01, reviewer = P1:
  - frame 7 và 8 trên cam03 (calib_step);
  - frame 9 và 10 trên LiDAR (size_drift t3);
  - frame 13 trên cam01 và frame 19 trên LiDAR (overlap t8/t10).
- `ket-qua/flags_01.csv`: điền `checked`/`correct` cho 3 cờ. Precision: calib_step 1/1, size_drift 1/1, overlap 0/1.
- Số trung vị residual của xe đỗ và xe chạy theo sequence (seq01 3,0/3,1; seq02 2,2/2,7; seq03 1,8/2,6; seq04 2,2/2,8 px), cung cấp cho `check_report.md`.
- `present.pdf`: slide 1 (ngưỡng và lý do).

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
- Trả lời: Nhiều khả năng là **lệch đồng bộ thời gian** giữa camera và LiDAR. Nếu calibration sai thì xe đỗ cũng phải lệch, nhưng ở đây xe đỗ khớp. Xe chạy lệch vì trong khoảng thời gian lệch đó nó đã đi được một đoạn. Mã **SNS** (đồng bộ cảm biến), chấp nhận cả **PRC** nếu lỗi nằm ở bước ghép timestamp khi xử lý dữ liệu.

2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
- Trả lời: Ngưỡng được chọn bằng cách nhìn vào sequence 01–04, nên kết quả trên các sequence đó lạc quan một cách tự nhiên. Nếu chỉnh ngưỡng sau khi thấy cờ của seq05 thì seq05 trở thành dữ liệu luyện, và precision báo cáo không còn trung thực. Tag `lock-d27` là bằng chứng có thời điểm rằng ngưỡng được chốt trước khi coach phát seq05.

3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
- Trả lời: (a) **Nhầm/đổi ID**: box của track nhảy sang một xe khác giữa hai frame (LBL hoặc MDL). (b) **Box đặt sai vị trí** trong một frame (LBL), hoặc lỗi timestamp hay frame bị rơi làm khoảng dt sai (PRC). Một lượt mở ảnh để phân biệt: mở frame ngay sau bước nhảy trên một camera thấy rõ xe.
  - Box đang ôm **một chiếc xe khác** → đổi ID. Đặc biệt nếu có track thứ hai cũng nhảy đúng frame đó: seq03 t4 và t6 cùng 84 m/s ở frame 11–12 là dấu hiệu hai ID bị tráo cho nhau.
  - Box **lệch ra chỗ trống** trong khi xe vẫn ở chỗ cũ → box sai vị trí.
