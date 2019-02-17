## 1. 登录
### 1.1 请求uri
    v1/rank/list
### 1.2 请求方式
    POST

### 1.3 请求参数
字段       |字段类型       |字段说明
------------|-----------|-----------
-       |-        |-

### 1.4 返回参数
字段       |字段类型       |字段说明
------------|-----------|-----------
name       |string        |用户名字
head_img       |string        |用户头像
point       |int        |用户积分
level_name       |string        |用户等级名字

### 1.5 返回结果示例
```json  
{
    "code": 0,
    "message": "成功",
    "data": [
        {
            "name": "33",
            "head_img": "2",
            "point": 111,
            "level_name": "等级3"
        },
        {
            "name": "",
            "head_img": "",
            "point": 21,
            "level_name": "等级2"
        },
        {
            "name": null,
            "head_img": "222",
            "point": 0,
            "level_name": "等级1"
        }
    ]
}
