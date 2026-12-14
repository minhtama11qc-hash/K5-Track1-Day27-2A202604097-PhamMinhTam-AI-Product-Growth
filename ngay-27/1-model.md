# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

Bài chọn: **A · Keeply** (app AI nghe cuộc họp và viết biên bản cho cá nhân).

## Ba câu hỏi

- Ai trả tiền: chính người dùng cá nhân, tự bấm thanh toán gói 99.000đ/tháng trên app (cổng thanh toán / app store); không có doanh nghiệp nào ký hợp đồng, không có đối tác chia doanh thu.
- Ai dùng: cũng chính người đó: tự cài app, tự bật ghi âm cuộc họp của mình và tự đọc biên bản; người trả tiền và người dùng là một.
- Chạm người dùng cuối: Không có trung gian: Keeply có tài khoản, email, dữ liệu sự kiện trong app và thương hiệu đứng trực tiếp trước mặt người dùng, nên chạm được họ mọi lúc.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Keeply là B2C vì tiền đến từ từng cá nhân tự trả 99.000đ/tháng, người dùng thật cũng chính là người trả tiền đó, và chúng tôi chạm họ trực tiếp qua app, email và dữ liệu sử dụng của họ mà không qua bên trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Repo không chép slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27, nên bảng dưới là thực đơn chỉ số B2C chuẩn (kích hoạt, giữ chân, chuyển đổi, rời bỏ, CAC, hoàn vốn, LTV/CAC, chi phí AI, lãi gộp); cần đối chiếu lại với slide trên LMS. Trả lời theo vai người vận hành Keeply hôm nay, chưa mở Khối 2.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Kích hoạt 7 ngày (làm xong biên bản cuộc họp thật đầu tiên) | Chưa đo được, làm được trong 2 tuần | Gắn sự kiện `summary_completed` kèm độ dài ghi âm vào bảng sự kiện của app, lọc tài khoản nội bộ |
| Giữ chân tuần 4 của người trả tiền (còn ghi cuộc họp) | Chưa đo được, làm được trong 2 tuần | Có sự kiện ghi âm rồi, cần ghép với bảng thanh toán theo cohort ngày trả tiền; số đầu tiên phải chờ cohort đủ 4 tuần |
| Chuyển đổi miễn phí → trả tiền trong 30 ngày | Đo được hôm nay | Ghép bảng đăng ký tài khoản với cổng thanh toán (ngày trả tiền đầu tiên) |
| Tỷ lệ rời bỏ tháng của người trả tiền | Đo được hôm nay | Cổng thanh toán / app store: số thuê bao huỷ hoặc không gia hạn trong tháng ÷ thuê bao đầu tháng |
| CAC mỗi người trả tiền | Đo được hôm nay | Khối 1 (420.000đ); hằng tuần: chi quảng cáo trên tài khoản quảng cáo ÷ người trả tiền mới từ kênh trả tiền |
| Chi phí AI trung bình mỗi người trả tiền | Đo được hôm nay | Khối 1 (28.000đ/tháng); hằng tuần: hoá đơn nhà cung cấp mô hình + log token theo user_id |
| Tỷ lệ người trả tiền dùng nặng (chi phí AI cao) | Đo được hôm nay | Khối 1 (10% dùng nặng nhất tốn 85.000đ/tháng); log token theo user_id cộng dồn 30 ngày |
| Chi phí AI mỗi người dùng miễn phí | Đo được hôm nay | Khối 1 (2.500đ/tháng); log token lọc theo gói miễn phí |
| Biên lãi gộp trên người trả tiền | Đo được hôm nay | Doanh thu cổng thanh toán − chi phí AI của người trả tiền (hoá đơn nhà cung cấp mô hình) |
| Hoàn vốn CAC (tháng) | Đo được hôm nay | Tính từ CAC ÷ lãi gộp mỗi người trả tiền mỗi tháng (Khối 1) |
| LTV/CAC | Chưa đo được, làm được trong 2 tuần | Cần tỷ lệ rời bỏ ổn định ít nhất 2 tháng; trong 2 tuần chỉ có ước tính từ Khối 1 |
| Hệ số lan truyền (người mới đến từ biên bản được chia sẻ) | Chưa biết cách đo | Link chia sẻ biên bản chưa gắn mã người gửi; người nhận cài app qua store thì mất dấu nguồn |
| Chất lượng biên bản (độ đúng nội dung, hành động) | Chưa biết cách đo | Chưa có bộ chấm khách quan; người dùng sửa biên bản có thể vì văn phong chứ không vì sai |
