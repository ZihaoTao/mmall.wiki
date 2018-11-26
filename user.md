[MENU]

####1.log in


**/user/login.do**  post

> request

```
username,password
```
> response

fail
```
{
    "status": 1,
    "msg": "incorrect password"
}
```

success
```
{
    "status": 0,
    "data": {
        "id": 12,
        "username": "aaa",
        "email": "aaa@163.com",
        "phone": null,
        "role": 0,
        "createTime": 1479048325000,
        "updateTime": 1479048325000
    }
}
```


-------

####2.sign up
**/user/register.do**

> request

```
username,password,email,phone,question,answer
```


> response

success
```
{
    "status": 0,
    "msg": "Successfully verified"
}
```


fail
```
{
    "status": 1,
    "msg": "user exists"
}
```


--------

####3.check if username invalid

**/user/check_valid.do**

/check_valid.do?str=admin&type=username



> request

```
str,type
str can be username or email type is username or email

```

>response

success
```
{
    "status": 0,
    "msg": "Successfully verified"
}

```

fail
```
{
    "status": 1,
    "msg": "user exists"
}

```


-----------


####4.get user info
**/user/get_user_info.do**


> request

```
N/A
```
> response

success
```
{
    "status": 0,
    "data": {
        "id": 12,
        "username": "aaa",
        "email": "aaa@163.com",
        "phone": null,
        "role": 0,
        "createTime": 1479048325000,
        "updateTime": 1479048325000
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

####5.forget password
**/user/forget_get_question.do**

localhost:8080/user/forget_get_question.do?username=geely



> request

```
username
```
> response

success

```
{
    "status": 0,
    "data": "question"
}
```

fail
```
{
    "status": 1,
    "msg": "Cannot find security question"
}
```


---------

####6.submit answer
**/user/forget_check_answer.do**

localhost:8080/user/forget_check_answer.do?username=aaa&question=aa&answer=sss


> request

```
username,question,answer
```

> response

token



success

```
{
    "status": 0,
    "data": "531ef4b4-9663-4e6d-9a20-fb56367446a5"
}
```

fail

```
{
    "status": 1,
    "msg": "wrong answer"
}
```


------

####7.reset password
**/user/forget_reset_password.do**

localhost:8080/user/forget_reset_password.do?username=aaa&passwordNew=xxx&forgetToken=531ef4b4-9663-4e6d-9a20-fb56367446a5

> request

```
username,passwordNew,forgetToken
```

> response

success

```
{
    "status": 0,
    "msg": "Successfully reset password"
}
```

fail
```
{
    "status": 1,
    "msg": "Cannot reset password"
}
```
OR
```
{
    "status": 1,
    "msg": "token expires"
}
```


------
####8.reset password with Login status
**/user/reset_password.do**

> request

```
passwordOld,passwordNew

```

> response

success

```
{
    "status": 0,
    "msg": "Successfully reset password"
}
```

fail
```
{
    "status": 1,
    "msg": "incorrect old password"
}
```

------
####9.update info
**/user/update_information.do**

> request

```
email,phone,question,answer
```

> response

success

```
{
    "status": 0,
    "msg": "Successfully update info"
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
####10.get detail and login
**/user/get_information.do**


> request

```
N/A
```
> response

success
```
{
    "status": 0,
    "data": {
        "id": 1,
        "username": "admin",
        "password": "",
        "email": "admin@163.com",
        "phone": "13800138000",
        "question": "question",
        "answer": "answer",
        "role": 1,
        "createTime": 1478422605000,
        "updateTime": 1491305256000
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


####11.log out
**/user/logout.do**

> request

```
N/A
```

> response

success

```
{
    "status": 0,
    "msg": "Log out successfully"
}
```

fail
```
{
    "status": 1,
    "msg": "Something is wrong"
}
```