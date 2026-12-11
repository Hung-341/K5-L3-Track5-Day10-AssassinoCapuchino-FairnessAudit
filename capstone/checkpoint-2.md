# Checkpoint 2 · Khung quản trị AI v1 · Nhóm AssassinoCapuchino

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Danh mục AI (Ngày 7) | capstone/khung-ai/danh-muc-ai.csv | Danh mục ghi đối tượng chịu ảnh hưởng và người can thiệp cho DriverFast. |
| Xếp loại rủi ro theo hai luật (Ngày 8) | capstone/khung-ai/xep-loai-rui-ro.csv | Bảng tình huống ghi riêng bậc EU và mức Việt Nam cho từng hệ thống. |
| Sổ đăng ký AI và chính sách AI (Ngày 9) | capstone/khung-ai/so-dang-ky-ai.csv, capstone/khung-ai/chinh-sach-ai.md | Bảy hệ thống có cấp nội bộ và đường phê duyệt. Chủ nghiệp vụ tuyến 1 của A05 còn cần xác nhận. |
| DPIA (Ngày 6) | ngay-06/dpia.md | Hồ sơ xác định điều kiện trình lại sau khi dừng thiết kế 0.9 của FaceCheck và SafeScore. |
| Đánh giá tác động AI (Ngày 9) | capstone/khung-ai/danh-gia-tac-dong.md | Hồ sơ SafeScore nối rủi ro dữ liệu với hậu quả sai điểm và chỉ định người chịu trách nhiệm từng biện pháp. |
| Kiểm định công bằng (Ngày 10) | ngay-10/kiem-dinh.md, ket-qua/v2-giao-thoa.md | DI của v2 qua ngưỡng ở từng chiều, còn ô giao thoa Nữ × nội thành cần thêm bằng chứng. |
| Model card (Ngày 10) | capstone/khung-ai/model-card.md | Model Card ghi kết quả theo nhóm, giới hạn tập đánh giá và cách xin xem xét lại. |

## Soát chéo DriverFast (A10)

Cột `CO` xác nhận thông tin hiện có giữa các nguồn nhất quán. Ô ghi dẫn chiếu cho biết tệp gốc chưa có trường tương ứng.

| Thông tin | danh-muc-ai.csv | xep-loai-rui-ro.csv | so-dang-ky-ai.csv | danh-gia-tac-dong.md | model-card.md | Khớp? |
|---|---|---|---|---|---|---|
| Chủ hệ thống | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | Trưởng phòng Tuyển dụng tài xế | CO |
| Mức rủi ro (bậc EU, mức Việt Nam, cấp nội bộ) | Tác động cao, dẫn chiếu bảng xếp loại và sổ đăng ký | EU `CAO`, Việt Nam `THAP`, cấp nội bộ theo sổ đăng ký | `CAO` / `THAP` / `CAP_3` | `CAO` / `THAP` / `CAP_3` | `CAO` / `THAP` / `CAP_3` | CO |
| Tác hại hay chỉ số công bằng chính | Tác động cao đến ứng viên tài xế, nhân viên duyệt cuối | Nghĩa vụ giám sát của con người, dẫn chiếu kiểm định Ngày 10 | Hỗ trợ duyệt hoặc từ chối hồ sơ, dẫn chiếu kiểm định Ngày 10 | Loại oan, mất cơ hội việc làm, DI `0.80` | Loại oan, mất cơ hội việc làm, DI `0.80` | CO |

## Điểm yếu nhất nhóm tự thấy

Điểm yếu lớn nhất là kiểm định chéo v2 chỉ có 977 hồ sơ giả lập và dùng quyết định tuyển dụng lịch sử làm nhãn. Nhóm cần đánh giá độc lập trên dữ liệu phù hợp trước khi dùng cho ứng viên thật, bổ sung dữ liệu cho các ô giao thoa nhỏ và kiểm tra nhãn theo kết quả lái thử. Chủ hệ thống chịu trách nhiệm về dữ liệu, Nhóm Kiểm định chạy lại báo cáo trước khi trình Ủy ban.

Hai chỗ trong sổ đăng ký còn phải xử lý. Một là A05 đã đổi mục đích từ 10/2026 sang tự động khóa tài khoản tài xế theo nhật ký triển khai Ngày 9, chưa được thẩm định lại và trái với mục cấm 2 của chính sách AI (không tự động khóa khi chưa có người xem lại trong 24 giờ). Hai là A08 và A11 ghi `DANG_CHAY` theo nhật ký triển khai, trong khi DPIA Ngày 6 kết luận `DUNG` và mô tả thiết kế 0.9 chưa triển khai; chủ hệ thống cần xác nhận bản đang chạy có phải bản DPIA đã đánh giá hay không.
