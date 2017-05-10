
新标准适用范围
新标准规范要点
三套环境地址
 遵循RESTful风格
 必须基于http 1.1
 建议使用 https
 使用URL定位资源
 使用标准HTTP Methods
 使用HTTP Status Code 表示服务／资源的状态
错误表示规范
 Headers 使用规范
 请求
响应
 3xx系列状态码 和 重定向问题
 缓存处理
 JSON作为数据的表示形式
 Request 消息格式
 Response 消息格式
 消息中的字段说明
 消息格式规范
 命名建议
 API保留字段
 Debug 输出 和 日志追踪
 Debug输出
 日志追踪
 JS 适配
规范分为： 必须、建议、可选、弃用 4个级别。
新标准适用范围
所有面向客户端 和 面向内部服务的 HTTP API；
面向H5的API，经过适配层处理后，也可遵循此标准提供JSONP服务。
新标准规范要点
三套环境地址

开发环境：               http://api.bs.dev.gomeplus.com (内网) 无外网
预生产环境（测试）：         http://api.bs.pre.gomeplus.com (内网)            https://api-bs-pre.gomeplus.com (APP, 浏览器) 
生成环境：                           http://api.bs.pro.gomeplus.com (内网)            https://api-bs.gomeplus.com (外网)
 遵循RESTful风格

 必须基于http 1.1
 建议使用 https
 使用URL定位资源
除特殊情况下，必须用URL来作为资源的标识。
Query Parameters 是URL的一部分，因此以下两种定位风格都是可接受的。
a) https://api.bs.dev.gomeplus.com/v2/user/131
b) https://api.bs.dev.gomeplus.com/v2/user?id=131    (目前使用)
 使用标准HTTP Methods
除个别特殊场景，必须使用标准的HTTP Methods 来标示对资源的操作。
GET 获取URL定位的资源内容；
POST 基于URL定位，创建新的资源；
PUT 基于URL定位的资源，执行创建或更新操作；
DELETE 基于URL定位的资源，执行删除操作。
不同方法是否支持 request body 如下表，必须严格遵守。
GET	N	Y
PUT	Y	Y
POST	Y	Y
DELETE	N	Y
操作（方法）
Request Body
Response Body
 使用HTTP Status Code 表示服务／资源的状态
常用code如下
2xx 成功／已接受
3xx 重定向
4xx 可预期的业务层错误
5xx 非业务预期／容器级错误
200	Success 成功	...	必须	必须
201	Created 已创建	请求成功，并创建了新的资源，常用于POST 和PUT操作	建议	建议
202	Accepted 已接受	但尚未处理，通常用于异步处理的API	可选	建议
301	Moved Permanently 永久迁移	资源或API被迁移到新的URL，API 更名应该使用该code	必须	可选
302	Found 临时重定向	用于基于业务原因，每次被定向到不同的URI的场景	必须	可选
400	Bad Request 请求格式错误	例如请求指定Content-Type为application/json, 实际的请求体为form-url-encoded, 服务端应返回400	必须	必须
401	Unauthorized 未授权	用户loginToken无效 或 access token无效，应使用本错误码	建议	建议
403	Forbidden 禁止访问	API 不存在时（路由不到 action时），应使用本错误码；鉴权成功，但无权限操作，也使用本Code。	建议	建议
404	Not Found 资源不存在	例如 GET /api/v2.0/user?id=xxx 时，xxx用户不存在，报出 404错误。通常查询一个list, 如果list 不存在,建议返回200, 输出空数组 [ ]。	建议	建议
405	Method Not Allowed 不允许该操作	例如某个只读资源，只允许GET操作，但client 执行了put操作，服务端应返回本错误码。	建议	建议
406	Not Acceptable 不可接受	表示 client 请求时Accept 头给定的Content-type、编码等服务端不接受，无法处理。例如Accept期望服务端返回application/xml，但服务端只能处理json格式，报该错误码。	建议	建议
409	Conflict	资源冲突	建议	建议
410	Gone	资源已失效，已过期或已解散。	建议	建议
415	Unsupported Media Type 不支持的媒体类型	表示请求时 Content-Type 指定的类型，服务端不支持。	建议	建议
422	Unprocessable Entity 无法处理的实体	提交数据校验失败时，使用本错误码。	必须	建议
500	Internal Server Error 服务端内部错误	例如服务内部异常、数据库连接失败等，报出该错误码。	必须	必须
Code
表示状态
说明
客户端支持
Server端支持
对于可选和建议支持的code，客户端可以采用降级处理的策略，例如201 code，可以降级视为等同于200 处理。
对于4XX的code，如果接口文档没有特殊说明，客户端可将消息中message字段直接显示。
对于5XX的code，属服务器内部错误，其message字段客户端只能用作日志及问题调查，不能显示给用户。
当4xx 错误时，需要详细错误信息的情况，遵循 V2 - HTTP Status Code 4xx系列错误输出数据规范 
错误表示规范
详见： V2 - HTTP Status Code 4xx系列错误输出数据规范 
 Headers 使用规范
 请求
