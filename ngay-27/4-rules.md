# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

Bài A · Keeply (B2C). Phản xạ sai hay gặp của B2C khi đèn đỏ là **đổ thêm quảng cáo**; ba luật dưới cấm thẳng phản xạ đó. L1 và O1 chưa có luật vì ngưỡng là TỰ ĐO, chưa có mốc: viết luật cho một con số chưa có là viết điều ước.

## Luật 1 · L2 giữ chân tuần 4 ⏹
- NẾU: L2 < 91,6%
- TRONG: 2 cohort tuần liên tiếp
- VÀ: mỗi cohort có ≥ 100 người trả tiền lần đầu (dưới 100 người, 1 người bỏ dùng đã làm lệch 1 điểm %)
- THÌ: đóng băng ngân sách quảng cáo ở mức tuần trước (không tăng thêm đồng nào); trong tuần gọi cho 15 người trả tiền đã bỏ dùng ở tuần 4 để hỏi cuộc họp gần nhất họ không ghi là cuộc nào và vì sao; viết 1 trang lý do bỏ dùng trước thứ Sáu.
- KHÔNG THÌ: không tăng ngân sách quảng cáo để bù số người trả tiền mới, và không tặng tháng miễn phí cho người đã bỏ dùng để giữ số thuê bao.

## Luật 2 · L3 tỷ lệ dùng nặng ⏹
- NẾU: L3 > 19,5%
- TRONG: 2 tuần liên tiếp
- VÀ: có ≥ 200 người trả tiền đang hoạt động
- THÌ: dừng cho phép ghi không giới hạn ở gói 99.000đ: đặt trần 15 giờ ghi/tháng cho người đăng ký mới từ thứ Hai tới; tách gói Pro không giới hạn cho người vượt trần; gửi email báo trước 30 ngày cho người đang dùng nặng.
- KHÔNG THÌ: không tăng giá gói 99.000đ cho mọi người, và không lặng lẽ đổi sang mô hình kém hơn cho toàn bộ người dùng chỉ để kéo chi phí của 20% người dùng nặng.

## Luật 3 · O2 CAC ⏹
- NẾU: O2 > 497.000đ
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần có ≥ 50 người trả tiền mới từ quảng cáo
- THÌ: cắt 30% ngân sách ở kênh quảng cáo có CAC cao nhất ngay thứ Hai; tắt các nhóm quảng cáo có CAC > 600.000đ; chuyển phần tiền cắt về quỹ dự phòng, không chuyển sang kênh khác trong 2 tuần.
- KHÔNG THÌ: không tăng ngân sách với lý do "chạy lớn hơn thì CAC sẽ giảm", và không giảm giá gói để kéo tỷ lệ chuyển đổi.

## Luật 4 · O3 chi phí AI trung bình
- NẾU: O3 > 39.000đ/người trả tiền/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: hoá đơn nhà cung cấp mô hình khớp log token trong khoảng ±5%
- THÌ: chuyển phần tóm tắt cuộc họp dài > 60 phút sang mô hình rẻ hơn theo 2 bước (tóm tắt từng đoạn rồi gộp); bật bộ nhớ đệm cho phần nhận giọng nói ghi lại; chạy thử A/B chất lượng trên 50 biên bản trước khi bật cho tất cả.
- KHÔNG THÌ: không cắt gói miễn phí và không hạ chất lượng cho người trả tiền khi chưa có kết quả A/B; không đổ lỗi cho "khách dùng nhiều" mà không đọc log.

## Luật 5 · G1 rời bỏ tháng ⏹
- NẾU: G1 > 8,4%
- TRONG: 2 tháng liên tiếp
- VÀ: mỗi tháng có ≥ 300 thuê bao trả tiền đầu tháng
- THÌ: dừng toàn bộ quảng cáo trả tiền cho tới khi L2 xanh 2 cohort liền; chuyển 1 kỹ sư sang sửa đúng 2 lý do huỷ hàng đầu trong khảo sát huỷ gói.
- KHÔNG THÌ: không chạy khuyến mãi giảm giá để giữ chân, và không tăng quảng cáo để số thuê bao trông vẫn tăng.

## Guardrail

- Khi đẩy O3 xuống (Luật 4: đổi mô hình rẻ hơn) hoặc đặt trần giờ ghi (Luật 2), L2 không được giảm quá 2 điểm phần trăm so với 2 cohort trước thay đổi và G1 không được vượt 5,6%; vượt thì thay đổi đó không tính là thắng và phải quay lại cấu hình cũ.
- Khi đẩy O1 (chuyển đổi miễn phí → trả tiền) bằng khuyến mãi hay chặn gói miễn phí, tỷ lệ huỷ trong tháng đầu của cohort đó không được cao hơn G1 xanh 5,6%; người mua vội rời sớm thì chuyển đổi đó không tính.
