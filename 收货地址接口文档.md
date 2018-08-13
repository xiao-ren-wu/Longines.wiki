【注意】该模块需要用户登录如果用户没有登录的话会出现
{
    "status": 10,
    "msg": "NEED_LOGIN",
    "data": null,
    "success": false
}
添加收货地址
请求方式 ：POST **localhost:8080/rec/recInsert1**

request

u_id							用户ID
consignee=geely				收货人姓名
c_tel=18688888888		 电话号码	
province=北京			   省
city=北京市			  市
district=海淀区		  区			
address=中关村			  详细地址	

response

fail

{
    "status": 1,
    "msg": "新建地址失败"
}
succcess

{
    "status": 0,
    "msg": "新建地址成功",
    "data": {
        "aid": 30
    },
    "success": true
}
删除收货地址
请求方式GET localhost:8080/rec/deleteByID

request

aid
response

fail

{
    "status": 1,
    "msg": "参数传递错误",
    "data": null,
    "success": false
}
success

{
    "status": 0,
    "msg": null,
    "data": "删除地址成功",
    "success": true
}
登录状态更新地址
请求方式：POST localhost:8080/rec/recEdit

request

a_id							   收货地址id
consignee=geely				收货人姓名
c_tel=18688888888		 电话号码
province=北京			   省
city=北京市			 	   市
district=海淀区		 	   区			
address=中关村			  详细地址
response

fail

{
    "status": 1,
    "msg": "更新地址失败",
    "data": null,
    "success": false
}
success

{
    "status": 1,
    "msg": "更新地址成功",
    "data": null,
    "success": false
}
查看选中的具体地址
请求方式：GET localhost:8080/rec/recSelect

request

aid
response

fail

{
    "status": 1,
    "msg": "没有查到收货地址",
    "data": null,
    "success": false
}
success

{
    "status": 0,
    "msg": null,
    "data": {
		"a_id": 32,
        "u_id": 25,
        "consignee": "小人物",
        "c_tel": "18629015421",
        "province": "陕西省",
        "city":"西安市",
        "district": "长安区",
        "address": "西安邮电大学",
    },
    "success": true
}
查看一个客户的收货地址列表
请求方式：GET localhost:8080/rec/recSelect1

request

u_id
response

fail

{
    "status": 1,
    "msg": "没有查到收货地址",
    "data": null,
    "success": false
}
success		

{
    "status": 0,
    "msg": null,
    "data": [
        {
			"a_id": 32,
            "u_id": 25,
            "consignee": "小人物",
            "c_tel": "18629015421",
            "province": "陕西省",
            "city": "西安市",
            "district": "长安区",
            "address": "西安邮电大学"
        },
        {
			"a_id": 32,
            "u_id": 25,
            "consignee": "小人物",
            "c_tel": "18629015421",
            "province": "陕西省",
            "city": "西安市",
            "district": "长安区",
            "address": "西安邮电大学"
        }
    ],
    "success": true
}