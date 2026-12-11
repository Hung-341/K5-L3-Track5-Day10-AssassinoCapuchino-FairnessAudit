# Chính sách AI của CaseCo · bản phác thảo

> Một đến hai trang. Thay mọi “…” bằng nội dung của nhóm, mỗi mục vài gạch đầu dòng. Khung và câu hỏi của từng mục: `du-lieu/khung-chinh-sach-ai.md`.
> Bắt đầu từ ba mục cấm nhóm viết ở chu trình 2. Chạy `python3 scripts/kiem_so_dang_ky.py`.

## 1. Mục đích và phạm vi

- Chính sách này đặt ra điều gì phải đúng khi CaseCo xây, mua hay dùng một hệ thống AI, ai chịu trách nhiệm, và quy trình nào áp dụng.
- Áp dụng cho ba loại: hệ thống CaseCo tự xây (DriverFast, SafeScore, ETA), hệ thống mua của bên thứ ba (FaceCheck, mô hình ngôn ngữ của chatbot), và công cụ AI công cộng nhân viên dùng trong công việc.
- "Hệ thống AI" hiểu theo định nghĩa ở EU AI Act Điều 3 và Luật Trí tuệ nhân tạo 134/2025: hệ thống tự suy ra đầu ra (dự đoán, nội dung, khuyến nghị, quyết định) từ dữ liệu đầu vào. Quy tắc viết tay như "thưởng đủ 40 chuyến" không phải AI, nhưng vẫn ghi vào danh mục để biết nó không cần quy trình này.
- Áp dụng ở mọi thị trường CaseCo hoạt động (Việt Nam, Ba Lan). Chỗ nào luật nước sở tại chặt hơn thì theo luật đó.

## 2. Nguyên tắc

- **Công bằng:** mô hình ra quyết định về người phải có tỷ số tỷ lệ kết quả theo giới tính và nhóm tuổi ≥ 0,8, đo ở mỗi phiên bản trước khi phát hành.
- **Con người quyết định cuối:** không khóa tài khoản, giữ tiền hay từ chối việc làm chỉ dựa trên mô hình. 100% quyết định loại này có mã người duyệt trong nhật ký.
- **Minh bạch:** người dùng biết khi đang nói chuyện với AI hay xem nội dung do AI tạo. 100% kênh chatbot có câu báo ở lời chào đầu tiên.
- **Giải thích và khiếu nại:** người bị ảnh hưởng được biết lý do và khiếu nại được với người thật. 100% khiếu nại được trả lời trong 5 ngày làm việc.
- **Riêng tư:** chỉ dùng dữ liệu cá nhân đúng mục đích đã ghi trong DPIA. Mỗi hệ thống cấp 2, cấp 3 dùng dữ liệu cá nhân có DPIA được DPO duyệt.

## 3. Vai trò

- **Tuyến 1:** chủ hệ thống là giám đốc nghiệp vụ dùng kết quả (ví dụ Giám đốc Vận hành tài xế với SafeScore). Họ sở hữu rủi ro, điền phiếu tiếp nhận, tự đánh giá rủi ro. Nhóm Khoa học dữ liệu xây mô hình và viết tài liệu kỹ thuật, nhưng không sở hữu quyết định.
- **Tuyến 2:** Phòng Rủi ro AI soạn chính sách, giữ sổ đăng ký, thách thức tuyến 1. Nhóm Kiểm định mô hình kiểm định độc lập, báo cáo cho Giám đốc Rủi ro, không báo cáo cho Giám đốc Công nghệ, và không phê duyệt. DPO duyệt DPIA và đồng phê duyệt khi có dữ liệu cá nhân.
- **Tuyến 3:** Kiểm toán nội bộ đánh giá cả tuyến 1 và tuyến 2, báo cáo Ủy ban Kiểm toán thuộc HĐQT.
- **Ủy ban Quản trị AI:** Giám đốc Rủi ro chủ trì. Thành viên gồm Giám đốc Pháp chế, DPO, Giám đốc Công nghệ và các giám đốc nghiệp vụ có hệ thống cấp 3. Ủy ban phê duyệt hệ thống cấp 3 và chính sách này. Ủy ban dùng chung danh mục và owner với Hội đồng quản trị dữ liệu của Ngày 2.

## 4. Phân cấp rủi ro

- Mọi hệ thống được xếp một trong bốn cấp theo `du-lieu/quy-tac-phan-cap.md`: `CAM` (R0), `CAP_3` (R3a–R3c), `CAP_2` (R2a–R2c), `CAP_1` (R1). Xét từ cấp cao xuống, ghi mọi quy tắc khớp.
- **Nối với luật:** bậc rủi ro cao theo EU AI Act, hoặc mức cao theo Luật 134/2025 (Danh mục QĐ 33/2026) luôn là `CAP_3` (R3a).
- **Chặt hơn luật Việt Nam:** hệ thống quyết định về việc làm, thu nhập hay khóa tài khoản của một người (R3b) là `CAP_3`, dù Luật 134 xếp thấp vì Danh mục không có việc làm. Vì vậy DriverFast, SafeScore và phát hiện gian lận đều là cấp 3.
- Hệ thống có rủi ro trung bình theo Luật 134 (người dùng có thể không biết đang dùng AI) ít nhất là `CAP_2` (R2b).

