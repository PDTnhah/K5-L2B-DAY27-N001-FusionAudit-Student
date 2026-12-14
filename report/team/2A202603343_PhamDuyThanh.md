# Báo cáo cá nhân — PhamDuyThanh-2A202603343

## 1. Thông tin thành viên

- Họ tên: Phạm Duy Thanh
- MSSV: 2A202603343
- Email: phamduythanh43@gmail.com
- Bí danh & vai trò trong nhóm: **P2, Người chạy lệnh**. Tôi chạy `python -m labkit --health` và `scripts/fusion_checks_l2.py` cho sequence_01–04, giữ đúng tên tệp trong `ket-qua/`, điền `checked`/`correct` vào `flags_0N.csv` sau mỗi lượt mở ảnh, và xác nhận cờ của sequence_02 trên CVAT.

## 2. Phần việc phụ trách và đóng góp cụ thể

- **Phần việc đã làm (P2, Người chạy lệnh):**
  - Chạy `python -m labkit --health sequence_0N` cho sequence_01–04, xuất `ket-qua/track_health_01..04.csv`. Đây là 41 dòng số liệu nhóm dùng để chốt ngưỡng.
  - Chạy `scripts/fusion_checks_l2.py` với `ket-qua/thresholds.yaml` của nhóm, xuất `ket-qua/flags_01..04.csv` và giữ đúng tên tệp theo quy định.
  - Viết thêm luật `overlap` trong `fusion_checks_l2.py`: tính BEV IoU có xét yaw (cắt đa giác Sutherland–Hodgman) để bắt hai cuboid chồng nhau khi nhìn từ trên xuống. Chạy lại bộ kiểm tra thì luật này báo thêm 3 cờ ở seq01, seq02 và seq04.
  - Sau mỗi lượt mở ảnh do P3 ghi vào `audit_log.csv`, điền `checked`/`correct` vào dòng cờ tương ứng: đủ 10/10 cờ, 9/10 đúng.
- **Một cờ đã xem trên CVAT:** `overlap`, **sequence_02, track 7 và track 9, frame 0–14, cam01**, BEV IoU max 0,52. **Kết luận: cờ đúng.**
  - Frame 0 là frame chồng nhiều nhất. Trên LiDAR có **hai đám điểm tách riêng**, tức là hai xe thật. Nhưng cuboid t7 và t9 chồng lên nhau ở phần đầu/đuôi.
  - Theo `labels.json`, tâm hai box chỉ cách nhau **1,28 m**, trong khi mỗi xe dài khoảng 4,5 m (l_mean 4,48 m). Hai xe thật không thể đứng gần như vậy, nên cuboid bị đặt sai vị trí hoặc sai kích thước. Đây là lỗi người gán nhãn (**LBL**), không phải box trùng.
  - Frame 17: hai cuboid bắt đầu tách ra. Điều này khớp với script: IoU > 0,05 đến frame 14, sau đó hai box chỉ còn chạm nhẹ đến frame 17. Khoảng frame mà script báo là đúng.
  - So sánh với cặp seq01 t8/t10 (IoU 0,36), P1 kết luận cờ sai: đám điểm ở đó **liền thành một khối** đúng bằng phần hợp của hai box. Khác biệt nằm ở số đám điểm: hai đám tách riêng mà box chồng nhau thì box sai, còn một khối liền thì nhãn vẫn khớp dữ liệu cảm biến.
- **Một lần đổi ý khi thấy số liệu mới:** lần chạy đầu với 6 luật mặc định (commit `cdd13b0`), `flags_02.csv` chỉ có dòng tiêu đề. Tôi định ghi sequence_02 là "sạch". Sau đó tôi tính BEV IoU cho mọi cặp track và thấy seq02 t7/t9 chồng nhau tới 0,52 trong 15 frame. Tôi đổi ý: không có cờ chỉ nghĩa là **6 luật không nhìn thấy loại lỗi này**, chưa phải là dữ liệu sạch. Vì vậy tôi thêm luật `overlap` (commit `570fa03`). Luật này báo thêm 3 cờ, và 2/3 cờ được xác nhận đúng trên CVAT, trong đó có cờ duy nhất của seq02.
- **Dấu hiệu tin nhất để phân biệt calibration và đồng bộ:** so **xe đỗ** với **xe chạy** trên cùng camera, cùng frame.
  - Xe đỗ cũng lệch, xe chạy lệch cùng cỡ và cùng hướng, và độ lệch nhảy lên từ một frame rồi giữ nguyên → **calibration**. Ví dụ seq01 cam03 từ frame 8: xe đỗ lệch 16–23 px, xe chạy lệch 21–26 px, mức 1,10° ≈ 19 px.
  - Xe đỗ khớp, chỉ xe chạy lệch, và xe càng nhanh càng lệch → **đồng bộ thời gian**. Ví dụ seq03 cam05: xe đỗ lệch 0,8–4,4 px, xe chạy lệch 9,6–18,4 px (`moving_only` báo chênh lệch 9,7 px).

