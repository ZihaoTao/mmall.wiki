[MENU]

------

####1.Order List

http://localhost:8080/manage/order/list.do?pageSize=3

**/manage/order/list.do**

> request

```
pageSize(default=10)
pageNum(default=1)
```

> response

success

```
{
  "status": 0,
  "data": {
    "pageNum": 1,
    "pageSize": 3,
    "size": 3,
    "orderBy": null,
    "startRow": 1,
    "endRow": 3,
    "total": 16,
    "pages": 6,
    "list": [
      {
        "orderNo": 1485158676346,
        "payment": 2999.11,
        "paymentType": 1,
        "paymentTypeDesc": "ONLINE",
        "postage": 0,
        "status": 10,
        "statusDesc": "UNPAID",
        "paymentTime": "2017-02-11 12:27:18",
        "sendTime": "2017-02-11 12:27:18",
        "endTime": "2017-02-11 12:27:18",
        "closeTime": "2017-02-11 12:27:18",
        "createTime": "2017-01-23 16:04:36",
        "orderItemVoList": [
          {
            "orderNo": 1485158676346,
            "productId": 2,
            "productName": "oppo R8",
            "productImage": "mainimage.jpg",
            "currentUnitPrice": 2999.11,
            "quantity": 1,
            "totalPrice": 2999.11,
            "createTime": "2017-01-23 16:04:36"
          }
        ],
        "imageHost": "http://img.taozihao.xyz/",
        "shippingId": 5,
        "shippingVo": null
      }
    ]
  }
}
```

fail
```
{
  "status": 10,
  "msg": "Need Login"
}


OR

{
  "status": 1,
  "msg": "No Admin Permission"
}



```

------

####2.Check order with order number

http://localhost:8080/manage/order/search.do?orderNo=1480515829406

**/manage/order/search.do**

> request

```
orderNo
```

> response

success

```
{
  "status": 0,
  "data": {
    "pageNum": 1,
    "pageSize": 3,
    "size": 3,
    "orderBy": null,
    "startRow": 1,
    "endRow": 3,
    "total": 16,
    "pages": 6,
    "list": [
      {
        "orderNo": 1485158675316,
        "payment": 2999.11,
        "paymentType": 1,
        "paymentTypeDesc": "ONLINE",
        "postage": 0,
        "status": 10,
        "statusDesc": "UNPAID",
        "paymentTime": "2017-02-11 12:27:18",
        "sendTime": "2017-02-11 12:27:18",
        "endTime": "2017-02-11 12:27:18",
        "closeTime": "2017-02-11 12:27:18",
        "createTime": "2017-01-23 16:04:35",
        "orderItemVoList": [
          {
            "orderNo": 1485158675316,
            "productId": 2,
            "productName": "oppo R8",
            "productImage": "mainimage.jpg",
            "currentUnitPrice": 2999.11,
            "quantity": 1,
            "totalPrice": 2999.11,
            "createTime": "2017-01-23 16:04:35"
          }
        ],
        "imageHost": "http://img.taozihao.xyz/",
        "shippingId": 5,
        "receiverName": "geely",
        "shippingVo": null
      }
    ],
    "firstPage": 1,
    "prePage": 0,
    "nextPage": 2,
    "lastPage": 6,
    "isFirstPage": true,
    "isLastPage": false,
    "hasPreviousPage": false,
    "hasNextPage": true,
    "navigatePages": 8,
    "navigatepageNums": [
      1,
      2,
      3,
      4,
      5,
      6
    ]
  }
}
```

fail
```
{
  "status": 1,
  "msg": "Cannot find the order"
}
```

------

####3.order detail

http://localhost:8080/manage/order/detail.do?orderNo=1480515829406

**/manage/order/detail.do**

> request

```
orderNo
```

> response

success

```
{
  "status": 0,
  "data": {
    "orderNo": 1480515829406,
    "payment": 30000.00,
    "paymentType": 1,
    "paymentTypeDesc": "ONLINE",
    "postage": 0,
    "status": 10,
    "statusDesc": "UNPAID",
    "paymentTime": "",
    "sendTime": "",
    "endTime": "",
    "closeTime": "",
    "createTime": "2016-11-30 22:23:49",
    "orderItemVoList": [
      {
        "orderNo": 1480515829406,
        "productId": 1,
        "productName": "iphone7",
        "productImage": "mainimage.jpg",
        "currentUnitPrice": 10000.00,
        "quantity": 1,
        "totalPrice": 10000.00,
        "createTime": "2016-11-30 22:23:49"
      },
      {
        "orderNo": 1480515829406,
        "productId": 2,
        "productName": "oppo R8",
        "productImage": "mainimage.jpg",
        "currentUnitPrice": 20000.00,
        "quantity": 1,
        "totalPrice": 20000.00,
        "createTime": "2016-11-30 22:23:49"
      }
    ],
    "imageHost": "http://img.taozihao.xyz/",
    "shippingId": 3,
    "receiverName": "geely",
    "shippingVo": {
      "receiverName": "geely",
      "receiverPhone": "0100",
      "receiverMobile": "186",
      "receiverProvince": "WA",
      "receiverCity": "Seattle",
      "receiverDistrict": "UDISTRICT",
      "receiverAddress": "4717Brooklyn",
      "receiverZip": "98105"
    }
  }
}

```

fail
```
{
  "status": 1,
  "msg": "Cannot find order"
}
```

------

####4.order status: shipped

http://localhost:8080/manage/order/send_goods.do?orderNo=1480515829406


**/manage/order/send_goods.do**

> request

```
orderNo
```

> response

success

```
{
  "status": 0,
  "data": "Successfully shipped"
}

```

fail
```
{
  "status": 1,
  "msg": "Cannot ship"
}
```

------