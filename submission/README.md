# Day 21 · Nhóm BacDaiCa

## Phân công

Bảng dưới ghi trách nhiệm được giao. Minh cập nhật cột đóng góp từ ZIP, nhật ký review và kết quả thực tế khi chốt bài.

| Thành viên | Phần việc được giao | Đóng góp đã xác nhận |
|---|---|---|
| A · Minh, nhóm trưởng | Gán state/event cho c1 và 4 ảnh landmark. Sửa nhãn c1, xác nhận danh mục bài nộp. | Chờ bằng chứng |
| B · Thái An | Gán c2 và 4 ảnh. Gom ZIP, kiểm độ phủ, chạy pipeline trước/sau và đo đồng thuận. | Chờ bằng chứng |
| C · Bắc | Gán c3 và 4 ảnh. Review flag cùng chủ clip, phân xử bất đồng của Minh và Lực, hoàn thiện phiếu QC. | Đã review 480 frame và 4 ảnh c3, chốt hai flag. |
| D · Lực | Gán độc lập c1 và 3 ảnh tổng hợp ở task đuôi `-r2`. Giữ bản riêng tới khi đo đồng thuận, sau đó tổng hợp báo cáo. | Chờ bằng chứng |

## Tái lập trên Windows

Toolkit trong repo là `dms_lab 1.1.0`, guideline là `dms-lab-v1.1`. Máy chủ nhóm dùng CVAT 2.74.1, đã kiểm tra qua API ngày 07/12/2026. Các lệnh dưới là quy trình dành cho dữ liệu nhóm. Chạy từ gốc repo trong môi trường đã cài `requirements.txt`.

1. Giải nén đúng gói nhóm để có `data/manifests/` và `data/prepared/`. Kiểm tra môi trường, sau đó dry-run task trên từng máy. Minh dùng `--clips c1`, Thái An dùng `--clips c2`, Bắc dùng `--clips c3`, Lực dùng `--clips c1 --replica 2`.

```powershell
python -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
python -m dms_lab preflight --config config/lab.yaml --cvat on
```

2. Minh, Thái An và Bắc xuất mỗi người hai ZIP annotations-only cho mỗi lượt. Trước khi chia sẻ qua kênh riêng, kiểm tra trong ZIP và làm sạch metadata tên thật/email theo SUBMISSION.md. Thái An gom sáu ZIP lượt đầu, kiểm đủ ba clip và mười hai ảnh.

```powershell
python -m dms_lab normalize --input exports/before --out work/before
python -m dms_lab check --input work/before --out reports/before
```

3. Bắc lập `qc/review_log.csv` từ issues lượt đầu. Với mỗi flag đã xem, ghi trạng thái, quyết định và bằng chứng theo clip/frame, ảnh hoặc ID điểm. Chủ clip sửa trên CVAT, Save rồi xuất ZIP mới. Lực xuất hai ZIP riêng bằng `python -m dms_lab export --replica 2 --out exports/overlap`.

```powershell
python -m dms_lab normalize --input exports/after --out work/after
python -m dms_lab check --input work/after --out reports/after
python -m dms_lab normalize --input exports/overlap --out work/overlap
python -m dms_lab compare --ref work/after --pred work/overlap --intersect --out qc/agreement.json
```

4. Bắc phân xử các bất đồng theo guideline, ghi bằng chứng và điền phiếu cho từng clip. Thái An lập hai YAML từ số đơn vị đã kiểm và số lỗi xác nhận riêng của từng tầng ở mỗi lượt. Tạo phiếu trống trước khi điền.

```powershell
python -m dms_lab qc --form-template qc/qc_form.csv
python -m dms_lab qc --input qc/qc_input_after.yaml --before qc/qc_input_before.yaml --out qc/qc_summary.json
```

5. Minh đối chiếu danh mục trong [hướng dẫn nộp](../SUBMISSION.md). Bài gồm manifest, 6 ZIP trước sửa, 6 ZIP sau sửa, 2 ZIP overlap, dữ liệu normalized lượt sau, báo cáo check cả hai lượt, review log, agreement, phiếu và tóm tắt QC, README và báo cáo nhóm.

## Tiến độ ngày 07/12/2026

