# Đánh giá tác động · A08 Điểm an toàn lái xe (SafeScore) · capstone

> Bản rút gọn theo cấu trúc trong `du-lieu/tom-tat-danh-gia-tac-dong.md`. Thay mọi “…” bằng nội dung của nhóm.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Nộp trước Checkpoint 2 (Ngày 10). Chạy `python3 scripts/kiem_danh_gia.py capstone/khung-ai/danh-gia-tac-dong.md`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: SafeScore chấm điểm an toàn lái xe hằng tuần cho từng tài xế, từ tốc độ, gia tốc và phanh gấp ghi qua app tài xế. Điểm dùng để xét thưởng và kỷ luật. Theo luồng dữ liệu ở Ngày 6, điểm thấp còn làm tài xế nhận ít cuốc hơn.
- Ai dùng kết quả, có người duyệt trước không: chủ hệ thống là Giám đốc Vận hành tài xế. Bộ phận Thưởng và kỷ luật tài xế xem điểm trước khi xét thưởng và kỷ luật, nhưng hệ thống xếp chuyến dùng điểm thẳng mà không có người duyệt.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: toàn bộ tài xế đang hoạt động ở Việt Nam (khoảng 42.000 người, theo số tài xế ở phiếu BonusFit), và tài xế ở Ba Lan khi mở dịch vụ. Gián tiếp là khách hàng: điểm sai làm đẩy cuốc khỏi tài xế lái tốt.
- Vì sao chọn hệ thống này: SafeScore thuộc cấp 3 trong sổ đăng ký (R3a và R3b). Điểm có thể ảnh hưởng tới thu nhập của nhiều tài xế. Phương án đang xét cần bằng chứng kiểm định độc lập.

## 2. Dùng lại từ DPIA

