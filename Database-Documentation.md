# DB Documentation of Jupiter
> Sprint1, 2018/4/18 updated by Jerry

## About Database:
数据编码：gbk_chinese_ci

## Table:"user_info"

| 字段名 | 数据类型 | 字段含义 |
| :----- | :----- | :----- | 
| user_id | INT(9) | 用户ID |
| phone_num | VARCHAR(14) | 电话号码（含国际区号） |
| user_name | VARCHAR(20) | 用户名|
| crypted_password | TEXT | 加密密码串，使用bcrypt加密 |
| authority |  INT(1) | 用户权限 |
| create_at | DATETIME | 创建日期，格式：YYYY-MM-DD|
| profile_picture | VARCHAR(255) | 头像图片链接 |

## Table:"wechat_user_info"
| 字段名 | 数据类型 | 字段含义 |
| :----- | :----- | :----- | 
| user_id | INT(9) | 用户ID |
| openid | CHAR(28) | 使用微信登录用户的唯一标识，由微信提供 |

## Table:"experience_info"

| 字段名 | 数据类型 | 字段含义 |
| :----- | :----- | :----- | 
| experience_id | INT(9) | 体验ID |
| experience_title | VARCHAR(14) | 体验名称 |
| experience_brief_decription | VARCHAR(255) | 体验的简要说明 |
| experience_introduction | TEXT | 体验的正式介绍 |
| experience_feature1 | VARCHAR(8) | 体验类型1 |
| experience_feature2 | VARCHAR(8) | 体验类型2 |
| experience_feature3 | VARCHAR(8) | 体验类型3 |
| recommend_reason | TEXT | 推荐体验的理由 |
| highlight_information | TEXT | 额外重点信息 |
| user_id | INT(9) | 作者的id信息 |
| cover_img | VARCHAR(255) | 封面图片的url链接信息 |
| create_at | DATETIME | 创建日期，格式：YYYY-MM-DD|
| city_id | INT(9) | 城市ID |
| feature3_image_id | INT(9) | 体验类型ID |

## Table:"experience_review_info"

| 字段名 | 数据类型 | 字段含义 |
| :----- | :----- | :----- | 
| experience_review_id | INT(9) | 体验点评ID |
| experience_review_text | TEXT | 点评的内容 |
| experience_id | INT(9) | 体验ID |
| star_rank | ENUM | 体验的星级 |
| like_num | INT(4) | 点赞人数 |
| comment_num| INT(4) | 评论数 |
| user_id | INT(9) | 点评作者的id信息 |
| create_at | DATETIME | 创建日期，格式：YYYY-MM-DD|
| feature1 | VARCHAR(16)| 特点1 |
| feature2 | VARCHAR(16)| 特点2 |
| feature3 | VARCHAR(16)| 特点3 |
| photo1 | VARCHAR(255)| 图片1 |
| photo2 | VARCHAR(255)| 图片2 |
| photo3 | VARCHAR(255)| 图片3 |
| photo4 | VARCHAR(255)| 图片4 |
| photo5 | VARCHAR(255)| 图片5 |
| photo6 | VARCHAR(255)| 图片6 |
| photo7 | VARCHAR(255)| 图片7 |
| photo8 | VARCHAR(255)| 图片8 |
| photo9 | VARCHAR(255)| 图片9 |

## Table:"review_comment_info"

| 字段名 | 数据类型 | 字段含义 |
| :----- | :----- | :----- | 
| review_comment_id | INT(9) | 点评评论ID |
| experience_review_text | TEXT | 评论的内容 |
| experience_review_id | INT(9) | 点评ID |
| user_id | INT(9) | 评论作者的id信息 |
| create_at | DATETIME | 创建日期，格式：YYYY-MM-DD|

## Table:"country_info"

| 字段名 | 数据类型 | 字段含义 |
| :----- | :----- | :----- | 
| country_id | INT(9) | 国家ID |
| country_name | VARCHAR(255) | 国家名称 |

## Table:"city_info"

| 字段名 | 数据类型 | 字段含义 |
| :----- | :----- | :----- | 
| city_id | INT(9) | 城市ID |
| city_name | VARCHAR(255) | 城市名称 |
| city_img | VARCHAR(255) | 城市图片的url链接信息 |
| country_id | VARCHAR(255) | 城市所属国家的id |

## Table:"city_experience_info"

| 字段名 | 数据类型 | 字段含义 |
| :----- | :----- | :----- | 
| city_id | INT(9) | 城市ID |
| experience_id | INT(9) | 体验ID |
| feature3_image_id | INT(9) | 体验类型ID |

## Table:"feature3_image_info"

| 字段名 | 数据类型 | 字段含义 |
| :----- | :----- | :----- | 
| feature3_image_id | INT(9) | 体验类型ID |
| feature3_image_name | VARCHAR(14) | 体验类型名称 |
| cover_img | VARCHAR(255) | 体验类型对应的图片的url链接信息 |

## Table:"review_like_info"

| 字段名 | 数据类型 | 字段含义 |
| :----- | :----- | :----- | 
| experience_review_id | VARCHAR(14) | 体验点评ID |
| user_id | INT(9) | 用户ID |