# 1–2 · Danh sách việc theo giả thuyết và chấm điểm ưu tiên

> Bảng 1 theo [Nhiệm vụ 1](../docs/04-nhiem-vu-1-gia-thuyet.md), bảng 2 theo [Nhiệm vụ 2](../docs/05-nhiem-vu-2-uu-tien.md). Ít nhất **5 việc**; tối đa 10. Việc không dùng thì để trống cả dòng ở hai bảng. Không xuống dòng và không dùng dấu `|` trong ô.

## Bảng 1 · Giả thuyết (Nhiệm vụ 1)

Mẫu câu: *Ta tin rằng [làm X] cho [ai] sẽ [đạt kết quả Y]. Ta biết mình đúng khi [chỉ số] đạt [ngưỡng] trước [ngày].*

| # | Việc, cho ai | Kết quả muốn đạt | Giả thuyết: Ta tin rằng … sẽ … | Chỉ số, ngưỡng, ngày kiểm chứng |
|---|---|---|---|---|
| 1 | Chuyển đầu ra sang JSON Schema chặt và hiệu chỉnh prompt Giám khảo (`v3`) cho hệ thống trợ lý đặt vé | Xóa sạch lỗi lệch cột CSV (8 ca ở v2) và lỗi Judge chấm sai 6 ca tiếp nhận hợp lệ | Ta tin rằng ép định dạng JSON có kiểm schema kết hợp sửa lại luật Giám khảo sẽ đẩy `case_pass` từ mức 33,3% của v2 vượt ngưỡng phát hành an toàn | `All-8 Exact Match ≥ 90%`, `case_pass ≥ 85%` và `0` lỗi critical trên 24 ca v2 + 50 ca mới trước ngày 30 |
| 2 | Mở rộng bộ đề kiểm thử từ 26 ca giả lập lên ≥ 500 ca ẩn danh có tập hold-out riêng cho đội sản phẩm | Đủ cỡ mẫu thống kê theo Quy tắc số 3 (cận trên lỗi < 0,6%) để xét cổng lên Mức 1 và Mức 2 | Ta tin rằng xây dựng tập ≥ 500 ca ẩn danh đa dạng ca mơ hồ và thao túng sẽ chặn rò rỉ điểm ảo trước khi đưa vào vận hành | Có đủ ≥ 500 ca (2 người gán nhãn khớp ≥ 92% trên 100 ca mẫu) trước ngày 45 |
| 3 | Chuẩn hóa tuân thủ: che ẩn SĐT trong log, gắn nhãn AI (Điều 11) và hồ sơ rủi ro (Điều 9 Luật AI 134/2025/QH15) cho nhà xe | Bảo vệ dữ liệu khách hàng và đủ điều kiện pháp lý trước khi tăng quyền tự động | Ta tin rằng che SĐT trước khi lưu log và khóa hồ sơ phân loại rủi ro sớm sẽ loại trừ rủi ro pháp lý khi thử nghiệm với tin nhắn thật | 100% log che PII và hồ sơ Điều 9 + Điều 11 được phê duyệt trước ngày 45 |
| 4 | Dựng hàng duyệt tổng đài viên kèm nút gắn cờ, công tắc ngắt khẩn cấp và bảng log đo chỉ số + chi phí đơn vị | Giúp tổng đài viên xử lý nhanh ca đúng, tập trung sửa ca khó và đo được biên thực tế ngày 30/60/90 | Ta tin rằng gom bản nháp kèm cờ cảnh báo vào một màn hình duyệt cho tổng đài viên sẽ cắt giảm thao tác gõ tay mà không lọt lỗi critical | Tỷ lệ gửi nguyên bản nháp ≥ 75%, thời gian duyệt trung vị ≤ 2 phút/ca và bảng log chạy đủ số trước ngày 60 |
| 5 | Dùng năng lực mô hình nền cho chuẩn hóa tiếng Việt teencode/viết tắt (`hn`, `sp`, không dấu) và phân loại 4 intent | Tránh tốn công tự huấn luyện mô hình NLP riêng cho bài toán mà LLM đã giải quyết tốt | Ta tin rằng sử dụng trực tiếp API mô hình nền thay vì tự dựng bộ chuẩn hóa từ điển riêng sẽ rút ngắn thời gian dựng hệ thống mà vẫn giữ chính xác | Độ chính xác `intent ≥ 95%` trên bộ đề khóa trước ngày 30 (không phát sinh chi phí bảo trì riêng) |
| 6 | Bật chế độ tự gửi câu hỏi bổ sung tối đa 2 lượt cho ca đặt vé thiếu thông tin và hỏi lịch 4 tuyến cố định (lên Mức 2) | Giảm mạnh tỷ lệ tổng đài viên phải duyệt mọi lượt tin nhắn (từ 100% xuống ~25%) để biên đạt trên 80% | Ta tin rằng cho phép AI tự phản hồi khung câu hỏi an toàn sẽ nâng biên mỗi lượt từ 43% lên ≥ 80% mà không gây khiếu nại vé | Tỷ lệ bản nháp phải sửa < 5% trên ≥ 500 hội thoại song song và `0` critical trước ngày 150 |
| 7 | Tích hợp API tồn chỗ thời gian thực và thử giữ chỗ có kiểm soát đối soát (tiến tới Mức 3) | Khóa giữ ghế tự động khi hệ thống kho vé xác nhận còn chỗ, chỉ đẩy ngoại lệ cho trưởng ca | Ta tin rằng đối chiếu tồn chỗ theo thời gian thực qua API có khóa giao dịch sẽ cho phép giữ vé tự động an toàn ở các tuyến cố định | Sai lệch tồn kho = 0% khi chạy đối soát ảo 2 tuần và `0` critical trên ≥ 3.000 lượt (chưa ấn định ngày giao) |
| 8 | Bổ sung trợ lý tư vấn địa điểm ăn chơi, du lịch tại Sa Pa và Đà Nẵng trong khung chat đặt vé | Tăng tương tác ngoài giờ xe chạy cho khách hàng | Ta tin rằng gợi ý du lịch ngoài luồng đặt vé sẽ tăng độ hài lòng nhưng làm loãng luồng chính và tăng nguy cơ sai phạm vi | Không triển khai; tỷ lệ câu hỏi đặt vé giữ nguyên trên 95% và rà soát lại nhu cầu trước ngày 180 |