Content-Type	Y	指定请求body的内容类型 默认charset=utf-8	application/json, application/x-www-form-urlencoded(不建议), multi-part/form-data(用于文件上传)
Accept	Y	表示客户端可接受的内容类型	application/json, application/javascript
x-gomeplus-login-token	N	用户登陆token	 
x-gomeplus-trace-id	N	用于追踪日志记录	 
字段
必须
说明
可选值
响应
Content-Type	Y	指定请求body的内容类型 默认charset=utf-8	application/json, application/javascript
x-gomeplus-trace-id	N	用于追踪日志记录	 
字段
必须
说明
可选值
 3xx系列状态码 和 重定向问题
使用3xx 系列状态码时，response消息一律不包含body。
一般API，只有接口迁移、更名时启用重定向。
对于POST或PUT操作，重定向后，专为GET操作。
一些资源型API，例如用户头像等需要输出图片的特殊API，应视情况使用301或302跳转。
 缓存处理
TODO
 JSON作为数据的表示形式
Request 和 Response 的body 默认Content-Type 为application/json。
 Request 消息格式
建议Request 最外层为 object
例如一个更新圈子信息的请求应该形如
PUT /v1/social/group?id=321 HTTP/1.1
Host api.bs.dev.gomeplus.com
Content-Type: application/json;charset=UTF-8
Accept: application/json
x-gomeplus-login-token: askdj8132k1jjlsdfdsf

{
  "name":"xxx",
  "description":"xxxx",
}
 Response 消息格式
默认情况，服务统一使用包含外层状态封装的JSON Object作为消息体格式。
业务成功时的消息形如：
{
    "message": "",
    "data": {
        "id": 123321,
        "name": "balabala"
    }
}
业务成功时，message为””。
如果没有需要特别表示的内容，data保留空{}即可。
业务失败时，消息形如：
{
    "message": "用户不存在。",
    "data": { }
}
如果涉及客服需要使用的客服错误代码，在Message中体现。
{
    "message": "支付失败。错误代码：1234567",
    "data": { }
}
message是面向用户提供的消息，如果没有特别的错误消息，message留空即可，client 采用默认的消息提示用户。
 消息中的字段说明
message	string	Y	""	N	用于输出面向最终用户的提醒及错误信息。
data	object	Y	{}	N	表示资源实体。接口出错时，data保持{}。
debug	string	N	""	N	当服务端开启debug模式时，debug字段出现在消息体中，debug字段用于输出异常调用栈或其他调试信息。建议在开发测试环境默认开启，预生产环境和生产环境关闭。
字段
类型
必须
默认值
是否可为null
说明
 消息格式规范
使用最贴切的数据类型，避免用 string表示数字，避免用 数字或字符串表示boolean。
同一个概念在不同地方出现，应保持名称相同，结构相同（字段可以为完成信息的子集），应尽量保持相同的数据类型。
建议区分面向客户端的偏展现的接口和纯业务接口。
API应该隐藏不必要的实现，将同一事务多次调用合并为一次调用。
钱数表达，以分为单位的长整型。
时间及时刻表达，以毫秒为单位的长整型。
array数据里，元素的数据类型要保持一致，如果有混排需求，统一封装成object。
明确空数据表示策略，必须在接口定义时就确定数据为空时展现 0、null 或“”或 ｛｝中的哪一种形式。
由于IOS客户端处理null数据的代价很大，数据传递过程中应尽量避免出现null，特殊情况不得不使用null时请在wiki文档中标明。
空array如无特殊需求，表示为 [ ]。
空string 如无特殊需求，表示为“”。
空object类型字段如无特殊需求，该字段不出现在消息中。
boolean 字段无特殊需求不能为空。
空数字类型字段，根据业务场景，双方沟通协定一个合理值作为空值表达。
该消息规范对request和response共同有效。
 命名建议
