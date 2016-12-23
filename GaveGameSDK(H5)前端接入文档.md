
1.概述

天赐H5SDK是天赐之恒有限公司提供给游戏开发者用于将游戏接入各游戏平台的工具包，封装各渠道所需求接口。本文将介绍快速集成gavegameSDK(H5)的方法，帮助游戏开发者顺利接入SDK。

2.SDK引入

在网页中加载GAVEGAME_SDK 脚本文件

http://test.tiancigame.cn/gavegame_sdk.min.js

3.API说明及使用

3.1 初始化SDK

```
GAVEGAME_SDK.init()
```

3.2 参数初始化

```
GAVEGAME_SDK.config(
    {

        app_id: "游戏ID",
        channel_id: "渠道ID",
        pay: {

            success: {

                //支付成功回调

            },

            cancel: {

                //支付取消回调
            },

            failed: {

                //支付失败回调
            }

        },
        share: {
            timeline: {
                title: "分享朋友圈标题",
                imgUrl: "分享朋友圈图片URL",
                success: {

                    //分享成功回调函数
                },

                cancel: {
                    //分享取消回调函数
                }
            }
        },
        friend: {
            title: "分享给好友的标题",
            desc: "分享给好友的描述",
            imgUrl: "分享给好友的图片链接",
            success: {

                //分享好友成功回调函数
            },
            cancel: {

                //分享好友取消回调函数
            }
        }


    });


```

3.3 支付接口

需要在SDK初始化后调用支付，需要在config中注册回调监听


```
支付信息对象

payInfo : 
       {     
          user_id:  , // 天赐用户ID
          login_token:  , // token
          game_user_id:  , // 游戏角色ID
          game_user_name: , // 游戏角色名
          product_id:  , // 商品ID
          product_name:  , // 商品名称
          product_description: , // 商品描述
          amount: , // 商品总价(单位元) 
          game_coin_amount: , // 商品对应游戏比数量
          count: , // 道具购买数量(默认为1)
          game_server_id: , // 游戏服务器ID
          game_extra: , //  游戏透传信息()
          sign: // 签名，签名方式请参考服务端文档

}
```


```
GAVEGAME_SDK.pay(payInfo)

```



