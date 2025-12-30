# 接口文档
## 接口规范
- 请求方式：RESTful（GET/POST/PUT/DELETE）
- 数据格式：JSON
- 基础路径：/api/v1
## 核心接口
### 1. 用户登录
- 路径：/user/login
- 方法：POST
- 请求参数：{"username":"","password":""}
- 响应参数：{"code":200,"msg":"success","data":{"token":""}}