## 3. Bằng chứng

- `scripts/fusion_checks_l2.py`: các hàm `bev_corners`, `polygon_area`, `clip_polygon`, `bev_iou` và luật `@rule("overlap")`. Tôi cũng thêm `overlap_iou` và `overlap_frames` vào `DEFAULTS` (commit `570fa03`).
- `ket-qua/track_health_01..04.csv`: chạy `python -m labkit --health sequence_0N` (commit `cdd13b0`).
- `ket-qua/flags_01..04.csv`: tạo bằng `fusion_checks_l2.py`, tổng 10 cờ. Tôi điền `checked`/`correct` cho cả 10 cờ theo `audit_log.csv`: 10/10 đã xem, 9/10 đúng.
- `ket-qua/audit_log.csv`: 2 dòng reviewer = P2, gồm sequence_02 frame 0 và frame 17, track 7, cam01 (cờ overlap t7/t9). P3 là người ghi vào log.
- `ket-qua/check_report.md`: số liệu cột `Cờ báo` và `Đã xem / Đúng / Sai` lấy từ `flags_0N.csv` do tôi chạy và điền.

## 4. Exit ticket (3 câu)

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Trả lời: Nhiều khả năng là **lệch đồng bộ thời gian** giữa camera và LiDAR, không phải calibration. Nếu ngoại tham số sai thì mọi hộp trên camera đó đều dời, kể cả xe đỗ. Ở đây xe đỗ khớp, nên hình học chiếu vẫn đúng. Xe chạy lệch vì trong khoảng lệch thời gian Δt nó đã đi thêm v·Δt. Nếu lệch do Δt thì xe nhanh hơn phải lệch nhiều hơn, và có thể kiểm điều này trên bảng residual theo tốc độ. Mã **SNS** nếu lệch nằm ở đồng hồ hoặc trigger của cảm biến. Mã **PRC** nếu lỗi nằm ở bước ghép timestamp khi xử lý dữ liệu, ví dụ ghép ảnh với sweep LiDAR lệch một frame.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Trả lời: Ngưỡng được chọn bằng cách nhìn sequence 01–04, nên precision trên 01–04 lạc quan sẵn. Sequence 05 là phép thử duy nhất cho thấy ngưỡng có tổng quát hóa hay không. Nếu chỉnh ngưỡng sau khi thấy cờ seq05, ví dụ nâng `overlap_iou` để tắt một cờ sai, thì seq05 trở thành dữ liệu luyện và con số báo cáo không còn trung thực. Tag `lock-d27` là bằng chứng có thời điểm rằng `thresholds.yaml` được chốt trước khi chạy seq05. Người chạy lệnh chỉ chạy seq05 **một lần** trên đúng commit đó.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Trả lời: (a) **Đổi/tráo ID**: box của track nhảy sang một xe khác giữa hai frame (LBL, hoặc MDL nếu ID do tracker gán). (b) **Box đặt sai vị trí** trong một frame (LBL), hoặc timestamp/frame bị rơi làm sai dt (PRC). Lượt mở ảnh để phân biệt: mở **frame ngay sau bước nhảy** trên camera thấy rõ xe, rồi so vị trí box với xe trong ảnh.
     - Box ôm đúng **một chiếc xe khác** → tráo ID. Dấu hiệu mạnh nhất là có track thứ hai nhảy ngược lại đúng frame đó. Ví dụ seq03 t4 và t6 cùng báo 84 m/s ở frame 11–12, vị trí và kích thước đổi chỗ cho nhau.
     - Box nằm **ở chỗ trống**, xe vẫn ở chỗ cũ → box sai vị trí.
     - Mọi box trong frame cùng nhảy → vấn đề timestamp (PRC).
