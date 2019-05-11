1. Điểm mạnh và điểm yêu khi dùng Stripe để thanh toán 

1.1. Điểm yếu 
- Người dùng phải nhập thông tin credit card vào form, điều này dẫn đến việc web site của chúng ta có thể lưu được thông tin đó và người dùng sẽ cảm thấy không an toàn, nếu chúng ta dùng phương thức payment client nhưng cũng không có cách nào chứng minh cho khách hàng về độ an toàn thông tin 

- Nhiều cổng thanh toán có cách thanh toán giống với Stripe. Paypal là cổng thanh toán phổ biến nhưng có tiến trình xử lý thanh toán hoàn toàn khác. Nó được gọi là: vũ khí tao nhã, thanh lịch từ thời đại văn minh. Paypal xử lý vấn đề security bằng cách không gửi trực tiếp thông tin credit card tới server của chúng ta. Stripe dùng ajax và cơ chế token để tách rời credit card inform khởi site của chúng ta, còn Paypal yêu cầu users login và nhập thông tin như một bước trong quá trình thanh toán của họ 

1.2. Điểm mạnh

- Dễ setup