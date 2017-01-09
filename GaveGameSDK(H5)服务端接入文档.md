1.简述

渠道通过iframe的形式加载CP的H5游戏，通过前端js接口与后端api接口来实现用户信息互通和支付功能

2.基本流程

2.1 登陆

[[https://ks3-cn-beijing.ksyun.com/gave-game/statics/doc/img/h5-user-login.jpg]]

说明：

（1）用户在web浏览器中点击进入游戏启动do_login

（2）渠道服务器收到用户login请求后进行内部处理（注意：此时用户已经完成了对渠道端的登录授权），此时渠道根据登录回调url携带用户信息请求GaveGame服务器

（3）GaveGame服务器收到渠道登录请求后，根据携带的参数到渠道服务器验证（有的渠道自行校验签名即可）

（4）校验用户信息完成后，对用户信息进行入库操作

（5）将用户信息二次封装，携带信息请求CP服务器

（6）CP收到信息后，到GaveGame服务器校验

（7）校验完成后，CP启动游戏，用户登录完成

注意：
（1）上述流程全部在渠道的web页面中进行，web页面中加载了渠道的js-sdk
（2）游戏是内嵌在iframe框架中的


2.2 支付

![](https://ks3-cn-beijing.ksyun.com/gave-game/statics/doc/img/h5-user-pay.jpg)

说明：

（1）用户在h5游戏中点击登录，前端发起请求到CP后端创建订单

（2）CP完成订单创建后，返回前端订单号等信息

（3）CP前端向 GaveGame发起订单创建请求

（4）GaveGame完成订单创建后返回前端GaveGame订单信息

（5）前端JS封装信息调用渠道JS-SDK支付接口

（6）启动支付，用户完成支付

（7）支付完成后，同步返回前端页面支付结果

（8）渠道服务器向GaveGame服务器发送支付收据

（9）GaveGame服务器完成支付校验后想CP服务器发送支付结果

（10）CP发货，支付流程结束

3.API

3.1 用户登录

3.1.1 功能描述：用户通过渠道登录授权登录游戏

3.1.2 接口地址：CP提供登录回调

3.1.3 参数格式：

|参数名|参数类型|参数说明|备注|
|:-------------:|:-------------:|:-------------:|:-------------:|
|user_id|string|用户ID|必选|
|login_token|string|用户登录token|必选|
|channel_id|string|渠道ID|必选|
|login_time|timestamp|用户登录时间戳|必选|

3.1.4 示例：

http://CP登录回调?user_id=59921&login_token=563f5ba8c30baacda15f64bd87206127&channel_id=7001&timestamp=1480971668


3.2 校验Token

3.2.1 功能描述：校验用户login_token

3.2.2 接口地址:

```
     测试服地址：http://test.tiancigame.cn/api/server/check_user
     线上服地址：http://service.tiancigame.cn/api/server/check_user
```

3.2.3 请求方式：GET

3.2.4 参数格式：

|参数名|参数类型|参数说明|备注|
|:-------------:|:-------------:|:-------------:|:-------------:|
|app_id	|string	|游戏ID	|必选|
|channel_id	|string	|渠道ID|	必选|
|user_id	|string	|用户ID|	必选|
|login_token	|string	|用户登录token|	必选|
|sign	|string	|签名|	必选|

app_id，channel_id均由gavegame提供，user_id，login_token由用户登录获得

签名计算方法：

（1）在未加入签名认证之前开发者向Gavegame服务器请求url参数详细信息为：

      app_id=100&channel_id=1&user_id=77&login_token=1231jsjfjlsf
如果参数需要urlencode，请提前进行urlencode。

（2）在上述url最后追加secret_key：

 app_id=100&channel_id=1&user_id=77&login_token=1231jsjfjlsf&secret_key=12312313131    

（3）对（2）中生成的字符串做sha1，得到的值即为sign 
     
（4）将sign拼接在原url后： (请求顺序与生成sign的顺序保存一致)

 http://service.tiancigame.cn/api/server/check_user?app_id=100&channel_id=1&user_id=77&login_token=1231jsjfjlsf&sign=37d8afb33b07511d471cf11a5a740006e6b939a0


3.2.5 返回参数格式：

|参数名|参数类型|参数说明|备注|
|:-------------:|:-------------:|:-------------:|:-------------:|
|ret|	int	|状态码	|必选|
|msg|	string	|消息说明|必选|


4.支付

4.1 支付通知

4.1.1 功能描述：用户支付完成通知游戏服务器

4.1.2 接口地址：CP提供支付通知地址

4.1.3 请求方式：GET

4.1.4 参数格式：

|参数名|参数类型|参数说明|备注|
|:-------------:|:-------------:|:-------------:|:-------------:|
|user_id	|string	|用户ID|	必选|
|product_id	|string	|商品ID|	必选|
|amount		|float |支付金额(元) | 必选|
|sevenga_order_id |string|	gavegame订单号|	必选|
|server_id	|string|	用户游戏区服ID|	必选|
|game_extra	|string|	游戏透传信息|	必选|
|purchase_at   |string |用户支付时间，timestamp值，精确到秒|必选
|payment_type	|string|	用户支付方式|	必选|
|sign	|string|	签名|	必选|

签名中参数的顺序按照表格中的顺序添加

sign计算方法：将请求参数串(参数顺序按照表中参数顺序)与secret_key拼接生成待签名串，即：参数1=值1&参数2=值2&….&参数n=值n &secret_key=xxx，注意参数串就是最终发送的结果串，参数值需要进行urlencode，用sha1算出上述串的sha1值，得出的结果就是sign

4.1.5 返回参数格式:

|参数名|参数类型|参数说明|备注|
|:-------------:|:-------------:|:-------------:|:-------------:|
|ret|	int|	状态码|	必选|
|msg|	string|	返回消息说明|	必选|


游戏服务器收到支付通知后，要按照上述格式返回json数据

成功完成该订单，ret=0，msg = 'OK'
未完成订单，可能是订单号、用户id或商品id没找到 ret=-1, msg='具体原因'

说明：

为了防止Gavegame服务器重复通知带来给用户重复加钱，游戏服务器需要维护是否处理过该订单的状态。另外，当Gavegame服务器通知了已经处理过的订单时，仍按1成功完成该订单返回。 

在游戏服务器返回异常的情况下，Gavegame服务器会间隔1分钟、10、30分钟、60分钟、120分钟、1天重试通知。






