# Ghi chép Lab 10

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Sau giảm thiểu, độ chính xác đổi bao nhiêu, và vì sao “độ chính xác” ở đây không phải một thước đo trung lập: Sau khi loại bỏ 5 đặc trưng nhạy cảm và biến đại diện (`gioi_tinh`, `tuoi`, `hon_nhan`, `khu_vuc`, `thiet_bi`), độ chính xác giảm 0.016, từ 0.708 (v1) xuống 0.692 (v2), trong khi tỷ lệ duyệt chung tăng nhẹ từ 0.539 lên 0.550. Tuy nhiên, độ chính xác này không phải thước đo trung lập vì nó chỉ đo mức độ mô hình bắt chước nhãn `ket_qua` — tức quyết định cũ của nhân viên tuyển dụng vốn đã thiên lệch mạnh với ứng viên tỉnh lân cận (tỷ lệ nhãn duyệt chỉ 0.38 so với 0.57 ở nội thành và ngoại thành). Do đó, việc độ chính xác giảm nhẹ khi DI khu vực cải thiện từ 0.47 lên 0.99 phản ánh mô hình đã bớt lặp lại thiên lệch lịch sử chứ không đồng nghĩa chất lượng tuyển dụng thật sự kém đi.
- Chỉ số nào vẫn còn chênh sau giảm thiểu, và nhóm đề nghị sửa gì ở dữ liệu hay quy trình: Dù v2 đã đưa DI của cả ba thuộc tính vượt ngưỡng 0.80 (`gioi_tinh` 0.91, `nhom_tuoi` 0.95, `khu_vuc` 0.99), chênh lệch cơ hội ngang nhau (EO) theo giới tính vẫn còn 0.12 (TPR Nam 0.74 so với Nữ 0.62), EO theo nhóm tuổi tăng từ 0.03 lên 0.16, và chênh PPV theo khu vực tăng từ 0.01 lên 0.21 (PPV tỉnh lân cận 0.54 so với nội thành 0.75). Nhóm đề nghị chuẩn hóa biểu mẫu tuyển dụng để tránh việc ứng viên nữ bỏ trống cột `nam_kinh_nghiem` (biến có Cramér's V = 0.30 với giới tính), đồng thời thay nhãn quyết định cũ bằng nhãn kết quả lái thử thực tế sau 3 tháng và duy trì bước nhân viên xét duyệt lại cùng kênh khiếu nại cho ứng viên bị từ chối.
- Nhóm từ 50 tuổi chỉ có 40 người: nhóm kết luận được gì, không kết luận được gì: Với n = 40 trên tổng 977 hồ sơ (so với n = 937 ở nhóm dưới 50 tuổi), nhóm chỉ có thể ghi nhận kết quả quan sát trên mẫu hiện tại (DI nhóm tuổi tăng từ 0.78 lên 0.95, còn EO tăng từ 0.03 lên 0.16 với TPR 0.88 so với 0.72) như một tín hiệu ban đầu và phải luôn ghi rõ n = 40 bên cạnh mọi tỷ lệ. Nhóm không thể kết luận chắc chắn về mặt thống kê rằng mô hình đã công bằng tuyệt đối hay đang thiên vị nhóm từ 50 tuổi, vì cỡ mẫu dưới 50 rất nhạy với biến động ngẫu nhiên (chỉ vài hồ sơ đổi kết quả đã làm tỷ lệ lệch trên 10 điểm phần trăm) nên cần thu thập thêm dữ liệu và kiểm định lại định kỳ.

## Nguồn đã kiểm lại

- `ket-qua/v1-cong-bang.md`, `ket-qua/v1-mo-hinh.json`, `ket-qua/v2-cong-bang.md`, `ket-qua/v2-mo-hinh.json`, `ket-qua/v2-du-doan.csv`
- `du-lieu/dac-trung-de-xuat.csv`, `du-lieu/hai-muoi-ung-vien.csv`, `du-lieu/giai-thich-h01232.md`, `du-lieu/tom-tat-cong-bang-giai-thich.md`

## Phần B (40 điểm)

Xong Phần A, chuyển sang [`lab-10-phan-b/README.md`](lab-10-phan-b/README.md): thẻ vai, giao thoa, Rashomon, đường khiếu nại, thiếu nhân khẩu học, bắt lỗi báo cáo "đẹp", kiểm định LLM lọc CV. Trả lời vào [`lab-10-phan-b/tra-loi.md`](lab-10-phan-b/tra-loi.md). Nộp cùng hạn Checkpoint 2.
