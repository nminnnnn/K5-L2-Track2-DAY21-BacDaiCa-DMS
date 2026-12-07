# Phần bàn giao c3 — Bắc, g03

Đây là phần c3 đã chốt, **không phải bộ nộp hoàn chỉnh toàn nhóm**.

- Bắc đã xem 480 frame và 4 ảnh; giữ nhãn sau review.
- Check: 0 blocker, 0 error, 2 review có quyết định trong [nhật ký](qc/review_log.csv).
- Mắt trái ảnh 178: giữ occluded/hand theo xác nhận Bắc vẫn ước lượng được vị trí.
- Nhắm mắt 472–479: giữ pending, đoạn 8 frame bị cắt cuối clip.
- Phiếu QC chỉ có A1/B1/B7 c3 được kiểm cấu trúc tự động; các ô trống chưa kết luận.
- Chờ xác nhận c1 với Minh, agreement/nhãn Minh–Lực và QC đầy đủ. Chưa Release toàn nhóm.
- ZIP annotations-only đã bỏ metadata tài khoản và ID server cục bộ; đối chiếu cho thấy nhãn không đổi.

## Chạy lại

```powershell
py -3.12 -X utf8 -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out work/reproduce-c3
py -3.12 -X utf8 -m dms_lab check --input work/reproduce-c3 --out reports/reproduce-c3
```

Guideline: dms-lab-v1.1. Python: 3.12.6. Phiên bản CVAT live chưa xác minh.

| Thành viên | Đóng góp |
|---|---|
| Bắc | Review state/event 480 frame và 4 ảnh landmark c3, sửa nhãn, chốt hai ca review. |

Xem [biên bản chốt](CHOT_PHAN_C3.txt) và [báo cáo](qc/after/report.html).
