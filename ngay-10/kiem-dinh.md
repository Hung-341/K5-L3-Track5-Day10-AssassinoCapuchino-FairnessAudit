# Kiểm định công bằng DriverFast · Lab 10

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`. Mã viết hoa chép đúng.
> Chạy `python3 scripts/kiem_kiem_dinh.py`.

## 1. Mô hình gốc

- Độ chính xác v1: 0.708
- Nhóm và chỉ số đáng lo nhất: Khu vực sống (khu_vuc), đặc biệt nhóm tỉnh lân cận (TINH_LAN_CAN, n = 192) chỉ có tỷ lệ duyệt 0.29 so với nội thành (NOI_THANH, n = 427, 0.60) và ngoại thành (NGOAI_THANH, n = 358, 0.60), dẫn tới tỷ số tỷ lệ duyệt DI = 0.47 (thấp hơn rất nhiều ngưỡng 0.80), DP = 0.32 và chênh TPR (EO) = 0.21; ngoài ra nhóm tuổi (nhom_tuoi) có DI = 0.78 (nhóm 50 trở lên n = 40) và giới tính có EO = 0.13 (Nữ n = 122).

## 2. Chỉ số công bằng

- Chỉ số chính (DP, DI, EO, EODDS hoặc PP): DI
- Ngưỡng chấp nhận: 0.80
- Vì sao chọn chỉ số này cho DriverFast: DriverFast hỗ trợ quyết định tuyển dụng tài xế (phân bổ cơ hội việc làm, nơi bị từ chối oan gây thiệt hại trực tiếp cho ứng viên), trong khi nhãn huấn luyện là quyết định cũ của nhân viên tuyển dụng vốn đã mang thiên lệch lịch sử (duyệt ít hơn rõ rệt cho tỉnh lân cận và nữ giới). Các chỉ số phụ thuộc nhãn như EO, EODDS hay PP dễ lặp lại thiên lệch của nhãn lịch sử; do đó chọn DI theo quy tắc bốn phần năm (ngưỡng 0.80) để đo trực tiếp tác động bất lợi ở đầu ra duyệt hồ sơ mà không lệ thuộc nhãn cũ, đồng thời vẫn theo dõi thêm EO và PP để ghi nhận đầy đủ đánh đổi.

## 3. Giảm thiểu

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): BO_BIEN
- Lệnh đã chạy: python3 scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: gioi_tinh DI từ 0.85 lên 0.91 (Nam n = 855, Nữ n = 122); nhom_tuoi DI từ 0.78 lên 0.95 (50 trở lên n = 40, dưới 50 n = 937); khu_vuc DI từ 0.47 lên 0.99 (NOI_THANH n = 427, NGOAI_THANH n = 358, TINH_LAN_CAN n = 192).
- Độ chính xác v2: 0.692
- Đánh đổi: Độ chính xác so với nhãn quyết định cũ giảm nhẹ 0.016 (từ 0.708 xuống 0.692) do v2 ngừng lặp lại thiên lệch loại trừ ứng viên tỉnh lân cận. Một số chỉ số phụ thuộc nhãn xấu đi: chênh PPV (PP) theo khu_vuc tăng từ 0.01 lên 0.21 (PPV của TINH_LAN_CAN giảm từ 0.73 xuống 0.54), PP theo gioi_tinh tăng từ 0.10 lên 0.14, chênh TPR (EO) theo nhom_tuoi tăng từ 0.03 lên 0.16 (lưu ý nhóm 50 trở lên chỉ có n = 40), và EO theo gioi_tinh vẫn còn 0.12 (Nam 0.74 so với Nữ 0.62, liên quan đến biến nam_kinh_nghiem có tỷ lệ bỏ trống khác nhau giữa hai giới).

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): H00903
- Hai lý do chính, viết cho ứng viên: Thứ nhất, điểm bài kiểm tra lái xe và luật hiện tại chưa đạt mức cần thiết để vượt qua vòng xét duyệt sơ bộ. Thứ hai, hồ sơ của bạn hiện chưa ghi nhận thông tin số năm kinh nghiệm lái xe.
- Điều gì sẽ đổi kết quả: Bạn có thể ôn tập và thi lại bài kiểm tra lái xe và luật; chỉ cần thêm ít nhất 15 điểm là hồ sơ qua được vòng sơ bộ. Khi nộp lại, bạn cũng nên khai đầy đủ số năm kinh nghiệm lái xe thực tế.

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): DUYET_CO_DIEU_KIEN
- Điều kiện hoặc việc còn phải làm: (1) Con người quyết định cuối cùng: DriverFast v2 chỉ dùng để hỗ trợ sàng lọc sơ bộ, nhân viên tuyển dụng phải duyệt cuối và không tự động từ chối hồ sơ. (2) Sửa dữ liệu kinh nghiệm và nhãn huấn luyện: chuẩn hóa biểu mẫu để hướng dẫn mọi ứng viên khai rõ số năm kinh nghiệm nhằm giảm chênh EO theo giới tính (hiện là 0.12), đồng thời thu thập nhãn kết quả lái thử an toàn sau 3 tháng để thay thế nhãn quyết định cũ của nhân viên ở phiên bản kế tiếp. (3) Minh bạch và kênh khiếu nại: gửi thư từ chối bằng lời thường nêu rõ lý do và cách cải thiện, kèm kênh khiếu nại để nhân viên xem xét lại trong vòng 5 ngày làm việc. (4) Kiểm định công bằng định kỳ hằng quý (gồm cả nhóm giao thoa và nhóm nhỏ từ 50 tuổi khi đủ cỡ mẫu), tách riêng dữ liệu thuộc tính nhạy cảm chỉ dùng cho kiểm định với quyền truy cập hạn chế.
