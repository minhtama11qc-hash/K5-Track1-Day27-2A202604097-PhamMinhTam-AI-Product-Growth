# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

Công cụ: Claude Code (Claude Opus) chạy trong repo. Khai thật: AI soạn bản nháp đầu của cả 5 file theo yêu cầu của tôi; tôi đọc lại, kiểm số và quyết từng chỗ dưới đây.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A · Keeply, chốt B2C | AI đề xuất, tôi quyết | Đối chiếu ba câu hỏi: người trả tiền = người dùng, không có trung gian, chạm trực tiếp qua app |
| Bảng bộ chỉ số Trạm 1 | AI soạn | Repo không có slide deck nên bảng là thực đơn B2C chuẩn; tôi phải đối chiếu lại với slide "Bộ chỉ số" trên LMS |
| Chọn 8 chỉ số, phân tầng | AI soạn, tôi quyết | Từ chối NPS và DAU: NPS không viết được cột `predicts`; DAU sai nhịp dùng tự nhiên (họp theo tuần, không theo ngày) |
| Ngưỡng TỰ TÍNH G1, O3, O2, L3, G2, L2 | AI tính, tôi kiểm | Chạy lại bằng Python: 71.000 = 99.000 − 28.000; 1.260.000 ÷ 71.000 ≈ 17,75 → 5,63%; 420.000 ÷ 6 = 70.000 → 29.000đ; (29.000 − 21.667) ÷ 63.333 ≈ 11,58%; 7 × 71.000 = 497.000. Tính LTV trên lãi gộp, không trên doanh thu |
| Nguồn NGÀNH | AI đề xuất để trống | Từ chối dùng số benchmark nhớ từ ngoài vì không phải số của deck Day 27 và không có ngày kiểm tra; L1, O1 để TỰ ĐO |
| Đỏ của L3 | AI đề xuất, tôi giữ | Đỏ cùng mức O3 (p ≈ 27,4%) thì đèn sớm bật cùng lúc với O3; chọn nửa đường 34.000đ → 19,5% để L3 báo trước |
| Commit ngưỡng trước khi mở Khối 2 | AI làm theo thứ tự đề | Commit "Tram 1-4" có trước commit dashboard; `kiem_nop_bai.py` mục "Thứ tự commit" in ✓ |
| Tô màu dashboard | AI soạn, tôi quyết | Khối 2 chỉ có đường giữ chân của mọi người đăng ký: L2 tô ĐỎ có ghi rõ là proxy; 7 chỉ số khác để XÁM thay vì lấy số kế hoạch Khối 1 tô XANH |
| Duyệt toàn bộ bản nháp của AI | Tôi | Đọc lại cả 5 file, README và AI log trước khi nộp; đồng ý với lựa chọn và lập luận trong bản nháp |
| Điểm mù chi phí AI người miễn phí | AI phát hiện khi đọc Khối 2 | Tính lại: 9.000 × 2.500 = 22,5 triệu; 610 × 71.000 ≈ 43,3 triệu → ≈ 52%. Không sửa định nghĩa O3, G2 đã commit; ghi vào "Chưa đo được" |
