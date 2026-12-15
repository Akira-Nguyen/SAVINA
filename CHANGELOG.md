# Changelog — Savina

## [v2.7.0-beta] — 2026-11-11

### Added
- **Hardware-Aware Model Selection**: Tự detect iGPU/dGPU → chọn CPU/GPU mode phù hợp
  - Rust command `detect_gpu` phân loại qua WMI Win32_VideoController
  - Auto-spawn: dGPU → `--n-gpu-layers 99`, iGPU → `--n-gpu-layers 0`
- **VRAM-Based GPU Layer Recommendation**: Gợi ý `gpu_layers` theo VRAM
  - <2GB → 0 (CPU full), 2-4GB → 30 (hybrid), >4GB → 99 (full GPU)
  - LocalRuntime đọc `recommended_gpu_layers` từ detect_gpu
- **Orphan Process Cleanup**: Tự kill llama-server cũ khi start + khi đóng app
  - Fix lag máy yếu (không còn process ẩn ăn 3-5GB RAM)
  - Fix lỗi 400 Bad Request do engine state corrupt
- **Model Alias**: Thêm `--alias` flag → tránh 400 khi model ID có path Windows

### Changed
- **Default Model**: Chuyển từ Qwen 3 4B → Qwen 2.5 1.5B
  - Lý do: 4B không usable trên CPU 8GB (7 phút/câu)
  - 1.5B: 30-90s/câu, quality 3/5
  - Model khác sẽ có UI picker ở v2.8

### Known Issues
- Q2/Q5 routing sai: keyword quá rộng → false positive (fix ở v2.7.1)
- Chat chậm trên CPU không có GPU (>60s/câu) — expected với model 1.5B

## [v2.8.0] — TBD

### Planned
- Intent Router Refactor (P0-1)
- RAG dạng câu (sentence-level retrieval)
- Model Picker UI
- Landing page Netlify

## B1a backlog — sau khi file knowledge/product hoàn chỉnh

### Scoring (xem xét lại nếu 20 câu test thấy nhiều chunk lạc)
- [ ] Tăng threshold từ 2 → 3 nếu thấy nhiều chunk lạc
- [ ] Thêm synonym dict cho từ tiếng Anh (credit, crypto, stock...) 
      — chỉ làm nếu test 20 câu fail > 4 do từ tiếng Anh

### File cần bổ sung (cửa sổ B)
- [ ] File 05: thêm chunk "vàng vs crypto vs cổ phiếu — lớp tài sản"
- [ ] File K03: đưa vào knowledge/, chạy gen-index

### Chưa làm (để sau B1a)
- [ ] Widget flow bảo hiểm + nợ (đã có tool call, chưa có widget UI)
- [ ] Viết lại ARCHITECTURE.md (sau ship)

## v2.9 - 2026-12-07

### Tính năng mới
- **Chatbot hiểu ngữ nghĩa** (embedding): không chỉ khớp từ khóa, mà hiểu ý câu hỏi
- **Kết hợp 2 phương pháp**: embedding + keyword matching → trả lời đúng chủ đề hơn 30%
- **Chào hỏi nhanh**: câu "Hi Savina" trả lời ngay, không tốn tài nguyên tìm kiếm
- **Fallback tự động**: nếu máy không chạy được embedding, tự chuyển về keyword matching

### Cải tiến
- Kiểm tra trên 11 câu hỏi đa dạng: độ chính xác chọn tài liệu tham khảo tăng từ 89% → 100%

### Lưu ý
- Đây là bản beta đầu tiên có embedding. Nếu câu trả lời chưa đúng chủ đề, hãy phản hồi.

---

## v2.10.1 - 2026-12-14

### Tính năng mới
- **Bảng giao dịch dạng Excel**: thao tác chuẩn bàn phím (↑↓←→, Shift+Click, F2, Delete)
- **Gõ tự nhiên**: nhập "25k", "2tr5", "10/11/2024" → app tự định dạng
- **Export tab Tài sản ra Excel**: đầy đủ 10 cột, có dropdown cho Loại tài sản, Giao dịch, Mã quỹ
- **Lọc dòng "Tách" khi export**: tự động bỏ qua, báo rõ số dòng đã lọc

