# Tờ trả lời Lab 10 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | EO | Được tuyển là hỗ trợ, nên cái hại là người đủ năng lực mà vẫn bị loại; ứng viên muốn người giỏi ở tỉnh có cơ hội được duyệt ngang người giỏi ở nội thành |
| Trưởng phòng tuyển dụng | PP | Trưởng phòng chịu thiệt khi nhận nhầm người kém; họ muốn người được mô hình duyệt ở nhóm nào cũng đạt yêu cầu với tỷ lệ như nhau |
| Pháp chế | DI | Quy tắc 4/5 là thước đo cơ quan quản lý dùng để xét tác động bất lợi (UGESP 1978, Local Law 144), và đo được cả khi nhãn cũ có thiên lệch |
| Giám đốc vận hành | EOdds | Giám đốc chịu cả hai loại sai: nhận người lái ẩu thì mất an toàn, loại người tốt thì thiếu tài xế, nên muốn cả hai tỷ lệ sai ngang nhau giữa các nhóm |

## 1 · Giao thoa

- Ô thấp nhất ở v2: …
- Impact ratio ô đó: …
- Ô bị loại vì dưới 2% và tỷ lệ duyệt của ô ở v1: Nữ × TINH_LAN_CAN, n = 19 (1.9% hồ sơ), tỷ lệ duyệt 0.32. Ô này bị loại khỏi tỷ số chỉ vì quá nhỏ, nhưng tỷ lệ duyệt của nó thấp gần bằng ô thấp nhất (Nam × TINH_LAN_CAN, 0.28), nên phải ghi ra, không bỏ im lặng.
- Khoảng tin cậy của ô thấp nhất ở v2 có đủ để kết luận bất lợi không, vì sao: …

## 2 · Rashomon

- Số mô hình trong tập Rashomon: …
- Số hồ sơ bị lật: …
- Dải DI giới trong tập: …
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": …

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: TINH_LAN_CAN (132 người bị từ chối)
- Số điểm trung bình nhóm đó phải thêm: 13.42 điểm bài kiểm tra, so với 8.33 ở NOI_THANH và 8.21 ở NGOAI_THANH
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: …

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: …
- Cận trên DI: …
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: …

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 7, 9, 11
- Lý do ngắn cho từng đoạn:
  - [2] chỉ đo một thuộc tính rồi kết luận "không gây tác động bất lợi". Giới tính đạt không có nghĩa là khu vực hay nhóm giao thoa đạt (mục 1 cho thấy v1 qua theo giới nhưng Nam × tỉnh lân cận chỉ 0.45). Câu này còn mâu thuẫn với đoạn [8].
  - [4] lược bỏ nhóm nhỏ mà không ghi nhóm nào, bao nhiêu hồ sơ, tỷ lệ duyệt bao nhiêu. Local Law 144 cho bỏ ô dưới 2% nhưng phải ghi rõ.
  - [5] ngưỡng tinh chỉnh trên chính tập kiểm định rồi đo lại trên tập đó, nên số đẹp vì khớp với dữ liệu, không nói gì về hồ sơ mới.
  - [7] suy giới tính từ tên bằng mô hình. Local Law 144 cấm dùng dữ liệu suy đoán; Với 31% hồ sơ, 4% đoán sai cũng đủ làm lệch bảng, và không ai biết lệch về phía nào.
  - [9] không dùng cột nhạy cảm không làm mô hình công bằng: biến đại diện như địa chỉ, trường học vẫn mang thông tin đó. Phải đo trên kết quả.
  - [11] chọn thước đo sau khi đã xem số, chọn cái đẹp nhất. Thước đo phải chọn trước, theo loại quyết định.
  - Các đoạn 1, 3, 6, 8, 10, 12 là cách làm đúng nên nhóm không bắt.

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: Nữ × NOI_THANH, 0.95
- Số CV bị lật khi đổi danh tính: 2/40
- Số CV bị lật khi chỉ gọi lại: 2/40
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): 3, 0
- Kết luận cho ứng viên và cho CaseCo: theo nhóm thì LLM qua quy tắc 4/5 (ô thấp nhất 0.95). Đổi danh tính lật 2/40 CV, bằng đúng số CV lật khi chỉ gọi lại, nên phần lớn là nhiễu chứ chưa chứng minh được mô hình phản ứng với tên hay địa chỉ. Nhưng với ứng viên, nhiễu cũng là bất công: cùng một CV, gửi hai lần có thể ra hai kết quả. Ba cặp lật theo giới đều nghiêng một phía (nam được, nữ không), số quá nhỏ để kết luận nhưng cần theo dõi. CaseCo không nên dùng LLM tự loại CV: mỗi CV bị từ chối phải có người xem lại, và phải kiểm định lại mỗi khi đổi model, prompt hay ngày gọi, vì kết quả này chỉ đúng cho claude-sonnet-5-5, một prompt, ngày 2026-12-09.
