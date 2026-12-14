# Báo cáo cá nhân — Nguyễn Thị Hương Giang

## 1. Thông tin thành viên

- **Họ tên** Nguyễn Thị Hương Giang
- **MSSV** 2A202603233
- **Email** nthgiang0511@gmail.com
- **Nhóm** N001, lớp L2B
- **Bí danh và vai trò** P4 — Trưởng QC. Tôi kiểm cờ của sequence 04 trên CVAT và tổng hợp bằng chứng vào Phiếu QC 6 và bảng quyết định bàn giao của nhóm.

## 2. Phần việc phụ trách và đóng góp cụ thể

**Ngưỡng tôi đối chiếu.** Tôi đề nghị giữ giới hạn chiều dài xe con ở 6,0 m cho luật `size_plausible`. Trong bảng sức khỏe của seq04, 10/11 track có chiều dài trung bình từ 4,25 đến 4,79 m. Track 5 dài 9,50 m và có `size_cv = 0` qua 20 frame. Kết quả xem CVAT ở frame 0 cho thấy cuboid vượt quá chiều dài thân xe, phù hợp với lỗi kích thước kéo dài trên track này. [Bảng sức khỏe seq04](../../ket-qua/track_health_04.csv) · [Ngưỡng đã khóa](../../ket-qua/thresholds.yaml)

| Cờ đã xem | Vị trí kiểm trong CVAT | Phát hiện | Kết quả |
| --- | --- | --- | --- |
| `size_plausible` | seq04, `cam01`, frame 0, track 5 | Cuboid dài 9,50 m và vượt chiều dài thực tế của xe. Cờ báo frame 0–19. | Đúng |
| `no_support` | seq04, `cam01`, frame 4, track 90 | Tại frame 4, tôi không thấy điểm LiDAR nào trong cuboid. Cờ báo dưới 10 điểm hỗ trợ ở frame 4–11. | Đúng |
| `overlap` | seq04, `cam01`, frame 0, track 8 và 10 | Hai cuboid cùng bao một vật thể. Cờ báo frame 0–19 và IoU mặt bằng tối đa 0,95. | Đúng |

**Cách tôi điều chỉnh kết luận theo bằng chứng.** Track 90 có cuboid rỗng tại frame đã kiểm, nên tôi xác nhận cờ `no_support`. Tôi chọn `Hold` cho track này vì còn cần đối chiếu vị trí trên ảnh và các frame lân cận để xác nhận box ma. Với track 5 và cặp track 8–10, bằng chứng đủ để đề xuất `Rework` cho từng lỗi nhãn.

**Dấu hiệu tôi dùng để phân biệt calibration và đồng bộ.** Tôi so xe đỗ và xe chạy trên cùng camera trong cùng đoạn frame. Ở seq01, `cam03`, từ frame 8 xe đỗ lệch 16–23 px và xe chạy lệch 21–26 px cùng hướng, phù hợp với lỗi calibration. Ở seq03, `cam05`, xe đỗ lệch 0,8–4,4 px còn xe chạy lệch 9,6–18,4 px, phù hợp với lỗi đồng bộ. Đây là số đo từ phần kiểm của nhóm. [Bảng kiểm cờ](../../ket-qua/check_report.md)

## 3. Bằng chứng

- Cả ba cờ seq04 đã xem đều có `checked=yes` và `correct=yes`. Cặp track 8 và 10 là một cờ `overlap`. [Cờ seq04](../../ket-qua/flags_04.csv)
- Nhật ký ghi các phát hiện của `P4` trên `cam01` ở frame 0 và frame 4. [Nhật ký seq04](../../ket-qua/audit_log_04.csv)
- Phiếu QC ghi kết quả theo camera. Bảng quyết định nêu phạm vi sửa của track 5, cặp track 8–10 và điều kiện kiểm thêm của track 90. [Phiếu QC 6](../../ket-qua/qc6.csv) · [Quyết định bàn giao](../../ket-qua/decision.md)

## 4. Exit ticket

1. **Xe đỗ khớp ảnh nhưng xe chạy lệch 10 px. Lỗi nhiều khả năng ở đâu, mã nguyên nhân gì?**
   - Nhiều khả năng ảnh camera và LiDAR lệch thời điểm. Trong khoảng thời gian lệch đó, xe chạy đã đổi vị trí còn xe đỗ vẫn ở chỗ cũ. Tôi dùng mã `SNS` cho lỗi đồng bộ cảm biến, hoặc `PRC` nếu xác định lỗi nằm ở khâu ghép timestamp.
2. **Vì sao phải khóa ngưỡng trước khi chạy sequence 05?**
   - Seq05 dùng để đánh giá khả năng phát hiện lỗi trên dữ liệu giữ lại. Khóa ngưỡng bằng tag `lock-d27` giúp xác định đúng bộ luật và ngưỡng đã chốt trên seq01–04. Chạy seq05 một lần với bản đó giữ kết quả đánh giá độc lập với quá trình chọn ngưỡng.
3. **Cờ `implied_speed` báo 80 m/s ở một xe con. Hai nguyên nhân có thể, và một lượt mở ảnh để phân biệt.**
   - Có thể ID nhảy sang một xe khác, hoặc tâm cuboid bị đặt sai trong một frame. Tôi xem vị trí track ở frame trước trong khung 3D, rồi mở ảnh của frame ngay sau cú nhảy trên camera thấy rõ khu vực đó. Nếu cuboid đang ôm một xe khác thì nghi nhầm ID. Nếu cuboid lệch khỏi xe gốc và nằm ở vùng trống thì nghi cuboid bị đặt sai vị trí.
