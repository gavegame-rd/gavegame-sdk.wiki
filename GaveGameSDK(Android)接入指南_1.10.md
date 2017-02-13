## 天赐支付平台SDK接入指南-V1.10.0
注：所有接口都需按照要求接入（如有特殊情况，看情况而定来接入），channelID，appID 不要写固定值，在3.12，3.13 接口分别获取 ，不理解的请和技术联系，不要按照自己理解来接入

更新1.9.0-->1.10.0

1 新增生命周期接口
 2 修改用户游戏信息上传接口
 3 增加登录三方渠道返回的状态



| 时间 | 文档版本 | 备注 |
| ------------- |:-------------:| -----:| 
| 2014/09/13 | V1.0.0| 加入生命周期接口<br>调整悬浮窗接口<br>加入绑定游戏信息接口 |
| 2014/11/20 |V1.1.0 | 增加悬浮窗账户信息注册接口<br>增加登出接口 |
| 2015/03/05 | V1.2.0 | 商品描述 |
| 2015/05/20 | V1.3.0|调整权限列表<br>调整AndroidManifest项 |
| 2015/07/16 | V1.4.0 | 调整权限列表<br>修复user类的说明<调整AndroidManifest项> |
| 2015/12/08|  V1.6.0 | 增加两个生命周期接口<br>增加两个获取appID和channelId接口 |
| 2016/7/22 | V1.7.0 | Android6.0适配<br> 调整AndroidManifest配置<br>增加悬浮窗吸边隐藏功能<br>增加权限修改的界面GrantActivity |
| 2017/02/13 | V1.10.0| 增加生命周期<br> 增加登录三方渠道返回的状态<br>修改上传数据接口<br>修改初始化逻辑|


###文档结构：

