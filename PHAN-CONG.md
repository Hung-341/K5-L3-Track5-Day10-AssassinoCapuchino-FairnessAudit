# Phân công công việc · Ngày 10 (Lab 10 & Checkpoint 2)

> **Nhóm:** AssassinoCapuchino (3 thành viên)
> **Mục tiêu:** Hoàn thành trọn vẹn **Lab 10 (100 điểm: Phần A 60đ + Phần B 40đ)** và **Checkpoint 2 (25% điểm khóa học)** trước **23:59**, không xung đột file khi làm việc song song trên nhánh `main`.

---

## Tổng quan phân công (3 người)

| Thành viên | Phụ trách chính | Tệp đầu ra chính | Phụ thuộc |
|---|---|---|---|
| **Người 1** (`@rollingthunder02`) | **3 Chu trình + Toàn bộ Lab 10 · Phần A (60đ)** | `ngay-10/bien-dai-dien.csv`, `ngay-10/tinh-tay.md`, `ngay-10/thu-tu-choi.md`, `ngay-10/dac-trung-v2.txt`, `ngay-10/kiem-dinh.md`, `ngay-10/lab-10.md`, `ket-qua/v1-*`, `ket-qua/v2-*` | Làm **đầu tiên** và push sớm để mở khóa cho Người 2 & Người 3 |
| **Người 2** (`@thanh-vien-2`) | **Toàn bộ Lab 10 · Phần B (40đ)** | `ngay-10/lab-10-phan-b/tra-loi.md`, `ket-qua/v1-giao-thoa.json`, `ket-qua/v2-giao-thoa.json`, `ket-qua/rashomon.json`, `ket-qua/v1-khieu-nai.json`, `ket-qua/v2-khieu-nai.json`, `ket-qua/v2-thieu-nhan-khau.json`, `ket-qua/llm-kiem-dinh.json` | Mục 0 & Mục 5 làm ngay được; Mục 1–4, 6 chạy sau khi Người 1 push `ket-qua/v1-*` & `ket-qua/v2-*` |
| **Người 3** (`@thanh-vien-3`) | **Toàn bộ Checkpoint 2 (25% điểm khóa học)** | `capstone/khung-ai/model-card.md`, `capstone/van-hanh/charter-v0.md`, `capstone/checkpoint-2.md`, chép & cập nhật các file Ngày 9 (`so-dang-ky-ai.csv`, `chinh-sach-ai.md`, `danh-gia-tac-dong.md`) + DPIA Ngày 6 | Chép file Ngày 9 & Ngày 6 làm ngay được; Model Card mục 7 & Soát chéo A10 làm sau khi Người 1 push `ket-qua/v2-*` |

---

## Chi tiết từng người

### Người 1 (`@rollingthunder02`) — 3 Chu trình & Lab 10 Phần A (60/100đ)

1. **Chu trình 1 · Biến đại diện (5đ):**
   - Đọc `du-lieu/dac-trung-de-xuat.csv`, điền đầy đủ F01–F10 vào `ngay-10/bien-dai-dien.csv`.
   - Kiểm tra: `python scripts/kiem_bien_dai_dien.py`.
2. **Chu trình 2 · Tính tay công bằng (5đ):**
   - Đọc `du-lieu/hai-muoi-ung-vien.csv`, điền bảng và 2 kết luận vào `ngay-10/tinh-tay.md`.
   - Kiểm tra: `python scripts/kiem_tinh_tay.py`.
3. **Chu trình 3 · Thư từ chối (5đ):**
   - Đọc `du-lieu/giai-thich-h01232.md`, viết `ngay-10/thu-tu-choi.md` (lời thường, không số thập phân/thuật ngữ, có dòng cho Ủy ban).
   - Kiểm tra: `python scripts/kiem_thu_tu_choi.py`.
