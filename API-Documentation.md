# 接口文档

## 微信登录
### 简要描述
 - 使用微信登录接口
 - 已注册用户 -> 进入木星
 - 未注册用户 -> 跳转到注册页面

### 授权流程说明

微信OAuth2.0授权登录目前支持authorization_code模式，适用于拥有server端的应用授权。该模式整体流程为：

>1. 第三方发起微信授权登录请求，微信用户允许授权第三方应用后，微信会拉起应用或重定向到第三方网站，并且带上授权临时票据code参数；
>2. 通过code参数加上AppID和AppSecret等，通过API换取access_token；
>3. 通过access_token进行接口调用，获取用户基本数据资源或帮助用户实现基本操作。

### 请求URL
 - https://open.weixin.qq.com/connect/qrconnect?appid=APPID&redirect_uri=REDIRECT_URI&response_type=code&scope=SCOPE&state=STATE#wechat_redirect

### 请求方式
 - GET

### 参数
 | 参数名 | 必选 | 说明 |
 | :-- | :-- | :-- |
 | appid | 是 | 微信应用唯一标识 |
 | redirect_uri | 是 | 请使用urlEncode对链接进行处理 |
 | response_type | 是 | 填code |
 | scope | 是 | 应用授权作用域，拥有多个作用域用逗号（,）分隔，网页应用目前仅填写snsapi_login |
 | state | 否 | 用于保持请求和回调的状态，授权请求后原样带回给第三方。该参数可用于防止csrf攻击（跨站请求伪造攻击），建议第三方带上该参数，可设置为简单的随机数加session进行校验 |

注：redirect_uri应重定向到「微信登录重定向」，由后端进行逻辑判断后返回主页面或注册页面对应数据，redirect_uri为119.23.201.138/api/v1/wechat_jump_page

### 返回参数说明
此处为微信接口，由微信开发平台返回code和state到后端。

### 备注
微信官方文档：https://open.weixin.qq.com/cgi-bin/showdocument?action=dir_list&t=resource/res_list&verify=1&id=open1419316505&token=&lang=zh_CN

***

## 微信登录重定向

### 简要描述
 - 使用微信登录后，根据数据库中是否有该用户的信息，判断重定向的路径。

### 请求URL
39.108.15.127/Jupiter/wechat_jump_page（此接口由微信拉起）
### 请求方式
 - GET 

### 参数
 | 参数名 | 必选 | 说明 |
 | :-- | :-- | :-- |
 | code | 否 | 使用code来请求用户信息，仅当用户授权时带该参数 |
 | state | 是 | 返回状态 |

### 返回参数说明
 - 如果用户授权：
     - 如果用户已经注册：返回主页用户信息数据
     - 如果用户未注册：返回微信的openid和用户权限（用于注册）
 - 如果用户不授权：
     - 返回411："Unauthorized user."

### 返回示例
返回主页面：
```json
    {
        "error_code": 0,
        "data": {
            "uid": "000000001",
            "username": "zscd",
            "authority": 1
        }
    }
```
返回注册页面：
```json
    {
        "error_code": 0,
        "data": {
            "openid": "offered_by_wechat",
            "authority": 1
        }
    }
```

用户不授权：
```json
    {
        "error_code": 411,
        "messege": "Unauthorized user."
    }
```
***

## 注册时手机验证码获取

### 简要描述
 - 通过上传手机，经过对数据库的查重验证后，向手机发送验证码进行身份验证，并将验证码传回。

### 请求URL
39.108.15.127/Jupiter/registration/mobile_message

### 请求方式
 - POST 

### 参数
 | 参数名 | 必选 | 说明 |
 | :-- | :-- | :-- |
 | phone_num | 是 | 提供要注册的手机进行查重并获取验证码 |
 | password | 是 | 提供要注册的手机所选用的密码 |


### 返回参数说明
  - 如果用户已经注册：返回错误信息，error_code:413, error_info: "mobile has been registered"。
  - 如果用户未注册：返回成功的信息，error_code:200。

### 返回示例
用户已经注册：
```json
    {
        "error_code": 413,
        "data": {
            "phone_num": "13888888888",
            "error_info": "mobile has been registered"
        }
    }
```
用户未注册：
```json
    {
        "error_code": 200,
        "data": {
            "phone_num": "13888888888",
            "error_info"：""
        }
    }
```
***

## 登录时手机验证码确认

### 简要描述
 - 通过上传验证码，并与原本所需验证码比较，并返回相应参数。

### 请求URL
39.108.15.127/Jupiter/modify_password/verify_message

### 请求方式
 - POST 

### 参数
 | 参数名 | 必选 | 说明 |
 | :-- | :-- | :-- |
 | message | 是 | 提供所受到的验证码 |