## Bảng 2 · Chấm điểm ưu tiên (Nhiệm vụ 2)

Cột **Điểm** và **Hạng** để trống: chạy `python3 scripts/tinh_diem.py --ghi` để script điền. Cột **Chọn** ghi một trong: `Tự làm`, `Mua`, `Chờ`, `Không làm`. Chọn `Chờ` thì cột Lý do phải có ngày xem lại.

| # | Độ phủ (1–5) | Tác động (1–5) | Tự tin (0,5 / 0,8 / 1) | Công sức (1–5) | Sẵn sàng dữ liệu (0–1) | Sẵn sàng đánh giá (0–1) | Rủi ro bị nuốt (0–1) | Điểm | Hạng | Chọn | Lý do |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 5 | 5 | 1 | 1 | 0,9 | 0,9 | 0,1 | 22,56 | 1 | Tự làm | Gỡ thẳng 2 nút thắt của báo cáo v2 (`ngay-21/5-decision.md`), dữ liệu và rubric đã sẵn sàng để đẩy vượt ngưỡng 80% ngay tuần đầu. |
| 2 | 5 | 4 | 0,8 | 2 | 0,7 | 0,8 | 0,1 | 6,65 | 2 | Tự làm | Bộ đề 26 ca chưa đủ tin cậy để mở Mức 1; tập ≥ 500 ca ẩn danh là tài sản nghiệp vụ riêng không thể mua ngoài. |
| 3 | 5 | 4 | 0,8 | 2 | 0,6 | 0,6 | 0,1 | 6,08 | 3 | Tự làm | Điều kiện bắt buộc của Luật AI 134/2025/QH15 trước khi thử tin thật và trước khi xét tự động Mức 2. |
| 4 | 4 | 4 | 0,8 | 2 | 0,7 | 0,6 | 0,2 | 4,75 | 4 | Tự làm | Tạo màn hình vận hành Mức 1 và thu dữ liệu đo lường thật cho bài toán kinh tế đơn vị còn thiếu ở NV0. |
| 5 | 4 | 3 | 0,8 | 2 | 0,8 | 0,8 | 0,9 | 2,38 | 5 | Mua | Mô hình nền mới liên tục cải thiện đọc tiếng Việt không dấu và ý định ngắn; rủi ro bị nuốt 0,9 nên gọi sẵn qua API thay vì tự xây. |
| 6 | 4 | 5 | 0,5 | 3 | 0,5 | 0,6 | 0,3 | 2,20 | 6 | Chờ | Chờ xem lại vào ngày 90 sau khi Mức 1 chạy đủ ≥ 500 hội thoại thực tế và giữ `0` lỗi critical. |
| 7 | 4 | 5 | 0,5 | 5 | 0,2 | 0,3 | 0,2 | 1,13 | 7 | Chờ | Chờ xem lại vào tháng 6 khi Mức 2 ổn định và nhà xe nâng cấp xong API khóa chỗ thời gian thực. |
| 8 | 2 | 1 | 0,5 | 3 | 0,2 | 0,2 | 0,9 | 0,11 | 8 | Không làm | Độ phủ và tác động tới doanh số đặt vé quá thấp, dễ bị mô hình phổ thông thay thế và gây loãng luồng tổng đài. |
| 9 | | | | | | | | | | | |
| 10 | | | | | | | | | | | |

- Vì sao việc hạng 1 đứng đầu: Việc 1 có Độ phủ 5, Tác động 5, Tự tin 1 và Công sức chỉ 1 (nhân sẵn sàng dữ liệu/đánh giá 0,9 từ Day 21, rủi ro bị nuốt 0,1 vì gắn chặt đặc tả lịch tuyến nhà xe) nên đạt hiệu suất cao nhất để gỡ ngay các ca lỗi format và chấm nhầm của bản v2.
