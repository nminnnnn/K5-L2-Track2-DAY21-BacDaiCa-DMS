# Day 21 · BacDaiCa · g03

Bộ nộp có 6 ZIP before, 6 ZIP after và 2 ZIP overlap. Nhóm xác nhận Lực tự gán độc lập video c1 và 3 ảnh tổng hợp. Công cụ: CVAT 2.74.1, dms_lab 1.1.0, guideline dms-lab-v1.1.

## Tái lập

Chạy từ gốc repo sau khi cài requirements.txt. Trên Windows, dùng UTF-8 để đọc các báo cáo tiếng Việt. Các lệnh dưới đây ghi kết quả vào một thư mục mới và giữ nguyên bộ nộp để so sánh.

```powershell
$run = Join-Path $env:TEMP ("day21-g03-" + [guid]::NewGuid().ToString("N"))
python -X utf8 -m dms_lab normalize --input submission/exports/before --manifest submission/manifest --out "$run/before"
python -X utf8 -m dms_lab check --input "$run/before" --out "$run/check-before"
python -X utf8 -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out "$run/after"
python -X utf8 -m dms_lab check --input "$run/after" --out "$run/check-after"
python -X utf8 -m dms_lab normalize --input submission/exports/overlap --manifest submission/manifest --out "$run/overlap"
python -X utf8 -m dms_lab compare --ref "$run/after" --pred "$run/overlap" --intersect --out "$run/agreement.json"
python -X utf8 -m dms_lab compare --ref "$run/overlap" --pred "$run/before" --intersect --out "$run/before-vs-independent.json"
python -X utf8 -m dms_lab qc --before submission/qc/qc_input_before.yaml --input submission/qc/qc_input_after.yaml --out "$run/qc-summary.json"
```

## Thành viên

| Thành viên | Phần việc được giao | Đóng góp đã xác nhận |
|---|---|---|
| A · Minh, nhóm trưởng | Gán state/event cho c1 và 4 ảnh landmark. Sửa nhãn c1, xác nhận danh mục bài nộp. | Cùng Bắc chốt c1 frame 466–479, giữ pending do chạm cuối clip. |
| B · Thái An | Gán c2 và 4 ảnh. Gom ZIP, kiểm độ phủ, chạy pipeline trước/sau và đo đồng thuận. | Nhóm xác nhận An đã hoàn thành toàn bộ phần được giao. Đầu ra gồm [ZIP state c2](exports/after/day21-g03-state-g03-c2.zip), [ZIP landmark c2](exports/after/day21-g03-landmark-g03-c2.zip), [kết quả kiểm sau sửa](qc/after/summary.json) và [kết quả đo đồng thuận](qc/agreement.json). |
| C · Bắc | Gán c3 và 4 ảnh. Review flag cùng chủ clip, phân xử bất đồng của Minh và Lực, hoàn thiện phiếu QC. | Đã review 480 frame và 4 ảnh c3, chốt hai flag. |
| D · Lực | Gán độc lập c1 và 3 ảnh tổng hợp ở task đuôi `-r2`. Giữ bản riêng tới khi đo đồng thuận, sau đó tổng hợp báo cáo. | Nhóm xác nhận Lực tự gán 480 frame và 150 điểm, đồng thời đã đọc minh chứng và duyệt cả 54 dòng của [phiếu QC](qc/qc_form.csv). |

## Bằng chứng

[Báo cáo và phạm vi mẫu QC](report.md) · [Phiếu QC](qc/qc_form.csv) · [Nhật ký phân xử](qc/review_log.csv) · [Quyết định trước/sau](qc/qc_summary.json).

Biên bản CHOT_PHAN_C3.txt và qc/export_equivalence.json ghi nhận lần bàn giao c3 trước hiệu chỉnh B6. Bản ZIP state c3 trong exports/after đã được sửa offline ở tám frame; CVAT chưa được đồng bộ thay đổi này.
