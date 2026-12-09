# 4 · Lịch rà soát và khám nghiệm trước

> Điền theo [Nhiệm vụ 4](../docs/07-nhiem-vu-4-lo-trinh.md#lịch-rà-soát). Mỗi lần rà soát ghi rõ: **nhìn chỉ số nào, ra quyết định gì, ai quyết**.

## A · Lịch rà soát

Trên lớp điền 3 dòng Ngày 30, 60, 90. Bốn dòng theo sự kiện và mục B hoàn thiện ở nhà, trước hạn nộp.

| Khi nào | Nhìn chỉ số nào, ngưỡng bao nhiêu | Quyết định có thể | Ai quyết |
|---|---|---|---|
| Ngày 30 | `All-8 Exact Match` (`≥ 90%`), `case_pass` (`≥ 85%`) trên `v3`, tiến độ gom `≥ 500` ca ẩn danh và độ phủ che PII (`100%`). | Cho phép đưa bản `v3` vào hàng duyệt thử nghiệm Mức 1 hay tiếp tục sửa schema/prompt trước khi chạm khách. | Trưởng nhóm sản phẩm |
| Ngày 60 | Tỷ lệ gửi nguyên bản nháp (`≥ 75%`), thời gian duyệt trung vị (`≤ 2 phút/ca`), lỗi critical trên khách thật (`= 0` trên `≥ 500` ca) và chi phí thực mỗi lượt. | Nghiệm thu tầng Bây giờ tại Mức 1, hoặc kích hoạt điều kiện dừng nếu tỷ lệ gửi nguyên `< 50%` hay dính critical. | Trưởng nhóm sản phẩm & Quản lý vận hành |
| Ngày 90 | Tỷ lệ bản nháp phải sửa trên dữ liệu thật (`< 5%`), chi phí/biên thực tế so với ước lượng 43%→81%, và hồ sơ phân loại rủi ro Điều 9 Luật AI. | Ra quyết định có mở thử nghiệm song song Mức 2 (tầng Tiếp theo) không, hay giữ nguyên Mức 1 / sửa / dừng. | Quản lý vận hành & Giám đốc nhà xe |
| Có mô hình mới, hoặc mô hình đang dùng bị báo ngừng | Chạy lại 100% bộ đề `≥ 500` ca hold-out: kiểm tra `All-8`, `case_pass ≥ 85%`, `0` critical và tính lại chi phí mỗi lượt ở bảng B. | Chuyển sang mô hình mới nếu điểm không tụt và chi phí giảm/ổn định; giữ cấu hình fallback nếu hiệu năng giảm. | Trưởng nhóm sản phẩm & Kỹ sư phụ trách prompt |
| Giá mô hình thay đổi | Cập nhật dòng "Chi phí mô hình mỗi việc" (hiện 80 đ/lượt) trong `2-muc-tu-dong.md` và chạy lại biên ở bảng C cho Mức 1–2. | Đổi sang mô hình nhẹ hơn cho phần phân loại ý định (Việc 5), hoặc đẩy nhanh lộ trình giảm % duyệt xuống 25%. | Trưởng nhóm sản phẩm & Chủ đầu tư nhà xe |
| Đối thủ hoặc nền tảng lớn ra tính năng tương tự | So sánh khả năng trích lịch 4 chiều tuyến cố định của nền tảng (Zalo/LLM) với quy trình hàng duyệt và kho vé nội bộ. | Bỏ các việc phần vỏ dễ bị nuốt (như chuẩn hóa teencode ở Việc 5), dồn nguồn lực vào dữ liệu tuyến và luồng tồn chỗ. | Trưởng nhóm sản phẩm |
| Quy định mới hoặc hạn tuân thủ | Rà lại quy định minh bạch (Điều 11), phân loại rủi ro (Điều 9 Luật AI 134/2025/QH15) và nghĩa vụ lưu trữ/ẩn dữ liệu khách hàng. | Bổ sung bước kiểm soát, thông báo người dùng và đặt hạn hoàn thành tuân thủ thành mốc chặn cứng trước khi lên mức mới. | Người phụ trách tuân thủ & Giám đốc nhà xe |

## B · Khám nghiệm trước (ở nhà)

Giả định 12 tháng sau dự án đã thất bại. Mỗi người tự viết lý do, rồi chọn 3 lý do đáng lo nhất. Cột "Xử lý" chọn một: `Điều kiện dừng`, `Việc tầng Bây giờ`, `Rủi ro theo dõi`.

| # | Lý do dự án có thể đã thất bại | Xử lý | Đã đưa vào đâu trong lộ trình |
|---|---|---|---|
| 1 | Tổng đài viên thấy duyệt bản nháp AI chậm hơn tự gõ (tỷ lệ gửi nguyên thấp, biên vẫn kẹt dưới 45% vì phải duyệt 100%) nên quay lại nhắn tay bỏ hệ thống. | Điều kiện dừng | Dòng 8, tầng Bây giờ trong `3-lo-trinh-ba-tang.md` và Mục B–C trong `2-muc-tu-dong.md` |
| 2 | Lộ câu khẳng định "đã giữ vé thành công" cho chuyến hết chỗ hoặc lộ SĐT khách hàng trong log thử nghiệm vì thiếu tập hold-out 500 ca và lớp kiểm PII. | Việc tầng Bây giờ | Việc 1, Việc 2, Việc 3 trong `1-danh-sach-viec.md` và dòng 1, 6 tầng Bây giờ trong `3-lo-trinh-ba-tang.md` |
| 3 | Nhà cung cấp mô hình hoặc Zalo cập nhật sẵn trợ lý trả lời lịch xe và đọc tin ngắn, khiến công sức tự xây tính năng chuẩn hóa cơ bản bị vô hiệu. | Rủi ro theo dõi | Dòng "Đối thủ hoặc nền tảng lớn ra tính năng tương tự" ở Mục A phía trên và Việc 5 trong `1-danh-sach-viec.md` |
