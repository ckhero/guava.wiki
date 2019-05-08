## 1. 课程详细信息
### 1.1 请求uri
    v1/lesson/detail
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
-options       |array        |题目选项
--lesson_question_item_option       |array        |选项
--lesson_question_item_detail       |array        |选项内容

### 1.5 返回结果示例
```json  
{
    "code": 0,
    "message": "成功",
    "data": {
        "lesson_datum": {
            "datum_type": "url",
            "datum_name": "name",
            "datum_detail": "detail\n"
        },
        "questions": {
            "1": {
                "lesson_question_id": 2,
                "lesson_question_sort": 1,
                "lesson_question_type": "text",
                "lesson_question_detail": "NULL312312312",
                "options": []
            },
            "2": {
                "lesson_question_id": 1,
                "lesson_question_sort": 2,
                "lesson_question_type": "text",
                "lesson_question_detail": "22222222",
                "options": {
                    "A": {
                        "lesson_question_item_option": "A",
                        "lesson_question_item_detail": "NULL3123131"
                    },
                    "B": {
                        "lesson_question_item_option": "B",
                        "lesson_question_item_detail": "2222222"
                    }
                }
            }
        }
    }
}