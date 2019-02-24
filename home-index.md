## 1. 首页信息
### 1.1 请求uri
    v1/home/index
### 1.2 请求方式
    POST

### 1.3 请求参数
   无

### 1.4 返回参数
字段       |字段类型       |字段说明
------------|-----------|-----------
schedule       |array        |课程基本信息 key是课程类型
-total       |int        |一共几节课
-done       |int        |已经完成几节课
today       |string        |今天课程情况
-right_type_num       |int        |完成的课程
-type_num|int|总的课程数

### 1.5 返回结果示例
```json  
{
    "code": 0,
    "message": "成功",
    "data": {
        "schedule": {
            "english": {
                "done": 0,
                "total": 3
            },
            "math": {
                "done": 0,
                "total": 3
            },
            "logic": {
                "done": 0,
                "total": 3
            }
        },
        "today": {
            "lessons": {
                "1": {
                    "lesson_id": 11,
                    "lesson_type": "英语",
                    "lesson_name": "第一天",
                    "status": "init"
                },
                "2": {
                    "lesson_id": 5,
                    "lesson_type": "数学",
                    "lesson_name": "第一天",
                    "status": "init"
                },
                "3": {
                    "lesson_id": 8,
                    "lesson_type": "逻辑",
                    "lesson_name": "第一天",
                    "status": "init"
                }
            },
            "day": 1,
            "right_type_num": 0,
            "type_num": 3
        }
    }
}
