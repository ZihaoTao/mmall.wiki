[MENU]


####1.add address

**/shipping/add.do**

http://localhost:8080/shipping/add.do?userId=1&receiverName=geely&receiverPhone=010&receiverMobile=18688888888&receiverProvince=%E5%8C%97%E4%BA%AC&receiverCity=%E5%8C%97%E4%BA%AC%E5%B8%82&receiverAddress=%E4%B8%AD%E5%85%B3%E6%9D%91&receiverZip=100000

> request

```
userId=1
receiverName=geely
receiverPhone=010
receiverMobile=18688888888
receiverProvince=WA
receiverCity=Seattle
receiverAddress=4717Brooklyn
receiverZip=98105

```

> response

success

```
{
    "status": 0,
    "msg": "Successfully add address",
    "data": {
        "shippingId": 28
    }
}
```

fail
```
{
    "status": 1,
    "msg": "Cannot add address"
}
```


------


####2.delete address

**/shipping/del.do**

> request

```
shippingId
```

> response

success

```
{
    "status": 0,
    "msg": "Successfully delete address"
}
```

fail
```
{
    "status": 1,
    "msg": "Cannot delete address"
}
```


------


####3.update address

**/shipping/update.do**

http://localhost:8080/shipping/update.do?id=5&receiverName=AAA&receiverPhone=010&receiverMobile=18688888888&receiverProvince=%E5%8C%97%E4%BA%AC&receiverCity=%E5%8C%97%E4%BA%AC%E5%B8%82&receiverDistrict=%E6%B5%B7%E6%B7%80%E5%8C%BA&receiverAddress=%E4%B8%AD%E5%85%B3%E6%9D%91&receiverZip=100000

> request

```
id=1
receiverName=geely
receiverPhone=010
receiverMobile=18688888888
receiverProvince=WA
receiverCity=Seattle
receiverAddress=4717Brooklyn
receiverZip=98105
```

> response

success

```
{
    "status": 0,
    "msg": "Successfully update address"
}
```

fail
```
{
    "status": 1,
    "msg": "Cannot update address"
}
```


------


####4.select address

**/shipping/select.do**

> request

```
shippingId
```

> response

success

```
{
    "status": 0,
    "data": {
        "id": 4,
        "userId": 13,
        "receiverName": "geely",
        "receiverPhone": "010",
        "receiverMobile": "18688888888",
        "receiverProvince": "WA",
        "receiverCity": "Seattle",
        "receiverAddress": "4717Brooklyn",
        "receiverZip": "98105",
        "createTime": 1485066385000,
        "updateTime": 1485066385000
    }
}
```

fail
```
{
    "status": 1,
    "msg": "Need Login"
}
```


------


####5.address list

**/shipping/list.do**

http://localhost:8080/shipping/list.do

> request

```
pageNum(default1),pageSize(default10)
```

> response

success

```
{
    "status": 0,
    "data": {
        "pageNum": 1,
        "pageSize": 10,
        "size": 2,
        "orderBy": null,
        "startRow": 1,
        "endRow": 2,
        "total": 2,
        "pages": 1,
        "list": [
            {
                "id": 4,
                "userId": 13,
                "receiverName": "geely",
                "receiverPhone": "010",
                "receiverMobile": "18688888888",
                "receiverProvince": "WA",
                "receiverCity": "Seattle",
                "receiverAddress": 4717Brooklyn",
                "receiverZip": "98105",
                "createTime": 1485066385000,
                "updateTime": 1485066385000
            }
        ],
        "firstPage": 1,
        "prePage": 0,
        "nextPage": 0,
        "lastPage": 1,
        "isFirstPage": true,
        "isLastPage": true,
        "hasPreviousPage": false,
        "hasNextPage": false,
        "navigatePages": 8,
        "navigatepageNums": [
            1
        ]
    }
}
```

fail
```
{
    "status": 1,
    "msg": "Need Login"
}
```