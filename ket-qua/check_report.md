# Bảng đúng/sai của bộ kiểm tra · Day 27

Nhóm N001 · 4 sequence thực hành (01–04), ngưỡng đã chốt ở `ket-qua/thresholds.yaml`.

> Nguồn số: cột `Cờ báo` đếm từ `ket-qua/flags_0N.csv`; cột `Đã xem / Đúng / Sai` lấy từ `checked` / `correct` trong chính các file đó (đã điền `yes`/`no` cho toàn bộ 10 cờ), đối chiếu với `ket-qua/audit_log.csv` (17 lượt, quỹ 30).

| Luật | Sequence | Cờ báo | Đã xem | Đúng | Sai | Precision (đúng/đã xem) | Ghi chú |
| --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| calib_step | 01 | 1 | 1 | 1 | 0 | 1/1 | cam03 f8–19, 1.10°. Xe đỗ lệch 16–23 px, xe chạy lệch 21–26 px — cùng cỡ, không tăng theo tốc độ ⇒ calibration (`SNS`), không phải đồng bộ. 1.10° ≈ 19 px khớp số đo. |
| moving_only | 03 | 1 | 1 | 1 | 0 | 1/1 | cam05 f0–9, bao 9.7 px. Xe chạy lệch 9.6–18.4 px, xe đỗ khớp 0.8–4.4 px trên cùng camera ⇒ đồng bộ (`SNS`/`PRC`). |
| size_plausible | 04 | 1 | 1 | 1 | 0 | 1/1 | t5 dài 9.50 m, ngoài khoảng hợp lệ 3.0–6.0 m ⇒ `LBL`. |
| size_drift | 01 | 1 | 1 | 1 | 0 | 1/1 | t3 f10–19, box dài 5.44 m (+25%) trong khi đám điểm LiDAR vẫn ~4.3 m ⇒ `LBL`. |
| yaw_flip | 03 | 1 | 1 | 1 | 0 | 1/1 | t2 (xe đỗ) đứng yên tại x=13.2 nhưng yaw lật −180° → 0° (f6–9) → −180° (f10) ⇒ `LBL`. |
| implied_speed | 03 | 2 | 2 | 2 | 0 | 2/2 | t4 và t6 hoán đổi danh tính ở f12 (vị trí *và* kích thước nhảy sang nhau) ⇒ ID swap (`LBL`/`MDL`), không phải xe chạy 84 m/s. |
| no_support | 04 | 1 | 1 | 1 | 0 | 1/1 | t90 f4–11, không có điểm LiDAR trong cuboid ⇒ ghost (`MDL`/`LBL`). |
| overlap | 01, 02, 04 | 3 | 3 | 2 | 1 | 2/3 | 01: t8/t10 chồng nhau nhưng đám điểm liền một khối đúng bằng hợp 2 box ⇒ **cờ sai** về mặt annotation. 02: t7/t9 tâm cách 1.28 m trong khi xe dài ~4.5 m ⇒ cuboid sai (`LBL`), cờ đúng. 04: t8/t10 cùng bao một vật thể, cờ đúng. |
| **Tổng** | | **10** | **10** | **9** | **1** | **9/10** | |

## Sequence sạch (nếu có) và ngưỡng đã chỉnh vì nó

Không có sequence nào sạch hoàn toàn: cả 4 sequence đều có ít nhất 1 cờ. Ngưỡng hiện tại không quá lỏng ở mức "bỏ sót cả sequence".

Ngược lại, cần cân nhắc ngưỡng `overlap`: luật báo 3/10 cờ nhưng chỉ 2 đúng (2/3). Với IoU ngưỡng thấp, hai xe đi cùng làn sát nhau bị báo nhầm. Nếu chỉnh, nên nâng ngưỡng IoU và ghi lý do kèm phân bố IoU của 3 cặp đã xem.

## Phân biệt đồng bộ và calibration: xe đỗ vs xe chạy

- **Calibration (cam03, sequence_01, f8–19):** xe đỗ t2 lệch **16–23 px**, xe chạy t9 lệch **21–26 px**. Hai nhóm cùng cỡ ⇒ lỗi nằm ở ngoại tham số camera, không phụ thuộc vận tốc.
- **Đồng bộ (cam05, sequence_03, f0–9):** xe đỗ lệch **0.8–4.4 px**, xe chạy lệch **9.6–18.4 px** (khoảng cách trung vị 9.7 px). Xe đỗ khớp, xe chạy lệch ⇒ lỗi ở trục thời gian, tăng theo tốc độ.

Quy đổi dùng chung: fx = 1000 px ⇒ 0.5° ≈ 9 px ở tâm ảnh.

## Nhánh C: recall

Chưa làm (nhóm chạy nhánh A). Không ghi recall khi chưa có mẫu số.
