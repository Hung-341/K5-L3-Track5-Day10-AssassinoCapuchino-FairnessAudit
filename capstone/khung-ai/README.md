# Khung quản trị AI của CaseCo

Phần thứ hai của capstone, nộp ở **Checkpoint 2 (hôm nay, Ngày 10)** cùng phiếu `capstone/checkpoint-2.md`.

| Ngày | File trong thư mục này |
|---|---|
| 7 | `danh-muc-ai.csv`: danh mục hệ thống AI |
| 8 | `xep-loai-rui-ro.csv`: mức rủi ro theo EU AI Act và Luật 134/2025, nghĩa vụ chính |
| 9 | `so-dang-ky-ai.csv`, `chinh-sach-ai.md`, `danh-gia-tac-dong.md` |
| 10 | `model-card.md`: model card của DriverFast sau kiểm định công bằng |

## Nguồn hồ sơ Checkpoint 2

- Danh mục AI và bảng xếp loại rủi ro là bản tham khảo của lớp. Chính sách AI và đánh giá SafeScore lấy từ [fork Ngày 9 của nhóm](https://github.com/rollingthunder02/K5-L3-Track5-Day09-TungTungTung-AIOperatingModel/tree/3141bfbf8575d8e76dafedadce5d8ced1ab5f281/capstone/khung-ai).
- Sổ đăng ký dùng trạng thái triển khai và tháng thẩm định trong hồ sơ kiểm toán Ngày 9. Cột `kiem_dinh_gan_nhat` lấy tháng có phát hiện kiểm định gần nhất của từng hệ thống. Riêng DriverFast ghi `2026-12` theo kết quả kiểm định v2 của nhóm trong commit `eb96ed1`. [Hồ sơ kiểm toán Ngày 9](https://github.com/rollingthunder02/K5-L3-Track5-Day09-TungTungTung-AIOperatingModel/tree/3141bfbf8575d8e76dafedadce5d8ced1ab5f281/du-lieu/kiem-toan) · [Kết quả DriverFast v2](../../ket-qua/v2-cong-bang.md)
- Hạn thẩm định lại tính theo chu kỳ 12 tháng cho cấp 3 và 24 tháng cho cấp 2, hoặc đến sớm hơn khi thay đổi mục đích hay thay phiên bản mô hình bên thứ ba. `DANG_CHAY` ghi nhận hệ thống có trong nhật ký triển khai mô phỏng. A05 vẫn mang chức danh chủ hệ thống ghi trong nguồn Ngày 9 và cần nhóm xác nhận người phụ trách nghiệp vụ tuyến 1. [Kết quả soát sổ Ngày 9](https://github.com/rollingthunder02/K5-L3-Track5-Day09-TungTungTung-AIOperatingModel/blob/3141bfbf8575d8e76dafedadce5d8ced1ab5f281/ket-qua/kt4-so-dang-ky.md)
- Bằng chứng dùng cho SafeScore là [DPIA FaceCheck và SafeScore](../../ngay-06/dpia.md), chép từ [bản gốc ở fork Ngày 6](https://github.com/NguyenQuangDunghe161764/K5-L3-Track5-DAY06-2A202604031-PrivacyLaw/blob/066fd04aecbf58e0bbd4c929299820e582f69c1f/ngay-06/dpia.md).

## Kiểm
```bash
python3 scripts/kiem_model_card.py
python3 -m labkit --checkpoint-2
```
