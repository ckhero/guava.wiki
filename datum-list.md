## 1. 资料列表
### 1.1 请求uri
    v1/datum/list
### 1.2 请求方式
    POST

### 1.3 请求参数
字段       |字段类型       |字段说明
------------|-----------|-----------
curr_page       |int        |第几页
page_size       |int        |每页几个

### 1.4 返回参数
字段       |字段类型       |字段说明
------------|-----------|-----------
datum_detail_type       |string        |资料类型 url
datum_name       |string        |资料名字
datum_detail       |string        |资料细节

### 1.5 返回结果示例
```json  
{
    "code": 0,
    "message": "成功",
    "data": [
        {
            "datum_id": 13,
            "datum_type": "default",
            "datum_detail_type": "url",
            "datum_name": "nzme",
            "datum_detail": "22222",
            "datum_create_at": "2019-02-24 17:35:38",
            "datum_update_at": "2019-02-24 17:42:44"
        },
        {
            "datum_id": 12,
            "datum_type": "default",
            "datum_detail_type": "url",
            "datum_name": "nzme",
            "datum_detail": "22222",
            "datum_create_at": "2019-02-24 17:35:38",
            "datum_update_at": "2019-02-24 17:42:44"
        }
    ]
}