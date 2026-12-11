# TEAM · Track 5 · Day 10

- **Tên nhóm:** AssassinoCapuchino
- **Lớp:** K5-L3 · Track 5
- **Nhóm đọc chéo Checkpoint 2 của chúng tôi:** *(điền tên nhóm đọc chéo khi được phân công)*

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 10 và Checkpoint 2 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | `@rollingthunder02` | | | Người 1: 3 Chu trình (`bien-dai-dien.csv`, `tinh-tay.md`, `thu-tu-choi.md`) + Toàn bộ Lab 10 Phần A (huấn luyện & kiểm định `v1`/`v2`, `dac-trung-v2.txt`, `kiem-dinh.md`, `lab-10.md`) |
| 2 | `@Hung-341` | | | Người 2: Lab 10 Phần B (`ngay-10/lab-10-phan-b/tra-loi.md`, các file JSON Phần B trong `ket-qua/`) |
| 3 | `@NguyenQuangDunghe161764` | | | Người 3: Toàn bộ Checkpoint 2 (chép & cập nhật file Ngày 9/DPIA Ngày 6, `model-card.md`, mục Ngày 10 trong `charter-v0.md`, `checkpoint-2.md`, chạy `labkit --checkpoint-2`) |

## Vai trong ba chu trình và Lab 10

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-10/lab-10.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Biến đại diện | `@rollingthunder02` | `@Hung-341` | `@NguyenQuangDunghe161764` |
| Chu trình 2 · Đo công bằng | `@Hung-341` | `@NguyenQuangDunghe161764` | `@rollingthunder02` |
| Chu trình 3 · Thư từ chối | `@NguyenQuangDunghe161764` | `@rollingthunder02` | `@Hung-341` |
| Lab 10 | `@rollingthunder02` (Phần A), `@Hung-341` (Phần B) | `@NguyenQuangDunghe161764` | `@rollingthunder02` (Phần A), `@Hung-341` (Phần B) |
| Checkpoint 2 · người trình bày nếu được gọi | `@NguyenQuangDunghe161764` | | |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @rollingthunder02

- Việc đã làm: Hoàn thiện toàn bộ 3 chu trình (phân loại biến đại diện F01–F10, tính tay hai thước đo công bằng trên 20 ứng viên, viết thư từ chối cho H01232) và toàn bộ Lab 10 Phần A (huấn luyện mô hình gốc v1, chọn chỉ số DI với ngưỡng 0.80, giảm thiểu bằng bỏ 5 biến nhạy cảm/đại diện để huấn luyện v2 đạt DI >= 0.91 trên cả ba nhóm, giải thích hồ sơ H00903, viết báo cáo `kiem-dinh.md` và ghi chép `lab-10.md`).
- Điều học được: Độ chính xác so với nhãn lịch sử không phải thước đo trung lập khi nhãn vốn mang thiên lệch cũ; ngoài ra, ngay cả khi bỏ hết biến nhạy cảm giúp DI vượt ngưỡng 0.80 (khu vực tăng từ 0.47 lên 0.99), vẫn có đánh đổi ở các chỉ số phụ thuộc nhãn (PP khu vực tăng lên 0.21, EO giới tính còn 0.12 do biến `nam_kinh_nghiem` bị bỏ trống không đều) nên cần kết hợp sửa dữ liệu, con người duyệt cuối và kênh khiếu nại.

### @Hung-341

- Việc đã làm: Phần B: thẻ vai, giao thoa, thí nghiệm Rashomon, đường khiếu nại, thiếu nhân khẩu học, bắt lỗi báo cáo HireRank và kiểm định LLM lọc CV.
- Điều học được: một mô hình có thể qua quy tắc 4/5 theo từng chiều mà vẫn bất lợi ở ô giao thoa. Với LLM, đổi tên lật 2/40 CV, đúng bằng số lật khi chỉ gọi lại, nên tỷ lệ nhóm đẹp chưa có nghĩa là quyết định với từng người ổn định.

### @NguyenQuangDunghe161764

- Việc đã làm: Tổng hợp DPIA, sổ đăng ký, chính sách và đánh giá tác động vào hồ sơ Checkpoint 2. Đối chiếu Model Card với kết quả DriverFast v2, hoàn thiện hai mục Charter và chạy tự kiểm.
- Điều học được: Tỷ số tỷ lệ duyệt có thể qua ngưỡng ở từng chiều trong khi một nhóm giao thoa vẫn có kết quả thấp. Cần đọc cùng cỡ nhóm và khoảng tin cậy trước khi kết luận.
