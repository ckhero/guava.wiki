## 1. 课程详细信息
### 1.1 请求uri
    v1/lesson/review
### 1.2 请求方式
    POST

### 1.3 请求参数
字段       |字段类型       |字段说明
------------|-----------|-----------
id       |int        |课程id

### 1.4 返回参数
字段       |字段类型       |字段说明
------------|-----------|-----------
lesson_datum       |array        |课程资料
-datum_type       |string        |资料类型
-datum_name       |string        |资料名字
-datum_detail       |string        |资料细节
 questions       |array        |题目
-lesson_question_id       |int        |题目id
-lesson_question_sort       |int        |第几题从1开始
-lesson_question_type       |int        |题目类型 text;img
-lesson_question_detail       |int        |题目细节 text为文字，img为图片地址
-lesson_question_explanation       |string        |题目解析
-user_option       |string        |用户选项 ABCD
-options       |array        |题目选项
--lesson_question_item_option       |string        |选项
--lesson_question_item_detail       |string        |选项内容
--lesson_question_item_right       |string        |是否是正确选项  yes|no
### 1.5 返回结果示例
```json  
{
    "code": 0,
    "message": "成功",
    "data": {
        "lesson_datum": {
            "datum_type": "img",
            "datum_name": "name2",
            "datum_detail": "https://guava.51qwer.com/learn.png"
        },
        "questions": {
            "1": {
                "lesson_question_id": 10,
                "lesson_question_sort": 1,
                "lesson_question_type": "img",
                "lesson_question_detail": "https://guava.51qwer.com/title.jpeg",
                "lesson_question_explanation": null,
                "user_option": null,
                "options": {
                    "A": {
                        "lesson_question_item_option": "A",
                        "lesson_question_item_detail": "fghjjjj",
                        "lesson_question_item_right": "no",
                        "check": false
                    },
                    "B": {
                        "lesson_question_item_option": "B",
                        "lesson_question_item_detail": "dsaaaa",
                        "lesson_question_item_right": "no",
                        "check": false
                    },
                    "C": {
                        "lesson_question_item_option": "C",
                        "lesson_question_item_detail": "werdss",
                        "lesson_question_item_right": "no",
                        "check": false
                    },
                    "D": {
                        "lesson_question_item_option": "D",
                        "lesson_question_item_detail": "dfssfsfff",
                        "lesson_question_item_right": "yes",
                        "check": false
                    }
                }
            },
            "2": {
                "lesson_question_id": 11,
                "lesson_question_sort": 2,
                "lesson_question_type": "text",
                "lesson_question_detail": "dffffffffffggg",
                "lesson_question_explanation": null,
                "user_option": "C",
                "options": {
                    "A": {
                        "lesson_question_item_option": "A",
                        "lesson_question_item_detail": "assdewd",
                        "lesson_question_item_right": "no",
                        "check": false
                    },
                    "B": {
                        "lesson_question_item_option": "B",
                        "lesson_question_item_detail": "addwd",
                        "lesson_question_item_right": "no",
                        "check": false
                    },
                    "C": {
                        "lesson_question_item_option": "C",
                        "lesson_question_item_detail": "asdfeg",
                        "lesson_question_item_right": "yes",
                        "check": false
                    },
                    "D": {
                        "lesson_question_item_option": "D",
                        "lesson_question_item_detail": "asdfeg",
                        "lesson_question_item_right": "no",
                        "check": false
                    }
                }
            },
            "3": {
                "lesson_question_id": 12,
                "lesson_question_sort": 3,
                "lesson_question_type": "text",
                "lesson_question_detail": "eeeertyyui",
                "lesson_question_explanation": null,
                "user_option": null,
                "options": []
            },
            "4": {
                "lesson_question_id": 13,
                "lesson_question_sort": 4,
                "lesson_question_type": "text",
                "lesson_question_detail": "jhhgffff",
                "lesson_question_explanation": null,
                "user_option": null,
                "options": []
            },
            "5": {
                "lesson_question_id": 14,
                "lesson_question_sort": 5,
                "lesson_question_type": "text",
                "lesson_question_detail": "fghjgfdd",
                "lesson_question_explanation": null,
                "user_option": null,
                "options": []
            }
        }
    }
}