[***1.概述***](#title_1)	
[***2.环境搭建***](#title_2)<br>
--[2.1参数获取](#2.1)<br>
--[2.2 导入SDK](#2.2)<br>
--[2.3 复制文件](#2.3)<br>
--[2.4 配置 AndroidManifest.xml](#2.4)<br>
--[2.5 设置闪屏](#2.5)<br>
[***3.支付API说明及使用***](#title_3)<br>
--[3.1使用或继承TivicloudApplication](#3.1)<br>
--[3.2初始化SDK](#3.2)<br>
--[3.3用户实体类User](#3.3)<br>
--[3.4登录接口](#3.4)<br>
--[3.5切换用户接口](#3.5)<br>
--[3.6注销用户接口](#3.6)<br>
--[3.7注册浮窗账号切换消息回调接口](#3.7)<br>
--[3.8用户游戏信息上传接口](#3.8)<br>
--[3.9支付接口](#3.9)<br>
--[3.10退出游戏接口](#3.10)<br>
--[3.11获取channelID接口](#3.11)<br>
--[3.12获取appID接口](#3.12)<br>
[***4.FAQ***](#title_4)

### <span id="title_1">1.概述</span>
***
gavegameSDK 是天赐之恒有限公司提供给游戏开发者用于将游戏接入各游戏平台的工具包，包括用户注册、登录、支付及统计等功能。
本文将介绍快速集成gavegameSDK的方法，帮助游戏开发者顺利接入SDK。
### <span id="title_2">2.环境搭建</span>
***
##### <span id="2.1">2.1 参数获取</span>

请先在GaveGameSDK的管理后台创建App，获得AppKey。
##### <span id="2.2">2.2 导入SDK</span>
天赐支付平台SDK是library库的形式导入至项目中的，请按照以下步骤导入SDK:

- 下载云视支付平台SDK并解压缩。
- 导入GaveGameSDK工程。
- 进入 GaveGameSDK工程Properties,Android选项,勾选IsLibrary选项。
- 在您的工程的Properties,Android选项中,将tivicloud_sdk工程引入。

##### <span id="2.3">2.3 复制文件</span>
复制GaveGameSDKDemo中TivicloudSDK.xml与tivicloud_strings.xml至对应位置。

注：TivicloudSDK.xml位于demo中aeests文件夹下，tivicloud_strings.xml位于res-values文件夹下。

##### <span id="2.4">2.4 配置 AndroidManifest.xml</span>

***配置相应权限：***
 
 <font color=red>【V1.7.0 Change】有改动，请重新复制</font> 


	<uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="com.android.vending.BILLING" />
    <uses-permission android:name="android.permission.READ_PHONE_STATE" />
    <uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.GET_TASKS" />
    <uses-permission android:name="android.permission.SEND_SMS" />
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
   
    
***相关权限说明：***   

| 权限 | 用途 | 
| ------------- |:-------------:| 
| INTERNET| 允许程序联网，以便向我们的服务器端发送数据 |
| READ_PHONE_STATE |获取用户手机的IMEI，用来唯一的标识用户 | 
| ACCESS_WIFI_STATE | 用于统计模块 | 
| ACCESS_NETWORK_STATE |用于统计模块 | 
| SYSTEM_ALERT_WINDOW |允许程序打开窗口使用，悬浮窗应用此权限 | 
| WRITE_EXTERNAL_STORAGE | 用于强制更新模块 | 
| READ_EXTERNAL_STORAGE | 用于强制更新模块| 

***配置Activity：***

<font color=red>增加了WebLoginActivity 【V1.9.0 Change】有改动，请重新复制</font> 	

	
         <!-- GaveGame SDK 配置项 -->
    <activity
        android:name="com.tivicloud.ui.SplashActivity"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:screenOrientation="landscape" >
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
        android:name="com.tivicloud.ui.ExceptionActivity"
        android:configChanges="keyboardHidden|orientation|screenSize" >
    </activity>
<!-- 1.9版本新增的Activity -->
     <activity
        android:name="com.tivicloud.ui.web.WebLoginActivity"
        android:configChanges="keyboardHidden|orientation|screenSize" >
    </activity>
    <activity
        android:name="com.tivicloud.ui.pay.PayActivity"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:theme="@style/tivic_dialog_activity" >
    </activity>
    <activity
        android:name="com.tivicloud.ui.user.OriginalUserCenterActivity"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:theme="@style/tivic_dialog_activity" >
    </activity>
    <activity
        android:name="com.tivicloud.ui.GrantActivity"
        android:configChanges="keyboardHidden|orientation|screenSize"
        android:screenOrientation="landscape"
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
	
##### <span id="2.5">2.5 设置闪屏</span>

 <font color=red>各运营商或渠道均有闪屏要求，故此闪屏项为必接项。 </font>
 
 ***2.5.1 修改主Activity***
 
 若渠道及运营商自带闪屏接口，则会优先调用渠道闪屏, 之后调用SDK闪屏，最后启动游戏原先入口Activiy 。
 
设置启动Activity为闪屏Activity , 请在AndroidManifest文件下进行如下改动:
	
		//1、设置启动Activity为SplashActivity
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
    	<string name="tivic_main_activity">com.tivicloud.demo.MainActivity</string> \主Activit
	</resources>
<font color=red> 注意事项如下：

- tivic_main_activity 需填写原入口Activity完整包名及类名
- tivic_splash_path_x 为空串时则默认跳过该闪屏 ，最多支持5张闪屏
- tivic_splash_path_x 即闪屏图片只能位于assets下
- tivic_splash_duration 闪屏间隔不得为空，单位为毫秒</font>



### <span id="title_3">3.支付API说明及使用</span>
***

##### <span id="3.1">3.1 使用或继承TivicloudApplication</span>
	import com.tivicloud.engine.TivicloudApplication
	
  	public class YourApplication extends TivicloudApplication
  	...
 并在AndroidManifest中进行配置:

	<application
      ...
      android:name="YourApplication"
      ...>
    
若仅使用TivicloudSDK本平台支付，则不强制要求继承或使用TivicloudApplication，若使用SDK并派生至其他 渠道，则必须继承或使用TivicloudApplication。
##### <span id="3.2">3.2 初始化SDK</span>
***3.2.1配置TivicloudSDK.xml***
	
	<?xml version="1.0" encoding="utf-8"?>
	<TivicloudSDK>
 	 <RunConfig
    	 appId="Your AppId,分配的appid"
     	 appKey="Your AppKey分配的appkey"
     	 channelId="1" 
     	 extraSDK=""
     	 checkVersion="是否开启强制更新模式，true开启"
     	 debug="是否开启调试模式，接入时请填入true开启"
     	 screenOrientation="若为横屏模式则设置为 LANDSCAPE"
     	 language="zh" />
	</TivicloudSDK>

***3.2.2 初始化接口***
	
初始化及状态改变，在游戏所在的Activity的相关声明周期方法中，调用TivicloudSDK的如下方法：

	@Override
	protected void onCreate() {
	//...

	TivicloudPlatform.init(this,
	new TivicloudPlatform.PlatformInitCompleteCallback() {
	@Override
	public void onPlatformInitComplete(int code) {
	switch (code) {
    case PlatformInitCompleteCallback.SUCCESS:
    //进行游戏的初始化
    break;
    default:
    //初始化失败
    break;
     }
    }
	});

	}

	@Override
	protected void onPause() {
	TivicloudPlatform.getInstance().onActivityPause();
	super.onPause();
	}
	@Override
	protected void onResume() {
	TivicloudPlatform.getInstance().onActivityResume();
	super.onResume();
	}
	@Override
	protected void onStart() {
	TivicloudPlatform.getInstance().onActivityStart();
	super.onStart();
	}
	@Override
	protected void onStop() {
	TivicloudPlatform.getInstance().onActivityStop();
	super.onStop();
	}
	@Override
	protected void onDestroy() {
	TivicloudPlatform.release();
	super.onDestroy();
	}
	@Override
	protected void onActivityResult(int requestCode, int resultCode, Intent data) {
	TivicloudPlatform.getInstance().onActivityResult(
	requestCode, resultCode, data
	);
	super.onActivityResult(requestCode, resultCode, data);
	}
	//v1.6.0新增部分！
	@Override
	protected void onRestart() {
		// TODO Auto-generated method stub
		TivicloudPlatform.getInstance().onActivityRestart();
		super.onRestart();
	}
	//v1.6.0新增部分！
	@Override
	protected void onNewIntent(Intent intent) {
		// TODO Auto-generated method stub
		TivicloudPlatform.getInstance().onActivityNewIntent(intent);
		super.onNewIntent(intent);
		}
	//v1.10.0新增部分！
	@Override
	protected void onConfigurationChanged(Configuration newConfig) {
		// TODO Auto-generated method stub
			 	TivicloudPlatform.getInstance().onActivityConfigurationChanged(newConfig);
		super.onActivityConfigurationChanged(newConfig);
		}


		
##### <span id="3.3">3.3 用户实体类User</span>
	* String user.getUserId();                  获得用户Id
  	* String user.getDisplayName();             获得用户昵称
 	* String user.getToken();                   获得登录Token
  	* String user.getThirdPlatformName();       获得第三方平台名称
  	* String user.getThirdPlatformUserId();     获得第三方用户ID
  
##### <span id="3.4">3.4 登录接口</span>
	
	//登录:
	TivicloudPlatform.getInstance().getUserManager().requestLogin(this,new UserLoginHandler() {
		@Override
		protected void onLoginSuccess(final User user) {
		//登录成功
		}
		@Override
		protected void onUserCancel() {
		//用户取消
		}
		@Override
		protected void onLoginFailed() {
		//登录失败
		}
		//1.10版本新添加的方法
		@Override
		protected void onTPLoginFailed(String reason) {
		 //reason 透传三方渠道信息。
		}
	});

##### <span id="3.5">3.5 切换用户接口</span>
	TivicloudPlatform.getInstance().getUserManager().requestSwitchUser(new SwitchUserHandler() {
		@Override
		protected void onNewUserLogin(final User user) {
		//新用户登录
		}
		@Override
		protected void onOldUserLogout(final User user) {
		//原用户登出
		}
		@Override
		protected void onUserCancel() {
		//用户取消
		}
		@Override	
		protected void onLoginFailed() {
		//登录失败
		}
	});
	
	
##### <span id="3.6">3.6 注销用户接口</span>
	
	TivicloudPlatform.getInstance().getUserManager().requestLogout(new UserLogoutHandler() {
		@Override
		protected void onLogoutSuccess(final User user) {
		//用户注销
		}
		@Override
		protected void onUserNotLogin() {
		//注销失败，用户未登录
		}
	});
 
##### <span id="3.7">3.7 注册浮窗账号切换消息回调接口</span>
 <font color=red>【V1.7.0 Change】请务必保证在SDK初始化成功之后调用该接口</font> 

	TivicloudPlatform.getInstance().getToolbarManager().registerAccountEvent(this,new AccountEventHandler(){

      @Override
      protected void onAccountChange() {

          // 建议直接返回游戏登陆界面
      	}

      @Override
      protected void onAccountLogin() {
          // 保留

     	}

      @Override
      protected void onAccountLogout() {
          // 保留

      	}

 	 });
 	 
##### <span id="3.8">3.8 用户游戏信息上传接口</span>
 <font color=red>【V1.10.0 Change】请务必重新接入</font>
  
***3.8.1 绑定用户游戏信息（注意：在第一次创建角色时和修改角色名字的调用此接口）***

在玩家创建角色后调用，用户游戏信息实体类GameUserInfo:
 
 - GameUserInfo.setUserId(String) 设置游戏内用户ID
 - GameUserInfo.setUsername(String) 设置游戏内用户名
 - GameUserInfo.setServerId(String) 设置服务器Id
 - GameUserInfo.setServerName(String) 设置服务器名称
 - GameUserInfo.setUserLevel(int) 设置玩家等级
 
 
######1.10版本增加上传的数据
 - GameUserInfo.RoleCreateAt(String) 设置角色创建时间(时间戳的方式 单位：秒)
 - GameUserInfo.setType(String) 设置上传类型 （CreateRole(创建角色)  EnterServer(登录) LevelUp(升 级)  ChangeName(修改名字)）
 - GameUserInfo.setVipLevel(int) 设置vip等级
 
   ######下面字段根据需求选接
   
 - GameUserInfo.setProfessionRoleId(String) 设置职业称号ID 
 - GameUserInfo.setProfessionRoleName(String) 设置职业称号
 - GameUserInfo.setPower(String) 设置战力值 
 - GameUserInfo.setPartyId(String) 设置公会ID
 - GameUserInfo.setPartyName(String) 公会名称
 - GameUserInfo.setBalance(HashMap) 设置游戏币可以设置多种 
 - GameUserInfo.setExtraData(HashMap) 设置扩展字段
  
 
 
 绑定用户游戏信息接口：
 
 	GameUserInfo info = new GameUserInfo();
 	
	info.setUserId("007");
	
	info.setUsername("Ant");
	
	info.setServerId("001");
	
	info.setRoleCreateAt(1486548103);//角色创建时间
	
	info.setType("CreateRole"); 
		
	info.setVipLevel(1); //vip等级
	
	/**
	* 选填信息
	 */
	 
	info.setProfessionRoleId("法师123"); //职业称号ID 
	
	info.setProfessionRoleName("法师");  // 职业称号
	
	info.setPower("100"); // 战力值 
	
	info.setPartyId("0"); // 公会ID 	
	
	info.setPartyName("公会");   // 公会名称
	
		//账号余额  游戏币可以设置多种  
		//balanceid    货币 ID    1
		//balancename  货币名称    钢材 
		//balancenum   货币数额   100
	     HashMap<String, BalaceInfo> balaceInfo=new HashMap<String, BalaceInfo>();
	     
		 balaceInfo.put("balaceInfo",new BalaceInfo("1", "钢材", "100"));
		 
		 balaceInfo.put("balaceInfo2",new BalaceInfo("2", "石油", "100"));
		 
	info.setBalance(balaceInfsso);
		//扩展字段
		HashMap<String, String> ExtraData=new HashMap<String, String>();
		ExtraData.put("ExtraData", "ExtraData");
		
	info.setExtraData(ExtraData);
	TivicloudPlatform.getInstance().getUserManager().bindGameUserInfo(info);

***3.8.2 更新用户游戏信息***

在玩家进入游戏后调用，用户游戏信息实体类GameUserInfo:

 - GameUserInfo.setUserId(String) 设置游戏内用户ID
 - GameUserInfo.setUsername(String) 设置游戏内用户名
 - GameUserInfo.setServerId(String) 设置服务器Id
 - GameUserInfo.setServerName(String) 设置服务器名称
 - GameUserInfo.setUserLevel(int) 设置玩家等级
 
######1.10版本增加上传的数据
 
  - GameUserInfo.RoleCreateAt(String) 设置角色创建时间（时间戳的方式 单位：秒)
 - GameUserInfo.setType(String) 设置上传类型 （CreateRole(创建角色)  EnterServer(登录) LevelUp(升 级)  ChangeName(修改名字)）
 - GameUserInfo.setVipLevel(int) 设置vip等级
 
  ######下面字段根据需求选接
  
 - GameUserInfo.setProfessionRoleId(String) 设置职业称号ID 
 - GameUserInfo.setProfessionRoleName(String) 设置职业称号
 - GameUserInfo.setPower(String) 设置战力值 
 - GameUserInfo.setPartyId(String) 设置公会ID
 - GameUserInfo.setPartyName(String) 公会名称
 - GameUserInfo.setBalance(HashMap) 设置游戏币可以设置多种 
 - GameUserInfo.setExtraData(HashMap) 设置扩展字段
 
 更新用户游戏信息接口：
 
 	GameUserInfo info = new GameUserInfo();
 	
	info.setUserId("007");
	
	info.setUsername("Ant");
	
	info.setServerId("001");
	
	info.setRoleCreateAt(1486548103);//角色创建时间
	
	info.setType("EnterServer"); 
	
	info.setVipLevel(1); //vip等级
		
	/**
	* 选填信息
	 */
	 
	info.setProfessionRoleId("法师123"); //职业称号ID 
	
	info.setProfessionRoleName("法师");  // 职业称号
	
	info.setPower("100"); // 战力值 
	
	info.setPartyId("0"); // 公会ID 
	
	info.setPartyName("公会");   // 公会名称
		//账号余额  游戏币可以设置多种  
		//balanceid    货币 ID    1
		//balancename  货币名称    钢材 
		//balancenum   货币数额   100
	     HashMap<String, BalaceInfo> balaceInfo=new HashMap<String, BalaceInfo>();
	     
		 balaceInfo.put("balaceInfo",new BalaceInfo("1", "钢材", "100"));
		 
		 balaceInfo.put("balaceInfo2",new BalaceInfo("2", "石油", "100"));
		 
	info.setBalance(balaceInfsso);
		//扩展字段
		HashMap<String, String> ExtraData=new HashMap<String, String>();
		
		ExtraData.put("ExtraData", "ExtraData");
		
	info.setExtraData(ExtraData);

	TivicloudPlatform.getInstance().getUserManager().updateGameUserInfo(info);
 	

***3.8.3 升级用户游戏信息上传***

在玩家升级时调用，用户游戏信息实体类GameUserInfo:

 - GameUserInfo.setUserId(String) 设置游戏内用户ID
 - GameUserInfo.setUsername(String) 设置游戏内用户名
 - GameUserInfo.setServerId(String) 设置服务器Id
 - GameUserInfo.setServerName(String) 设置服务器名称
 - GameUserInfo.setUserLevel(int) 设置玩家等级
 
 ######1.10版本增加上传的数据
 
 - GameUserInfo.RoleCreateAt(String) 设置角色创建时间(时间戳的方式 单位：秒)
 - GameUserInfo.setType(String) 设置上传类型 （CreateRole(创建角色)  EnterServer(登录) LevelUp(升 级)  ChangeName(修改名字)）
 - GameUserInfo.setVipLevel(int) 设置vip等级
 
######下面字段根据需求选接
  
 - GameUserInfo.setProfessionRoleId(String) 设置职业称号ID 
 - GameUserInfo.setProfessionRoleName(String) 设置职业称号
 - GameUserInfo.setPower(String) 设置战力值 
 - GameUserInfo.setPartyId(String) 设置公会ID
 - GameUserInfo.setPartyName(String) 公会名称
 - GameUserInfo.setBalance(HashMap) 设置游戏币可以设置多种 
 - GameUserInfo.setExtraData(HashMap) 设置扩展字段
 
 升级用户游戏信息上传：
 
 	GameUserInfo info = new GameUserInfo();
 	
	info.setUserId("007");
	
	info.setUsername("Ant");
	
	info.setServerId("001");
	
	info.setRoleCreateAt(1486548103);//角色创建时间
		
	info.setType("LevelUp"); 
		
	info.setVipLevel(1); //vip等级
	/**
	* 选填信息
	 */
	 
	info.setProfessionRoleId("法师123"); //职业称号ID 
	
	info.setProfessionRoleName("法师");  // 职业称号
	
	info.setPower("100"); // 战力值 
	
	info.setPartyId("0"); // 公会ID 
	
	info.setPartyName("公会");   // 公会名称
		//账号余额  游戏币可以设置多种  
		//balanceid    货币 ID    1
		//balancename  货币名称    钢材 
		//balancenum   货币数额   100
	     HashMap<String, BalaceInfo> balaceInfo=new HashMap<String, BalaceInfo>();
	     
		 balaceInfo.put("balaceInfo",new BalaceInfo("1", "钢材", "100"));
		 
		 balaceInfo.put("balaceInfo2",new BalaceInfo("2", "石油", "100"));
		 
	info.setBalance(balaceInfsso);
		//扩展字段
		HashMap<String, String> ExtraData=new HashMap<String, String>();
		
		ExtraData.put("ExtraData", "ExtraData");
		
	info.setExtraData(ExtraData);

	TivicloudPlatform.getInstance().getUserManager().updateGameUserInfo(info);
	
	
	
	***3.8.4 修改角色名称游戏信息上传***

在玩家升级时调用，用户游戏信息实体类GameUserInfo:

 - GameUserInfo.setUserId(String) 设置游戏内用户ID
 - GameUserInfo.setUsername(String) 设置游戏内用户名
 - GameUserInfo.setServerId(String) 设置服务器Id
 - GameUserInfo.setServerName(String) 设置服务器名称
 - GameUserInfo.setUserLevel(int) 设置玩家等级
 
 ######1.10版本增加上传的数据
 
 - GameUserInfo.RoleCreateAt(String) 设置角色创建时间(时间戳的方式 单位：秒)
 - GameUserInfo.setType(String) 设置上传类型 （CreateRole(创建角色)  EnterServer(登录) LevelUp(升 级)  ChangeName(修改名字)）
 - GameUserInfo.setVipLevel(int) 设置vip等级
 
######下面字段根据需求选接
  
 - GameUserInfo.setProfessionRoleId(String) 设置职业称号ID 
 - GameUserInfo.setProfessionRoleName(String) 设置职业称号
 - GameUserInfo.setPower(String) 设置战力值 
 - GameUserInfo.setPartyId(String) 设置公会ID
 - GameUserInfo.setPartyName(String) 公会名称
 - GameUserInfo.setBalance(HashMap) 设置游戏币可以设置多种 
 - GameUserInfo.setExtraData(HashMap) 设置扩展字段
 
 升级用户游戏信息上传：
 
 	GameUserInfo info = new GameUserInfo();
 	
	info.setUserId("007");
	
	info.setUsername("Ant");
	
	info.setServerId("001");
	
	info.setRoleCreateAt(1486548103);//角色创建时间
		
	info.setType("ChangeName"); 
		
	info.setVipLevel(1); //vip等级
	/**
	* 选填信息
	 */
	 
	info.setProfessionRoleId("法师123"); //职业称号ID 
	
	info.setProfessionRoleName("法师");  // 职业称号
	
	info.setPower("100"); // 战力值 
	
	info.setPartyId("0"); // 公会ID 
	
	info.setPartyName("公会");   // 公会名称
		//账号余额  游戏币可以设置多种  
		//balanceid    货币 ID    1
		//balancename  货币名称    钢材 
		//balancenum   货币数额   100
	     HashMap<String, BalaceInfo> balaceInfo=new HashMap<String, BalaceInfo>();
	     
		 balaceInfo.put("balaceInfo",new BalaceInfo("1", "钢材", "100"));
		 
		 balaceInfo.put("balaceInfo2",new BalaceInfo("2", "石油", "100"));
		 
	info.setBalance(balaceInfsso);
		//扩展字段
		HashMap<String, String> ExtraData=new HashMap<String, String>();
		
		ExtraData.put("ExtraData", "ExtraData");
		
	info.setExtraData(ExtraData);

	TivicloudPlatform.getInstance().getUserManager().updateGameUserInfo(info);

##### <span id="3.9">3.9 支付接口</span>

***3.9.1支付参数*** 

支付API: public static void pay(PaymentRequest request, PaymentHandler handler)

参数介绍：
PaymentRequest支付请求类实体，需要填充如下字段：

| Setter | 类型 | 说明 |
| ------------- |:-------------:| -----:|
| setProductId | String| 商品ID |
| setProductName | String | 商品名称 |
| setProductDescription | String | 商品描述 |
| setAmount | float |商品价格，单位为元 |
| setCurrency | String | 货币单位，默认为“cny” |
| setGameUserId | String | 游戏用户ID |
| setGameExtra | String | 游戏附加信息 |
| setServerId | String | 服务器标识|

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
	
	PaymentManager.PaymentRequest request = new PaymentManager.PaymentRequest();
	request.setProductId("商品ID");
	request.setProductName("商品名称");
	request.setProductDescription("商品描述");
	request.setAmount(1f);//价格,float值
	request.setCurrency("cny");
	request.setGameUserId("游戏用户Id");
	request.setGameExtra("extra");//透传字段
	request.setServerId("服务器标识");
	TivicloudPlatform.getInstance().getPaymentManager().requestPay(request,
	new PaymentHandler() {
		@Override
		protected void onPaymentSuccess(PaymentEvent event) {
		//支付成功
		}
		@Override
		protected void onUserCancel() {
		//用户取消
		}
		@Override
		protected void onPaymentFailed() {
		//支付失败
		}
		@Override
		protected void onUserTokenUnavailable() {
		//用户token验证失败
		}
		@Override
		protected void onServerError() {
		//服务器错误
		}
		@Override
		protected void onPaymentProcessing() {
		//支付处理中
		}
	});
##### <span id="3.10">3.10 退出游戏接口</span>
		
	TivicloudPlatform.getInstance().exit(Activity context, new ExitHandler() {
      @Override
      protected void onExit() {
          // 执行退出逻辑    
          finish();
      }

      @Override
      protected void onCancel() {
          // 用户取消退出

      }
  	});
  	
##### <span id="3.11">3.11 获取channelID接口</span>
	String channelID = TivicloudPlatform.getInstance().getChannel();
##### <span id="3.12">3.12 获取appID接口</span>
	String appID = TivicloudPlatform.getInstance().getAppID();

	
### <span id="title_4">4.FAQ</span>
***
##### 待更新