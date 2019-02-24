## 1. 用户信息
### 1.1 请求uri
    v1/lesson/pay-status
### 1.2 请求方式
    POST

### 1.3 请求参数
   无

### 1.4 返回参数
字段       |字段类型       |字段说明
------------|-----------|-----------
status       |bool        |true:已支付;false:未支付

### 1.5 返回结果示例
```json  
{
    "code": 0,
    "message": "成功",
    "data": {
        "name": true
   }
}