除个别缩写惯例，建议所有名称均使用英文全写，所有命名与词汇表保持一致。
URL path 和 query parameters 建议使用首字母小写的驼峰风格命名, 例如 /shop?id=xxx。
Headers 中的扩展信息命名方式为 X-Gomeplus-Xxx 的形式。
消息体中的字段建议使用首字母小写的驼峰风格命名。
对于一个资源，资源本身的信息表示，不建议带上前缀。例如 /shop?id=xxx 而不建议 /shop?shopId=xxx
 API保留字段

以下保留字在部分或全部场景里有很大机率使用，因此其他业务参数必须不能与保留参数冲突。
为了方便不同的client使用，API提供URL Query Parameters传参和Header 发送参数两种形式，如果两个参数同时存在，优先取URL传递的参数。
loginToken	HeaderField( X-Gomeplus-Login-Token), Query Parameter	N	string	
用于标示用户登录状态
示例："L8WWgoV13766XDBQ55D63j47"
userId	HeaderField( X-Gomeplus-User-Id), Query Parameter	N	long	
当使用loginToken的时候，必须同时传递userId
示例：1362
accessToken	HeaderField( X-Gomeplus-Access-Token), Query Parameter	N	string｜用于服务认证	 
device	HeaderField( X-Gomeplus-Device), Query Parameter	Y	String	
{OSType}/{OSVersion}/{DeviceModel}/{DeviceId} 主要用于APP统计和适配
示例："Android/5.33.2/Mi3/dsa2432212"
app	HeaderField( X-Gomeplus-App), Query Parameter	Y	String	
{AppId}/{From} 主要用于APP统计和适配
示例："001/0110105010010000"
net	HeaderField( X-Gomeplus-Net), Query Parameter	N	String	
网络类型
示例："Wifi"
accept	HeaderField( Accept), Query Parameter	N	String	
可接受的数据类型
示例："application/json"
traceId	HeaderField( X-Gomeplus-Trace-Id), Query Parameter	N	String	日志追踪代码
jsonp	Query Parameter	N	String	使用jsonp时的回调函数名称
appVersion	Query Parameter	Y	String	
app版本号
示例："1.1.0"
uniqueDeviceId	HeaderField( X-Gomeplus-Unique-Device-Id), Query Parameter	N	String	设备唯一ID（对于iOS：多次重装app也保持不变）
sid	HeaderField( X-Gomeplus-Sid), Query Parameter	N	String	统计用ID，可拼装各种ID，注意要组织好内部格式
参数
传参方式
必填
类型
说明
 device 参数各字段含义
OSType	Android/iOS	 
OSVersion	xx.xx.xx	OS的系统版本
DeviceModel	iPad/iPhone/Samsung Galaxy	 
DeviceId	iOS:推送标示符 Android: mac地址的哈希值	 
参数
数值定义
说明
 app 参数各字段含义
AppId	美信iOS: 001 美信Android: 002 美信Wap: 003 H5：004 PC：005	 
From	具体定义参考 统计相关	 
参数
数值定义
说明
 Debug 输出 和 日志追踪

 Debug输出
Server端开发和测试环境，建议开启debug，详细错误信息和调试信息将在消息体中的 debug字段（字符串）中输出。
由于debug可能包含敏感系统信息，不建议预生产及生产环境开启，如果需要使用，也应该是条件性的开启。（比如针对某个具体用户开启）
 日志追踪
建议基于 traceId （Request 和 Response消息头中的 x-gomeplus-trace-id 字段）实现日志追踪功能，以便快速定位、排查问题。
一个面向客户端的外层接口，当接到调用时，应该为当此请求生成唯一的traceId（可以是UUID），所有此请求关联的调用，产生的日志，都记录此ID。
建议此ID也作为可选参数，在后续的dobbo和http调用中传递。
当请求中已提供traceId，服务框架不再生成新ID，而是沿用指定的ID。无论生成还是指定，该ID均在response 消息中输出。
 JS 适配

建议服务端框架支持自动JS适配，当 accept 包含 application/javascript， 同时通过 jsCallback 参数指定回调函数时，开启JS适配。
开启JS适配后：
HTTP Status Code不再传递状态，一律返回200，消息中增加 status字段，表述该信息。
例如：
Request:
GET /user?id=123&jsCallback= callbackName HTTP/1.1
Host: api.bs.dev.gomeplus.com
...
Response:
HTTP/1.1 200 OK
Content-Type: application/javascript; charset=UTF-8
Content-Length:123

typeof callbackName === "function" && callbackName ({
 "status": 200,
 "message":"",
 "data":{
   "id":123,
   "name":"张三"
  }
});