4. **Lab 10 · Phần A (45đ):**
   - **Bước 1 (Mô hình gốc):** Chạy `huan_luyen.py --ten v1 --cau-hinh du-lieu/driverfast-v1.txt` và `do_cong_bang.py --ten v1`. Điền mục 1 `ngay-10/kiem-dinh.md`.
   - **Bước 2 (Chỉ số & ngưỡng):** Chọn chỉ số chính và ngưỡng trong mục 2 `ngay-10/kiem-dinh.md` trước khi giảm thiểu.
   - **Bước 3 (Giảm thiểu):** Sửa `ngay-10/dac-trung-v2.txt` (loại thuộc tính bảo vệ & biến đại diện), huấn luyện `v2` (có thể kết hợp `--trong-so`), chạy `do_cong_bang.py --ten v2 --so-sanh v1`. Đảm bảo đạt ngưỡng bốn phần năm và ghi đầy đủ đánh đổi ở mục 3 `ngay-10/kiem-dinh.md`. Xóa các file thử nghiệm `ket-qua/thu*` nếu có.
   - **Bước 4 (Giải thích):** Chọn 1 hồ sơ bị `v2` từ chối trong `ket-qua/v2-du-doan.csv`, chạy `giai_thich.py --ten v2 --ho-so H.....`, viết mục 4 `ngay-10/kiem-dinh.md`.
   - **Bước 5 (Đề xuất cho Ủy ban):** Viết mục 5 `ngay-10/kiem-dinh.md` với ít nhất 3 điều kiện cụ thể.
   - **Bước 6 (Ghi chép & tự kiểm):** Hoàn thiện `ngay-10/lab-10.md` (3 câu dùng số từ `ket-qua/` + nguồn đã kiểm).
5. **Tự kiểm & bàn giao:**
   - Chạy `python -m labkit` đảm bảo in `Sẵn sàng nộp.` và 0 lỗi.
   - Điền thông tin của mình vào `TEAM.md`, commit & push lên nhánh `main` để Người 2 & Người 3 pull về làm tiếp.

---

### Người 2 (`@thanh-vien-2`) — Lab 10 Phần B · Kiểm định nâng cao (40/100đ)

1. **Làm ngay (không cần đợi Người 1):**
   - **Mục 0 · Thẻ vai (2đ):** Điền bảng 4 vai (Ứng viên tỉnh lân cận, Trưởng phòng tuyển dụng, Pháp chế, Giám đốc vận hành) vào `ngay-10/lab-10-phan-b/tra-loi.md` **trước khi chạy script**.
   - **Mục 5 · Fairness theatre (8đ):** Đọc kỹ `ngay-10/lab-10-phan-b/bao-cao-nha-cung-cap.md` (12 đoạn), xác định chính xác các đoạn có lỗi (tránh bắt nhầm vì bị trừ điểm) và viết lý do ngắn vào Mục 5 `tra-loi.md`.
2. **Sau khi pull `ket-qua/v1-*`, `ket-qua/v2-*`, `ngay-10/dac-trung-v2.txt` từ Người 1:**
   - Chạy lần lượt các lệnh (bật `$env:PYTHONUTF8 = "1"` trên PowerShell):
     ```powershell
     python scripts/giao_thoa.py --ten v1
     python scripts/giao_thoa.py --ten v2
     python scripts/rashomon.py --cau-hinh ngay-10/dac-trung-v2.txt
     python scripts/khieu_nai.py --ten v1
     python scripts/khieu_nai.py --ten v2
     python scripts/thieu_nhan_khau.py --ten v2
     python scripts/kiem_dinh_llm.py
     ```
   - Kiểm tra đủ **7 tệp JSON** trong `ket-qua/`: `v1-giao-thoa.json`, `v2-giao-thoa.json`, `rashomon.json`, `v1-khieu-nai.json`, `v2-khieu-nai.json`, `v2-thieu-nhan-khau.json`, `llm-kiem-dinh.json`.
   - Điền **Mục 1 (Giao thoa - 6đ), Mục 2 (Rashomon - 6đ), Mục 3 (Đường khiếu nại - 6đ), Mục 4 (Thiếu nhân khẩu học - 4đ), Mục 6 (Kiểm định LLM - 8đ)** vào `ngay-10/lab-10-phan-b/tra-loi.md`.
   - Đối chiếu mọi con số (2 chữ số thập phân) khớp 100% với các file JSON trong `ket-qua/`.
3. **Hoàn tất:**
   - Cập nhật tên GitHub, phân công và mục `INDIVIDUAL` của mình trong `TEAM.md`.
   - Commit & push `ngay-10/lab-10-phan-b/tra-loi.md`, 7 file JSON mới trong `ket-qua/`, và `TEAM.md`.

---

