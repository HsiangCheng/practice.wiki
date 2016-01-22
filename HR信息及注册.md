# api/student/
对hr用户操作
## 支持方法
GET， POST
## GET
### 功能
获取当前用户的信息
### 支持格式
JSON
### 是否需要登录  
是
### 返回字段说明
- username | string | 用户名
- email | string | 电子邮箱
- full_name | string | 真实姓名

### 返回示例
	
	[
		{
			"user":	{
				"username":"kid",
				"email":"407@qq.com"
			},
			"full_name":""
		}
	]

## POST
### 功能
新建一个用户
### 支持格式
JSON
### 是否需要登录
否
### 发送字段说明
- **username | string | 用户名**
- **password | string | 密码**
- email | string | 电子邮箱
- full_name | string | 真实姓名

（加粗为必填）
### JSON示例
	{
	    "user": {
	        "username": "too",
			"password": "123",
	        "email": "11@qq.com"
	    },
	    "full_name": "李斯特"
	}

### 成功返回示例
	{
	    "user": {
	        "username": "too",
	        "email": "11@qq.com"
	    },
	    "full_name": "李斯特"
	}	
