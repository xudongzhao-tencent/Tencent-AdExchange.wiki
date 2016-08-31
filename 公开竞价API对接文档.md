## 一、摘要
ADX是腾讯发布的广告实时交易平台，支持以实时竞标的方式售卖腾讯及其合作伙伴的广告曝光资源，为广告曝光交易提供了一种更加公平透明高效的方式。DSP代表广告主可以在ADX平台更加实时高效地购买腾讯及其合作伙伴的广告曝光，精准定位目标人群，从而进一步提高广告投放ROI；同时媒体合作伙伴也可以通过ADX将曝光以实时竞标的方式售卖出去，从而实现曝光流量地最大化变现。  
该文档面向DSP产品、开发人员，主要介绍DSP和ADX的接口技术规范，即DSP如何接入ADX并参与竞标。整个过程大致可以分为：接入准备、实时竞标和报表查看。  
1. 接入准备
DSP首先需要在ADX平台进行账号注册，然后进行广告位、广告信息的同步，并完成Cookie Mapping。  
通过账号注册，ADX会分配给DSP一个标识其合法身份的唯一ID，并需要DSP提供实时竞标服务器URL、Cookie Mapping服务器URL、默认Win Notice URL等信息。同时DSP可以根据广告位、行业分类等信息选择接入感兴趣的广告曝光和目标人群。  
广告位、广告信息的同步是指DSP从ADX同步媒体广告位信息，并将广告主及广告信息上传至ADX。相关信息通过审核后，才可以参与后续的实时竞标。审核过程包括对广告主资质，素材URL，点击跳转URL，曝光检测URL等信息的审核。  
Cookie Mapping是指ADX和DSP双方的用户ID映射。对于同一用户，在访问不同网站时会各自产生用来标识其身份的ID，存储在各自网站域下的Cookie中。因此将同一用户在不同网站域下的ID进行映射后，DSP才可以从ADX海量用户数据中识别出目标人群，并参与后续的实时竞标。  
2. 实时竞价
实时竞价 (RTB) 是指用户在访问媒体产生广告曝光机会时，众多家广告主（通常由DSP代理）根据曝光的上下文以及用户属性实时地评估曝光价值并给出报价，经过广告交易所拍卖后最终获胜的广告主赢得此次曝光机会。  
下图描述了一个曝光从发生到实时竞标，直到最后获胜广告展示的全过程：  
![](http://doc.star7th.com/Public/Uploads/2016-03-20/56ee7c1ac594f.png)  
1). 用户（user）向媒体网站（publisher）发起访问请求  
2). 产生曝光机会时，媒体将用户重定向到ADX  
3). ADX向众多家DSP并行发起曝光竞标请求  
4). DSP进行估值后给出此次曝光的报价，ADX集齐DSP报价返回后进行拍卖  
5). ADX对竞标成功的DSP发送获胜通知  
6). DX按照媒体广告模板进行样式渲染后，将获胜DSP的广告返回给用户展示  
其中ADX与DSP的实时交互集中在3),4),5)，具体API详见第三章节。  
3. 报表查看
当DSP接入ADX后，可以通过DSP自助平台查看每天广告的竞标、曝光、点击和消耗等明细数据。同时ADX也提供相应API供DSP定期获取报表数据，详见下文。  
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
**API请求格式注意：**
Content-Type:application/x-www-form-urlencoded
对参数请进行URL Encode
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
请参考[API返回码说明](https://github.com/xudong0612/Tencent-AdExchange/wiki/API%E8%BF%94%E5%9B%9E%E7%A0%81%E8%AF%B4%E6%98%8E)。  
#### API的参数编码
参数的编码请使用UTF-8。  
#### API的协议说明
所有的参数传递，请通过POST提交。  
#### 参数校验错误时的ret_msg说明
API在校验参数时，如果发生错误，ret_msg的信息是  错误编码=>参数名的数组，Demo如下：
{"306":["mapping_url","bid_url"]}。 
### 3. 账号信息设置
DSP可以通过API设置RTB url， Cookie Mapping url， default win notice url，QPS，是否接受通投，是否接受腾讯用户属性，RTB消息格式等信息。  
相应的API接口：  
沙箱环境：http://opentest.adx.qq.com/config/set  
正式环境：http://open.adx.qq.com/config/set  
请求的业务参数信息：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>mapping_url</td><td>string</td><td>Cookie Mapping URL</td></tr>
<tr><td>bid_url</td><td>string</td><td>RTB URL</td></tr>
<tr><td>win_notice_url</td><td>string</td><td>default win notice url</td></tr>
<tr><td>qps</td><td>int</td><td>QPS，0为不限制，目前ADX允许最高QPS为10W</td></tr>
<tr><td>no_cm_response</td><td>string</td><td>是否接受通投，Y或N，Y为接受，N为不接受</td></tr>
<tr><td>use_tuserinfo</td><td>string</td><td>是否接受腾讯用户属性，Y或N，Y为接受，N为不接受</td></tr>
<tr><td>rtb_msg_format</td><td>string</td><td>RTB消息格式，json或pb</td></tr>
</table>
返回的参数信息：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>ret_code</td><td>int</td><td>返回的编码，详情请参考API返回码说明</td></tr>
<tr><td>ret_msg</td><td>array of objects</td><td>成功时，成功的提示信息；
失败时，返回的错误码</td></tr>
<tr><td>error_code</td><td>int</td><td>错误码</td></tr>
</table>
### 4. 广告位信息同步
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
### 5. 客户信息同步
客户信息需要事先进行资质审核，只有审核通过的客户的广告才可以参与竞标，并最终被播放展示。目前可通过API接口上传客户信息或者通过管理系统人工上传。此外，也可以通过相应API接口，获取客户的审核状态信息。  
#### 批量上传客户信息
相应的API接口：
沙箱环境：http://opentest.adx.qq.com/client/sync  
正式环境：http://open.adx.qq.com/client/sync  
批量上传客户的信息，包括名称、url，以及客户的资质文件等。  
请求信息中需要包含业务参数，业务参数及详细含义如下：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>client_info</td><td>string</td><td>本次同步需要新增/修改的客户信息，是JSON格式的数据</td></tr>
</table>
JSON中具体的参数信息：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>name</td><td>string</td><td>客户名称，必须参数，如果该客户不存在，则新增；如果已存在则修改信息</td></tr>
<tr><td>new_name</td><td>string</td><td>新客户名称，可选参数，仅用于修改已有的客户的名称</td></tr>
<tr><td>url</td><td>string</td><td>客户的url，新增时是必须参数，修改时是可选参数</td></tr>
<tr><td>overwrite_qualification</td><td>bool</td><td>是否覆盖资质文件，可选参数，默认是false，即每次的资质文件都是增量的，不会删除原来的文件；如果是true，则会用新传入的资质文件覆盖掉原来的资质文件</td></tr>
<tr><td>qualification_files</td><td>array</td><td>资质文件信息，可选参数，JSON格式的数组。file_name为文件的描述名称，file_url为可获取到该文件的url</td></tr>
<tr><td>memo</td><td>string</td><td>备注信息，必须参数</td></tr>
</table>
请求信息client_info的示例：  
`[{`  
`"name”: "client_name1" , `  
`"url”: "http:\/\/www.qq.com" , `  
`"qualification_files”:`  
 `[`  
 `{"file_name":"企业营业执照","file_url":"http:\/\/adsfile.qq.com/1.jpg"},`  
 `{"file_name":"ICP证",,"file_url":"http:\/\/adsfile.qq.com/2.gif"}`  
 `],`  
`"memo": "备注信息"`  
`}, `  
 `{`  
`"name”: "client_name2" , `  
`"url”: "http:\/\/news.qq.com" , `  
`"new_name":"新客户名称",`  
`"overwrite_qualification":true,`  
`"qualification_files”:`  
`[`  
`{"file_name":"法人代表身份证","file_url":"http:\/\/adsfile.qq.com/3.png"},`  
`{"file_name":"ICP证",,"file_url":"http:\/\/adsfile.qq.com/4.jpg"}`  
`],`  
`"memo": "备注信息"`  
`}]`  
返回信息说明：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>ret_code</td><td>int</td><td>返回的编码，详情请参考API返回码说明</td></tr>
<tr><td>ret_msg</td><td>array of objects</td><td>如果是 参数校验错误，返回的详细信息请参考API返回码说明
如果是处理过程中出现错误，返回的信息是 错误的Code类型 跟客户名称 的数组，如Demo所示。
</td></tr>
<tr><td>error_code</td><td>int</td><td>错误码</td></tr>
</table>
有错误发生时，ret_msg中前面的数值是错误的code类型，后面的数组是该错误类型下的客户名称列表，示例如下：  
{  
"503" :["client_name1”],  
"513" :["client_name2”]  
}  
#### 批量获取客户的审核信息
相应的API接口：  
沙箱环境：http://opentest.adx.qq.com/client/info  
正式环境：http://open.adx.qq.com/client/info  
根据客户名称列表获取客户的审核信息。  
请求信息中需要包含业务参数，业务参数及详细含义如下：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>names</td><td>array</td><td>客户名称的列表，是JSON格式的数据</td></tr>
</table>
请求信息names的示例：  
["client_name1","client_name2"]  
返回信息说明：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>ret_code</td><td>int</td><td>返回的编码，详情请参考API返回码说明</td></tr>
<tr><td>ret_msg</td><td>array of objects</td><td>客户的审核状态和审核意见</td></tr>
<tr><td>error_code</td><td>int</td><td>错误码</td></tr>
</table>
正常返回时，ret_msg的信息是客户的审核信息列表，示例如下：  
`{`  
	`"client_name1": {`  
		`"verify_status":"待审核",`  
          `"audit_info":"客户新建，等待审核",`  
          `"is_black":"Y",`  
		`"vocation":"网络游戏类",`  
		`"vocation_all":"001002003"`  
	`},`  
     `"client_name2": {`  
		`"verify_status":"不通过",`  
          `"audit_info":"资质文件不符合要求",`  
          `"is_black":"N",`  
		`"vocation":"网络游戏类",`  
		`"vocation_all":"001002003"`  
	`}`  
`}`  
#### 获取审核通过客户的信息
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
正常返回时，ret_msg的信息是客户的审核信息列表，示例如下：  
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
		`"type":"ADX",`  
		`"vocation":"网络游戏类",`  
		`"vocation_all":"001002003"`  
		`},`  
		`{`  
		`"client_id"":"59",`  
		`"name":"PICC _\u54c1\u724c ",`  
		`"url":"http:\/\/www.e-picc.com.cn",`  
		`"is_black":"N",`  
		`"verify_status":"1",`  
		`"add_time":"2012-11-08 11:41:57",`  
		`"memo":"\u5fae\u8f6f",`  
		`"type":" \u54c1\u724c ",`  
		`"vocation":"网络游戏类",`  
		`"vocation_all":"001002003"`  
		`}]`  
`}`  
### 6. 广告信息同步
广告信息在投放前必须通过审核，只有审核通过的广告才可能通过ADX播放出来，通过API接口上传广告信息。另通过接口， 获取审核未通过的广告信息。  
#### 上传广告信息
(1)单素材demo  
相应的API接口：  
沙箱环境：http://opentest.adx.qq.com/order/sync  
正式环境：http://open.adx.qq.com/order/sync  
请求信息中需要包含业务参数，业务参数及详细含义如下：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>order_info</td><td>string</td><td>本次同步需要新增/修改的广告信息，是JSON格式的数据</td></tr>
</table>
请求信息order_info的示例：  
`[{`  
`"dsp_order_id”: "OL171766”, `  
`"client_name”: "广告主的中文名称，跟通过管理系统录入的广告主名称一致" ,`  
	`"file_info":[{`  
		`"file_url": "http:\/\/adwinfile.qq.com\/443.flv"`  
	`}],`  
`"targeting_url”: "http://www.qq.com" , `  
`"monitor_url”: [],`  
`},`  
`{`  
`"dsp_order_id”: "4ac1d086d92880ddfe0bdf9f9483b60b”,`  
`"client_name”: "广告主的中文名称，跟通过管理系统录入的广告主名称一致" , `  
	`"file_info":[{`  
		`"file_url": "http:\/\/adwinfile.qq.com\/444.swf"`  
	`}],`  
`"targeting_url”: "http://www.qq.com" , `  
`"monitor_url”: ["http://www.qq.com/ monitor "],`  
`}]`  
返回信息说明：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>ret_code</td><td>int</td><td>返回的编码，详情请参考API返回码说明</td></tr>
<tr><td>ret_msg</td><td>array of objects</td><td>如果是参数校验错误，返回的详细信息请参考API返回码说明，如果是处理过程中出现错误，返回的信息是错误的Code类型 跟dsp_order_id的数组，如Demo所示。</td></tr>
<tr><td>error_code</td><td>int</td><td>错误码</td></tr>
</table>
有错误发生时，ret_msg中前面的数值是错误的code类型，后面的数组是该错误类型下的文件URL列表，示例如下：  
{
"400" :["OL171766”],
"601" :["4ac1d086d92880ddfe0bdf9f9483b60b”]
}  
(2)多素材demo  
相应的API接口：  
沙箱环境：http://opentest.adx.qq.com/order/sync  
正式环境：http://open.adx.qq.com/order/sync  
多素材上传时候素材的顺序请参考资源清单，素材上传必须按顺序上传，否则会校验不通过。  
请求信息中需要包含业务参数，业务参数及详细含义如下：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>order_info</td><td>string</td><td>本次同步需要新增/修改的广告信息，是JSON格式的数据</td></tr>
</table>
请求信息order_info的示例：  
`[{`  
`"dsp_order_id”: "OL171766”, `  
`"client_name”: "广告主的中文名称，先调用接口获取" ,`  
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
`"display_id”: 10000,`  
`},`  
`{`  
`"dsp_order_id”: "4ac1d086d92880ddfe0bdf9f9483b60b”, `  
`"client_name”: "广告主的中文名称，先调用接口获取" ,`  
	`"file_info":[{`  
		`"file_url": "http:\/\/adwinfile.qq.com\/444.swf"`  
	`}],`  
`"targeting_url”: "http://www.qq.com" , `  
`"monitor_url”: ["http://www.qq.com/ monitor "],`  
`}]`  
返回信息说明：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>ret_code</td><td>int</td><td>返回的编码，详情请参考API返回码说明</td></tr>
<tr><td>ret_msg</td><td>array of objects</td><td>如果是参数校验错误，返回的详细信息请参考API返回码说明，如果是处理过程中出现错误，返回的信息是错误的Code类型 跟dsp_order_id的数组，如Demo所示。</td></tr>
<tr><td>error_code</td><td>int</td><td>错误码</td></tr>
</table>
有错误发生时，ret_msg中前面的数值是错误的code类型，后面的数组是该错误类型下的文件URL列表，示例如下：  
{
"400" :["OL171766”],
"601" :["4ac1d086d92880ddfe0bdf9f9483b60b”]
}  
#### 获取审核未通过的广告信息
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
`"dsp_order_id”: "776309f062a2e7d385b8d9b2ed851865" (如果有dsp_order_id才返回)`  
`}, `  
`{ `  
`"file_url”: "http://adsfile.qq.com/default2.swf”, `  
`"targeting_url”: "http://www.qq.com" , `  
`"reason”: "素材跟跳转链接地址不符" `  
`}`  
`]`  
`}`  
#### 批量获取广告的审核状态
相应的API接口：  
沙箱环境：http://opentest.adx.qq.com/order/getstatus  
正式环境：http://open.adx.qq.com/order/getstatus  
根据素材URL列表获取素材的审核状态。  
请求信息中需要包含业务参数，业务参数及详细含义如下：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>dsp_order_id_info</td><td>string</td><td>上打算获取审核状态的dsp_order_id的列表，是JSON格式的数据
</td></tr>
</table>
请求信息dsp_order_id_info的示例：  
["100406521","OL171766","4ac1d086d92880ddfe0bdf9f9483b60b"]  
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
针对某普通banner广告位和视频类型广告位发送请求和进行回复的举例请参考如下：
[Request/Response PB格式示例](http://share.weiyun.com/f930e9275bb5e5fc29be19ff49d37b8b)  
[Request/Response JSON格式示例](http://share.weiyun.com/432b72abc739cce288da4168ecc549a7)  
### 5.请求与回复例子
针对某普通banner广告位发送请求和进行回复的举例请参考[Request/Response示例](http://share.weiyun.com/903bfb022afbc7caef28c76a1f150792)  
### 6.DSP参与竞价前的逻辑判断
实时竞价服务在收到DSP回复后会进行实时校验，为减少不必要的无效参与竞价建议DSP参与竞价前进行以下逻辑预处理：
1. 通过API接口确认想要参与竞价的素材是否审核通过；  
2. 校验出价应高于RTB Request 中的广告位底价；  
3. 校验想参与竞价的素材尺寸与本次请求中的广告位规格匹配；  
4. 校验想参与竞价的广告所属行业不在本广告位的限制行业中。  
（Request.Impression.tradecode 为该广告位禁止的行业编码列表）    
### 7.曝光监测及计费
* 计费说明
目前计费以腾讯统计的曝光数据为准，DSP可根据第三方曝光检测获取曝光信息，并由第三方曝光监测中的price和key_ver（详见下一小节字段描述）来获取的加密后的价格信息，从而进行计费。关于各语言版本的价格解密工具和使用方法均可以通过adx.qq.com中帮助页下的资料下载中进行下载；而价格密钥可以在adx.qq.com中平台设置下的DSP配置中进行查看，需注意价格密钥设定后，请勿频繁更换。  
注意： 在同一个广告有多个曝光或点击监测链接地址时，监测地址间有先后的跳转关系，故会在监测跳转时带来一定的损耗，目前看来这种损耗在5%以内是正常的。通常情况下，监测跳转的先后关系是DSP->第三方曝光监测->腾讯，故实际统计的数据中腾讯侧统计的为最小曝光值，我们也会以该值作为最终的计费依据和数据展现，即DSP无需承担曝光损耗带来的损失。  
* 曝光监测和点击监测支持的宏
DSP可以通过上传广告信息接口设置广告的曝光监测和点击跳转URL，并支持与win notice url类似的宏定义（可以传递实时竞标相关的相关参数, 以方便win notice，曝光检测和点击跳转进行映射）  
点击跳转（targetting url）支持的宏定义：    
<table>
<tr><td>参数</td><td>宏</td><td>描述</td></tr>
<tr><td>impid</td><td>${AUCTION_IMP_ID}</td><td>Impression ID from tencent adx</td></tr>
<tr><td>ext</td><td>${EXT}</td><td>扩展数据，不超过512字节, **需要base64 encode**(不进行base64编码宏替换有替换失败的风险)；同时adx保留监控ext字段信息的权利</td></tr>
</table>
曝光检测（monitor url）支持的宏定义：  
<table>
<tr><td>参数</td><td>宏</td><td>描述</td></tr>
<tr><td>impid</td><td>${AUCTION_IMP_ID}</td><td>Impression ID from tencent adx</td></tr>
<tr><td>ext</td><td>${EXT}</td><td>扩展数据，不超过512字节, **需要base64 encode**；同时adx保留监控ext字段信息的权利</td></tr>
<tr><td>ext2</td><td>${EXT2}</td><td>扩展数据，不超过512字节, **需要base64 encode**；同时adx保留监控ext2字段信息的权利</td></tr>
<tr><td>price</td><td>${AUCTION_ENCRYPT_PRICE}</td><td>Encrypted Settlement price加密后的成交价格</td></tr>
<tr><td>key_ver</td><td>${AUCTION_ENCRYPT_VER}</td><td>Version of Key,加密密钥的版本(前端页面使用，非rtb)</td></tr>
</table>
说明：  
1. 在第三方曝光监测中可以通过price和key_ver宏取得加密后的价格以及加密的密钥版本号。解密的密钥和版本可在adx.qq.com DSP管理平台中设置和修改。  
2. 目前已支持多个第三方曝光监测。  
3. 上传的素材中包含第三方曝光监测地址时，需提前将第三方曝光监测地址报备到腾讯侧，以做监测地址的检查并保证素材的顺利上传。此过程可联系腾讯接口人进行。  
注：如果曝光检测和点击地址需要使用不同的ext宏，建议点击使用ext，曝光使用ext2  
## 五、报表查看
DSP接入ADX平台后，可以通过API获取相关的报表数据，传入参数是一个时间段：开始时间和结束时间，返回的信息是[每天、每个广告、每个广告位]上的参与竞价次数、成功竞价次数、曝光数、点击数、计费的费用，DSP拿到这个信息之后可以进行进一步的加工。  
特别说明：为了保证数据返回的速度，一次获取的时间间隔建议不要超过一周。对于时间跨度超过一周的请求，我们将直接返回异常。  
### 1.获取相关效果数据接口
相应的API接口：  
沙箱环境：http://opentest.adx.qq.com/order/report  
正式环境：http://open.adx.qq.com/order/report  
请求信息中需要包含业务参数，业务参数及详细含义如下：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>start_date</td><td>string</td><td>报表查询的开始日期，要求是YYYY-MM-dd的格式，如2012-02-01</td></tr>
<tr><td>end_date</td><td>string</td><td>报表查询的结束日期，要求是YYYY-MM-dd的格式，如2012-02-07</td></tr>
</table>
返回信息说明：  
<table>
<tr><td>字段名称</td><td>类型</td><td>描述</td></tr>
<tr><td>ret_code</td><td>int</td><td>返回的编码，详情请参考API返回码说明</td></tr>
<tr><td>ret_msg</td><td>array of objects</td><td>正确返回时为给定查询的时间段中的统计数据，数据是个多层级的结构</td></tr>
<tr><td>error_code</td><td>int</td><td>错误码</td></tr>
</table>
正确返回时的ret_msg的示例：  
`{`  
`"total” :1,`  
`"count” :1,`  
`"records” : {`  
    `"dsp_order_id1": {`  
            `"2012-02-01": [{`  
                `"lid": "Astro_F_Rectangle",`  
                `"bid": 3000,`  
                `"suc_bid": 2000,`  
                `"pv": 1950,`  
                `"click": 100,`  
                `"amount": 39.5`  
            `},`  
            `{`  
                `"lid": "Auto_F_Rectangle",`  
                `"bid": 5000,`  
                `"suc_bid": 4000,`  
                `"pv": 3950,`  
                `"click": 400,`  
                `"amount": 100`  
            `}]`  
`}`  
`}`  
`}`  

 