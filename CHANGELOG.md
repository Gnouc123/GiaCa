# Nhật ký thay đổi

## v1.7.1
- Giá và lãi suất được nhúng sẵn vào trang lúc đăng nên hiện cùng lúc với trang, không chờ tải dữ liệu.
- Biểu đồ và DCA hiện sau, khi lịch sử giá tải xong; một file lịch sử lỗi chỉ ảnh hưởng biểu đồ của nó.

## v1.7.0
- Thêm ETF FUEVFVND: thẻ giá, biểu đồ 5 năm và mô phỏng DCA.
- Ô lãi suất tiết kiệm trải hết chiều ngang trang.

## v1.6.2
- Vietcap lỗi thì lấy giá E1VFVN30 phiên gần nhất từ 24HMoney và ghép vào lịch sử đã lưu; cả hai nguồn đều lỗi mới báo đỏ.

## v1.6.1
- Nguồn giá lỗi thì GitHub Actions báo đỏ và trang ghi rõ mục nào chưa có giá mới; các nguồn còn lại vẫn cập nhật.
- Không ghi đè dữ liệu cũ khi nguồn trả rỗng hoặc thiếu; Coinbase lỗi thì vẫn giữ lịch sử BTC 5 năm.
- Ngày của DCDS, VESAF là ngày của giá, không phải ngày Fmarket cập nhật.
- Tự thử lại khi mất kết nối hoặc quá giờ.
- DCA tính đúng 12 lần mua mỗi năm (trước là 13 lần cho 1 năm).
