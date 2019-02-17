## 1. 用户信息
### 1.1 请求uri
    v1/user/info
### 1.2 请求方式
    POST

### 1.3 请求参数
   无

### 1.4 返回参数
字段       |字段类型       |字段说明
------------|-----------|-----------
name       |string        |用户名字
point       |int        |用户积分
rank       |int        |用户排名
head_img       |string        |用户头像
level       |string        |用户等级名称
sign_day       |int        |用户签到天数，也就是学习天数

### 1.5 返回结果示例
```json  
{
    "code": 0,
    "message": "成功",
    "data": {
        "name": "",
        "point": 1221,
        "rank": 1,
        "head_img": "",
        "level": "等级3",
        "sign_day": 2
    }
}
