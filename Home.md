Zoomy Open Platform

**1, Add/Edit one resource**
URL:
http://wifimanage.zoomy-media.com:8080/wifi/file/saveOrUpdate.action
Parameters:


	基本信息(Basic Information)
通讯协议(Agreement)	HTTP
接口名字(name)	/wifi/file/saveOrUpdate.action
HTTP方法(Method)	post
方法说明	


	上行参数包括：
参数(Parameters)	类型（type）	说明(Explanation)
param	json	参数  必须(Explanation )(You have to)

	下线参数说明：
	变量(Parameters)	类型(type)	说明(Explanation)
1.		status	String	返回状态(Ok,Fail)
2.		result	String	结果

	上行实例 eg
list={
 
     "list": 
        [{
            "id": 1,// if is not null --Update如果id不为空则为修改否则为添加
            "name": "aaa",
            "url": "aaa",//必须
            "final_place": "aaa",//必须
            "crt_time": "yyyy-MM-dd hh:mm:ss",//必须
            "upd_time": "yyyy-MM-dd hh:mm:ss",//必须
        "comkey": "Awed@sssuhh",
            "file_size": 4,
        "md5": "111h"

        }]//数据传什么就添加/修改什么，接口不做任何处理
}

	下行实例 result  eg
{"result":”Success”,"status":”OK”}




	基本信息(Basic Information)
通讯协议(Agreement)	HTTP
接口名字(name)	/wifi/file/list.action
HTTP方法(Method)	get
方法说明	

	上行参数包括：
参数(Parameters)	类型(type)	说明(Explanation)
comkey	String	获权码 （必须）  Eligible for the right code (required)
 page	int	第几页（必须）
limit	int	一页显示几条（必须）

	下线参数说明：
	变量(Parameters)	类型(type)	说明(Explanation)
3.		status	String	返回状态(Ok,Fail)
4.		result	String	json

	上行实例   eg
http://wifimanage.zoomy-media.com/wifi/file/list.action?file_place=web/app.jsp&comkey=Awed@sssuhh7&page=0&limit=2

注释：file_place可传可不传用于搜索更新地点的
	下行实例 result    eg 
{
"comkey": "Awed@sssuhh",
"count": 30,//总共有多少条
"status":"Ok",
    "result": [
        {
            "id": 1,
            "name": "aaa",
            "url": "aaa",
           
            "final_place": "aaa",
            "crt_time": "yyyy-MM-dd HH:mm",
            "upd_time": "yyyy-MM-dd HH:mm",
            "file_size": 4,
        "md5": "111h"




        },
        {  
           "id": 2,
            "name": "bbb",
            "url": "bbb",
            "final_place": "bbb",
            "crt_time": "date2",
            "upd_time": "date22",
            "file_size": 4,
        "md5": "111h"


        },
        {
            "id": 3,
            "name": "ccc",
            "url": "ccc",
            "final_place": "ccc",
            "crt_time": "date3",
            "upd_time": "date32",
            "file_size": 4,
        "md5": "111h"


        }
    ]
}





	基本信息(Basic Information)
通讯协议(Agreement)	HTTP
接口名字(name)	/wifi/file/delete.action
HTTP方法(Method)	get
方法说明	

	上行参数包括：
参数(Parameters)	类型(type)	说明(Explanation)
comkey	String	参数
ids	String	需要删除的id组合

	下线参数说明：
	变量(Parameters)	类型(type)	说明(Explanation)
5.		status	String	返回状态(Ok,Fail)
6.		result	String	

	上行实例 eg
http://wifimanage.zoomy-media.com/wifi/file/delete.action?comkey=Awed@sssuhh&ids=1,2,3

	下行实例 result    eg
{"result":"Success","status":”OK”}


	基本信息(Basic Information)
通讯协议(Agreement)	HTTP
接口名字(name)	/wifi/file/edit.action
HTTP方法(Method)	get
方法说明	

	上行参数包括：
参数(Parameters)	类型(type)	说明(Explanation)
id	Int(11)	

	下线参数说明：
	变量(Parameters)	类型(type)	说明(Explanation)
7.		status	String	返回状态(Ok,Fail)
8.		result	String	json

	上行实例 eg
http://wifimanage.zoomy-media.com/wifi/file/edit.action?id=1&comkey=Awed@sssuhh

	下行实例 result    eg
{
"status": "Ok",

"comkey": "Awed@sssuhh",
    "result": 
        {
            "id": 1,
            "name": "aaa",
            "url": "aaa",  
            "final_place": "aaa",
            "crt_time": "date1",
            "upd_time": "date2",
            "file_size": 4,
        "md5": "111h"

        }
       
    
}




	基本信息(Basic Information)
通讯协议(Agreement)	HTTP
接口名字(name)	/wifi/file/uniqueName.action
HTTP方法(Method)	get
方法说明	用于判断更新地点是否唯一

	上行参数包括：
参数(Parameters)	类型(type)	说明(Explanation)
name	String	
comkey	String	
id	int	可传可不传（传 为修改 不传为添加）

	下线参数说明：
	变量(Parameters)	类型(type)	说明(Explanation)
9.		status	String	返回状态(Ok,Fail)
10.		result	String	json

	上行实例 eg
http://wifimanage.zoomy-media.com/wifi/file/uniqueName.action?id=1&comkey=Awed@sssuhh&name=aaa

	下行实例 result    eg
{
"status": "Ok",
    "result": "aa already exists",//无值证明没有此名称，有值证明有此名称不可添加
     "id": "1"//存在的地点分类的id
       
    
}




	基本信息(Basic Information)
通讯协议(Agreement)	HTTP
接口名字(name)	/wifi/file/login.action
HTTP方法(Method)	get
方法说明	

	上行参数包括：
参数(Parameters)	类型(type)	说明(Explanation)
name	String	用户名
comkey	String	

	下线参数说明：
	变量(Parameters)	类型(type)	说明(Explanation)
11.		status	String	返回状态(Ok,Fail)
12.		result	String	json

	上行实例 eg
http://wifimanage.zoomy-media.com/wifi/file/login.action?name=aaa&comkey=Awed@sssuhh&name

	下行实例 result    eg
{
"status": "Ok",
    "result": "Success"//登陆成功      
       
    
}