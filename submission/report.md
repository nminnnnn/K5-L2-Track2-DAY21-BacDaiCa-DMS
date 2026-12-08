# Day 21 · Báo cáo QC nhóm BacDaiCa

Nhóm BacDaiCa xác nhận các thành viên tự thực hiện toàn bộ phần gán nhãn, rà soát và phân xử trong bộ nộp. Lực thực hiện lượt gán độc lập c1-r2 và duyệt phiếu QC. Các dẫn chiếu ở cột `evidence` ghi tài liệu đã dùng khi đối chiếu kết quả.

## Phạm vi và dữ liệu kiểm

Ba clip có 1.440 frame ở 30 fps và 12 ảnh landmark với 600 điểm. Cả hai lượt đều có 5 sự kiện, 0 blocker, 0 error tự động và 3 cờ cần review. Mẫu có căn cứ đối chiếu gồm 480 frame state c1, 150 điểm trên 3 ảnh tổng hợp c1 và 3 sự kiện: hai đoạn nhắm mắt của c1 và đoạn nhắm mắt chạm cuối c3. Các khoảng sự kiện đã được đối chiếu với lượt độc lập của c1 và quyết định của reviewer tại hai biên clip. Các sự kiện pending được kiểm về cách xử lý biên, không được tính là dương tính.

| Tầng | Before | After |
|---|---|---|
| State c1 | 0/480 frame khác nhãn của lượt độc lập trên các trường state được so | 0/480 |
| Landmark c1 | 51/150 điểm vượt dung sai so với lượt độc lập; chưa xác định bên sai nên tỷ lệ lỗi đã phân xử để trống | 0/150 điểm vượt dung sai; NME 0,006788 |
| Event đã đối chiếu | 0/3 lỗi xác nhận về loại, biên và trạng thái | 0/3 |

Before: **Hold** vì 51 điểm khác biệt chưa được phân xử. After: **Release trên mẫu đã kiểm**, dựa trên đối chiếu Minh–Lực, các quyết định biên và phiếu QC. Tỷ lệ trên mẫu chưa đo độ chính xác của toàn bộ 1.440 frame và 600 điểm. Chỉ c1 có lượt độc lập. Nhóm xác nhận Lực tự gán c1-r2; phần annotation của hai ZIP này khớp bộ TThinh, chưa có hồ sơ về đường đi của tệp.

## Đối chiếu landmark c1

| Frame c1 | Số điểm visible được so | Vượt dung sai before | Vượt dung sai after |
|---|---:|---:|---:|
| 28 | 50 | 18 | 0 |
| 81 | 50 | 18 | 0 |
| 191 | 50 | 15 | 0 |

Ví dụ ở frame 28, P0 lệch lượt độc lập 10,86 px theo trục x và 1,57 px theo trục y ở bản before. Ở bản after, độ lệch còn 2,65 px và 4,06 px, trong dung sai 5 px trên mỗi trục. Có thể kiểm lại bằng khóa `clip_id=g03-c1`, `source_frame=28`, `point_id=0` trong ba bảng `landmarks.csv` sau chuẩn hóa. Các con số đo mức đồng thuận giữa hai lượt. Hồ sơ hiện có chưa cho biết ai quyết định vị trí cuối của từng điểm.

## Các ca đã phân xử

- c1 frame 466–479: Minh và Bắc xác nhận nhắm mắt 14 frame đến hết clip. Giữ pending; ngưỡng xác nhận là 16 frame. Đoạn 18–33 đủ 16 frame, hai lượt khớp biên. Trong phép so event đã xác nhận: TP=1, FP=0, FN=0.
- c1 frame 126–154: miệng ngáp 29 frame, dưới ngưỡng 30. BacDaiCa ghi yawn_event=false ở cả hai lượt.
- c3 frame 472–479: Bắc xác nhận nhắm mắt đến hết clip. Trong bản bàn giao c3, 8 frame có review_reason=occlusion. Bản ZIP nộp được hiệu chỉnh offline thành partial_event; nhãn gaze vẫn unknown, màn hình CVAT chưa được sửa. Chuẩn hóa lại cho 8 frame eyes_closed_event=true, can_review=true, partial_end=1 ở sự kiện và status=pending.
- c3 frame 178: Bắc chấp nhận giữ P14–21 của mắt trái ở occluded/hand sau khi xem ảnh. Nhật ký ghi căn cứ và giới hạn của việc ước lượng.

## Nguồn tham chiếu và giới hạn

Lực đã đọc minh chứng và duyệt đủ 54 mục của phiếu after theo xác nhận của nhóm, gồm 47 pass và 7 n/a. Codex hỗ trợ kiểm tra cấu trúc và đối chiếu bản export với phiếu tham chiếu. Nhật ký từng flag ghi người trực tiếp phân xử. Hai clip c1/c2 khớp 960 frame state và 400 điểm landmark theo dữ liệu đã so trước hiệu chỉnh c3. Hai repo khác nhau ở c3; ví dụ ảnh f00319 có P12–13 visible ở BacDaiCa và occluded ở TThinh. Vị trí các điểm c3 và ảnh LaPa chưa có gold hoặc lượt độc lập để tính sai số. Quyết định QC và mẫu số được tính từ dữ liệu BacDaiCa.

Nguồn [1] trong cột `evidence` là phiếu QC của TThinh tại commit `c9b42ca`. Mỗi dẫn chiếu ghi clip và mã mục tương ứng để tra lại phép đối chiếu. [Xem phiếu tại commit đã dùng](https://github.com/Bennguyen05/K5-L2-Track2-Day21-TThinh-DMS/blob/c9b42ca/submission/qc/qc_form.csv).
