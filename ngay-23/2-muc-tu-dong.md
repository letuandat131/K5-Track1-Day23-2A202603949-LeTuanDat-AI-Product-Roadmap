# 3 · Các mức tự động và cổng đánh giá

> Điền theo [Nhiệm vụ 3](../docs/06-nhiem-vu-3-muc-tu-dong.md). Mức được định nghĩa theo **người làm gì**, không theo độ "thông minh" của AI. Cổng đánh giá đủ 4 phần: **chỉ số, ngưỡng, cỡ mẫu, người xác nhận**.

## A · Bốn mức tự động của sản phẩm

Cột "% việc có người duyệt" ghi số phần trăm, ví dụ `25%`. Mức 0 là điểm xuất phát nên không cần cổng.

| Mức | AI làm gì | Người làm gì | Cổng để lên mức này | Điều kiện cần: dữ liệu, hạ tầng, tuân thủ, con người | % việc có người duyệt | Ai duyệt |
|---|---|---|---|---|---|---|
| Mức 0 · Gợi ý | Đọc tin nhắn khách và xuất bản nháp JSON 8 trường cùng câu trả lời gợi ý ở khung tham khảo riêng; chưa đẩy thẳng vào hàng gửi. | Tổng đài viên tự kiểm tra lịch chạy, copy hoặc chỉnh sửa toàn bộ nội dung và tự bấm gửi 100% lượt phản hồi. | Không cần: điểm xuất phát | Dữ liệu: đặc tả 4 chiều tuyến cố định; hạ tầng: công cụ thử nội bộ tách khỏi Zalo chính; tuân thủ: dán nhãn tương tác AI (Điều 11 Luật AI 134/2025/QH15); con người: trưởng ca theo dõi mẫu. | 100% | Tổng đài viên trực ca |
| Mức 1 · Hỗ trợ có duyệt | Tự trích JSON 8 trường, gắn cờ cảnh báo ca thiếu ngày/giờ hoặc ngoài tuyến và điền sẵn bản nháp `reply` vào hàng duyệt. | Tổng đài viên rà nhanh 8 trường đã trích, tự xử lý ca gắn cờ, giữ trách nhiệm xác nhận chỗ trống và bấm gửi 100% ca. | Phiên bản v3 đạt `case_pass ≥ 85%` (v2 hiện đạt 8/24 = 33,3%, cận trên ~25%) trên ≥ 500 ca hold-out và 0 critical trên ≥ 500 tin thật (cận trên < 0,6% theo Quy tắc số 3); Trưởng nhóm sản phẩm xác nhận. | Dữ liệu: bộ đề ≥ 500 ca ẩn danh tách tập hold-out; hạ tầng: ép schema JSON chặt + nút tắt khẩn cấp về thủ công; tuân thủ: che SĐT/PII trong log; con người: tổng đài viên được hướng dẫn bắt lỗi critical. | 100% | Tổng đài viên trực ca |
| Mức 2 · Tự động một phần | Tự gửi câu hỏi làm rõ 1–2 lượt theo mẫu cố định cho ca đặt vé thiếu trường hoặc trả lời lịch 4 tuyến; chuyển toàn bộ ca đổi/hủy, ngoài tuyến và ca nghi vấn về nhân viên. | Tổng đài viên xử lý 100% hàng chuyển lên và soát mẫu ngẫu nhiên 10% ca tự động để phản hồi chất lượng. | Chạy thử song song có duyệt đạt tỷ lệ bản nháp phải sửa < 5% trên ≥ 500 hội thoại thật, 0 critical trên ≥ 1.000 ca (cận trên < 0,3%) và thời gian phản hồi đầu trung vị ≤ 2 phút; Quản lý vận hành xác nhận. | Dữ liệu: ≥ 500 hội thoại thực tế đã rà lỗi; hạ tầng: bộ lọc từ khóa cấm khẳng định đặt vé + định tuyến hàng chuyển + công tắc hạ mức; tuân thủ: hoàn tất phân loại rủi ro Điều 9 Luật AI 134/2025/QH15; con người: trưởng ca trực hàng chuyển. | 25% | Tổng đài viên (ca chuyển) và Trưởng ca (soát mẫu) |
| Mức 3 · Tự động có giám sát | Tự hỏi làm rõ và gọi API khóa tạm chỗ trên hệ thống tồn vé khi kho xác nhận còn ghế, giữ 10% ngoại lệ và mẫu kiểm toán. | Trưởng ca giám sát bảng cảnh báo theo ca và xử lý các ngoại lệ; Giám đốc duyệt khung giới hạn giữ chỗ. | Đạt 0 critical (khóa sai chỗ hoặc tự khẳng định sai lịch) trên ≥ 3.000 lượt vận hành (cận trên < 0,1%) và tỷ lệ khiếu nại không cao hơn nhóm đối chứng thủ công trên ≥ 3.000 ca mỗi nhóm; Giám đốc nhà xe xác nhận. | Dữ liệu: tồn vé đồng bộ thời gian thực; hạ tầng: chạy đối soát ảo 2 tuần trước khi mở quyền ghi chỗ + cơ chế tự ngắt khi lệch tồn; tuân thủ: nhật ký kiểm toán giữ chỗ và thu hồi quyền; con người: trưởng ca xử lý sự cố và khiếu nại. | 10% | Trưởng ca trực và Giám đốc nhà xe |

