1. Tạo tài khoản
- Tạo 1 business account
- Nhập các thông tin cần thiết như họ tên, business name, địa chỉ, passport, số đt, email 
- Chọn cách accept paypal trong website: chọn option "Thêm button thanh toán tới website"
- Thêm thông tin để tạo button thanh toán
- Sau khi đăng ký tài khoản thành công có thể test thanh toán trong chế độ development trong sendbox , mặc định thì Paypal đã tạo 2 tài khoản test rồi: https://developer.paypal.com/developer/accounts . Một tài khoản cho chủ kinh doanh, 1 tài khoản cho người mua
- Với các tài khoản test này, chúng ta có thể dùng chúng như các nguồn API keys chúng ta cần, cũng như dùng nó để xác thực và test các giao dịch 

```Ruby
test: &default

  # Credentials for REST APIs
  client_id: <%= ENV["PAYPAL_CLIENT_ID"] %>
  client_secret: <%= ENV["PAYPAL_CLIENT_SECRET"] %>

  # Mode can be 'live' or 'sandbox'
  mode: sandbox

development:
  <<: *default

production:
  <<: *default
  mode: live
```

- Để enalbe việc thanh toán thực tế: tạo các button (add_to_cart, checkout_cart ...) link tài khoản ngân hàng vào

- Dùng ngrok để faker server để Paypal có thể gọi call back url :  https://dashboard.ngrok.com/get-started
- Cách thức chạy của Paypal là: Tạo 1 đối tượng PayPalPayment mới sau đó lấy url của đối tượng đó, và đưa user tới paypal theo url đó , user thực hiện authenticate, nếu authenticate thành công, Paypal redirect back url của site đã được config sẵn, site nhận request từ paypal và sẽ thực hiện việc call api để execute việc thanh toán 