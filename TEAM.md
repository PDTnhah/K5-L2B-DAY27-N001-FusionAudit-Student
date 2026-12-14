# Team · Day 27

## Thông tin nhóm

- Tên nhóm (mã nhóm): N001
- Lớp / Level: L2B
- Nhánh thực hiện: A (chỉ chỉnh ngưỡng trong `thresholds.yaml`)
- Repo nhóm: `K5-L2B-DAY27-N001-FusionAudit`

## Thành viên

Điền đầy đủ thành viên (4–5 người). Dùng cột `Bí danh` (`P1` … `P5`) khi ghi cột `reviewer` trong `ket-qua/audit_log.csv`.

| STT | Họ tên | MSSV | Email | Bí danh | Vai trò |
| --: | ------ | ---- | ----- | ------- | ------- |
|   1 | Nguyễn Ngọc Đức |  2A202603326  | nnduc1520@gmail.com | P1      | Trưởng guideline (chốt ngưỡng `thresholds.yaml`, ghi lý do từ phân bố) |
|   2 | Phạm Duy Thanh | 2A202603343 | phamduythanh43@gmail.com | P2      | Người chạy lệnh (`labkit`, `fusion_checks_l2.py`, giữ tên tệp) |
|   3 | Trần Trọng Thái | 2A202604065 | trantrongthai.aleri@gmail.com | P3      | Trưởng nhật ký (`audit_log.csv`, giữ quỹ 30 lượt; kiêm Điều phối nếu nhóm 4) |
|   4 | Nguyễn Thị Hương Giang | 2A202603233  | nthgiang0511@gmail.com   | P4      | Trưởng QC (`qc6.csv`, kiểm mỗi nhận định có một con số) |

*(Nếu nhóm 5 người, thêm dòng `5` với bí danh `P5`, vai trò `Điều phối (giữ giờ, 5 slide)`.)*

Chia sequence 01–04 cho các máy: một sequence chỉ nằm trên một máy CVAT; ai mở ảnh của sequence nào thì sang máy đó. Trưởng nhật ký là người duy nhất ghi `audit_log.csv` để quỹ 30 lượt không bị đếm trùng.

## Ghi nhận T1 · Ba nhân chứng (frame 0, sequence 01)

- Xe đỗ track: 1, 2, 3, 4, 5, 6 (0,36–0,58 m/s); lệch hình chiếu 0,6–3,4 px trên cam01/cam03/cam05
- Xe chạy track: 7, 8, 9, 10 (6,8–13,4 m/s); lệch hình chiếu 0,3–3,0 px
- Nhân chứng đang bất đồng (nếu có): không. Cả 3 nhân chứng đồng ý ở frame 0 — mọi độ lệch ≤ 3,4 px,
  dưới ngưỡng 0,5° ≈ 9 px, và xe chạy không lệch nhiều hơn xe đỗ

## Cá nhân

Mỗi thành viên tạo một báo cáo riêng trong `report/team/` theo dạng:

```text
report/team/MSSV_HoTen.md
```

Ví dụ: `report/team/2A20260001_NguyenVanAn.md`.