### 返回参数说明
  - 如果验证码匹配：返回成功信息，error_code:200。
  - 如果验证码不匹配：返回错误信息，error_code:412, error_info: "mobile message doesn't match"。

### 返回示例
验证码不匹配：
```json
    {
        "error_code": 412,
        "data": {
            "error_info": "mobile message doesn't match"
        }
    }
```
验证码匹配：
```json
    {
        "error_code": 200,
        "data": {
            "error_info": ""
        }
    }
```
***

## 手机注册

### 简要描述
 - 通过上传手机作为帐号，密码，手机验证码等信息，经过对数据库的查重验证后，完成注册。

### 请求URL
39.108.15.127/Jupiter/registration/registration_page （注册页面）

### 请求方式
 - POST 

### 参数
 | 参数名 | 必选 | 说明 |
 | :-- | :-- | :-- |
 | phone_num | 是 | 提供要注册的手机 |
 | mobile_message | 是 | 提供要注册的手机所获得的验证码 |


### 返回参数说明
  - 注册成功，返回成功的信息，error_code为200。
  - 注册失败，返回失败的信息，例如验证码不匹配，error_code为412, error_info: "mobile message doesn't match"。

### 返回示例
用户注册成功：
```json
    {
        "error_code": 200,
        "data": {
            "phone_num": "13888888888",
            "message_error": ""
        }
    }
```

用户注册失败：

```json
    {
        "error_code": 412,
        "data": {
            "phone_num": "13888888888",
            "message_error": "mobile message does not match"
        }
    }
```
## 手机登录

### 简要描述
 - 通过上传手机帐号，密码，经过对数据库的查重验证后，若不存在该手机号则返回注册界面，若存在该手机号但是密码信息不匹配，则返回登录错误。

### 请求URL
http://39.108.15.127/Jupiter/mobile_login

### 请求方式
 - POST

### 参数
 | 参数名 | 必选 | 说明 |
 | :-- | :-- | :-- |
 | phone_num | 是 | 提供要手机账号在数据库中查找记录 |
 | password | 是 | 提供密码进行验证 |


### 返回参数说明
  - 登录成功，返回http://www.jupiter.com/main_page (主页面)
  - 登录失败(未找到手机号)，返回http://www.jupiter.com/registration_page (注册页面)
  - 登录失败(密码错误)，返回密码错误提示

### 返回示例
用户登录成功：
```json
    {
        "error_code": 200,
        "data": {
             "uid": "000000001",
             "phone_num": "13888888888",
             "username": "zscd",
             "authority": 1
        }
    }
```
用户登录失败(未找到注册手机号)：
```json
    {
        "error_code": 401,
        "data": {
            "phone_num": "13888888888",
            "password": "zscd0218",
            "phone_num_error": "could not find the phone_num"
        }
    }
```
用户登录失败(密码错误)：
```json
    {
        "error_code": 402,
        "data": {
            "phone_num": "13888888888",
            "password": "zscd0218",
            "password_error": "password is invalid"
        }
    }
```

## 获取修改密码所需验证码

### 简要描述
 - 通过上传需要修改密码的手机号来获取验证码。

### 请求URL
39.108.15.127/Jupiter/modify_password/password_change

### 请求方式
 - POST 

### 参数
 | 参数名 | 必选 | 说明 |
 | :-- | :-- | :-- |
 | phone_num | 是 | 需要修改密码的手机号 |


### 返回参数说明
  - 如果用户已经注册：返回错误信息，error_code:414, error_info: "mobile has not been registered"。
  - 如果用户未注册：返回成功的信息，error_code:200。

### 返回示例
用户已经注册：
```json
    {
        "error_code": 414,
        "data": {
            "phone_num": "13888888888",
            "error_info": "mobile has not been registered"
        }
    }
```
用户未注册：
```json
    {
        "error_code": 200,
        "data": {
            "phone_num": "13888888888",
            "error_info": ""
        }
    }
```
***

## 修改密码

### 简要描述
 - 修改对应手机号用户的密码。

### 请求URL
39.108.15.127/Jupiter/modify_password/new_password

### 请求方式
 - POST 

### 参数
 | 参数名 | 必选 | 说明 |
 | :-- | :-- | :-- |
 | password | 是 | 修改后的新密码 |


### 返回参数说明
  - 如果新密码与旧密码重复：返回错误信息，error_code:415, error_info: "do not repeat your operations."。
  - 如果新密码与旧密码不重复：返回成功的信息，error_code:200。

### 返回示例
密码重复：
```json
    {
        "error_code": 415,
        "data": {
            "phone_num": "13888888888",
            "error_info": "do not repeat your operations."
        }
    }
```
修改成功：
```json
    {
        "error_code": 200,
        "data": {
            "phone_num": "13888888888",
            "error_info": "s",
        }
    }
```
***