- DPIA Ngày 6 kết luận `DUNG` đối với thiết kế 0.9 của FaceCheck và SafeScore. Đánh giá này dùng lại phạm vi xử lý, điều kiện trình lại và biện pháp bảo vệ dữ liệu trong hồ sơ đó. [DPIA FaceCheck và SafeScore](https://github.com/NguyenQuangDunghe161764/K5-L3-Track5-DAY06-2A202604031-PrivacyLaw/blob/066fd04aecbf58e0bbd4c929299820e582f69c1f/ngay-06/dpia.md)
  - Luồng dữ liệu gồm tín hiệu lái xe từ app tài xế, điểm dùng để xếp chuyến, xét thưởng và kỷ luật, cùng chặng sao lưu từ kho TP.HCM sang Singapore.
  - Cần xác nhận căn cứ riêng cho xếp chuyến, thưởng và kỷ luật trước khi trình lại. DPIA yêu cầu bỏ quyết định bất lợi chỉ dựa vào điểm và kiểm tra sai số.
  - DPIA đề xuất giới hạn tín hiệu lái xe trong chuyến, giữ GPS thô tối đa 7 ngày và cho tài xế khiếu nại qua app hoặc tổng đài. Hồ sơ chuyển dữ liệu là điều kiện cần hoàn tất trước khi mở luồng.
- Đánh giá tác động cần kiểm tra ba câu hỏi về kết quả chấm điểm. Mô hình có nhầm phanh để tránh tai nạn thành lái ẩu không? Tài xế chạy đường xấu hoặc chạy ca đêm có bị chấm thấp hơn có hệ thống không? Tài xế có đổi cách lái theo hướng nguy hiểm để giữ điểm không?

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---|---|---|
| Điểm sai vì GPS lỗi hay phanh gấp để tránh tai nạn, làm tài xế mất thưởng, nhận ít cuốc hoặc bị kỷ luật | Tài xế lái an toàn nhưng gặp tình huống bất thường | 3 | 2 | MOT_PHAN |
| Điểm thấp có hệ thống cho tài xế chạy khu đường xấu, ngoại thành, ca đêm hay xe cũ, không phải vì họ lái ẩu | Tài xế ở ngoại thành, tài xế ca đêm, tài xế thu nhập thấp | 2 | 3 | MOT_PHAN |
| Tài xế tránh phanh gấp để giữ điểm, kể cả khi cần phanh, nên tai nạn tăng | Tài xế, khách hàng, người đi đường | 3 | 1 | KHONG |
| Tài xế không biết vì sao bị trừ điểm, và khiếu nại không ai trả lời | Mọi tài xế bị trừ điểm | 2 | 3 | CO |

## 4. Quyền và lợi ích bị chạm tới

- Thu nhập: thưởng và số cuốc nhận được phụ thuộc vào điểm.
- Không bị phân biệt đối xử: điểm không được thấp hơn chỉ vì khu vực hay ca làm.
- An toàn tính mạng của tài xế, khách hàng và người đi đường.
- Được giải thích và được khiếu nại khi bị trừ điểm hay bị kỷ luật.
- Riêng tư: vị trí và cách lái của tài xế bị theo dõi liên tục trong chuyến (phần này đã xử lý ở DPIA).

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Điểm sai | Bỏ các sự kiện phanh gấp có va chạm tránh được hoặc có báo cáo sự cố; tài xế gửi video hành trình để xóa một lần trừ điểm. Không dùng điểm để giảm cuốc hay kỷ luật khi chưa có người xem lại (Cấm 2) | Giám đốc Vận hành tài xế |
| Lệch theo khu vực, ca làm | Kiểm định độc lập trước khi chạy ở Ba Lan: so điểm trung bình theo khu vực, ca làm, tuổi xe; chuẩn hóa điểm theo loại đường. Tỷ số giữa nhóm thấp nhất và cao nhất dưới 0,8 thì không phát hành | Trưởng bộ phận Thưởng và kỷ luật tài xế |
| Né phanh để giữ điểm | Theo dõi số vụ va chạm mỗi 1.000 chuyến trước và sau khi chạy SafeScore; tăng thì tạm dừng phần trừ điểm phanh gấp | Giám đốc Vận hành tài xế |
| Không giải thích, không khiếu nại được | App ghi từng lần bị trừ điểm, lúc nào, ở đâu, vì sao. Nút khiếu nại; nhân viên trả lời trong 5 ngày làm việc và được sửa điểm bằng tay | Trưởng nhóm Xử lý khiếu nại tài xế |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: tác hại né phanh vẫn ở mức nghiêm trọng 3 và không đảo ngược được. Cần theo dõi số vụ va chạm. Mức chênh lệch giữa các khu vực cần kiểm định riêng cho SafeScore.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: Đề xuất áp dụng cho phương án sửa đổi trình lại. Thiết kế 0.9 đang dừng theo DPIA. (1) Phương án tại Việt Nam chỉ đề xuất xét thưởng sau khi xác nhận căn cứ xử lý và đáp ứng các điều kiện DPIA. Phần giảm cuốc tự động theo điểm phải tắt trước 2027-03 theo kế hoạch Ngày 9. (2) Nhóm Kiểm định ký báo cáo độc lập trước 2027-06, gồm kiểm định công bằng theo khu vực và ca làm. (3) Phương án Ba Lan cần đủ bằng chứng cấp 3, ý kiến của Pháp chế và phê duyệt của Ủy ban Quản trị AI trước khi triển khai. Giám đốc Vận hành tài xế ký đề xuất, DPO ký phần dữ liệu và Trưởng phòng Rủi ro AI ký phần thách thức.

## Đối chiếu tác động của DriverFast (A10) ở Ngày 10

- Chủ hệ thống là Trưởng phòng Tuyển dụng tài xế. Mã phân loại trong hồ sơ mô phỏng là `CAO` (EU), `THAP` (Việt Nam) và `CAP_3` (nội bộ). [Danh mục AI](danh-muc-ai.csv) · [Bảng xếp loại](xep-loai-rui-ro.csv) · [Sổ đăng ký](so-dang-ky-ai.csv)
- Tác hại ưu tiên là ứng viên bị loại oan ở vòng sơ bộ và mất cơ hội việc làm. Nhóm chọn tỷ số tỷ lệ duyệt (DI) với ngưỡng `0.80`. Ở v2, DI là `0.91` theo giới, `0.95` theo nhóm tuổi và `0.99` theo khu vực. Chênh TPR theo tuổi là `0.16`, với nhóm từ 50 tuổi có 40 hồ sơ. [Kiểm định DriverFast](../../ngay-10/kiem-dinh.md) · [Kết quả v2](../../ket-qua/v2-cong-bang.md)
- Điều kiện trong kiểm định là nhân viên tuyển dụng quyết định cuối, ứng viên có kênh xin xem xét lại trong 5 ngày làm việc và nhóm kiểm định rà soát công bằng theo quý. DPIA Ngày 6 đánh giá FaceCheck và SafeScore. Phạm vi dữ liệu hồ sơ tuyển dụng và cách dùng kết quả DriverFast cần được xác nhận riêng. [Điều kiện kiểm định](../../ngay-10/kiem-dinh.md#5-đề-xuất-cho-ủy-ban) · [DPIA Ngày 6](../../ngay-06/dpia.md)
