目前已经完成项目要求的功能。部署在我个人在`DO`上的一个VPS: http://zhchbin.me/ ，因为服务器在国外，可能速度有点慢。

## 注册

使用用户名及密码进行注册，后台限制了用户名只能包含数字，大小写字母及`-._`，密码长度至少6位。

```
POST /cgi-bin/user_register.py
```

* 参数
    * username: 用户名
    * password: 密码

* 返回包含有两个字段`success`和`message`的JSON数据。其中`success`表示操作是否成功，`message`为相关信息。

    ```json
    {
         "success": true,
         "message": "Done."
    }
    ````

## 登录

```
POST /cgi-bin/user_login.py
```

* 参数
    * username: 用户名
    * password: 密码

## 登出
```
POST /cgi-bin/user_logout.py
```

## 上传头像

用户必须处于已经登陆状态，否则返回403，以表单的方式提交。后台限制了只能上传以下后缀的文件：`'bmp', 'jpeg', 'jpg', 'png', 'gif', 'webp'`。用户上传会覆盖掉之前上传的头像。

```
POST /cgi-bin/avatar_upload.py
```

* 参数
    * filename: 文件

## 提供头像访问API

该接口无需登陆，可以直接访问。

```
GET /cgi-bin/user_avatar.py?username=<USERNAME>
```

## 额外功能

为了方便同步服务器与仓库的代码，我实现了一个用于接受来自Github通知的接口：`http://zhchbin.me/cgi-bin/github_hook.py`。当`PUSH`代码到仓库中时，该接口会被调用，验证签名过后，更新服务器代码。