## 5. Phê duyệt và bằng chứng

- `CAP_3`: Ủy ban Quản trị AI phê duyệt sau khi Nhóm Kiểm định ký báo cáo kiểm định; thêm DPO nếu có dữ liệu cá nhân. Bằng chứng tối thiểu: phiếu tiếp nhận, đánh giá tác động AI, datasheet, báo cáo kiểm định độc lập, model card, kế hoạch giám sát, thiết kế giám sát của con người, ý kiến Pháp chế; thêm DPIA và đánh giá nhà cung cấp khi cần.
- `CAP_2`: Trưởng phòng Rủi ro AI phê duyệt, thêm DPO nếu có dữ liệu cá nhân. Bằng chứng: phiếu tiếp nhận, tự đánh giá rủi ro; thêm DPIA, thông báo minh bạch hay đánh giá nhà cung cấp tùy quy tắc khớp.
- `CAP_1`: chủ hệ thống tự phê duyệt, với phiếu tiếp nhận và tự đánh giá rủi ro.
- Chủ hệ thống không tự phê duyệt cấp 2, cấp 3. Thiếu bằng chứng thì trả lại, ghi rõ thiếu gì, ai nộp, trước ngày nào.

## 6. Sử dụng bị cấm

- CaseCo không dùng AI để làm năm việc CM1–CM5 trong quy tắc phân cấp: suy luận cảm xúc của tài xế, nhân viên; dùng dân tộc, tôn giáo, quốc tịch hay biến thay thế; chấm điểm người từ hành vi ngoài nền tảng; cào ảnh khuôn mặt; thao túng người dùng. Đề xuất khớp một mục thì từ chối ngay ở bước tiếp nhận.
- Không hạ mức thưởng hay nâng mục tiêu của một tài xế xuống dưới mức chung của khu vực dựa trên dự đoán độ nhạy với tiền thưởng hay mức cần tiền của người đó (Cấm 1, chu trình 2).
- Không để mô hình tự động khóa tài khoản, giữ tiền cuốc hay ngừng giao cuốc khi chưa có nhân viên xem lại trong 24 giờ (Cấm 2).
- Không đưa dữ liệu cá nhân của khách hàng hay tài xế vào công cụ AI chưa có trong sổ đăng ký, kể cả để thử nghiệm (Cấm 3).
- Cách kiểm từng mục ghi trong [bản ba mục cấm ở fork Ngày 9](https://github.com/rollingthunder02/K5-L3-Track5-Day09-TungTungTung-AIOperatingModel/blob/3141bfbf8575d8e76dafedadce5d8ced1ab5f281/ngay-09/cam-su-dung.md). EU AI Act Điều 5 và Luật 134/2025 Điều 7 là sàn tối thiểu; các mục trên là lựa chọn của CaseCo.

## 7. Sổ đăng ký và tiếp nhận

- Mọi hệ thống AI mới, và mọi lần đổi mục đích của hệ thống cũ, phải nộp phiếu tiếp nhận trước khi xây hay mua. Hệ thống chưa có trong sổ thì không được chạy production.
- Trường bắt buộc trong sổ: mã, tên, mục đích, chủ hệ thống (chức danh nghiệp vụ), bậc EU, mức Việt Nam, cấp nội bộ, quy tắc khớp, người phê duyệt, trạng thái, tháng kiểm định gần nhất, tháng thẩm định lại.
- Phòng Rủi ro AI giữ sổ và cập nhật trong 5 ngày làm việc sau mỗi quyết định tiếp nhận hay phê duyệt. Sổ ở `capstone/khung-ai/so-dang-ky-ai.csv`.

## 8. Giám sát, thẩm định lại, ngoại lệ

- Thẩm định lại: cấp 3 sau 12 tháng, cấp 2 sau 24 tháng, cấp 1 khi đổi mục đích. Đổi mục đích, đổi dữ liệu huấn luyện hay đổi nhà cung cấp mô hình thì thẩm định lại ngay.
- Hệ thống cấp 3 có kế hoạch giám sát với ngưỡng và hành động. Vượt ngưỡng thì chủ hệ thống báo Phòng Rủi ro AI trong 2 ngày làm việc. Giám đốc Rủi ro được quyền tạm dừng hệ thống.
- Ngoại lệ chỉ do Ủy ban Quản trị AI cho, có thời hạn tối đa 6 tháng, ghi trong sổ đăng ký cùng lý do và người chịu rủi ro. Không có ngoại lệ cho mục 6.
- Kiểm toán nội bộ kiểm toán việc thực hiện chính sách này mỗi năm một lần, đối chiếu sổ đăng ký với những gì đang chạy production.

## 9. Chủ sở hữu chính sách

- Chủ sở hữu: Giám đốc Rủi ro. Phòng Rủi ro AI soạn và cập nhật.
- Phê duyệt: Ủy ban Quản trị AI thông qua, Tổng giám đốc ký ban hành. HĐQT nhận báo cáo mỗi quý về các hệ thống cấp 3.
- Rà soát: mỗi năm một lần, và mỗi khi luật thay đổi. Lần rà soát tới phải xong trước 2/12/2027, ngày nghĩa vụ rủi ro cao của Phụ lục III EU AI Act bắt đầu áp dụng.
