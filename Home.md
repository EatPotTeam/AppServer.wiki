Welcome to the AppServer wiki!

# API Design

> * Version: 1.0
> * Status: **Unifinished**

## Common Rules

本API遵循RESTful的原则，有以下基本规则：

* 使用`GET`，`POST`，`PUT`和`DELETE`四种HTTP动词
* 使用HTTP标准状态码表达请求结果
* 使用JSON格式作为数据交换格式
* 因为作为一个API服务器，是没有session这一概念的，所以我们的API请求，部分需要用到`HTTPBasicAuth`作为认证需要

## Common Settings

* Host: `localhost:5000`（有待更新）

## Content

* something(wait for update the catalog)

## Authentication

### HttpBasicAuth认证方式

* 需要提供用户名和密码作为HttpBasicAuth的认证。
* 其中用户名即为User的邮箱，或者为从服务器处得到的一个有时限限制的token
* 而密码为该用户名的用户密码，如果用户名为token，则这里为空。

### 获取已经confirm过的用户的作为登录用的token

#### API

* URI: /api/token

* Method: GET

* HttpBasicAuth: NEED

* Response:

  ````json
  {
    "token": "TNDON343DNFoFD" #这里不止这么长好像
  }
  ````

### 注册新用户

#### API

* URI: /auth/register

* Method: POST

* HttpBasicAuth: NO NEED

* Request:

  ````json
  {
    "email": "leo.lizijie@gmail.com",
    "password": "12234810"
  }
  ````

* Response:

  如果没有请求中没有json：

  ````json
  {
    "error": "register fail!"
  }
  ````

  如果所输入的email已被使用：

  ```json
  {
    "error": "email is used!"
  }
  ```

  注册成功：

  ```json
  {
    "result": "success"
  }
  ```

### 认证用户邮箱

在注册成功后，服务器会自动向用户邮箱发送一封注册邮件，里面会包含一个认证的链接

这部分现在暂时返回的是json，后面会渲染成一个页面，有待增加

#### API

* URI: /confirm/:token

* Method: GET

* HttpBasicAuth: NO NEED

* Response:

  认证成功

  ```json
  {
    "result": "success"
  }
  ```

  认证失败

  ```json
  {
    "error": "The confirmation link is invalid or has expired."
  }
  ```

### 重发认证邮件

当之前的邮件失效了，用户可以申请重新发送一封认证邮件

#### API

* URI: /confirm

* Method: GET

* HttpBasicAuth: NO NEED

* Response:

  ```json
  {
    "result": "success"
  }
  ```

## Order

### 获取当前用户的所有订单

#### API

* URI: /orders

* Method: GET

* HttpBasicAuth: NEED

* Response:

  ```json
  {
    "result": [
      {
        "id": "23232",
        "cinema_name": "华影青宫电影院",
        "movie_name": "美女与野兽",
        "time": "15:00",
        "total_price": "88",
        "status": "True",
        "redeem_code": "123553347689",
        "order_items": [
          {
            "row": 2,
            "col": 4,
          }, 
          {
            "row": 2,
            "col": 5
          }
        ],
        "coupons": [
          {
            "discount_price": 2
          }, 
          {
            "discount_price": 5
          }
        ]
      }
    ]
  }
  ```

> 注：
>
> * 这里的status字段是指明该订单是否已支付，True为已支付，False为待支付。
> * redeem_code为已支付订单的取票码，为12位数字字符串

### 当前用户指定订单

#### API

- URI: /orders/:order_id

- Method: GET

- HttpBasicAuth: NEED

- Response:

  ```json
  {
    "id": "23232",
    "cinema_name": "华影青宫电影院",
    "movie_name": "美女与野兽",
    "time": "15:00",
    "total_price": "88",
    "status": "True",
    "redeem_code": "123553347689",
    "order_items": [
      {
        "row": 2,
        "col": 4,
      }, 
      {
        "row": 2,
        "col": 5
      }
    ],
    "coupons": [
      {
        "discount_price": 2
      }, 
      {
        "discount_price": 5
      }
    ]
  }
  ```

> 注：
>
> - 这里的status字段是指明该订单是否已支付，True为已支付，False为待支付。
> - redeem_code为已支付订单的取票码，为12位数字字符串

### 当前用户提交订单

#### API

* URI: /order

* Method: POST

* HttpBasicAuth: NEED

* Request:

  ```json
  {
    "cinema_name": "华影青宫电影院",
    "movie_name": "美女与野兽",
    "time": "15:00",
    "total_price": "88",
    "order_items": [
      {
        "row": 2,
        "col": 4,
      }, 
      {
        "row": 2,
        "col": 5
      }
    ],
    "coupons": [
      {
        "discount_price": 2
      }, 
      {
        "discount_price": 5
      }
    ]
  }
  ```

* Response:

  创建成功

  ```json
  {
    "result": "success"
  }
  ```

> 注：
>
> * 此处coupons键值可为无或空，但order_items键值不能为空。

### 当前用户指定订单付款

#### API

- URI: /order/:order_id/paid

- Method: POST

- HttpBasicAuth: NEED

- Request:

  ```json
  {
    "paid_token": ""
  }
  ```

- Response:

  如果订单存在

  ```json
  {
    "result": "success"
  }
  ```

  如果订单不存在

  ```json
  {
    "error": "order is not existed"
  }
  ```

  ​

> 注：
>
> * 因我们不打算接入第三方支付，所以这里POST什么都当支付成功。后台会自动更新订单状态，客户端应更新信息。

###当前用户指定订单状态

#### API

- URI: /order/:order_id/status

- Method: GET

- HttpBasicAuth: NEED

- Response:

  ```json
  {
    "status": "WAITING PAYMENT",
    "time": "13:02"
  }
  ```

这个接口是因为一个订单如果15分钟内未完成支付，就会取消订单的座位锁定，并视为订单终结。客户端可以有机制反馈给客户还剩多少时间可以延迟支付。