Từ sáu ZIP trong `submission/exports/before/` , xuất lại từ máy chủ để kiểm tra cho kết quả 1.440 dòng state, 5 event, 13 dòng unknown, 12 mặt và 600 điểm. Các giá trị state và 600 điểm đối chiếu theo ảnh và ID đều khớp với bản trước khi nạp. Check ghi 0 blocker, 0 error và cùng 3 flag. Nhật ký đang mở ở `qc/review_log.csv`.

Minh phụ trách c1, Thái An phụ trách c2 và Bắc phụ trách c3. Mỗi người mở hai task chính mang tên clip của mình, xem lại nhãn, lưu các thay đổi đã xác nhận và xuất hai ZIP sau review. Minh ghi nhận đóng góp của từng thành viên khi có kết quả. Quyết định QC hiện tại là Hold.

## Lượt c1-r2 ngày 07/12/2026

Đã gán 480 frame c1 và 150 điểm trên ba ảnh tổng hợp, lưu trên CVAT và xuất hai ZIP annotations-only đã làm sạch owner/assignee vào `submission/exports/overlap/`. Lượt này dựa trên việc xem các dạng khuôn mặt lặp lại trong video và đặt điểm trực quan.
Normalize đọc đủ 480 dòng state, 3 mặt và 150 điểm. Check ghi 0 blocker, 0 error và 1 flag EVENT_UNKNOWN ở cuối clip. Khi so với before, 20/480 frame có khác biệt state và 50/150 điểm vượt ngưỡng, NME 0,0159333. Event đã xác nhận có TP=1, FP=0, FN=0. Chi tiết ở `qc/agreement_before_codex.json`. Thái An chạy phép so chính thức ở bước 3 khi đã có sáu ZIP after và hai ZIP do Lực tự gán.

## Lượt c1-r2 nhận ngày 08/12/2026

Hai ZIP trong `submission/exports/overlap/` là bản đã làm sạch metadata của lượt mới. Bản ngày 07/12 được lưu riêng tại `exports/overlap-codex-20261207/`. Lực cần xác nhận nguồn và việc gán độc lập trước khi tính đồng thuận.

Normalize đọc đủ 480 frame c1, 3 mặt và 150 điểm. Check có 0 blocker, 0 error và 2 flag cần review. Tại frame 188, trạng thái mắt là unknown nhưng thiếu lý do. Đoạn nhắm mắt 466–479 chạm cuối clip ở 14 frame. Số liệu so sánh ngày 07/12 thuộc lượt cũ.

## Phần bàn giao c3 — Bắc, g03

Đây là phần c3 đã chốt, **không phải bộ nộp hoàn chỉnh toàn nhóm**.

- Bắc đã xem 480 frame và 4 ảnh; giữ nhãn sau review.
- Check: 0 blocker, 0 error, 2 review có quyết định trong [nhật ký](qc/review_log.csv).
- Mắt trái ảnh 178: giữ occluded/hand theo xác nhận Bắc vẫn ước lượng được vị trí.
- Nhắm mắt 472–479: giữ pending, đoạn 8 frame bị cắt cuối clip.
- Phiếu QC chỉ có A1/B1/B7 c3 được kiểm cấu trúc tự động; các ô trống chưa kết luận.
- Chờ xác nhận c1 với Minh, agreement/nhãn Minh–Lực và QC đầy đủ. Chưa Release toàn nhóm.
- ZIP annotations-only đã bỏ metadata tài khoản và ID server cục bộ; đối chiếu cho thấy nhãn không đổi.

### Chạy lại phần c3

```powershell
py -3.12 -X utf8 -m dms_lab normalize --input submission/exports/after --manifest submission/manifest --out work/reproduce-c3
py -3.12 -X utf8 -m dms_lab check --input work/reproduce-c3 --out reports/reproduce-c3
```

Guideline: dms-lab-v1.1. Python: 3.12.6. Phiên bản CVAT live chưa xác minh.

| Thành viên | Đóng góp |
|---|---|
| Bắc | Review state/event 480 frame và 4 ảnh landmark c3, sửa nhãn, chốt hai ca review. |

Xem [biên bản chốt](CHOT_PHAN_C3.txt) và [báo cáo](qc/after/report.html).
