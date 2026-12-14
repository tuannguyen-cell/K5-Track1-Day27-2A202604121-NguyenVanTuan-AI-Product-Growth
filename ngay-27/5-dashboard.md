# Keeply · Họp vận hành tháng đầu

- Sản phẩm: Keeply · biên bản họp AI
- Loại: B2C
- Cập nhật: 14/12/2026 (quy ước ngày 30)
- ĐÈN BẬT TRƯỚC: L1 · Giữ chân tuần kế tiếp · đợt 3 còn 49%, giảm 6 điểm % so với đợt 2 · XÁM vì chưa có mốc

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Giữ chân W1 | 58% → 55% → 49% | chưa có mốc | TỰ ĐO | G1 | XÁM |
| BÁO SỚM | L2 | AI nhóm nặng | Thiếu chi theo tuần | ≤85 / >85–95 / >95 nghìn đ | TỰ TÍNH | O1 | XÁM |
| VẬN HÀNH | O1 | AI trả phí | Thiếu hóa đơn | ≤28 / >28–29 / >29 nghìn đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O2 | CAC quảng cáo | Thiếu chi và đơn | ≤420 / >420–426 / >426 nghìn đ | TỰ TÍNH | G2 | XÁM |
| VẬN HÀNH | O3 | Tải miễn phí | 9.000 ÷ 610 ≈ 14,75 | ≤0,4 / >0,4 và <28,4 / ≥28,4 | TỰ TÍNH | G2 | VÀNG |
| KẾT QUẢ | G1 | Rời trả phí | Thiếu nhóm đầu kỳ | ≤5,55 / >5,55–5,63 / >5,63% | TỰ TÍNH | — | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn | Thiếu chi thực | ≤6 / >6–7 / >7 tháng | TỰ TÍNH | — | XÁM |

[Khối 2](../docs/08-khoi-2-so-thang-dau.md) · Giả định mỗi đợt là nhóm đăng ký tuần và số cuối tháng đại diện hai nhóm tính phí trong tháng. Với đơn giá và CAC [Khối 1](../docs/02-bon-de.md), 420.000 ÷ (71.000 − 2.500 × 9.000/610) ≈ **12,31 tháng** theo kịch bản, chưa có số thực để tô G2.

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU O1 >29.000đ TRONG 1 tháng THÌ dừng tạo lại bản trùng, KHÔNG THÌ cấm mua thêm lượt cài để bù lãi.
2. ⏹ NẾU L2 >95.000đ TRONG 2 tuần liền cùng tháng VÀ ≥10 người nhóm nặng mỗi lần THÌ tắt mặc định sinh nhiều bản, KHÔNG THÌ cấm khóa cả nhóm.
3. ⏹ NẾU G1 >5,63% TRONG 1 tháng VÀ ≥100 thuê bao đầu kỳ THÌ đóng băng tăng chi quảng cáo, phỏng vấn 5 khách, KHÔNG THÌ cấm giảm giá đại trà.
4. ⏹ NẾU O2 >426.000đ TRONG 1 tháng VÀ ≥30 khách mới hoặc chi ≥426.000đ với 0 đơn THÌ dừng nhóm đắt nhất, KHÔNG THÌ cấm tính khách tự nhiên.
5. NẾU O3 >0,4 TRONG 1 tháng THÌ thử nhắc nâng cấp sau cuộc họp thứ ba với 50% nhóm đủ điều kiện, KHÔNG THÌ cấm tặng thêm lượt.

- GUARDRAIL: Giảm L2 chỉ được nhân rộng khi G1 nhóm thử ≤5,63%/tháng và không cao hơn đối chứng, vi phạm thì hoàn tác.
- LUẬT CHẠY ĐẦU TIÊN: Luật 5 vì O3 tháng đầu ≈14,75 >0,4, đã chạm mức vàng cần can thiệp. Luật 1–4 thiếu dữ liệu thực.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | Giữ chân W1 đợt 3 | ≥55% như đợt 2 | Bảng W1 Khối 2, thực tế 49% | FIX · rút ngắn bước tạo biên bản thứ hai |
| Ngày 60 | O3 tháng thứ hai | ≤0,4 | Báo cáo tài khoản theo gói đã khử trùng | PIVOT · chuyển sang thử có hạn cho khách mới |
| Ngày 90 | G2 tháng thứ ba | ≤6 tháng | Bảng đối soát chi quảng cáo, hóa đơn AI và thuê bao | KILL · dừng thu hút khách trả phí qua quảng cáo cho gói này |

- KILL CRITERIA: Ngày 12/02/2027, nếu G2 tháng thứ ba vượt 6 tháng thì dừng mua quảng cáo cho gói 99.000đ.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · mốc W1 | Ghép đăng ký và biên bản hai nhóm tuần mới | 04/01/2027 |
| L2 · nhóm nặng | Phút và chi theo tài khoản qua hai kỳ tuần | 28/12/2026 |
| O1 · AI trả phí | Ghép hóa đơn AI tháng đầu với gói | 17/12/2026 |
| O2 · CAC | Ghép chi chiến dịch và đơn mới | 18/12/2026 |
| G1 · rời gói | Theo dõi 610 thuê bao tới cuối kỳ tiếp | 13/01/2027 |
| G2 · hoàn vốn | Đối soát O1–O3 và chi miễn phí thực tế | 19/12/2026 |