## B · Số đầu vào để tính chi phí mỗi việc

Ghi số, đơn vị đồng (hoặc đổi tất cả sang cùng một đơn vị). Viết `80.000`, `80k` hoặc `80 nghìn`; đừng viết `80` khi ý là 80 nghìn. "Việc" là một đơn vị công việc AI xử lý, ví dụ một hội thoại, một hồ sơ.

- Chi phí mô hình mỗi việc: 80 đồng
- Chi phí hạ tầng, công cụ khác mỗi việc: 120 đồng
- Số phút mỗi lần duyệt: 2 phút
- Chi phí một giờ của người duyệt: 45.000 đồng
- Doanh thu hoặc giá trị mỗi việc: 3.000 đồng
- Nguồn các số trên: ước lượng của nhóm: chưa có CS9 riêng cho nhà xe, ước lượng 80 đồng cho 1–2 lượt gọi mô hình JSON mỗi hội thoại, 120 đồng hạ tầng webhook Zalo, che PII và bảng log; chi phí ca trực tổng đài 45.000 đồng/giờ, mất 2 phút rà lịch và sửa ca gắn cờ trong giai đoạn đầu so với 4 phút gõ và dò lịch thủ công (giá trị thời gian tiết kiệm 4 ÷ 60 × 45.000 = 3.000 đồng/lượt). Sẽ đo lại trên nhật ký thật trong 60 ngày đầu.

## C · Chi phí mỗi việc và biên lợi nhuận theo mức

Để trống: chạy `python3 scripts/tinh_diem.py --ghi`. Công thức: chi phí = mô hình + hạ tầng + % duyệt × (phút ÷ 60 × chi phí giờ); biên = 1 − chi phí ÷ doanh thu.

| Mức | % duyệt | Chi phí mỗi việc | Biên lợi nhuận |
|---|---|---|---|
| Mức 0 | 100% | 1.700 | 43% |
| Mức 1 | 100% | 1.700 | 43% |
| Mức 2 | 25% | 575 | 81% |
| Mức 3 | 10% | 350 | 88% |

- Kết luận từ bảng C: Ở Mức 0 và Mức 1 (duyệt 100%), chi phí mỗi lượt là 1.700 đồng và biên giá trị chỉ đạt 43%, chưa đủ hiệu quả vận hành lâu dài (ngưỡng cần đạt ≥ 70%). Biên vượt lên 81% (chi phí 575 đồng/lượt) kể từ Mức 2 và 88% ở Mức 3; vì vậy Mức 0–1 phải giữ ngắn trong 60 ngày để thu đủ bằng chứng cổng, còn Mức 2 là đích vận hành chính.
