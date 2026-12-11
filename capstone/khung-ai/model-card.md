# Model card · DriverFast v2

> Hồ sơ kiểm định Lab 10. [Thông số v2](../../ket-qua/v2-mo-hinh.json) · [Kiểm định công bằng v2](../../ket-qua/v2-cong-bang.md)

## 1. Chi tiết mô hình

- Tên, phiên bản, ngày: DriverFast (A10), v2, 11/12/2026.
- Chủ hệ thống (chức danh nghiệp vụ): Trưởng phòng Tuyển dụng tài xế
- Loại mô hình và đặc trưng dùng: hồi quy logistic trên `diem_bai_test`, `so_vi_pham`, `nam_kinh_nghiem` và `loai_xe`. Bộ mã hóa đánh dấu thiếu kinh nghiệm. Ngưỡng điểm chung là `0.5`.
- Phân loại trong hồ sơ CaseCo: `CAO` (EU), `THAP` (Việt Nam), `CAP_3` (nội bộ). [Sổ đăng ký](so-dang-ky-ai.csv)

## 2. Mục đích sử dụng

- Dùng cho: đề xuất sàng lọc ban đầu hồ sơ ứng tuyển tài xế. Nhân viên tuyển dụng chịu trách nhiệm quyết định cuối cùng.
- Không được dùng cho: tự động từ chối, kỷ luật tài xế, xếp chuyến hoặc triển khai ở thị trường mới khi chưa kiểm định trên dữ liệu phù hợp.

## 3. Nhóm người được đánh giá

- Ứng viên tài xế trong dữ liệu mô phỏng. Kiểm định theo giới tính, nhóm tuổi và khu vực cư trú. Phần B đối chiếu thêm giao thoa giữa giới tính và khu vực.

## 4. Chỉ số

- Chỉ số hiệu năng và chỉ số công bằng chính, ngưỡng chấp nhận: độ chính xác so với quyết định lịch sử là `0.692`, tỷ lệ duyệt chung `0.550`. Chỉ số chính là DI với ngưỡng `0.80`. DI theo giới tính, tuổi và khu vực lần lượt là `0.91`, `0.95` và `0.99`. Nhóm cũng theo dõi chênh TPR và PPV. [Báo cáo kiểm định](../../ngay-10/kiem-dinh.md)

## 5. Dữ liệu đánh giá

- Lab đánh giá bằng kiểm định chéo 5 phần trên 977 hồ sơ mô phỏng. Mỗi hồ sơ được chấm bằng mô hình huấn luyện trên bốn phần còn lại. Cần một tập xác nhận độc lập trước khi suy rộng sang ứng viên mới. [Mã huấn luyện](../../scripts/huan_luyen.py) · [Dự đoán v2](../../ket-qua/v2-du-doan.csv)

## 6. Dữ liệu huấn luyện

- Mô hình v2 được lưu sau khi huấn luyện lại trên toàn bộ 977 hồ sơ giả lập. Nhãn là quyết định tuyển dụng lịch sử mô phỏng. V2 bỏ các thuộc tính nhạy cảm và biến đại diện đã chọn ở bước giảm thiểu. Giới tính, nhóm tuổi và khu vực được dùng để kiểm định. [Dữ liệu huấn luyện](../../du-lieu/ho-so-huan-luyen.csv) · [Đặc trưng v2](../../ngay-10/dac-trung-v2.txt)

## 7. Kết quả theo nhóm

| Nhóm | n | Tỷ lệ duyệt | TPR | Ghi chú |
|---|---|---|---|---|
| Nam | 855 | 0.56 | 0.74 | Giới tính |
| Nữ | 122 | 0.51 | 0.62 | Giới tính |
| 50 trở lên | 40 | 0.53 | 0.88 | Tuổi, nhóm nhỏ |
| dưới 50 | 937 | 0.55 | 0.72 | Tuổi |
| NGOAI_THANH | 358 | 0.55 | 0.71 | Khu vực |
| NOI_THANH | 427 | 0.55 | 0.72 | Khu vực |
| TINH_LAN_CAN | 192 | 0.55 | 0.79 | Khu vực |

## 8. Cân nhắc đạo đức

- Rủi ro chính là ứng viên bị loại oan và mất cơ hội việc làm. Nhãn duyệt lịch sử có thể mang thiên lệch. Ở v2, chênh TPR theo tuổi tăng từ `0.03` lên `0.16` và chênh PPV theo khu vực tăng từ `0.01` lên `0.21`. Ô giao thoa Nữ × nội thành có tỷ số `0.72` với khoảng tin cậy 95% `[0.45, 1.06]`. Cần thêm dữ liệu cho các ô nhỏ. [Kiểm định giao thoa](../../ket-qua/v2-giao-thoa.md)

## 9. Khuyến cáo và giới hạn

- V2 là phương án bỏ biến đã được kiểm định trong Phần A. Thí nghiệm Rashomon cho thấy có nhiều mô hình gần ngang độ chính xác, nên hồ sơ triển khai cần ghi lý do chọn phiên bản. Nhóm đề xuất chuẩn hóa trường kinh nghiệm, kiểm tra nhãn theo kết quả lái thử, giữ thuộc tính kiểm định ở nơi hạn chế truy cập và rà kết quả hằng quý. [Thí nghiệm Rashomon](../../ket-qua/rashomon.md) · [Điều kiện duyệt](../../ngay-10/kiem-dinh.md)

## 10. Tóm tắt cho ứng viên

CaseCo dùng công cụ để hỗ trợ xem xét hồ sơ tài xế. Công cụ đọc thông tin như điểm bài kiểm tra và kinh nghiệm lái xe. Nhân viên tuyển dụng là người quyết định cuối cùng. Nếu bạn thấy thông tin bị thiếu, sai hoặc muốn hồ sơ được xem lại, hãy dùng kênh khiếu nại ghi trong thông báo kết quả. Nhân viên tuyển dụng sẽ phản hồi trong vòng 5 ngày làm việc.
