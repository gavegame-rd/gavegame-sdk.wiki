注：channelID，appID 不要写固定值，需从前端传入。

####术语定义表

 名称| 含义 | 说明|
| ------- |:--------:| :-----:|
app_id    |游戏编号 |游戏唯一标识
channel_id|渠道号   |平台标识
app_key   |游戏   |调用SDK时需要
secret_key   |密钥   |服务器对接时需要
user_id   |用户id   |用户在Gavegame平台的唯一标识
login_token   |密钥   |服务器对接时需要
secret_key   |登陆session   |用来验证用户登陆合法性
sevenga_order_id   |订单号   |Gavegame订单号
server_base_url   |服务器基础地址   |Gavegame服务器基础地址

###文档结构：
[***1.基本介绍***](#title_1)	
[***2.基本流程***](#title_2)<br>
--[2.1登录](#2.1)<br>
--[2.2 支付验证（通知模式）](#2.2)<br>
--[2.3 获取数据接口格式](#2.3)<br>
[***3.Gavegame服务器查询接口***](#title_3)<br>
--[3.1 登录验证](#3.1)<br>
--[3.2  功能描述](#3.2)<br>
--[3.3 接口地址](#3.3)<br>
--[3.4 传入参数格式](#3.4)<br>
--[3.5 返回格式](#3.5)<br>
--[3.6 返回数据说明](#3.6)<br>
[***4.Gavegame服务器通知接口***](#title_4)<br>
--[4.1 支付通知结果](#4.1)<br>
--[4.2 功能描述](#4.2)<br>
--[4.3  接口地址(Http GET)](#4.3)<br>
--[4.4 传入参数格式](#4.4)<br>
--[4.5 4.5返回格式](#4.5)<br>
--[4.6 返回数据说明](#4.6)<br>
--[4.7 注意事项](#4.7)<br>
[***5.注意事项***](#title_5)<br>
[***6.附录***](#title_6)<br>
--[6.1 签名生成规则](#6.1)<br>
--[6.2 签名生成示例](#6.2)<br>
--[6.3 状态码说明](#6.3)<br>


## <span id="title_1">1.基本介绍</span>


  游戏开发者使用Gavegame游戏SDK接入时，会拿到app_id, channel_id, app_key和secret_key这些信息。
app_id是Gavegame分配给游戏的唯一id；channel_id是游戏所上的平台，如google play的channel_id是1，
app store的channel_id是2。app_key用来验证游戏前端请求，secret_key用来验证游戏服务器和Gavegame服务器间通信，
比如用户登陆认证和支付回调，  
<font color=red>请妥善保管secret_key，不要写到前端代码中。</font> 

  网络游戏需要用户进行登陆，如平台不要求使用平台账号，则使用Gavegame账号完成注册、登陆。用户登陆成功后，
SDK会返回用户user_id和用户的登陆凭证login_token给游戏，游戏需要使用user_id和login_token与Gavegame服务器验证用户是否合法。
<br>

支付流程是异步进行的，并需要Gavegame服务器验证用户的支付订单，在验证完成后，Gavegame服务器会通知游戏服务器。具体流程：
   用户发起支付，SDK与支付渠道通信弹出支付界面，用户完成支付，SDK返回支付结果，如果支付成功， 
Gavegame服务器与支付渠道验证订单完成后，会使用游戏方提供的服务器回调地址通知游戏服务器，
请在给用户操作完订单（加金币、成为VIP等）后返回处理结果。如果请求失败，服务器会继续尝试。
因为网络等原因，Gavegame服务器有可能对成功的订单再次通知，为防止重复加金币，游戏服务器需要做好对同一订单重复通知的处理。

## <span id="title_2">2.基本流程</span>
### <span id="2.1">2.1 登录</span>
 ![mulv_1](pic/pic1.png)
### <span id="2.2">2.2支付验证（通知模式)</span>
 ![mulv_2](pic/pic2.png)
 			
 在创建订单时，建议传入game_extra字段，记录游戏自身的订单号等信息，这个字段会在支付成功通知游戏服务器时携带
 <br>
 ![mulv_3](pic/pic3.png)
 
### <span id="2.3">2.3获取数据接口格式</span>

【调用方式】
<br> 
 数据通过HTTP GET方式传输到接口地址
<br> 
【传入参数】
<br>
Request_url?参数1=值1&参数2=值2&….&参数n=值n，文本参数值需根据情况对其UrlEncode，以避免因文本参数值中包含&=等引起的参数解析错误 
<br>
 【请求地址】
 <br>   
        
         请求基础地址server_base_url为http://server+app_id.service.tiancigame.cn/api/server 
         
         
【通信安全】
<br>
参数中带有数据校验的签名sign
<br>
【签名规则】
<br>
1.	将请求参数串与secret_key拼接生成待签名串，即：参数1=值1&参数2=值2&….&参数n=值n &secret_key=xxx，注意参数串就是最终发送的结果串，参数值需要进行urlencode


<br>
2.	用sha1算出上述串的sha1值，然后作为sign的值拼接在原请求后。最终请求参数串为：参数1=值1&参数2=值2&….&参数n=值n &sign=yyy
<br>	
【回传参数】
<br>
（json格式数据）{"返回参数1":"返回值1","返回参数2":"返回值2",….,"返回参数n":"返回值n"}
<br>
【回传约定】
<br>
	Gavegame服务器http请求成功时，返回为{‘ret’=>’状态码’, ‘data’=>’返回数据（json格式字符串）’}，ret状态码为0时表示结果正常，如有数据返回则在data中可以拿到；ret状态为非0时，根据状态码确定错误情况。	


## <span id="title_3">3.Gavegame服务器查询接口</span>

#### <span id="3.1">3.1 登录验证(HTTP GET)</span>

#### <span id="3.2">3.2 功能描述</span>

检查用户登入时的login_token是否有效

####<span id="3.3">3.3 接口地址</span>

<br>

    正式：http://server+app_id.service.tiancigame.cn/api/server/check_user

    测试：http://test.tiancigame.cn/api/server/check_user
    
####<span id="3.4">3.4 传入参数格式</span>

参数名| 参数类型| 参数说明 | 备注|
| -------  | ------- |:--------:| -----:|
app_id    |string |游戏id|必选
channel_id   |string |渠道id|必选
user_id   |string |用户id|必选
login_token    |string |登陆凭证|必选
sign    |string |签名|必选 

####<span id="3.5">3.5返回格式</span>

参数名|含义|
| ------- |:--------:|
ret  |状态码
data  |数据

####<span id="3.6">3.6返回数据说明</span>

ret状态码有3种，0为验证成功，-5000为请求格式错误，-5001为login_token无效

## <span id="title_4">4.Gavegame服务器通知接口
</span>

####<span id="4.1">4.1支付结果通知</span>

####<span id="4.2">4.2功能描述</span>
通知游戏服务器用户订单完成。

####<span id="4.3">4.3接口地址(Http GET)</span>
游戏服务器需要提供一个回调url供Gavegame服务器验证订单后通知订单验证结果，如果多个服务器有不同的地址，需提供服务器通知url列表。建议提供正式，测试两套回调url。

####<span id="4.4">4.4传入参数格式</span>

参数名| 参数类型| 参数说明 | 备注|
| -------  | ------- |:--------:| -----:|
user_id   |string |用户id|必选
product_id   |string |商品id|必选
amount   |float|支付金额（元）|必选
sevenga_order_id  |string |Gavegame订单号|必选
server_id    |string |区服id，创建订单时传入|必选
game_extra    |string |创建订单时传入的extra字段|必选
purchase_at   |string |用户支付时间，timestamp值，精确到秒|必选
payment_type  |string |用户支付方式|必选
sign |string |签名|必选

<font color=red>注意：请求生成sign的方式与游戏服务器请求时生成sign的方式相同, 对key和value做urlencode（即：签名的计算的参数顺序，按照这个表格给的参数顺序拼接，拼接的字符串时候需要对key和value做urlencode）。</font>

####<span id="4.5">4.5返回格式</spn>

参数名|含义|
| ------- |:--------:|
ret  |状态码
data  |数据

####<span id="4.6">4.6返回数据说明</span>

游戏服务器需要返回json数据：
<br>
成功完成该订单，
ret=0, msg=’OK’
<br>
未完成订单，可能是订单号、用户id或商品id没找到
ret=-1, msg=’具体原因’
<br>
####<span id="4.7">4.7注意事项</span>

<font color=red>为了防止Gavegame服务器重复通知带来给用户重复加钱，游戏服务器需要维护是否处理过该订单的状态。另外，当Gavegame服务器通知了已经处理过的订单时，仍按1成功完成该订单返回。</font>
<br> 
在游戏服务器返回异常的情况下，Gavegame服务器会间隔1分钟、10、30分钟、60分钟、120分钟、1天重试通知。

## <span id="title_5">5 注意事项</span>
在测试时请在SDK中开启测试模式，并在服务器验证时使用测试url。测试服务器和正式服务器连接不同的数据库，因此账号不互通。

## <span id="title_6">6 附录</span>
####<span id="6.1">6.1注意事项</span>

1.	将请求参数串与secret_key拼接生成待签名串，即：参数1=值1&参数2=值2&….&参数n=值n &secret_key=xxx，注意参数串就是最终发送的结果串，参数值需要进行urlencode。
2.	用sha1算出上述串的sha1值，然后作为sign的值拼接在原请求后。最终请求参数串为：参数1=值1&参数2=值2&….&参数n=值n &sign=yyy
	
	<br>
	
####<span id="6.2">6.2签名生成示例</span>
1.在未加入签名认证之前开发者向Gavegame服务器请求url参数详细信息为： 
          
          app_id=100&channel_id=1&user_id=77&login_token=1231jsjfjlsf
       
如果参数需要urlencode，请提前进行urlencode。         
          
2.在上述url最后追加secret_key： 
      
     app_id=100&channel_id=1&user_id=77&login_token=1231jsjfjlsf&secret_key=12312313131          
          
          
     
 3.对上述字符串进行Sha1加密生成sign值，拼接在原url后： (请求顺序与生成sign的顺序保存一致)
   
     http://server100.service.tiancigame.cn/api/server/check_user?app_id=100&channel_id=1&user_id=77&login_token=1231jsjfjlsf&sign=37d8afb33b07511d471cf11a5a740006e6b939a0
     
   <br>  
   
####<span id="6.3">6.3状态码说明</spn>

状态码|说明|
| -------------|:---------------:|
0  |成功/验证通过/订单有效
-5000 |请求格式错误
-5001 |login_token无效
-5002 |订单信息错误