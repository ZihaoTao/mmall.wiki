[MENU]

------

####1.product list

http://localhost:8080/manage/product/list.do

**/manage/product/list.do**

> request

```
pageNum(default=1)
pageSize(default=10)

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
                "id": 1,
                "categoryId": 3,
                "name": "iphone7",
                "subtitle": "subtitle",
                "mainImage": "mainimage.jpg",
                "status":1,
                "price": 7199.22
            },
            {
                "id": 2,
                "categoryId": 2,
                "name": "oppo R8",
                "subtitle": "subtitle",
                "mainImage": "mainimage.jpg",
                "status":1,
                "price": 2999.11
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
    "status": 10,
    "msg": "Need Login"
}

```

------

####2.search products

http://localhost:8080/manage/product/search.do?productName=p

http://localhost:8080/manage/product/search.do?productId=1



**/manage/product/search.do**

> request

```
productName
productId
pageNum(default=1)
pageSize(default=10)


```

> response

success

```
{
    "status": 0,
    "data": {
        "pageNum": 1,
        "pageSize": 10,
        "size": 1,
        "orderBy": null,
        "startRow": 1,
        "endRow": 1,
        "total": 1,
        "pages": 1,
        "list": [
            {
                "id": 1,
                "categoryId": 3,
                "name": "iphone7",
                "subtitle": "subtitle",
                "mainImage": "mainimage.jpg",
                "price": 7199.22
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
    "status": 10,
    "msg": "Need Login"
}

```

------

####3.upload pics

**/manage/product/upload.do**

> request

```

<form name="form2" action="/manage/product/upload.do" method="post"  enctype="multipart/form-data">
    <input type="file" name="upload_file">
    <input type="submit" value="upload"/>
</form>

```

> response

success

```
{
    "status": 0,
    "data": {
        "uri": "e6604558-c0ff-41b9-b6e1-30787a1e3412.jpg",
        "url": "http://img.happymmall.com/e6604558-c0ff-41b9-b6e1-30787a1e3412.jpg"
    }
}

```

fail
```
status!=0
```

------

####4.product detail

http://localhost:8080/manage/product/detail.do?productId=2

**/manage/product/detail.do**

> request

```
productId
```

> response

success

```
{
    "status": 0,
    "data": {
        "id": 2,
        "categoryId": 2,
        "parentCategoryId":1,
        "name": "oppo R8",
        "subtitle": "subtitle",
        "imageHost": "http://img.taozihao.xyz/",
        "mainImage": "mainimage.jpg",
        "subImages": "[\"mmall/aa.jpg\",\"mmall/bb.jpg\",\"mmall/cc.jpg\",\"mmall/dd.jpg\",\"mmall/ee.jpg\"]",
        "detail": "richtext",
        "price": 2999.11,
        "stock": 71,
        "status": 1,
        "createTime": "2016-11-20 14:21:53",
        "updateTime": "2016-11-20 14:21:53"
    }
}

```

fail
```
{
    "status": 1,
    "msg": "No permission"
}
```

------

####5.remove the products from the shelves

http://localhost:8080/manage/product/set_sale_status.do?productId=1&status=1

**/manage/product/set_sale_status.do**

> request

```
productId
status
```

> response

success

```
{
    "status": 0,
    "data": "Successfully change product status"
}
```

fail
```
{
    "status": 1,
    "data": "Cannot change product status"
}
```

------

####6.add or update products

add

add
http://localhost:8080/manage/product/save.do?categoryId=1&name=NAME&subtitle=SUBTITLE&subImages=test.jpg,11.jpg,2.jpg,3.jpg&detail=detailtext&price=1000&stock=100&status=1


update
http://localhost:8080/manage/product/save.do?categoryId=1&name=NAME&subtitle=SUBTITLE&subImages=test.jpg&detail=detailtext&price=1000&stock=100&status=1&id=3


**/manage/product/save.do**

> request

```
categoryId=1&name=NAME&subtitle=SUBTITLE&mainImage=sss.jpg&subImages=test.jpg&detail=detailtext&price=1000&stock=100&status=1&id=3
```

> response

success

```
{
    "status": 0,
    "data": "Successfully update product"
}

OR


{
    "status": 0,
    "data": "Successfully add product"
}

```

fail
```
{
    "status": 1,
    "data": "Cannot update product"
}
```

------



####7.upload richtext


**/manage/product/richtext_img_upload.do**

> request

```
<form name="form2" action="/manage/product/upload.do" method="post"  enctype="multipart/form-data">
    <input type="file" name="upload_file">
    <input type="submit" value="upload"/>
</form>

```

> response

success

```
{
    "file_path": "http://img.happymmall.com/5fb239f2-0007-40c1-b8e6-0dc11b22779c.jpg",
    "msg": "Upload successful",
    "success": true
}

```

fail
```
{
    "success": false,
    "msg": "error message",
    "file_path": "[real file path]"
}
```

------