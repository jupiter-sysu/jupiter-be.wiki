# DB Documentation of Jupiter
> Sprint1, 2018/4/18 updated by Jerry

## About Database:
数据编码：gbk_chinese_ci

## Table:"user_info"

| 字段名 | 数据类型 | 字段含义 |
| :----- | :----- | :----- | 
| user_id | CHAR(9) | 用户ID |
| phone_num | VARCHAR(14) | 电话号码（含国际区号） |
| user_name | VARCHAR(20) | 用户名|
| crypted_password | VARCHAR(255) | 加密密码串，使用bcrypt加密 |
| authority |  INT(1) | 用户权限 |
| create_at | DATE() | 创建日期，格式：YYYY-MM-DD|
| last_login | DATETIME() | 上次登录时间，格式：YYYY-MM-DD HH:MM:SS|

## Table:"wechat_user_info"
| 字段名 | 数据类型 | 字段含义 |
| :----- | :----- | :----- | 
| user_id | CHAR(9) | 用户ID |
| openid | CHAR(28) | 使用微信登录用户的唯一标识，由微信提供 |