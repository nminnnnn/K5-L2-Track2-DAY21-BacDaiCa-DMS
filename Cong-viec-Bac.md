> Cập nhật 08/12/2026: phần c3 đã chốt tại [submission](submission/README.md). Các mục dưới đây là kế hoạch và lịch sử; trạng thái mới nhất trong biên bản chốt. C1, agreement và QC toàn nhóm vẫn chờ.

# Công việc của Bắc · Day 21 · Nhóm g03

Minh giao Bắc review c3, chốt ba flag và phân xử bất đồng sau khi có lượt độc lập của Lực.

## Trạng thái tệp đã nhận — 07/12/2026

Đã sắp xếp đúng vị trí, giữ nguyên nội dung và kiểm SHA-256 sau khi chuyển:

| Tệp | Vị trí hiện tại | Trạng thái |
|---|---|---|
| ZIP state c3 | `exports/before/day21-g03-state-g03-c3.zip` | Đã nhận, đúng task c3; chỉ annotations.xml, không có metadata owner/assignee được điền. |
| ZIP landmark c3 | `exports/before/day21-g03-landmark-g03-c3.zip` | Chỉ chứa annotations.xml, không có ảnh; không có metadata owner/assignee được điền. |
| Báo cáo 3 flag của nhóm | `reports/before/issues.csv` | Giữ nguyên báo cáo được bàn giao. |
| Nhật ký nhận xét sơ bộ | `qc/review_log.csv` | Cả 3 dòng vẫn unresolved, reviewer=Codex; Bắc chưa xác nhận. |
| Phiếu QC trống | `qc/qc_form.csv` | Đã tạo bằng CLI; chưa điền kết quả kiểm thực tế. |

Đã normalize riêng ZIP landmark c3 vào `work/bac-before-landmark-c3/`, rồi chạy check tại
`reports/bac-before-landmark-c3/`: 4 mặt, 200 điểm, normalize không có issue;
check có 0 blocker, 0 error và 1 review (`VISIBILITY_MIN`, mắt trái frame 178).
Đây là kiểm tra cấu trúc, chưa xác nhận vị trí điểm đúng theo ảnh. Báo cáo cục bộ nằm ở
`reports/bac-before-landmark-c3/report.html`.

Đã kiểm tra kết hợp hai ZIP c3 tại `reports/bac-before-c3/report.html`: **480 frame state, 2 event, 200 điểm, 4 mặt**; normalize 0 issue, check 0 blocker/0 error và 2 review (EVENT_DURATION 472–479, VISIBILITY_MIN frame 178). Có 10 dòng unknown trong đầu ra chuẩn hóa; đây là thống kê, chưa phải kết luận lỗi. Báo cáo nhóm và nhật ký nhận được vẫn giữ nguyên.

**Bắc làm ngay theo thứ tự:**

1. Đã có đủ hai ZIP state và landmark c3 trong `exports/before/`. Mở đúng hai task c3 trên CVAT để review; nếu task trống thì import ZIP tương ứng.
2. Mở task landmark c3 trên CVAT, import ZIP đã nhận nếu task còn trống; kiểm ID 14–21 tại ảnh frame 178 và rà cả bốn ảnh theo mục 3 bên dưới.
3. Rà toàn bộ c3, đặc biệt 471–479 và đoạn ngáp 55–84. Cùng Minh xác nhận riêng c1 frame 465–479.
4. Điền quyết định thật vào ba dòng hiện có của `qc/review_log.csv`, giữ nguyên issue_id. Không đổi reviewer thành Bắc trước khi Bắc xem và xác nhận; không ghi fixed trước khi lưu sửa và kiểm export mới.
5. Sau khi sửa và Save, xuất **hai ZIP after c3** và bàn giao kèm nhật ký cho An. Chờ An gửi agreement cùng nhãn hai lượt để làm phần phân xử tại mục 5.

Chưa có `qc/agreement.json` hoặc ZIP overlap độc lập. Không dùng `demo/expected/adjudication.yaml` để phân xử dữ liệu g03.
Thư mục dữ liệu và hồ sơ làm việc đang được Git bỏ qua; chỉ gom kết quả hoàn tất vào `submission/` khi nhóm chốt bài.

## File và dữ liệu cần nhận

- `day21-g03-state-g03-c3.zip` và `day21-g03-landmark-g03-c3.zip` từ Minh.
- `reports/before/issues.csv` và nhật ký làm việc `qc/review_log.csv`.
- Repo toolkit, guideline và gói dữ liệu g03 gốc để có video c3 cùng bốn ảnh landmark.

## 1. Mở c3 trên CVAT của máy mình

Giải nén đúng gói g03, bật CVAT và cấu hình `.env` cá nhân theo hướng dẫn repo. Chạy từ gốc repo trong môi trường Python đã cài dependencies.

