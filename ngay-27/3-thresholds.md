# Keeply · Ngưỡng trước tháng đầu

Nguồn duy nhất cho kinh tế đơn vị là [Khối 1 bài A](../docs/02-bon-de.md). Không dùng benchmark ngành khi chưa có slide. Đơn vị tiền là đồng. So sánh trước khi làm tròn. Mẫu số bằng 0 thì để xám, riêng chi quảng cáo dương mà không có khách mới thì CAC vô hạn.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Giữ chân tuần kế tiếp | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 04/01/2027 | Cần quan sát hai nhóm đăng ký đủ tuần kế tiếp vì lịch họp thay đổi theo tuần. |
| L2 | AI nhóm dùng nặng | ≤85.000đ | >85.000 đến 95.000đ | >95.000đ | TỰ TÍNH: xem phép tính L2 | Nhóm này có thể tiêu hết dư địa hoàn vốn trước khi chốt hóa đơn tháng. |
| O1 | AI bình quân trả phí | ≤28.000đ | >28.000 đến 29.000đ | >29.000đ | TỰ TÍNH: xem phép tính O1 | Trên trần này ngay cả khách trả tiền riêng lẻ cũng hoàn vốn muộn. |
| O2 | CAC quảng cáo | ≤420.000đ | >420.000 đến 426.000đ | >426.000đ | TỰ TÍNH: xem phép tính O2 | Sáu tháng lãi gộp trực tiếp chỉ bù tối đa 426.000đ. |
| O3 | Tải miễn phí | ≤0,4 | >0,4 và <28,4 | ≥28,4 | TỰ TÍNH: xem phép tính O3 | Vàng đã trượt hoàn vốn, đỏ mất toàn bộ đóng góp để trả CAC. |
| G1 | Rời bỏ trả phí | ≤5,55% | >5,55% đến 5,63% | >5,63% | TỰ TÍNH: xem phép tính G1 | Xanh bảo vệ LTV/CAC ở mức đóng góp tối thiểu để hoàn vốn đúng hạn. |
| G2 | Hoàn vốn có trợ giá | ≤6 tháng | >6 đến 7 tháng | >7 tháng | TỰ TÍNH: xem phép tính G2 | Một kỳ thu phí bổ sung là thời gian khắc phục tối đa đề xuất. |

L2 và O1 tính theo người mỗi tháng, O2 theo khách mới, O3 theo người miễn phí/người trả phí, G1 theo tháng. Đếm mỗi tài khoản một lần mỗi tháng, ưu tiên trả phí nếu từng có quyền trả phí trong tháng. Phân bổ toàn bộ chi AI của tài khoản cho nhóm đã xếp. Kỳ chưa đủ tháng chỉ là dự báo theo tốc độ hiện tại.

L1 dùng hai nhóm đăng ký tuần 14 và 21/12. Sau khi đủ dữ liệu, lấy tỷ lệ thấp hơn làm sàn cảnh báo và tỷ lệ cao hơn làm mốc xanh tạm thời. Kiểm tra thêm theo nguồn khách vì người dùng miễn phí quay lại chưa chắc sẽ gia hạn.

## Phép tính TỰ TÍNH

Mỗi phép thử thay một biến và giữ các biến khác ở mức Khối 1. L2, O1, O2 xét riêng gói trả phí. G2 kiểm tra tổng hợp cả trợ giá, tránh tiêu cùng khoản dư nhiều lần.

### O1

- Lãi gộp trực tiếp = 99.000 − 28.000 = 71.000đ/tháng tại mốc xanh.
- Cần thu hồi mỗi tháng = 420.000 ÷ 6 = 70.000đ.
- Trần chi AI = 99.000 − 70.000 = 29.000đ.

### L2

- Mốc xanh nhóm nặng = 85.000đ theo Khối 1. Phần chi của 90% còn lại tính trên toàn bộ khách = 28.000 − 0,1 × 85.000 = 19.500đ.
- Trần nhóm nặng = (29.000 − 19.500) ÷ 0,1 = 95.000đ nếu cơ cấu không đổi. Với mẫu nhỏ làm tròn số người, kiểm tra lại O1.

### O2

- Mốc xanh = CAC kế hoạch = 420.000đ.
- CAC tối đa = 6 × 71.000 = 426.000đ.

### O3

- Ngân sách miễn phí mỗi khách trả tiền = 71.000 − 70.000 = 1.000đ.
- Tải tối đa để đạt 6 tháng = 1.000 ÷ 2.500 = 0,4.
- Điểm hết đóng góp = 71.000 ÷ 2.500 = 28,4.

### G1

- LTV cần thiết = 3 × 420.000 = 1.260.000đ. Giả định xác suất rời bỏ tháng ổn định, LTV = đóng góp tháng ÷ tỷ lệ rời bỏ.
- Với trợ giá trong ngân sách, cần 1.260.000 ÷ 70.000 = 18 tháng. Trần xanh = 1 ÷ 18 ≈ 5,5556%.
- Trước trợ giá, trần = 71.000 ÷ 1.260.000 ≈ 5,6349%. Cắt xuống hai chữ số thập phân cho cả hai ngưỡng để cảnh báo sớm. Nếu trợ giá vượt ngân sách thì cần tính lại LTV thực tế.

### G2

- Mục tiêu Khối 1 = 6 tháng, tương ứng 420.000 ÷ 6 = 70.000đ/tháng.
- Đề xuất cho phép sửa trong một kỳ tháng, 6 + 1 = 7 tháng, tương ứng 420.000 ÷ 7 = 60.000đ/tháng. Đây là thời gian hoàn vốn đơn giản, chưa điều chỉnh rời bỏ.
