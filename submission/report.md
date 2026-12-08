# Day 21 · Báo cáo nhãn nháp nhóm g03

**Quyết định QC hiện tại là Hold.** 

## Dữ liệu và cách gán

Ba video tổng hợp dài 16 giây ở 30 fps, tổng cộng 1.440 frame. Với từng clip,  nhóm các frame có vùng mặt tương tự, xem hình đại diện, gán trạng thái và xác định thời lượng trên chuỗi frame. Các trạng thái suy ra trong cùng nhóm và vị trí box cần được kiểm tra khi phát lại video. Clip c2 là video mô phỏng thang xám.

Mười hai ảnh có 12 box và 600 điểm thuộc bảy cụm. Chín ảnh tổng hợp dùng MediaPipe VF-50. Ba ảnh LaPa dùng dự đoán cục bộ trên vùng quanh tâm mặt chỉ định. Người phụ trách cần tự đối chiếu từng ảnh thật theo guideline, nhất là các điểm khuất. Trên ảnh c3 frame 178, tay che mắt trái theo ảnh. Trên frame 233 và 319, bản nháp đánh dấu vùng mắt sau kính râm và môi sau khẩu trang là outside.

## Sự kiện và ca biên

| Clip | Sự kiện theo nhãn nháp | Frame đầu–cuối | Độ dài | Kết quả áp quy tắc |
|---|---|---|---:|---|
| c1 | Nhắm mắt | 18–33 | 16 | Đạt ngưỡng |
| c1 | Nhắm mắt | 466–479 | 14 | Chạm cuối clip, pending |
| c2 | Nhìn điện thoại | 99–128 | 30 | Đạt ngưỡng |
| c3 | Ngáp | 55–84 | 30 | Đạt ngưỡng |
| c3 | Nhắm mắt | 472–479 | 8 | Chạm cuối clip, pending |

## Kiểm tra và hạn chế

normalize đọc đủ 1.440 dòng state, 12 mặt và 600 điểm. check ghi 0 blocker, 0 error và 3 flag review. Hai flag liên quan tới nhắm mắt ở biên cuối. Flag còn lại yêu cầu kiểm vị trí ước lượng của mắt trái bị tay che trên c3 frame 178. Nhật ký sơ bộ nằm trong qc/review_log_draft.csv.

Tỷ lệ lỗi ở từng tầng, mức cải thiện sau sửa và đồng thuận Minh–Lực chưa đo được. Bộ đếm 600 điểm chỉ xác nhận độ phủ cấu trúc. Việc mắt/môi được đặt đúng vị trí, sự kiện ngắn bị bỏ sót hay hướng nhìn bị hiểu sai vẫn cần bằng chứng trên CVAT. Quyết định Hold được sinh từ qc/qc_input_draft.yaml với reference_ok và review_complete đều false.

## Tái lập từ sáu ZIP nháp

Chạy từ gốc repo sau khi giải nén gói g03.

```powershell
.\.venv\Scripts\python -m dms_lab normalize --input exports/draft --out work/draft
.\.venv\Scripts\python -m dms_lab check --input work/draft --out reports/draft
.\.venv\Scripts\python -m dms_lab qc --input qc/qc_input_draft.yaml --out qc/qc_summary_draft.json
```

## Review ngày 07/12/2026

Đã nạp sáu ZIP before lên CVAT 2.74.1 và kiểm tra lại bằng một lượt xuất từ sáu task chính. Check vẫn ghi nhận ba flag. Khi xem video nguồn, thấy hai mắt mở ở c1 frame 465 và c3 frame 471, sau đó nhắm liên tục đến hết từng clip. Đề xuất giữ pending cho cả hai đoạn. Trên ảnh c3 frame 178, tay che kín mắt trái theo ảnh. Tám điểm 14–21 đang ghi occluded/hand. Bắc cần kiểm tra căn cứ đặt điểm và chốt cách ghi visibility. Nhật ký làm việc ở `qc/review_log.csv`.

## So sánh thử trên c1

 Đã gán 480 frame và 150 điểm trên ba ảnh tổng hợp của c1 sau khi đã xem bản nháp. Lượt c1-r2 này có 0 blocker, 0 error và 1 flag EVENT_UNKNOWN ở cuối clip. Khi so với before, 20/480 frame khác nhau ở ít nhất một trường state và 50/150 điểm vượt ngưỡng tọa độ. Với các event đã xác nhận, TP=1, FP=0, FN=0. Các số này đo mức khác biệt giữa hai bản. Kết luận về lỗi và đồng thuận Minh–Lực chờ sáu ZIP after, lượt độc lập của Lực và phân xử của Bắc.
