## 天赐支付平台SDK接入指南-V2.0.0





| 时间 | 文档版本 | 备注 |
| ------------- |:-------------:| :-----| 
| 2014/09/13 | V1.0.0| 加入生命周期接口<br>调整悬浮窗接口<br>加入绑定游戏信息接口 |
| 2014/11/20 |V1.1.0 | 增加悬浮窗账户信息注册接口<br>增加登出接口 |
| 2015/03/05 | V1.2.0 | 商品描述 |
| 2015/05/20 | V1.3.0|调整权限列表<br>调整AndroidManifest项 |
| 2015/07/16 | V1.4.0 | 调整权限列表<br>修复user类的说明<调整AndroidManifest项> |
| 2015/12/08|  V1.6.0 | 增加两个生命周期接口<br>增加两个获取appID和channelId接口 |
| 2016/7/22 | V1.7.0 | Android6.0适配<br> 调整AndroidManifest配置<br>增加悬浮窗吸边隐藏功能<br>增加权限修改的界面GrantActivity |
| 2017/02/13 | V1.10.0| 增加生命周期<br> 增加登录三方渠道返回的状态<br>修改上传数据接口<br>修改初始化逻辑|
| 2017/05/08 | V1.11.0| 增加身份认证<br> 修改使用游客登录，不提供支付功能<br>修改AndroidManifest.xml</br>替换资源文件<br/>
| 2017/08/14| V1.13.0| 对SDK UI进行修改<br/> 增加悬浮窗切换账号功能<br/>替换资源文件<br/>优化SDK权限问题
| 2017/10/10| V2.0.0| 对SDK UI进行修改<br/> 增加悬浮窗WEB 版本<br/>替换资源文件<br/>

###文档结构：

