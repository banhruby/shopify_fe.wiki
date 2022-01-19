Welcome to the shopify_fe wiki!
# Shopify CLI
Shopify CLI là 1 tool giúp tương tác với shopify trên máy local ví dụ như login, logout vào store, tạo shopify app, tạo, xoá products
cài đăt: `gem install shopify-cli`
Một số lệnh ví dụ: 
đăng nhập store `shopify login`
khởi động app trên local `shopify app serve`
# Ngrok
Ngrok là 1 tool giúp access vào localhost từ bên ngoài internet. Trong app này thì shopify store cần tương tác với shopify app trên local
[Ngrok](https://dashboard.ngrok.com/get-started/setup)

# Shopify App Bridge
App Bridge là một thư viện JavaScript. Shopify App Bridge cho phép bạn nhúng ứng dụng của mình trực tiếp vào bên trong ứng dụng Shopify và tùy chỉnh các phần tử Shopify UI. App Bridge cung cấp các Action và Component, dev sẽ thêm vào app của mình, tuỳ biến thêm logic.

[enable app-bridge](https://shopify.dev/apps/tools/app-bridge/getting-started)

Để tạo 1 shopify app với App Bridge chúng ta làm theo các bước sau
1. Tạo ứng dụng

```
shopify app create node
cd <APP_NAME>
shopify app tunnel auth <token ngrok>
shopify app serve
```
