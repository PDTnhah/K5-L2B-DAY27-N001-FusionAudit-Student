# Báo cáo nhóm · Day 27

## 1. Thông tin nhóm

- Tên nhóm: **N001** (L2B)
- Nhánh thực hiện: **A** (chỉ chỉnh ngưỡng trong `thresholds.yaml`), có bật thêm luật `overlap` cho bộ kiểm tra
- Danh sách thành viên, MSSV và phân công vai: xem [TEAM.md](../../TEAM.md)

| Bí danh | Vai trò | Sequence phụ trách |
| --- | --- | --- |
| P1 | Trưởng guideline | sequence_01 |
| P2 | Người chạy lệnh | sequence_02 |
| P3 | Trưởng nhật ký kiêm Điều phối | sequence_03 |
| P4 | Trưởng QC | sequence_04 |

## 2. Tóm tắt ngưỡng và kết quả kiểm định

- Bảng ngưỡng đã khóa tại tag `lock-d27`: xem `ket-qua/thresholds.yaml`. `calib_deg` giữ đúng 0,5 (tiêu chí lô, không đổi). Các ngưỡng còn lại đều có `# lý do:` lấy từ phân bố `track_health_01..04.csv`, ví dụ `moving_speed_ms: 1.0` vì xe đỗ 0–0,75 m/s (25 track) còn xe chạy 6,77–13,36 m/s (16 track) nên 1,0 nằm trong khoảng trống giữa hai nhóm.
- Bảng đúng/sai bộ kiểm tra và tách calibration vs đồng bộ: xem `ket-qua/check_report.md`. Precision tổng của bộ kiểm tra trên 4 sequence là **9/10**.
- Quỹ lượt mở ảnh đã dùng: **17 / 30** lượt (chi tiết trong `ket-qua/audit_log.csv`; không track nào vượt 3 lượt, không sequence nào vượt 10 lượt).

## 3. Kết quả sequence kiểm tra (sequence 05)

Sequence_05 được chạy **một lần** với ngưỡng đã khóa; `thresholds.yaml` không bị sửa sau tag `lock-d27` (kiểm bằng `git diff lock-d27 -- ket-qua/thresholds.yaml`, kết quả trống). Bộ kiểm tra báo 3 cờ, cả 3 đều đúng khi kiểm lại bằng số:

| Cờ | Giá trị | Kết luận | Bằng chứng |
| --- | --- | --- | --- |
| `calib_step` cam01, f12–19 | 0,75° | **Calibration** (`SNS`) | Xe **đỗ** cũng lệch 13–16 px, xe chạy 10–13 px trên cam01; cam03 và cam05 vẫn khớp ~2 px. Lệch không phụ thuộc vận tốc ⇒ ngoại tham số cam01 sai |
| `implied_speed` track 3 | 95 m/s | **ID swap** (`LBL`) | f14 x=18,91 (l=4,40) → f15 x=13,63 (l=4,31) |
| `implied_speed` track 8 | 91 m/s | **ID swap** (`LBL`) | f14 x=14,28 (l=4,31) → f15 x=18,88 (l=4,40) — hoán đổi vị trí *và* kích thước với track 3 |

Điểm đáng chú ý: sequence_05 có đúng loại lỗi mà nhóm đã gặp ở tập thực hành (calibration ở một camera, ID swap ở một cặp track), và ngưỡng khóa từ trước vẫn bắt được cả hai. Điều đó cho thấy ngưỡng tổng quát hoá được, không chỉ khớp với sequence_01–04.

## 4. Quyết định bàn giao và điều kiện

Quyết định được đưa ra ở **đơn vị nhỏ nhất đúng** (một camera từ frame F, hoặc một track), không phải cả sequence. Tổng hợp:

| Đơn vị | Quyết định | Nguyên nhân | Bằng chứng | Điều kiện mở lại |
| --- | --- | --- | --- | --- |
| sequence_01, cam03 từ f8 | **Rework** | `SNS` | calib_step 1,10° ≈ 19 px; xe đỗ lệch 16–23 px, xe chạy 21–26 px | Hiệu chuẩn lại cam03 rồi chạy lại f8–19 |
| sequence_05, cam01 từ f12 | **Rework** | `SNS` | calib_step 0,75°; xe đỗ lệch 13–16 px | Hiệu chuẩn lại cam01 rồi chạy lại f12–19 |
| sequence_03, cam05 f0–9 | **Hold** | `SNS`/`PRC` | moving_only 9,7 px; xe đỗ khớp 0,8–4,4 px, xe chạy lệch 9,6–18,4 px | Kiểm lại sau khi sửa đồng bộ cam05 |
| sequence_01, track 3 | **Rework** | `LBL` | size_drift 25%; box 5,44 m trong khi điểm LiDAR ~4,3 m | Sửa kích thước theo điểm LiDAR |
| sequence_03, track 2 | **Rework** | `LBL` | yaw lật 180° trong khi xe đỗ tại chỗ | Sửa yaw thống nhất cả track |
| sequence_03, track 4 + 6 | **Hold** | `LBL` | ID swap ở f12 | Tách lại hai track rồi kiểm f11–13 |
| sequence_05, track 3 + 8 | **Hold** | `LBL` | ID swap ở f15 | Tách lại hai track rồi kiểm f14–16 |
| sequence_04, track 90 | **Rework** | `MDL` | no_support: < 10 điểm LiDAR trong box, 8 frame | Xoá box ma hoặc gán lại theo điểm |
| sequence_02, track 7 | **Hold** | `LBL` | overlap t7/t9, tâm cách 1,28 m trong khi xe dài ~4,5 m | Sửa vị trí/kích thước cuboid |
| sequence_01, track 8 + 10 | **Release** | — | overlap đã kiểm: đám điểm liền một khối đúng bằng hợp 2 box, nhãn khớp cảm biến | Cờ sai về mặt annotation, không cần sửa |

Chi tiết đầy đủ theo từng dòng camera × sequence nằm trong `ket-qua/qc6.csv` và `ket-qua/decision.md` (do Trưởng QC P4 hoàn thiện).

## 5. Tổng hợp đóng góp và phần nâng cao (nếu có)

- Chi tiết đóng góp cá nhân và Exit ticket nằm trong từng tệp `report/team/<MSSV>_<HoTen>.md`.
- Không làm phần cộng điểm Xưởng tính năng CVAT trong buổi này. Nhóm dùng toàn bộ thời gian cho phần chính và cho việc nâng CVAT local lên v2.85.0 để chiếu được cuboid 3D lên ảnh camera.

## 6. Ghi chú về môi trường

Máy của một thành viên mặc định là Python 3.10, trong khi `cvat-sdk>=2.84` yêu cầu Python ≥ 3.11. Nhóm dùng launcher `py -3.12` cho toàn bộ lệnh trong buổi lab. CVAT local được nâng từ v2.81.0 lên v2.85.0 (có backup 3 volume `db`/`data`/`keys` trước khi nâng) để có tính năng chiếu cuboid lên ảnh camera.
