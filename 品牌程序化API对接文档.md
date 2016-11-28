## 一、摘要
本文档面向读者为广告客户方的技术开发人员，本文档将帮助开发人员完成腾讯程序化购买品牌流量的对接。  
腾讯品牌程序化购买流程主要分如下三个过程：  
1. 用户id映射（CookieMapping）  
2. 投放信息同步阶段（广告创意上传阶段）  
3. 实时请求处理（广告投放阶段）  
技术开发人员需要理解这三个过程的接口使用方法，才能顺利完成接入。本文档后续将主要介绍这三个阶段的接口规范。  

品牌程序化购买Non-RTB方式实现的总体流程  
![](http://doc.star7th.com/Public/Uploads/2016-02-18/56c5b0681c4cd.png)  
第一步，需要将待播放素材信息通过API上传，并检查审核通过。  
第二步，在现有品牌投放系统IMPRO中对目标资源进行预订和投放默认订单。  
第三步，用户曝光请求发送到腾讯Ad server。  
第四步，如果Ad Server选中GPB订单则将GPB订单曝光机会请求发送给AdExchange。  
第五步， AdExchange将会将曝光请求发送到对应的DSP或者Partner接入服务器。  
第六步，负责GPB订单的DSP/Partner可根据自身投放策略决定具体播放哪一个广告订单，前提是订单已被审核通过。  
第七步，AdExchange进行校验等逻辑处理后将会把该订单信息发送到Ad Server播放。  
第八步，Ad Server将返回播放信息供展现端展现广告，如果第六步中回复超时，则Ad Server将会使用投放的默认订单进行展现。  
## 二、用户ID映射
### 1. PC端资源
* 什么是CookieMapping？  
Cookie Mapping是指将腾讯id和客户方的用户ID进行映射的过程。对于同一用户，在访问不同网站时会各自产生用来标识其身份的ID，存储在各自网站域下的Cookie中。因此将同一用户在不同网站域下的ID进行映射后，客户方才可以从腾讯海量用户中识别其标识人群，并参与后续的实时请求。  
* 映射关系存储  
为了方便以后可能的多种合作方式，腾讯和客户方双方都存有该映射，目前Cookie Mapping的发起方为客户方。  
* tuid的生命周期  
tuid是根据腾讯用户id，客户方用户id等诸多因素重新哈希生成的ADX用户id，用来和客户方用户id进行mapping。目前其有效期目前为半年，客户方需要周期性发起Cookie Mapping。  
* Cookie Mapping流程  
![](http://doc.star7th.com/Public/Uploads/2016-03-15/56e7c5ab4ffaf.png)  
1) 用户到达客户方网络时，通过内嵌网站上的pixel，访问客户方的Cookie Mapping服务器。  
2) 客户方判断该用户是否与ADX在一定时间内做过Cookie Mapping。如果没有，客户方的Cookie Mapping服务器则将该请求重定向到TCMS，并在重定向的请求参数中加上dspid（客户id）、dspuid(客户方用户id)和gettuid，客户方也可以加上自己自定义的扩展参数ext，即请求被重定向为http://cm.l.qq.com/?dspid=23&dspuid=xxx&gettuid=1&ext=xxx  
TCMS收到该请求后，将保存该用户的dspuid，并将该请求再次重定向到DSP的Cookie Mapping服务器，同时在请求参数中加入该用户的tuid，如果在请求中DSP带上了ext扩展参数，也会被加入到参数中，同时参数中会添加上版本号ver信息，即请求被重定向为： http://cmapping.dspxx.com/?tuid=yyyy&ver=1&ext=xxx,   
如果请求参数错误,返回如下错误码  
`<?xml version="1.0" encoding="utf-8"?>  
<respond>  
<code>错误码</code>  
<desc>错误描述 </desc>  
</respond> `  
<table>
<tr><td>错误码</td><td>错误描述</td></tr>
<tr><td>-2</td><td>DSP ID不存在或者错误</td></tr>
<tr><td>-3</td><td>DSPUID不存在或者错误</td></tr>
</table>
如果获取不到tid，则返回的重定向为 cmapping.dspxx.com/cm.gif?tuid=0  
3) 客户方收到此请求后，将保存该用户的tuid，并给浏览器返回响应包，至此Cookie Mapping完成，ADX和客户双方都获得该用户的dspuid和tuid。  