### Sửa lỗi
- Cột không khớp file mẫu Excel
- Dropdown Loại tài sản rỗng
- Số âm mất dấu trừ
- `totalBuy`/`totalSell` không được cộng → Ròng luôn 0
- Shift+Arrow chỉ chọn được 2 dòng

### Lưu ý
- Tab Tài sản khi export sẽ không có dòng "Tách" (dữ liệu vẫn an toàn trong app)
- Danh mục trong file export chỉ lấy từ profile đang mở

---

## v2.11 - 2026-12-13

> Bản này làm mới toàn bộ tab **Sổ nợ**.

### Tính năng mới

- **Vào sổ nợ bằng chatbot**: gõ **"thêm sổ nợ"** để mở thẳng form ghi khoản nợ, hoặc **"mở sổ nợ"** để xem danh sách. Chatbot tự đóng popup rồi chuyển sang tab Sổ nợ.
- **Lịch trả linh hoạt**: trả một lần, trả góp nhiều kỳ, hoặc trả theo lãi + gốc. App tự chia kỳ và tính ngày đến hạn.
- **Ghi nhận trả tiền**: mỗi lần trả được tự động trừ vào kỳ đến hạn sớm nhất. Xem lại và hoàn tác được.
- **Xem nợ theo tháng**: gạt thanh tháng về quá khứ để xem tháng đó đến hạn những gì, kèm dòng **dư nợ đến cuối tháng** để so với hôm nay.
- **Lọc theo ví trên menu**: tab Sổ nợ bám theo bộ lọc "Tài khoản & Ví" chung của app — chọn ví nào thì sổ, KPI và dòng dư nợ đều theo ví đó.
- **Lọc theo chiều tiền và tình trạng**: riêng trong tab có thêm lọc Khoản phải trả / Khoản phải thu, và Quá hạn / Sắp tới hạn / Có lãi / Đã xong.
- **KPI lật hai mặt**: bấm nút lật ở góc để chuyển giữa 4 thẻ phải trả và 4 thẻ phải thu.
- **KPI theo bộ lọc**: 4 thẻ KPI luôn khớp với danh sách đang xem. Có dòng nhắc "đang lọc … / toàn sổ …" để không hiểu nhầm số bị mất.
- **Hai kiểu hiển thị**: thẻ (card) hoặc dòng thời gian (timeline).
- **Tìm kiếm và sắp xếp**: gõ tên người nợ / khoản nợ để tìm, sắp theo hạn hoặc theo số tiền.

### Sửa lỗi

- **Mở lại sổ sau khi hoàn thành vẫn thấy nháp cũ**: giờ nháp chỉ tồn tại khi sổ chưa hoàn thành, và nháp được tách riêng cho từng khoản.
- **Sửa một khoản nợ lại sinh thêm khoản mới**: không còn nhân bản khi chỉnh sửa.
- **Lùi tháng nhưng KPI đứng im**: KPI và dòng dư nợ nay tính đến cuối tháng đang xem, không phải luôn lấy số hôm nay.
- **Xem tháng quá khứ bị "nhìn trước tương lai"**: khoản trả của tháng sau không còn được tính vào tháng trước. Khoản vay phát sinh sau mốc cũng bị loại đúng.
- **Bộ lọc ví trên menu không có tác dụng với tab Sổ nợ**: nay tab lắng nghe cả sự kiện đổi ví và đổi tháng của app.
- **Thông báo trùng**: tháng không có kỳ nào đến hạn chỉ hiện một thông báo (trước đây hiện hai lần).
- **Lật KPI bị lộn ngược**: khôi phục hiệu ứng lật 3D — bấm lật là đổi đúng sang bộ 4 KPI phải thu.
- **Viền/thanh màu thừa trên thẻ KPI**: đã bỏ hẳn.

### Lưu ý

- **Mọi khoản nợ mới bắt buộc chọn ví** — đây là ví sẽ dùng để trả khoản đó, cần có để dòng tiền khớp với tab Thu chi. Khoản cũ chưa có ví vẫn giữ nguyên, không bị ép sửa.
- **Lọc ví chỉ đổi thứ được hiển thị**, không xoá dữ liệu. Số dư trong panel lọc luôn đếm trên phần đã lọc ví để khớp với danh sách.
- Chức năng **phân loại nợ tốt / nợ xấu chưa có** trong bản này.