### Người 3 (`@thanh-vien-3`) — Checkpoint 2 · Khung quản trị AI v1 (25% điểm khóa học)

1. **Làm ngay (không cần đợi Người 1):**
   - Chép bản của nhóm từ **fork Ngày 9** vào fork này:
     - `capstone/khung-ai/so-dang-ky-ai.csv`
     - `capstone/khung-ai/chinh-sach-ai.md`
     - `capstone/khung-ai/danh-gia-tac-dong.md`
     - `capstone/van-hanh/charter-v0.md` (các mục Ngày 2–9 đã điền)
   - Chép file DPIA từ **fork Ngày 6** (`capstone/dpia-nhap.md` hoặc `ngay-06/dpia.md`) vào fork này, hoặc chuẩn bị link/ghi chú chính xác fork Ngày 6 để điền vào `capstone/checkpoint-2.md`.
   - Cập nhật cột `kiem_dinh_gan_nhat` của dòng `A10` (DriverFast) trong `capstone/khung-ai/so-dang-ky-ai.csv` thành tháng hôm nay (`2026-12`).
   - Lưu ý kiểm tra lỗi trừ điểm: **Chủ hệ thống A10** phải là chức danh nghiệp vụ (`Trưởng phòng Tuyển dụng tài xế`), tuyệt đối không ghi IT/Data Science.
2. **Sau khi pull `ket-qua/v2-*` và `ngay-10/kiem-dinh.md` từ Người 1:**
   - **Model card (`capstone/khung-ai/model-card.md`):** Hoàn thiện đủ 10 mục.
     - Mục 1–6: nhất quán với `ket-qua/v2-mo-hinh.json`, `ngay-10/kiem-dinh.md`, `danh-muc-ai.csv`.
     - Mục 7: chép số liệu `n`, `Tỷ lệ duyệt`, `TPR` từ `ket-qua/v2-cong-bang.md` (ghi chú "nhóm nhỏ" cho nhóm `n < 50`, cụ thể là nhóm từ 50 tuổi `n = 40`).
     - Mục 8–9: cân nhắc đạo đức, khuyến cáo & giới hạn (nhãn lịch sử, nhóm nhỏ, đánh đổi).
     - Mục 10: tóm tắt cho ứng viên bằng lời thường (không số thập phân, không thuật ngữ `TPR/SHAP/DI/EO`, nêu rõ con người quyết định cuối cùng và kênh khiếu nại).
     - Chạy kiểm tra: `python scripts/kiem_model_card.py`.
   - **Charter (`capstone/van-hanh/charter-v0.md`):** Điền đầy đủ 5 ý trong mục `## Công bằng và minh bạch của mô hình`.
   - **Phiếu tự kiểm (`capstone/checkpoint-2.md`):** Điền tên nhóm ở tiêu đề, bảng bằng chứng 7 dòng, bảng soát chéo A10 (đảm bảo khớp `CO` ở cả 5 file), và phần điểm yếu nhất nhóm tự thấy.
3. **Tự kiểm tổng thể & chốt nộp:**
   - Cập nhật tên GitHub, phân công và mục `INDIVIDUAL` của mình trong `TEAM.md`.
   - Chạy cả hai lệnh kiểm tra:
     ```powershell
     python -m labkit
     python -m labkit --checkpoint-2
     ```
   - Đảm bảo in `Sẵn sàng nộp.` và `Sẵn sàng nộp Checkpoint 2.`, không còn ô `…`, không sửa bất kỳ file nào trong `du-lieu/` và `scripts/`.
   - Nhắc cả 3 thành viên nộp link fork trên LMS trước **23:59**.

---

## Quy ước phối hợp & tránh lỗi bị trừ điểm

1. **Không sửa `du-lieu/` và `scripts/`.**
2. **Chủ hệ thống là chức danh nghiệp vụ** (`Trưởng phòng Tuyển dụng tài xế` cho DriverFast A10), không phải IT hay nhóm Khoa học dữ liệu.
3. **Luôn `git pull --rebase` trước khi `git push`** trên nhánh `main`.
4. **Mọi số liệu đều lấy trực tiếp từ `ket-qua/`** — không tự làm tròn sai lệch hay giấu chỉ số xấu đi sau giảm thiểu.
5. **Xóa file thử nghiệm** (`ket-qua/thu*`) trước khi push bản cuối.
