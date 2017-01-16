Welcome to the HotelOfMinCat wiki!

Service Api: https://www.zybuluo.com/pfchai/note/633274

预订酒店

请求类型 POST 
请求地址 /api/book_hotel 
请求参数：

字段名称	值类型	描述	是否必须
name	string	姓名	是
phone	string	手机号码	是
startdate	string	入住日期,格式为 年/月/日 如：2017/1/16	是
howlong	int	入住几晚	是
price	float	价钱	是
room	string	房间	是
notes	string	备注信息	否
返回类型：

字段名称	值类型	描述	是否必须
issuccess	Boolean	true或者false	是
errorCode	int	错误码	否
判断房间是否已经被预订

请求类型 GET 
请求地址 /api/hotel/isbooked 
请求参数：

字段名称	值类型	描述	是否必须
room	string	房间	是
startdate	string	入住日期,格式为 年/月/日 如：2017/1/16，表示当天下午至第二天中午时间段	是
返回类型：

字段名称	值类型	描述	是否必须
isbooked	Boolean	true或者false	是
请求房间价格

请求类型 GET 
请求地址 /api/hotel/price 
请求参数：

字段名称	值类型	描述	是否必须
room	string	房间	是
startdate	string	入住日期,格式为 年/月/日 如：2017/1/16，表示当天下午至第二天中午时间段	是
返回类型：

字段名称	值类型	描述	是否必须
price	float	价钱	是
