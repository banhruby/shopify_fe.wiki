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
# Tạo ứng dụng
Để tạo 1 shopify app với App Bridge chúng ta làm theo các bước sau
1. Tạo ứng dụng

```
shopify app create node
cd <APP_NAME>
shopify app tunnel auth <token ngrok>
shopify app serve
```
2. Thêm product

`shopify populate products`

# GraphQL

GraphQL là công nghệ giúp gửi request api mà có thể xác định bao response bao gồm những trường nào(thay vì phụ thuộc vào định nghĩa trả về những trường nào như REST API)

ví dụ:

```
{
  products(first: 1) {
    edges {
      node {
        title
      }
    }
  }
}

```

Response sẽ như sau:

```
{
  "data": {
    "products": {
      "edges": [
        {
          "node": {
            "title": "Hiking backpack"
          }
        }
      ]
    }
  },
  "extensions": {
    "cost": {
      "requestedQueryCost": 3,
      "actualQueryCost": 3,
      "throttleStatus": {
        "maximumAvailable": 1000,
        "currentlyAvailable": 997,
        "restoreRate": 50
      }
    }
  }
}
```

# Shopify Polaris

Là hệ thống thiết kế các component làm việc cùng nhau để xây dựng UI cho app quản lý bán hàng cho người bán của Shopify

[Shopify Polaris example](https://polaris.shopify.com/components/structure/app-provider#all-examples)

# Add Shopify Polaris vào app của mình

vào pages/index.js

```
import React, { useState } from 'react';
import { Page, Layout, EmptyState } from "@shopify/polaris";

const img = "https://cdn.shopify.com/s/files/1/0757/9955/files/empty-state.svg";

const Index = () => {
  // 後ほど使用する
  const [open, setOpen] = useState(false)

  return (
    <Page>
      <Layout>
        <EmptyState // Empty state component
          heading="Discount your products temporarily"
          action={{
            content: "Select products",
            onAction: () => setOpen(true)
          }}
          image={img}
        >
          <p>Select products to change their price temporarily.</p>
        </EmptyState>
      </Layout>
    </Page>
  )
}

export default Index;

```