```powershell
py -3.12 -m dms_lab prepare --manifest data/manifests/clips.csv --out data/prepared --seed 21
py -3.12 -m dms_lab preflight --config config/lab.yaml --cvat on
py -3.12 -m dms_lab create-tasks --clips c3 --prefix day21-g03
py -3.12 -m dms_lab create-tasks --clips c3 --prefix day21-g03 --apply
```

Kiểm preflight có `0 FAIL`. Trong hai task c3 mới, còn trống, dùng **Import annotations → CVAT 1.1**. Nạp ZIP state vào task video và ZIP landmark vào task ảnh. Dùng các job trên máy Bắc để review.

Máy hiện dùng `py -3.12` vì lệnh `python` trỏ tới bản thiếu thư viện. Cần cài ffmpeg/ffprobe và cấu hình CVAT trước các bước trên.
Đây là lệnh để Bắc thao tác; agent chỉ được ghi lên CVAT khi Bắc yêu cầu rõ `--apply` theo AGENTS.md. Nếu đã có task c3 có nhãn, kiểm tra task đó trước khi import, tránh ghi đè nhãn đang làm.

## 2. Chốt ba flag

Nhật ký hiện ghi nhận xét sơ bộ của Codex. Bắc xem hình thực tế trước khi ghi quyết định.

| Flag | Việc cần xem và quyết định |
|---|---|
| c1 frame 466–479 | Hẹn Minh chia sẻ màn hình, xem từ frame 465 đến hết clip. Nếu xác nhận hai mắt nhắm liên tục ở 466–479, đề xuất giữ pending vì đoạn quan sát chỉ có 14 frame và bị cắt ở cuối clip. |
| c3 frame 472–479 | Xem từ frame 471 đến hết clip. Nếu xác nhận nhắm mắt liên tục ở 472–479, đề xuất giữ pending vì chỉ quan sát được 8 frame và clip đã kết thúc. |
| c3 ảnh frame 178 | Kiểm mắt trái theo ảnh, cụm mattrai, ID 14–21 đang ghi occluded/hand. Xác định căn cứ ước lượng vị trí từng điểm dưới bàn tay. Nếu thiếu căn cứ cho cả cụm, xử lý outside và ghi lý do theo guideline. |

Ngưỡng nhắm mắt theo bài là trên 0,5 giây, tương ứng ít nhất 16 frame ở 30 fps. Với hai đoạn cuối clip, ghi rõ quyết định và lý do áp dụng quy tắc sự kiện bị cắt.

Với mỗi flag, điền vào `qc/review_log.csv` frame hoặc ảnh, ID điểm nếu có, bằng chứng đã xem, quyết định, người review và trạng thái xử lý. Giữ liên hệ với issue_id ban đầu để đối chiếu trước/sau. Link job ở máy Minh và link job ở máy Bắc có thể khác nhau, nên ghi cả clip và frame.

## 3. Review toàn bộ c3 và sửa

- [ ] Xem hết 480 frame, đối chiếu state/event và frame chuyển trạng thái. Rà cả đoạn ngáp 55–84 và các đoạn còn lại.
- [ ] Kiểm bốn ảnh landmark, gồm ba ảnh tổng hợp và một ảnh LaPa. Rà box, vị trí điểm, visibility và lý do bị che, gồm kính râm hoặc khẩu trang khi xuất hiện.
- [ ] Sửa lỗi đã xác nhận, bấm **Save**, ghi thay đổi và bằng chứng trong nhật ký.
- [ ] Xác nhận cùng Minh quyết định cho c1 và ghi nhận vào nhật ký.

## 4. Xuất và gửi kết quả cho An

```powershell
python -m dms_lab export --replica 1 --out exports/after
```

Lệnh xuất các task replica 1 có trong manifest của máy. Chọn đúng hai ZIP c3 để bàn giao. Dùng thư mục xuất mới nếu đã có file, kiểm annotations-only và làm sạch metadata tên thật/email theo SUBMISSION.md.

Gửi An **hai ZIP after c3 cùng review_log.csv đã cập nhật**. Nếu flag vẫn xuất hiện trong check sau review, cung cấp quyết định và bằng chứng để nhóm hiểu trạng thái xử lý.

## 5. Phân xử Minh–Lực và hoàn thiện phiếu QC

Khi An gửi `qc/agreement.json`, đối chiếu các ca state, event hoặc landmark khác nhau với video và ảnh gốc. Ghi nhãn được chọn, lý do, bằng chứng và thay đổi cần thiết. Nếu phải sửa, báo chủ nhãn lưu và xuất ZIP mới để An chạy lại pipeline.

Hoàn thiện `qc/qc_form.csv` bằng kết quả kiểm thực tế. Chuyển số mẫu đã kiểm, số lỗi xác nhận theo tầng và quyết định QC cho An tổng hợp. Gửi các ca khó và quyết định cho Lực viết báo cáo, Minh kiểm bài nộp.