[***1.概述***](#title_1)<br>
[***2.环境搭建***](#title_2)<br>
--[2.1 参数获取](#2.1)<br>
--[2.2 导入SDK](#2.2)<br>
--[2.3 复制文件](#2.3)<br>
--[2.4 配置 AndroidManifest.xml](#2.4)<br>
--[2.5 设置闪屏](#2.5)<br>
[***3.支付API说明及使用***](#title_3)<br>
--[3.1 使用或继承TivicloudApplication](#3.1)<br>
--[3.2 初始化SDK](#3.2)<br>
--[3.3 用户实体类User](#3.3)<br>
--[3.4 登录接口](#3.4)<br>
--[3.5 切换用户接口](#3.5)<br>
--[3.6 注销用户接口](#3.6)<br>
--[3.7 注册浮窗账号切换消息回调接口](#3.7)<br>
--[3.8 用户游戏信息上传接口](#3.8)<br>
--[3.9 支付接口](#3.9)<br>
--[3.10 退出游戏接口](#3.10)<br>
--[3.11 获取channelID接口](#3.11)<br>
--[3.12 获取appID接口](#3.12)<br>
[***4.FAQ***](#title_4)

### <span id="title_1">1.概述</span>
***
gavegameSDK 是天赐之恒有限公司提供给游戏开发者用于将游戏接入各游戏平台的工具包，包括用户注册、登录、支付及统计等功能。
本文将介绍快速集成gavegameSDK的方法，帮助游戏开发者顺利接入SDK。

注：

1、 所有接口都需按照要求接入，凡在本文中标明 [必接] 的部分，请重点关注并确保接入。

2、若无特殊说明，所有接口请确保在android主线程调用。
### <span id="title_2">2.环境搭建</span>
***
##### <span id="2.1">2.1 参数获取</span>

在天赐SDK使用过程中，需要用到以下参数，请联系对接人员获取。

| 字段 | 参数 | 说明 | 
| --- |:----:|:-----|
| app_id |天赐应用ID|标识游戏项目的唯一ID|
| app_key |天赐应用Key|游戏秘钥，用于前端配置|
| secret_key |支付秘钥|secret_key用于支付校验签名，**请不要配置在客户端**，具体使用方式见服务端接入文档|
##### <span id="2.2">2.2 导入SDK</span>
天赐SDK以library的形式导入至项目，请按照以下步骤导入SDK:

- 下载云视支付平台SDK并解压缩。
- 导入GaveGameSDKRelease工程。
- 进入GaveGameSDKRelease工程Properties,Android选项,勾选IsLibrary选项。
- 在您的工程中引入GaveGameSDKRelease。

##### <span id="2.3">2.3 复制文件</span>
*  复制GaveGameSDKDemo中res/values/目录下的tivicloud_strings.xml文件至您工程的res/values/目录下,各项配置介绍参考**2.5章节**
* 复制GaveGameSDKDemo中assets目录下的TivicloudSDK.xml文件至您工程的assets目录下,各项配置介绍参考**3.2.1章节**
</br>

##### <span id="2.4">2.4 配置 AndroidManifest.xml</span>

***配置相应权限：***
 
 <font color=red>【V1.7.0 Change】有改动，请重新复制</font> 


	<uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
   
    
***相关权限说明：***   

| 权限 | 用途 | 
| ------------- |:-------------| 
| INTERNET| 允许程序联网，以便向我们的服务器端发送数据 |
| READ_PHONE_STATE |获取用户手机的IMEI，用来唯一的标识用户 | 
| ACCESS_WIFI_STATE | 用于统计模块 | 
| ACCESS_NETWORK_STATE |用于统计模块 | 
| SYSTEM_ALERT_WINDOW |允许程序打开窗口使用，悬浮窗应用此权限 | 
| WRITE_EXTERNAL_STORAGE | 用于强制更新模块 | 
| READ_EXTERNAL_STORAGE | 用于强制更新模块| 

***配置Activity：***
    
    
    	<activity
            android:name="com.tivicloud.ui.SplashActivity"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:screenOrientation="portrait" >    
             <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <activity
            android:name="com.tivicloud.ui.origin.OriginalLoginActivity"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:theme="@style/tivic_dialog_activity" >
        </activity>
           <activity
            android:name="com.tivicloud.ui.BindUserName"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:theme="@style/tivic_dialog_activity" >
        </activity>
        <activity
            android:name="com.tivicloud.ui.ExceptionActivity"
            android:configChanges="keyboardHidden|orientation|screenSize" >
        </activity>
        <activity
            android:name="com.tivicloud.ui.pay.PayActivity"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:theme="@style/tivic_dialog_activity" >
        </activity>
        <activity
            android:name="com.tivicloud.ui.GrantActivity"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:screenOrientation="landscape"
            android:theme="@style/tivic_dialog_activity" >
        </activity>
        
         <activity
            android:name="com.tivicloud.ui.user.OriginalUserCenterWebActivity"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:theme="@style/tivic_dialog_activity" >
        </activity>

        <service
            android:name="com.tivicloud.service.SuspensionWindowService"
            android:exported="false" >
            <intent-filter>
                <action android:name="fxService" />
            </intent-filter>
        </service>
        <service
            android:name="com.tivicloud.service.DownloadService"
            android:exported="false" >
        </service>
        <service
            android:name="com.tivicloud.service.StatService"
            android:exported="false" >
        </service>
	
		<!-- Bugly 配置请根据实际情况接入 参数请联系技术人员获取配置-->
		<!-- 配置APP ID -->
        <meta-data
            android:name="BUGLY_APPID"
            android:value="4472b33335" />
        <!-- 配置APP版本号 -->
        <meta-data
            android:name="BUGLY_APP_VERSION"
            android:value=“1.3.0” />
        <!-- 配置APP渠道号 -->
        <meta-data
            android:name="BUGLY_APP_CHANNEL"
            android:value="gavegame” />
        <!-- 配置Bugly调试模式（true或者false） -->
        <meta-data
            android:name="BUGLY_ENABLE_DEBUG"
            android:value="false" /> 
            
##### <span id="2.5">2.5 设置闪屏 <font color=red>[必接]</font></span>

 <font color=red>各运营商或渠道均有闪屏要求，故此闪屏项为必接项。 </font>
 
 ***2.5.1 修改主Activity***
 
 若渠道及运营商自带闪屏接口，则会优先调用渠道闪屏, 之后调用SDK闪屏，最后启动游戏原先入口Activiy 。
 
设置启动Activity为闪屏Activity , 请在AndroidManifest文件下进行如下改动:
	
		//设置启动Activity为SplashActivity
        <activity
            android:name="com.tivicloud.ui.SplashActivity"
            android:configChanges="keyboardHidden|orientation|screenSize"
            android:screenOrientation="landscape" > //设置闪屏横竖屏
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
***2.5.1 修改配置文件***

设置完成之后配置原入口(主)Activity至配置文件tivicloud_strings.xml中，闪屏结束后将根据配置调用原入口（主）Activity, tivicloud_strings.xml配置说明如下：
	
	<?xml version="1.0" encoding="utf-8"?>
	<resources>
		<string name="tivic_exit_title">是否退出游戏?</string> \退出 Dialog 标题
		<string name="tivic_exit_confirm">确定</string>       \退出 Dialog 确认项 文字
		<string name="tivic_exit_cancel">再玩玩</string>      \退出 Dialog 取消项 文字
    	<string name="tivic_splash_path_1"></string>         \闪屏图片1 路径(只允许位于assests下)
		<string name="tivic_splash_path_2"></string>         \闪屏图片2 路径(只允许位于assests下)
    	<string name="tivic_splash_path_3"></string>         \闪屏图片3 路径(只允许位于assests下)
		<string name="tivic_splash_path_4"></string>         \闪屏图片4 路径(只允许位于assests下)
		<string name="tivic_splash_path_5"></string>         \闪屏图片5 路径(只允许位于assests下)
		<string name="tivic_splash_duration">5</string>      \闪屏间隔(单位毫秒，不能为空)
    	<string name="tivic_main_activity">com.tivicloud.demo.MainActivity</string> \主Activity
	</resources>
<font color=red> 注意事项如下：

- tivic_main_activity 需填写原入口Activity完整包名及类名
- tivic_splash_path_x 为空串时则默认跳过该闪屏 ，最多支持5张闪屏
- tivic_splash_path_x 即闪屏图片只能位于assets下
- tivic_splash_duration 闪屏间隔不得为空，单位为毫秒

</font>




### <span id="title_3">3.API说明及使用</span>
***

##### <span id="3.1">3.1 使用或继承TivicloudApplication <font color=red>[必接]</font></span>
	import com.tivicloud.engine.TivicloudApplication
	
  	public class YourApplication extends TivicloudApplication
  	...
 并在AndroidManifest中进行配置:

	<application
      ...
      android:name="YourApplication"
      ...>
    

##### <span id="3.2">3.2 初始化SDK <font color=red>[必接]</font></span>
***3.2.1配置TivicloudSDK.xml***
	

	<?xml version="1.0" encoding="utf-8"?>
	<TivicloudSDK>
 	 <RunConfig
 	 	 <!-- 应用ID -->   
    	 appId="Your AppId"  
    	 <!-- 应用Key -->  	 
     	 appKey="Your AppKey"
     	 <!-- 渠道ID -->
     	 channelId="1" 
     	 <!-- 三方SDK，默认为空 -->
     	 extraSDK=""
     	 <!-- 强更开关 -->
     	 checkVersion="true"
     	 <!-- 正式环境请配置为false-->
     	 debug="true"
     	 <!-- 横竖屏配置-->
     	 screenOrientation="landscape"
     	 <!-- 语言-->
     	 language="zh" />
     	 
	</TivicloudSDK>

***3.2.2 初始化接口***<font color=red>[必接]</font>




初始化请于主Activity的onCreate生命周期中执行,需保证在其他天赐SDK接口调用前调用，调用初始化方法如下：

	@Override
	protected void onCreate() {
	
		TivicloudPlatform.init(this,
                new TivicloudPlatform.PlatformInitCompleteCallback() {

                    @Override
                    public void onPlatformInitComplete(int code) {
                        switch (code) {
                            case PlatformInitCompleteCallback.SUCCESS:

                                /**
                                 *  初始化成功，注意线程不保证为调用时线程，若有线程安全考量，请自行处理线程，示例中抛出至主线程
                                 */

                                new Handler(Looper.getMainLooper())
                                        .post(new Runnable() {
                                            @Override
                                            public void run() {

                                                /**
                                                 * 执行游戏初始化操作
                                                 */

                                                selfInit();
                                            }
                                        });
                                break;

                            default:

                                /**
                                 *  其他情况均为失败情况，建议提示用户后退出或重启游戏
                                 */

                                finish();
                                break;
                        }
                    }

                });

***3.2.3 各生命周期接口***<font color=red>[必接]</font>

<font color=red> 各生命周期接口请仔细核对，不要遗漏</font>    

	 @Override
    protected void onPause() {
        // TODO Auto-generated method stub

        super.onPause();
        TivicloudPlatform.getInstance().onActivityPause();
    }
	@Override
    protected void onResume() {
        // TODO Auto-generated method stub

        super.onResume();
        TivicloudPlatform.getInstance().onActivityResume();
    }
	@Override
    protected void onStart() {

        super.onStart();
        TivicloudPlatform.getInstance().onActivityStart();
    }
	@Override
    protected void onStop() {

        super.onStop();
        TivicloudPlatform.getInstance().onActivityStop();
    }
	@Override
    protected void onDestroy() {

        super.onDestroy();
        TivicloudPlatform.release();
        System.exit(1);      
    }
	@Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    
        TivicloudPlatform.getInstance().onActivityResult(requestCode,
                resultCode, data);
                
        super.onActivityResult(requestCode, resultCode, data);
    }
	//v1.6.0新增部分！
	@Override
    protected void onRestart() {
        // TODO Auto-generated method stub
        super.onRestart();

        TivicloudPlatform.getInstance().onActivityRestart();

    }
		
	//v1.6.0新增部分！
	@Override
    protected void onNewIntent(Intent intent) {
        // TODO Auto-generated method stub

        super.onNewIntent(intent);

        TivicloudPlatform.getInstance().onActivityNewIntent(intent);
    }
	//v1.10.0新增部分！
	@Override
    public void onConfigurationChanged(Configuration newConfig) {
        super.onConfigurationChanged(newConfig);

        TivicloudPlatform.getInstance().onActivityConfigurationChanged(newConfig);

    }
	//v1.13.0新增部分！
  	@TargetApi(23)
    public void onRequestPermissionsResult(int requestCode,
                                           String[] permissions, int[] grantResults) {
                                           
        TivicloudPlatform.getInstance().onRequestPermissionsResult(requestCode,
                permissions, grantResults);
                
        super.onRequestPermissionsResult(requestCode, permissions, grantResults);
    }		


		
##### <span id="3.3">3.3 用户实体类User</span>
用户完成登录后，可通过用户实体类 **User** 获取用户信息，使用 **UserID** 作为该用户在天赐平台的唯一标识

	* String user.getUserId();                  获得用户ID
  	* String user.getDisplayName();             获得用户昵称
 	* String user.getToken();                   获得登录Token
  	* String user.getThirdPlatformName();       获得第三方平台名称
  	* String user.getThirdPlatformUserId();     获得第三方用户ID
  
##### <span id="3.4">3.4 登录接口（请在点击登录按钮时调用此接口）</span><font color=red>[必接]</font> 


	TivicloudPlatform.getInstance().getUserManager().requestLogin(this, new UserLoginHandler() {

            @Override
            protected void onLoginSuccess(final User user) {
                /**
                 *  登陆成功,获得ID及Token
                 */

                String userID = user.getUserId();
                String token = user.getToken();

            }

            @Override
            protected void onUserCancel() {
                /**
                 *  用户取消登陆
                 */
            }

            @Override
            protected void onLoginFailed() {
                /**
                 *  登陆失败
                 */
            }

            @Override
            protected void onTPLoginFailed(String reason) {
                /**
                 *  三方SDK登陆失败透传
                 */
            }
        }); 

##### <span id="3.5">3.5 切换用户接口</span> [选接]
<font color=red>不推荐此接口，切换用户建议采用先登出再登入方式切换用户</font> 

	TivicloudPlatform.getInstance().getUserManager().requestSwitchUser(this,new SwitchUserHandler(){

                    @Override
                    protected void onUserCancel() {
                        /**
                         * 用户取消切换
                         */
                    }

                    @Override
                    protected void onNewUserLogin(User user) {
                        /**
                         *新用户登陆
                         */
                    }

                    @Override
                    protected void onOldUserLogout(User user) {

                        /**
                         * 旧用户注销
                         */
                    }

                    @Override
                    protected void onLoginFailed() {

                        /**
                         * 切换账户失败
                         */

                    }
                });	
	
##### <span id="3.6">3.6 注销用户接口</span><font color=red>[必接]</font>  

	TivicloudPlatform.getInstance().getUserManager().requestLogout(new UserLogoutHandler() {

                    @Override
                    protected void onUserNotLogin() {

                        /**
                         * 用户未登入
                         */

                    }

                    @Override
                    protected void onLogoutSuccess(User user) {

                        /**
                         * 用户注销成功
                         */

                    }
                }); 
##### <span id="3.7">3.7 注册浮窗账号切换消息回调接口</span><font color=red>[必接]</font>  

<font color=red>【V1.7.0 Change】请务必保证在SDK初始化成功之后调用该接口</font> 

	TivicloudPlatform.getInstance().getToolbarManager()
                .registerAccountEvent(this, new AccountEventHandler() {

                    @Override
                    protected void onAccountLogout() {
                        // TODO Auto-generated method stub
                        /**
                         * 保留，无需处理
                         */
                    }

                    @Override
                    protected void onAccountLogin() {
                        // TODO Auto-generated method stub
                        /**
                         *  保留，无需处理
                         */
                    }

                    @Override
                    protected void onAccountChange() {
                        // TODO Auto-generated method stu
                        /**
                         *  浮窗用户切换
                         *  此回调下进行退出至游戏登陆界面操作
                         */
                    }
                });
 	 
##### <span id="3.8">3.8 用户游戏信息上传接口</span>
 ***3.8.1 用户信息实体类***<font color=red>[必接]</font>

用户信息实体类 GameUserInfo 为游戏方传入的游戏内用户信息，当玩家首次创建角色、进入服务器、升级、修改角色名时需要构建该实体类进行用户信息上传。
 
 ````
GameUserInfo info = new GameUserInfo(); 

  /**
   *  以下信息必须传入
   */
 
info.setUserId(String)      		//设置游戏内用户ID 
info.setUsername(String)    		//设置游戏内用户名(角色名)
info.setServerId(String)    		//设置服务器ID
info.setServerName(String)  		//设置服务器名称
info.setUserLevel(int)      		//设置玩家等级
info.setRoleCreateAt(String)        //设置角色创建时间(时间戳的方式 单位：秒) 获取服务器存储的时间，不可用手机本地时间 
info.setVipLevel(int)               //设置vip等级

   /**
    * 设置上传场景
    * String
    * 必传
    * 四种情景,注意区分大小写
    * "CreateRole"   创建角色
    * "EnterServer"  进入区服
    * "LevelUp"      升级
    * "ChangeName"   修改名称
    */
 
info.setType(String)  


  /**
   *  以下信息选择传入
   */      


info.setProfessionRoleId(String)     //设置职业称号ID 
info.setProfessionRoleName(String)   //设置职业称号
info.setPower(String)                //设置战力值 
info.setPartyId(String)              //设置公会ID
info.setPartyName(String)            //公会名称
info.setBalance(HashMap)             //设置游戏内货币 
info.setExtraData(HashMap)           //设置扩展字段

  /**
   *  其中，游戏内货币可上传多种，具体方式如下   
   */  

BalaceInfo balaceInfo1 = new BalaceInfo("1","金币","1000");
BalaceInfo balaceInfo2 = new BalaceInfo("1","钢材","1000");

HashMap<String,BalaceInfo> map = new HashMap();
map.put("货币1",balaceInfo1);
map.put("货币2",balaceInfo2);
info.setBalance(map);	


  /**
   *  设置扩展字段
   */  

HashMap<String, String> extra=new HashMap<>();
extra.put("扩展1", "扩展信息1");
extra.put("扩展2", "扩展信息2");
info.setExtraData(extra);

 
 

````

 
  
***3.8.2 绑定用户游戏信息<font color=red>[必接]</font>（注意：在第一次创建角色时调用此接口）***

<font color=red>上传场景：CreateRole 创建角色时调用此接口。</font>

    TivicloudPlatform.getInstance().getUserManager().bindGameUserInfo(info);


***3.8.3 更新用户游戏信息***<font color=red>[必接]</font>


<font color=red>特别注意：需要区分以下场景，分别对应不同场景时调用时机</font>

场景1: 进入区服 "EnterServer"   <font color=red>在创建角色信息之前，请不要调用此状态</font>
 
场景2: 角色升级  "LevelUp"   

场景3: 修改角色名称  "ChangeName" 


    TivicloudPlatform.getInstance().getUserManager().updateGameUserInfo(info);






##### <span id="3.9">3.9 支付接口</span><font color=red>[必接]</font>

***3.9.1支付参数*** 

支付API: public static void pay(PaymentRequest request, PaymentHandler handler)

参数介绍：
PaymentRequest支付请求类实体，需要填充如下字段：

| Setter | 类型 | 说明 |
| ------------- |:-------------:|:-----|
| setProductId | String| 商品ID |
| setProductName | String | 商品名称 |
| setProductDescription | String | 商品描述 |
| setAmount | float |商品价格，单位为元 |
| setCurrency | String | 货币单位，默认为“cny” |
| setGameUserId | String | 游戏用户ID |
| setGameUsername | String | 游戏用户名称  |
| setGameExtra | String | 游戏附加信息 |
| setServerId | String | 服务器标识|
| setServername | String | 服务器名称|
| setGameUserLevel | String |角色等级|
| setCount | int |设置商品数量，现只支持单商品购买|


PaymentHandler,支付回调：

	   * onPaymentSuccess(PaymentEvent event)  支付成功
       * String event.getOrderId()   		   获得订单编号
       * String event.getProductId() 		   获得商品ID
 	   * onUserCancel()                        用户取消支付
 	   * onPaymentFailed()                     支付失败
  	   * onPaymentProcessing()                 支付处理中
   	   * onUserTokenUnavailable()              用户token验证失败
 	   * onServerError()                       服务器错误
***3.9.2支付示例*** 
	
				/**
                 * 构建支付请求实体类
                 */

                PaymentManager.PaymentRequest request = new PaymentManager.PaymentRequest();

                /**
                 * 以下均为必传项
                 */

                // 商品ID
                request.setProductId("android.test.purchased");
                // 商品名称
                request.setProductName("测试月卡");
                // 商品描述
                request.setProductDescription("测试月卡");
                // 商品价格
                request.setAmount(648.00f);
                // 区服ID(和玩家登陆区服保持一致)
                request.setServerId("10");
                // 区服名称(和玩家登陆区服保持一致)
                request.setServerName("测试1服");
                // 角色ID
                request.setGameUserId("110");
                // 角色名称
                request.setGameUsername("Wen");
                // 设置货币单位
                request.setCurrency("TWD");
                // 透传字段
                request.setGameExtra("extra");
                // 设置数量，暂支持单商品购买
                request.setCount(1);
                //设置角色等级
                request.setGameUserLevel("10");


                /**
                 * 拉起支付
                 */


                TivicloudPlatform
                        .getInstance()
                        .getPaymentManager()
                        .requestPay(MainActivity.this, request,
                                new PaymentHandler() {

                                    @Override
                                    protected void onPaymentSuccess(
                                            PaymentEvent event) {

                                        /**
                                         *  支付成功
                                         */


                                        showToast("Payment Success , orderId : "
                                                + event.getOrderId());

                                    }

                                    @Override
                                    protected void onUserCancel() {

                                        /**
                                         * 用户取消支付
                                         */

                                        showToast("User Cancel Payment.");
                                    }

                                    @Override
                                    protected void onPaymentFailed() {

                                        /**
                                         * 支付失败
                                         */
                                        showToast("Payment Failed.");
                                    }

                                    @Override
                                    protected void onUserTokenUnavailable() {

                                        /**
                                         * 用户token验证失败
                                         */
                                        showToast("The token of user is unavailable.");
                                    }

                                    @Override
                                    protected void onServerError() {

                                        /**
                                         * 服务器错误
                                         */
                                        showToast("Payment Failed Cause Server Error.");
                                    }

                                    @Override
                                    protected void onPaymentProcessing() {

                                        /**
                                         * 支付处理中，应按照支付成功处理
                                         */
                                        showToast("Payment Failed Cause Server Error.");
                                    }

                                });
	
##### <span id="3.10">3.10 退出游戏接口</span><font color=red>[必接]</font>
在 **onBackPressed** 及游戏退出选项中，调用退出游戏接口
	
	TivicloudPlatform.getInstance().exit(this, new ExitHandler() {

            @Override
            protected void onExit() {
                // TODO Auto-generated method stub

                /**
                 * 玩家选择退出
                 */

                finish();

            }

            @Override
            protected void onCancel() {
                // TODO Auto-generated method stub

                /**
                 * 玩家选择取消退出
                 */


                Toast.makeText(MainActivity.this, "Cancel", Toast.LENGTH_LONG)
                        .show();


            }
        });     
  	
##### <span id="3.11">3.11 获取channelID接口</span>
您可通过以下方式获得当前渠道号，当由天赐对您的游戏包进行二次分发时，**可能会动态改变配置中的ChannelID**，因此，建议您通过此方式动态获取ChannelID以上传后台或请求用户验证接口。

	String channelID = TivicloudPlatform.getInstance().getChannel();
##### <span id="3.12">3.12 获取appID接口</span>
您可通过此方式获得当前产品的唯一标识

	String appID = TivicloudPlatform.getInstance().getAppID();



		
	
### <span id="title_4">4.FAQ</span>
***
##### 待更新