## 1. 今天的课程列表
### 1.1 请求uri
    v1/lesson/pay-status
### 1.2 请求方式
    POST

### 1.3 请求参数
字段       |字段类型       |字段说明
------------|-----------|-----------
id       |int        |课程id

### 1.4 返回参数
字段       |字段类型       |字段说明
------------|-----------|-----------
- day       |int        |第几天的课程
- right_type_num       |int        |完成的课程数
- type_num       |int        |总的课程数
-- lesson_id | int | 课程id
-- lesson_type | int | 课程类型  
-- lesson_name | int | 课程名字
-- status | 状态 |已完成:finish;未完成:init; 锁定:lock;

### 1.5 返回结果示例
```json  
{
    "code": 0,
    "message": "成功",
    "data": {
        "1": {
            "lessons": {
                "1": {
                    "lesson_id": 11,
                    "lesson_type": "英语",
                    "lesson_name": "第一天",
                    "status": "finish"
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
            "right_type_num": 1,
            "type_num": 3
        },
        "2": {
            "lessons": {
                "1": {
                    "lesson_id": 2,
                    "lesson_type": "英语",
                    "lesson_name": "第二天",
                    "status": "lock"
                },
                "2": {
                    "lesson_id": 6,
                    "lesson_type": "数学",
                    "lesson_name": "第二天",
                    "status": "lock"
                },
                "3": {
                    "lesson_id": 9,
                    "lesson_type": "逻辑",
                    "lesson_name": "第二天",
                    "status": "lock"
                }
            },
            "day": 2,
            "right_type_num": 0,
            "type_num": 3
        },
        "3": {
            "lessons": {
                "1": {
                    "lesson_id": 4,
                    "lesson_type": "英语",
                    "lesson_name": "第三天",
                    "status": "lock"
                },
                "2": {
                    "lesson_id": 7,
                    "lesson_type": "数学",
                    "lesson_name": "第三天",
                    "status": "lock"
                },
                "3": {
                    "lesson_id": 10,
                    "lesson_type": "逻辑",
                    "lesson_name": "第三天",
                    "status": "lock"
                }
            },
            "day": 3,
            "right_type_num": 0,
            "type_num": 3
        }
    }
}
