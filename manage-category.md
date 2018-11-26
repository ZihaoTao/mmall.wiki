[MENU]

------

####1.get childNode of the same level

http://localhost:8080/manage/category/get_category.do
http://localhost:8080/manage/category/get_category.do?categoryId=0


http://localhost:8080/manage/category/get_category.do?categoryId=2

**/manage/category/get_category.do**

> request

```
categoryId(default=0)

```

> response

success

```

{
    "status": 0,
    "data": [
        {
            "id": 2,
            "parentId": 1,
            "name": "Mobile Phone",
            "status": true,
            "sortOrder": 3,
            "createTime": 1479622913000,
            "updateTime": 1479622913000
        },
        {
            "id": 4,
            "parentId": 1,
            "name": "Home Phone",
            "status": true,
            "sortOrder": 5,
            "createTime": 1480059936000,
            "updateTime": 1480491941000
        }
    ]
}

```


http://localhost:8080/manage/category/get_category.do?categoryId=19


fail
```
{
    "status": 10,
    "msg": "Need Login"
}
或

{
    "status": 1,
    "msg": "Cannot find this category"
}
```

------

####2.add Node

**/manage/category/add_category.do**

> request

```
parentId(default=0)
categoryName
```

> response

success

```
{
    "status": 0,
    "msg": "Successfully add category"
}
```

fail
```
{
    "status":1,
    "msg": "Cannot add category"
}
```

------

####3.change name of category

http://localhost:8080/manage/category/set_category_name.do?categoryId=999&categoryName=%E5%98%BB%E5%98%BB
http://localhost:8080/manage/category/set_category_name.do?categoryId=1&categoryName=%E5%98%BB%E5%98%BB


**/manage/category/set_category_name.do**

> request

```
categoryId
categoryName
```

> response

success

```
{
    "status": 0,
    "msg": "Successfully update category"
}
```

fail
```
{
    "status": 1,
    "msg": "Cannot update category"
}
```

------


####4.get category id and return all childNode categoryId

http://localhost:8080/manage/category/get_deep_category.do?categoryId=100001


**/manage/category/get_deep_category.do**

> request

```
categoryId
```

> response

success

```
{
    "status": 0,
    "data": [
        100009,
        100010,
        100001,
        100006,
        100007,
        100008
    ]
}
```

fail
```
{
    "status": 1,
    "msg": "Need Admin permission"
}
```

------