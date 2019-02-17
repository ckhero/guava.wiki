## 1. 登录
### 1.1 请求uri
    v1/user/login
### 1.2 请求方式
    POST

### 1.3 请求参数
字段       |字段类型       |字段说明
------------|-----------|-----------
openid       |string        |openid

### 1.4 返回参数
字段       |字段类型       |字段说明
------------|-----------|-----------
token       |string        |token值
expire_at       |string        |过期时间

### 1.5 返回结果示例
```json  
{
    "code": 0,
    "message": "成功",
    "data": {
        "token": "d09g2v500CqsC1XW6BOJMgOl487UAlJD",
        "expire_at": "2019-02-18 11:51:51"
    }
}
