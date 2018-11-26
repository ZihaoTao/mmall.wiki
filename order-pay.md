[MENU]



------

####1.pay

**/order/pay.do**

http://localhost:8080/order/pay.do?orderNo=1485158676346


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
        "orderNo": "1485158676346",
        "qrPath": "http://img.happymmall.com/qr-1492329044075.png"
    }
}
```

fail
```
{
    "status": 1,
    "msg": "Ali-pay cannot create order"
}
```

------

####2.check order status

**/order/query_order_pay_status.do**

http://localhost:8080/order/query_order_pay_status.do?orderNo=1485158676346


> request

```
orderNo
```

> response

success

```
{
    "status": 0,
    "data": true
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


####3.Callback

Document：
https://support.open.alipay.com/docs/doc.htm?spm=a219a.7629140.0.0.mFogPC&treeId=193&articleId=103296&docType=1

**/order/alipay_callback.do**

> request

```
HttpServletRequest
```

> response

success

```
success
```

fail
```
failed
```