请关注以下条件是否符合，如不符合将无法接入正式环境（正式环境进行强校验）  
条件1：其中传入的参数dspuid 可用字符为字母和数字，下划线”_”，并且Dspuid 最长不超过50字节  
条件2： 对于dsp主动发起的流量会存在流量上限（由腾讯根据竞价情况和重复度设定），如超过上限，或出现重复cookieMapping（2周内重复），腾讯侧将回复200ok，结束流程  
条件3：用户的dspUid 是否周期性变化，如果是，要求周期大于2周  
### 2. 移动端资源
对于移动端资源不需要CookieMapping，腾讯可提供基于以下数据的用户识别：iOS能提供IDFA、openudid、mac地址等信息；安卓能提供imei、androidid、mac地址等信息；  
相应信息提供如下两种加密方式：  
(1) 是根据对应MD5值加第三方公司名称再MD5处理后给出，例如imei具体处理办法为MD5(MD5(imei)转大写 + 第三方名称)转大写  
(2) IDFA、OpenUDID 不加密；IMEI、MAC、AndroidID 用一次加密； 加密规则是md5( key ).toUpper  
以上是总体情况供参考，具体能提供的字段可能因不同App会有所不同，以实际情况为准。  
## 三、API同步
API请求格式注意： Content-Type:application/x-www-form-urlencoded 对参数请进行URL Encode
### 1. 账号注册
在DSP和ADX双方运营人员初步沟通会议之后，由ADX运营人员以邮件或QQ的方式提供DSP账号和相应的Token信息。（暂不提供线上提交注册信息功能）  
### 2. 信息同步环节的API参数说明
描述了DSP平台的系统参数（每个API都必须包含的参数信息）、返回信息及相应参数的编码要求。另外每个API都可能会有业务参数，具体的业务参数参见具体的API。  
#### API系统参数（每个API都必须包含的参数信息）
<table>
<tr><td>参数名称</td><td>是否必须</td><td>含义</td></tr>
<tr><td>dsp_id</td><td>是</td><td>DSP在ADX系统中的ID，用来标识使用API的是哪个DSP</td></tr>
<tr><td>token</td><td>是</td><td>DSP对应的token值，用来进行权限验证</td></tr>
</table>
#### API返回信息
请参考[API返回码说明](https://github.com/xudongzhao-tencent/Tencent-AdExchange/wiki/API%E8%BF%94%E5%9B%9E%E7%A0%81%E8%AF%B4%E6%98%8E)。  
#### API的参数编码
参数的编码请使用UTF-8。  
#### API的协议说明
所有的参数传递，请通过POST提交。  
#### 参数校验错误时的ret_msg说明
API在校验参数时，如果发生错误，ret_msg的信息是  错误编码=>参数名的数组，Demo如下：
{"306":["mapping_url","bid_url"]}。 
### 3. 广告位信息同步
从ADX同步广告位信息，包含广告位ID、广告尺寸、支持的播放类型、资源底价、禁止投放的行业等，可通过API接口访问或者下载资源清单。  
相应的API接口：  
沙箱环境：http://opentest.adx.qq.com/location/list  
正式环境：http://open.adx.qq.com/location/list  
请求信息中可以包含业务参数，业务参数及详细含义如下：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>date</td><td>string</td><td>上次更新的时间戳：将返回该时间之后修改过的广告位信息
可以为空，为空时返回当前支持的广告位列表(该参数2012-05-18号开始支持)
格式要求：YYYY-MM-DD
</td></tr>
</table>
返回的参数信息：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>ret_code</td><td>int</td><td>返回的编码，详情请参考API返回码说明</td></tr>
<tr><td>ret_msg</td><td>array of objects</td><td>广告位的相关信息</td></tr>
<tr><td>error_code</td><td>int</td><td>错误码</td></tr>
</table>
正常返回时，ret_msg的示例：  
`{ `  
`"total” :2,`  
`"count” :2,`  
`"records” : [`  
`{ `  
`"location_id”: "Astro_F_Rectangle”, `  
`"location_name”: "星座频道-内容页-矩形大图" , `  
`"style”: "300*250" , `  
`"cpm_start_price”: 20 , `  
`"block_vocation”: [] , `  
`"allow_file”: ["jpg","gif","swf","png"], `  
`"screen”: "Y",`  
`"review_pic”: "http://info.qq.com/op/location_pics/Astro_2nd_Width1_small.jpg"，`  
`"loc_quality"："普通资源"`  
`}, `  
 `{ `  
`"location_id”: "LV_1001_LDVi_LD”, `  
`"location_name”: "腾讯视频-常规-点播-前贴片" , `  
`"style”: "400*300" , `  
`"cpm_start_price”: 15 , `  
`"block_vocation”: ["010","020"], `  
`"allow_file”: ["flv"],`  
`"enable”: "N", `  
`"screen”: "Y",`  
`"review_pic”: "http://info.qq.com/op/location_pics/Astro_2nd_Width1_small.jpg"，`  
`"loc_quality"："精选资源"`  
`}`  
`]`  
`}`  
et_msg.records中字段说明如下：  
广告位ID："location_id”: "Astro_F_Rectangle”,         
广告位名称："location_name”: "星座频道-内容页-矩形大图" ,   
广告位的尺寸："style”: "300*250" ,   
广告位的CPM底价，单位元(￥)："cpm_start_price”: 20 ,   
广告位上限制的行业："block_vocation”: [] ,   
广告位上支持的素材(物料)的文件格式："allow_file”: ["jpg","gif","swf","png"]   
广告位的屏次："screen”: U 未设置，Y 首屏，N 非首屏，T discuz弹窗  
如果广告位从支持变成不支持时，"enable"为N，并不总会出现  
### 4. 客户信息同步
客户信息由腾讯侧在下单时创建，DSP直接通过相应API接口，获取客户的名称和审核状态信息。    
#### 4.1 获取审核通过客户的信息
相应的API接口：  
沙箱环境：http://opentest.adx.qq.com/client/quali  
正式环境：http://open.adx.qq.com/client/quali  
通过该接口可以获取客户的详细信息。  
返回信息说明：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>ret_code</td><td>int</td><td>返回的编码，详情请参考API返回码说明</td></tr>
<tr><td>ret_msg</td><td>array of objects</td><td>客户的详细信息</td></tr>
<tr><td>error_code</td><td>int</td><td>错误码</td></tr>
</table>
正常返回时，ret_msg的信息是客户的审核信息列表（请注意客户类型type），示例如下：  
`{`  
	`"total": 2,`  
	`"count": 2,`  
	`"records": [{`  
		`"client_id"":"58",`  
		`"name":"\u5fae\u8f6f",`  
		`"url":"http:\/\/www.microsoft.com\/zh-cn\/default.aspx",`  
		`"is_black":"N",`  
		`"verify_status":"1",`  
		`"add_time":"2012-11-08 11:41:57",`  
		`"memo":"\u5fae\u8f6f",`  
		`"type":"ADX"      //普通效果类投放客户`  
		`},`  
		`{`  
		`"client_id"":"59",`  
		`"name":"PICC _\u54c1\u724c ",`  
		`"url":"http:\/\/www.e-picc.com.cn",`  
		`"is_black":"N",`  
		`"verify_status":"1",`  
		`"add_time":"2012-11-08 11:41:57",`  
		`"memo":"\u5fae\u8f6f",`  
		`"type":" \u54c1\u724c "   //自动创建品牌类客户`  
		`}]`  
`}`  
### 5. 广告信息同步
广告在投放前需要先由腾讯侧审核人员进行审核，只有审核通过的广告才可能通过ADX播放出来，可通过API接口上传广告信息或者通过管理系统人工上传。另通过接口， 获取审核未通过的广告信息。  
#### 5.1 上传广告信息
相应的API接口：  
沙箱环境：http://opentest.adx.qq.com/order/sync  
正式环境：http://open.adx.qq.com/order/sync  
多素材上传时候素材的顺序（文字链只支持GBK）：  
1. 新闻客户端闪屏（可点击）：iPhone图片1、iPhone图片2、Android图片1、Android图片2、标题、摘要  
2. 新闻客户端闪屏（不可点击）：iPhone图片1、iPhone图片2、Android图片1、Android图片2  
3. 原生信息流：标题、摘要、缩略图、客户名称、长标题    
4. 信息流大图：标题、图片、分享配图、摘要、落地页标题  
5. 内容页半屏：广告图片、文字、分享标题、分享配图、分享摘要  
6. 文字链：文字广告、分享配图、分享标题、分享摘要  
7. 组图最后一帧：图片、分享配图、分享标题、分享摘要  
图文形式的多素材说明，文字内容file_text，图片内容file_url。    
请求信息中需要包含业务参数（请先客户同步信息接口同步客户名称，然后将素材上传到品牌客户下，type为品牌，非ADX的客户），业务参数及详细含义如下：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>order_info</td><td>string</td><td>本次同步需要新增/修改的广告信息，是JSON格式的数据</td></tr>
</table>
请求信息order_info的示例：  
`[{`  
`"dsp_order_id”: "OL171766”, `  
`"client_name”: "广告主的中文名称，先调用接口获取（注意：沙箱联调用默认的广平测试帐号的客户名称，不需要用自己的客户，在客户管理中可以看到）" ,`  
	`"file_info":[{`  
		`"file_url": "http:\/\/adwinfile.qq.com\/443_640_330.jpg"`  
	`},{`  
		`"file_text": "广告文字"`  
	`},{`  
		`"file_text": "分享标题"`  
	`},{`  
		`"file_url": "http:\/\/adwinfile.qq.com\/443_150_110.jpg"`  
	`},{`  
		`"file_text": "分享摘要"`  
	`}],`  
`"targeting_url”: "http://www.qq.com" , `  
`"monitor_url”: [],`  
`"monitor_position”: [], ` //和monitor_url参数个数保持一致。如果monitor_url是3个监测地址，这里也需要入3个
`},`  
`{`  
`"dsp_order_id”: "1234567”, `  
`"client_name”: "广告主的中文名称，先调用接口获取" ,`  
	`"file_info":[{`  
		`"file_url": "http:\/\/adwinfile.qq.com\/444.flv"`  
	`}],`  
`"targeting_url”: "http://www.qq.com" , `  
`"monitor_url”: ["http://www.qq.com/ monitor "],`  
"click_monitor_url”: []  
`}]`  

请求信息order_info的示例（ott订单素材）：  
增加了ott_type参数，其他定义同原先order_info  
[{  
    "client_name":"腾讯视频",  
    "dsp_order_id":"TX2016031001",  
    "ott_type":1,  
    "file_info":[{  
        "file_url":"http://test.sucaifile.adx.addev.com/sample.flv"  
    }],  
    "monitor_url":[],  暂不支持
    "targeting_url":"http://qq.com",  
    ......  
}]  
  
返回信息说明：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>ret_code</td><td>int</td><td>返回的编码，详情请参考API返回码说明</td></tr>
<tr><td>ret_msg</td><td>array of objects</td><td>如果是参数校验错误，返回的详细信息请参考API返回码说明 
如果是处理过程中出现错误，返回的信息是 错误的Code类型 跟dsp_order_id的数组，如Demo所示。</td></tr>
<tr><td>error_code</td><td>int</td><td>错误码</td></tr>
</table>
有错误发生时，ret_msg中前面的数值是错误的code类型，后面的数组是该错误类型下的文件URL列表，示例如下：  
{  
"400" :["OL171766”],  
"601" :["4ac1d086d92880ddfe0bdf9f9483b60b”]  
}  
#### 5.2 获取审核未通过的广告信息
相应的API接口：  
沙箱环境：http://opentest.adx.qq.com/file/denylist  
正式环境：http://open.adx.qq.com/file/denylist  
请求信息中可以包含业务参数，业务参数及详细含义如下：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>upload_date</td><td>string</td><td>上传的时间：将返回该时间之后上传的所有未审核通过的广告列表
可以为空，为空时返回所有的审核未通过的广告列表
格式要求：YYYY-MM-DD
</td></tr>
</table>
返回信息说明：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>ret_code</td><td>int</td><td>返回的编码，详情请参考API返回码说明</td></tr>
<tr><td>ret_msg</td><td>array of objects</td><td>审核未通过的素材列表</td></tr>
<tr><td>error_code</td><td>int</td><td>错误码</td></tr>
</table>
正常返回时，ret_msg的信息是未审核通过的素材列表，示例如下：  
`{ `  
`"total” :2,`  
`"count” :2,`  
`"records” : [`  
`{ `  
`"file_url”: "http://adsfile.qq.com/default.swf”, `  
`"targeting_url”: "http://www.qq.com" , `  
`"reason”: "默认素材不需要上传了" ,`  
`"dsp_order_id”: "776309f062a2e7d385b8d9b2ed851865"`  
`}, `  
`{ `  
`"file_url”: "http://adsfile.qq.com/default2.swf”, `  
`"targeting_url”: "http://www.qq.com" , `  
`"reason”: "素材跟跳转链接地址不符" `  
`}`  
`]`  
`}`  
#### 5.3 批量获取广告的审核状态
相应的API接口：  
沙箱环境：http://opentest.adx.qq.com/order/getstatus  
正式环境：http://open.adx.qq.com/order/getstatus  
根据素材URL列表获取素材的审核状态。  
请求信息中需要包含业务参数，业务参数及详细含义如下：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>dsp_order_id_info</td><td>string</td><td>打算获取审核状态的dsp_order_id的列表，是JSON格式的数据</td></tr>
</table>
请求信息dsp_order_id_info的示例：  
`["100406521","OL171766","4ac1d086d92880ddfe0bdf9f9483b60b"]`  
返回信息说明：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>ret_code</td><td>int</td><td>返回的编码，详情请参考API返回码说明</td></tr>
<tr><td>ret_msg</td><td>array of objects</td><td>素材的地址及跳转地址对应的审核状态和原因（审核不通过时，有原因，其他的没有）</td></tr>
<tr><td>error_code</td><td>int</td><td>错误码</td></tr>
</table>
正常返回时，ret_msg的信息是未审核通过的素材列表，示例如下：  
`{`  
	`"total": 3,`  
	`"count": 3,`  
	`"records": {`  
		`"100406521": [{`  
			`"status": "审核通过",`  
			`"client_name": "腾果内部",`  
			`"file_count": "1",`  
			`"file_info":[`  
				`"http:\/\/adwinfile.qq.com\/443.swf",`  
			`],`  
			`"targeting_url”: "http:\/\/www.qq.com",`  
			`"monitor_url”: "[]"`  
		`}],`  
		`"OL171766":[{`  
			`"status": "审核不通过",`  
			`"client_name": "腾果内部",`  
			`"file_count": "1",`  
			`"file_info":[`  
				`"http:\/\/adwinfile.qq.com\/444.swf"`  
			`],`  
			`"targeting_url”: "http:\/\/www.qq.com",`  
			`"monitor_url”: "[]",`  
			`"reason": "跳转地址错误，不可访问"`  
		`},`  
		`"4ac1d086d92880ddfe0bdf9f9483b60b":[{`  
			`"status": "审核不通过",`  
			`"client_name": "腾果内部",`  
			`"file_count": "1",`    
			`"file_info":[`  
				`"http:\/\/adwinfile.qq.com\/445.swf"`  
			`],`  
			`"targeting_url”: "http:\/\/www.qq.com",`  
			`"monitor_url”:`  
 `"[\"http:\/\/www.a.com \",\"http:\/\/www.b.com \"]",`  
			`"reason": "跳转地址错误，不可访问"`  
		`}]`  
	`}`  
## 四、实时请求
接口与RTB方式总体相同，差异点在于Non-RTB模式需要用到在IMPRO品牌购买系统中的客户购买ID（Deal ID），Deal ID在Request.Impression.dealid字段中表示。  
### 1.IDC部署与要求
目前腾讯广告流量分布在天津（联通）、上海（电信）、深圳（电信）三个IDC，Ad Server与AdExchange服务器都采取就近接入的方式，要求DSP就近部署，进行网络测试Ping值最好在40ms以内，流量的处理能力在10000 QPS以上，超时率控制在10%以内。  
实时请求协议要求采用HTTP POST，开启keep-alive，要求支持pipeline（即支持同一连接在上一消息未收到回复的情况下可以再发送下一条消息）， 消息格式为ProtoBuf，timeout设为100ms。  
### 2.Real Time Request
实时请求API参考通用的OpenRTB规范，http://code.google.com/p/openrtb/  。请求头中设Content-Type为application/x-protobuf 。  
Real Time Request结构如下图所示：  
![](http://doc.star7th.com/Public/Uploads/2016-03-16/56e8fa860a120.png)  
其中关键字段有：  
1. Request.id 是用于标识请求的ID，Request.Impression.id 是标识请求中一次曝光机会的ID，因为一个请求中可能有多个广告位，需要注意区分。  
2. Requst.tagid 是字符串类型的广告位ID，用于标识资源名称。  
3. Request中可以有Banner、Video、MaterialFormat 三个对象中的一个，分别描述Banner、视频（播放器内的前贴、暂停、后贴等）和多素材广告。其中MaterialFormat对应的多素材广告可以是图文或者多个图片一起展现的广告形式。  
4. Request.Impression.dealid 标识在品牌购买的系统IMPRO中购买的资源ID。  
### 3.Real Time Response
Real Time Response结构如下图(Bid Response)所示：  
![](http://doc.star7th.com/Public/Uploads/2016-03-16/56e919508db02.png)  
说明：  
1. 收到请求后需要进行Http回复，其中返回状态码为HTTP 200 OK，Response.id需要填充为Request.id，以便对应防止错位（必填）。  
2. 如果对请求不参与投放，则回复Response.seatbid为空，HTTP状态码为200 OK。  
3. 如果需要参与投放，则可以对一个请求中的一个或多个Impression（广告位）进行回复，注意多个广告位对应填充在Resonpse.seatbid[0]的多个Bid中（默认使用seatbid[0]，目前不支持多个seatbid）。  
4. 回复要播放的广告信息在Bid结构中。其中Response.seatbid[0].bid中的impid填充为对应Request.Impression的id，用于标识对应Impression， 其他情况会当做出错处理。首先投放的广告信息必须通过API上传并通过审核，API上传时填充的dsp_order_id为标识广告创意信息的ID，投放时选择对应的广告创意ID dsp_order_id填在Bid中的adid字段即可。  
### 4.PB格式字段说明
PB文件请参考[PB文件Sample](https://share.weiyun.com/c58937d4797a26b8b1afeca7c4764b28)  
### 5.请求与回复例子
针对某普通banner广告位和视频类型广告位发送请求和进行回复的举例请参考如下：
[Request/Response PB格式示例](https://share.weiyun.com/f930e9275bb5e5fc29be19ff49d37b8b)  
[Request/Response JSON格式示例](https://share.weiyun.com/432b72abc739cce288da4168ecc549a7)  
### 6.曝光点击监测及计费说明
DSP在上传广告素材时，可以设置广告的曝光监测和点击URL，并支持宏定义（可以传递实时竞标相关参数, 以方便曝光检测和点击跳转进行跟踪映射）  
点击跳转和曝光监测（targetting url）支持的宏定义：  
<table>
<tr><td>参数</td><td>宏</td><td>描述</td></tr>
<tr><td>impid</td><td>${AUCTION_IMP_ID}</td><td>Impression ID from tencent adx</td></tr>
<tr><td>ext</td><td>${EXT}</td><td>扩展数据，不超过512字节, 需要base64 encode (不进行base64编码宏替换有替换失败的风险)；ext的值将替换掉曝光监测和点击中的宏${EXT} </td></tr>
<tr><td>ext2</td><td>${EXT2}</td><td>扩展数据，不超过512字节, 需要base64 encode；ext2的值将替换掉曝光监测中的宏${EXT2}</td></tr>
</table>
说明：  
1）目前已支持多个第三方曝光监测,最多不超过3个。  
2）进行第三方曝光监测的地址的域名需报备到腾讯侧，发送至腾讯接口人。  
关于计费：
针对品牌流量的程序化购买计费并非实时竞价产生，所以计费部分根据签订合同通过IMPRO系统流程完成。  