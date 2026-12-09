# 5 · Slide lộ trình cho lãnh đạo (ở nhà)

> Điền theo [Nhiệm vụ 5](../docs/08-nhiem-vu-5-va-nop-bai.md). Năm ô theo đúng thứ tự, **mỗi ô tối đa 60 chữ**. Ý trên cùng là tóm tắt của các ý bên dưới: người nghe chỉ kịp nghe câu đầu vẫn biết phải quyết định gì.

## A · Năm ô của slide

| Ô | Nội dung |
|---|---|
| 1. Kết luận | Đưa trợ lý đặt vé đạt hỗ trợ có duyệt ở Mức 1 (biên 43%) vào ngày 60 để thu dữ liệu thật, lấy quyết định nâng lên Mức 2 (biên 81%) vào ngày 90 với điều kiện giữ 0 lỗi khẳng định sai vé. |
| 2. Ba việc chính | Bây giờ (giao ngày 60): sửa JSON v3, gom ≥ 500 ca hold-out, che PII/Luật AI và chạy hàng duyệt Mức 1 · Tiếp theo (quyết ngày 90): thử tự hỏi bổ sung ở Mức 2 · Sau này: xét khóa chỗ qua API khi kho vé đồng bộ thực. |
| 3. Cần gì | Tổng đài viên rà bản nháp 100% ở Mức 1 (~2 phút/lượt, 1.700 đ/lượt so với 3.000 đ tiết kiệm), Trưởng nhóm chạy eval ≥ 500 ca ẩn danh, kỹ sư khóa JSON Schema và người phụ trách chốt hồ sơ Điều 9–11 Luật AI 134/2025/QH15. |
| 4. Rủi ro lớn nhất | AI tự khẳng định 'đã giữ vé' hoặc làm chậm tổng đài (biên dưới 45%). Kiểm sớm bằng kiểm 500 tin thật (cận trên < 0,6%), công tắc tắt khẩn cấp và buộc dừng vào ngày 60 nếu gửi nguyên < 50%. |
| 5. Khi nào xem lại | Xem lại định kỳ ngày 30 (chốt v3/bộ đề), ngày 60 (nghiệm thu hoặc dừng Mức 1) và ngày 90 (quyết mở Mức 2); cộng rà lại bộ đề ngay khi đổi mô hình, đổi giá hoặc có quy định mới. |

## B · Slide

- Link hoặc file slide: [slide-lanh-dao.pdf](slide-lanh-dao.pdf)

## C · Tập trả lời hai câu hỏi của lãnh đạo

| Câu hỏi | Câu trả lời của tôi |
|---|---|
| Bao giờ xong? | Tầng Bây giờ giao Mức 1 ở hàng duyệt tổng đài vào ngày 60. Tầng Tiếp theo (Mức 2 tự hỏi rõ) ra quyết định vào ngày 90 dựa trên tỷ lệ sửa < 5% và 0 lỗi critical. Tầng Sau này (giữ chỗ API) chưa chốt ngày, chỉ mở khi kho vé đồng bộ thời gian thực và Mức 2 chạy ổn định. |
| Nếu sai thì sao? | Nếu tỷ lệ gửi nguyên bản nháp dưới 50%, thời gian duyệt vượt 2,5 phút hoặc có critical ở ngày 60 thì dừng mở rộng và thu gọn về hỏi lịch cố định. Luôn báo trước tại mốc ngày 30; ở quy mô 500 tin thử nghiệm mức chi tối đa khoảng 850 nghìn đồng cho toàn đợt. |
