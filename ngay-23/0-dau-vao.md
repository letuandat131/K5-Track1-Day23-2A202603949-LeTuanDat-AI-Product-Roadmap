# 0 · Đầu vào, mục tiêu và chỉ số

> Điền theo [Nhiệm vụ 0](../docs/03-nhiem-vu-0-dau-vao.md). Có thì tận dụng, chưa có thì ghi việc cần làm. Cả hai lối đều đủ điểm; dùng số thật từ buổi trước được cộng điểm thưởng.

## A · Nhóm đã có gì

Cột "Có / Chưa" ghi đúng một chữ: `Có` hoặc `Chưa`.

| # | Đầu vào | Có / Chưa | Nếu có: tên file, link hoặc con số dùng lại | Dùng ở đâu, hoặc việc cần làm nếu chưa có |
|---|---|---|---|---|
| 1 | Kinh tế sản phẩm (CS9): chi phí mỗi việc, biên lợi nhuận, kịch bản, điều kiện dừng | Chưa | — | Chưa có CS9 cho bài toán đặt vé xe; lập ước lượng chi phí và giá trị tiết kiệm mỗi hội thoại ở NV3 và đo lại khi chạy thử (Việc 4 & 6). |
| 2 | Tài liệu yêu cầu sản phẩm, ghi chép phỏng vấn khách | Có | [Đặc tả trợ lý đặt vé v1 (`ngay-21/1-task.md`)](https://github.com/letuandat131/K5-Track1-Day21-2A202603949-LeTuanDat/blob/main/ngay-21/1-task.md): 8 trường trích xuất, 4 chiều tuyến cố định, 6 ca biên | Dùng để khoanh phạm vi kỹ thuật ở Việc 1 và bổ sung phỏng vấn 3–5 tổng đài viên trực ca trước khi chạy thử nghiệm. |
| 3 | Bộ bằng chứng: kết quả đánh giá, danh sách rủi ro, báo cáo chạy thử | Có | [Báo cáo so sánh v1–v2 (`ngay-21/5-decision.md`)](https://github.com/letuandat131/K5-Track1-Day21-2A202603949-LeTuanDat/blob/main/ngay-21/5-decision.md): v2 đạt `case_pass 33,3%` (`8/24`), `All-8 Exact Match 62,5%` (`15/24`), `critical = 0` (`A06` giảm từ `1 → 0`), quyết định `Iterate` | Làm số mốc xuất phát cho Việc 1 và cổng lên Mức 1; cần gỡ nốt 8 ca lệch định dạng CSV và hiệu chỉnh Judge từ kết quả v2. |
| 4 | Bộ đề chuẩn, báo cáo đánh giá, cổng phát hành | Có | [Dataset v1.1 26 ca (`2-dataset.csv`)](https://github.com/letuandat131/K5-Track1-Day21-2A202603949-LeTuanDat/blob/main/ngay-21/2-dataset.csv) và [Quality Bar (`3-rubric.md`)](https://github.com/letuandat131/K5-Track1-Day21-2A202603949-LeTuanDat/blob/main/ngay-21/3-rubric.md): mục tiêu `case_pass ≥ 80%`, `All-8 ≥ 85%`, `critical = 0` | Bộ đề hiện có 26 ca giả lập, chưa đủ cỡ mẫu xét cổng; dùng làm hạt nhân cho Việc 2 mở rộng lên `≥ 500` ca ẩn danh giữ riêng. |
| 5 | Kế hoạch tuân thủ: phân loại rủi ro, dữ liệu cá nhân | Chưa | — | Hoàn tất trước khi mở pilot (Việc 3): dán nhãn tương tác AI (Điều 11), phân loại rủi ro (Điều 9 Luật AI `134/2025/QH15`) và che SĐT trong log. |
| 6 | Bảng theo dõi chỉ số, luật xử lý ngày 30/60/90 | Chưa | — | Dựng bảng theo dõi hàng duyệt, chi phí đơn vị thực tế và gắn quy tắc xử lý ngày 30/60/90 ngay trong giai đoạn đầu (Việc 4). |

## B · Mục tiêu và chỉ số

- Chỉ số Sao Bắc Đẩu: Số lượt khách hỏi đặt vé nhận được thông tin xác nhận tuyến–giờ–số chỗ hợp lệ trong vòng 5 phút từ tin nhắn mở đầu (lượt phản hồi đạt chuẩn mỗi tuần).
- Chỉ số đầu vào 1: Tỷ lệ `All-8 Exact Match` và `case_pass` trên bộ đề hold-out khóa phiên bản trước mỗi lần phát hành (`% / lần đánh giá`).
- Chỉ số đầu vào 2: Tỷ lệ bản nháp AI tạo ra được tổng đài viên bấm gửi mà không cần sửa trường dữ liệu hoặc viết lại nội dung (`% / tuần`).
- Chỉ số đầu vào 3: Thời gian trung vị tổng đài viên xử lý trọn một yêu cầu đặt vé qua hàng duyệt AI (`phút / lượt, đo hằng tuần`).
