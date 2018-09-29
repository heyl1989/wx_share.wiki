分享与收藏功能开发文档（Android应用）

微信分享及收藏是指第三方App通过接入该功能，让用户可以从App分享文字、图片、音乐、视频、网页至微信好友会话、朋友圈或添加到微信收藏。

微信分享及收藏功能已向全体开发者开放，开发者在微信开放平台帐号下申请App并通过审核后，即可获得微信分享及收藏权限。

微信分享及收藏目前支持文字、图片、音乐、视频、网页共五种类型。开发者在App中在集成微信SDK后，可调用接口实现，以下依次是文字分享、图片分享、音乐分享、视频分享、网站分享的示例。

新增能力：移动应用支持小程序类型分享

移动应用分享功能支持小程序类型分享，要求发起分享的App与小程序属于同一微信开放平台帐号。支持分享小程序类型消息至好友会话，不支持“分享至朋友圈”及“收藏”。

微信客户端版本要求：6.5.6及以上微信客户端版本。为兼容旧版本客户端，若客户端版本低于6.5.6，小程序类型分享将自动转成网页类型分享。

分享或收藏的目标场景，通过修改scene场景值实现。

发送到聊天界面——WXSceneSession

发送到朋友圈——WXSceneTimeline

添加到微信收藏——WXSceneFavorite

一、文字类型分享示例

![](http://mmbiz.qpic.cn/mmbiz/PiajxSqBRaEIVJ6bW5EhIpIVZuxavukF9ibytQnmzaicVuRDkadsQvC5j98c0CP8pibKhSiaUTOBEpFbLEnajAhoILQ/0?wx_fmt=png)

二、图片类型分享示例

![](http://mmbiz.qpic.cn/mmbiz/PiajxSqBRaEIVJ6bW5EhIpIVZuxavukF9zUCzuoAKicofAtxibTBZOzsgP73GtO7jkkH2MQke21fOFC6Pnm0JvC6Q/0?wx_fmt=png)

三、音乐类型分享示例

![](http://mmbiz.qpic.cn/mmbiz/PiajxSqBRaEIVJ6bW5EhIpIVZuxavukF9QFCv8huhyAFhXWvianxRYw9vyfjoEmr8uSPAJOI3ckfRWLEiaJw6EIwA/0?wx_fmt=png)

注意：分享至微信的音乐，直接点击好友会话或朋友圈下的分享内容会跳转至第三方 APP，点击会话列表顶部的音乐分享内容将跳转至微信原生音乐播放器播放。

四、视频类型分享示例

![](http://mmbiz.qpic.cn/mmbiz/PiajxSqBRaEIVJ6bW5EhIpIVZuxavukF9JhA10EMZOsicxzgLueqWIR28hXzvabkwAoTgticTrW1OzFk0Q3icmdPHg/0?wx_fmt=png)

五、网页类型分享示例

![](http://mmbiz.qpic.cn/mmbiz/PiajxSqBRaEIVJ6bW5EhIpIVZuxavukF9WicwBLbwrFgB11Wu6mLIuEJI7eQfn0h8PBEGWO1D2vG0HmEPd7xic5ow/0?wx_fmt=png)

六、小程序类型分享示例
`
WXMiniProgramObject miniProgramObj = new WXMiniProgramObject();
miniProgramObj.webpageUrl = "http://www.qq.com"; // 兼容低版本的网页链接
miniProgramObj.miniprogramType = WXMiniProgramObject.MINIPTOGRAM_TYPE_RELEASE;// 正式版:0，测试版:1，体验版:2
miniProgramObj.userName = "gh_d43f693ca31f";     // 小程序原始id
miniProgramObj.path = "/pages/media";            //小程序页面路径
WXMediaMessage msg = new WXMediaMessage(miniProgramObj);
msg.title = "小程序消息Title";                    // 小程序消息title
msg.description = "小程序消息Desc";               // 小程序消息desc
msg.thumbData = getThumb();                      // 小程序消息封面图片，小于128k

SendMessageToWX.Req req = new SendMessageToWX.Req();
req.transaction = buildTransaction("webpage");
req.message = msg;
req.scene = SendMessageToWX.Req.WXSceneSession;  // 目前支持会话
api.sendReq(req);
`
支持从APP分享小程序类型消息至微信，用户接收后可打开进入小程序。

要求：

发起分享的App与小程序属于同一微信开放平台帐号。

支持分享小程序类型消息至会话，暂不支持分享至朋友圈。

若客户端版本低于6.5.6，小程序类型分享将自动转成网页类型分享。开发者必须填写网页链接字段，确保低版本客户端能正常打开网页链接。

支持分享大图卡片样式

自定义图片建议长宽比是 5:4。6.5.9及以上版本微信客户端小程序类型分享使用大图卡片样式。

支持分享开发版/体验版小程序

为支持开发者调试，开发者工具包支持分享开发版/体验版小程序至微信，开发者可控制分享的小程序版本。

6.5.13及以上版本微信客户端支持获取更多分享信息

通常开发者希望分享出去的小程序被二次打开时可以获取到更多信息，例如群的标识。可以设置withShareTicket为true，当分享卡片在群聊中被其他用户打开时，可以获取到shareTicket，用于获取更多分享信息。详见小程序获取更多分享信息

小程序原始ID获取方法：登录小程序管理后台-设置-基本设置-帐号信息
