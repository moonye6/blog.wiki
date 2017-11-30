# 腾讯课堂seo问题描述

## 问题描述
ke.qq.com为我们自有域名，目前该域名处于验证失效状态。

![](https://picabstract-preview-ftn.weiyun.com:8443/ftn_pic_abs_v2/c97fbdf7bdf89d5217489f153adaefe847077edac6e1240f944621ddc3b565ccd466a7bd967f5bf6680d42f1a8351196?pictype=scale&from=30113&version=2.0.0.2&uin=464461539&fname=1.png&size=1024)
<br>
我们尝试过如下两个方式来验证，都验证失败。
 - HTML标签验证，提示未知原因302
 - 文件验证，提示验证文件内容错误。
<br>

具体截图分别如下
<br>
![](https://picabstract-preview-ftn.weiyun.com:8443/ftn_pic_abs_v2/5d3507d7d83f4cba99e372f06ca84d384ed0652740512016bedc80c3ff998029d05ec450f5202cfaeff54be1b722b071?pictype=scale&from=30113&version=2.0.0.2&uin=464461539&fname=2.png&size=1024)
<br>
![](https://picabstract-preview-ftn.weiyun.com:8443/ftn_pic_abs_v2/5937e2d26baf6ed37ba141999d3d43e17f9281391b81989e6ffd53235f0eb03e3eaf5809cd76d94e8803137810c50dba?pictype=scale&from=30113&version=2.0.0.2&uin=464461539&fname=3.png&size=1024)

## 初步原因分析
1. 提示302状态，这个从表现上来看，通过https访问我们课堂首页，是返回200的。<br>
（如果通过http协议访问，是会有302跳转到https，但我们验证是通过https协议方式验证。）<br>
底层实现这块我简单描述下，不确定是否有影响。<br>
用户访问页面，是访问到nginx的80端口上，接着，nginx会将请求转到自身的87端口对应的服务上，再由87转到后台服务做直出。<br>
不确定这种实现方式是否对seo造成干扰了。


2. 验证文件内容错误这个没有头绪，我们按照官方文档指引，从官方下载文件下来，放在根域名下面。<br>
通过 https://ke.qq.com/baidu_verify_5g1RnHcPLq.html 可以正常访问，确认html内容和下下来的内容一致，没有插入其他内容。<br>
但是仍然提示验证文件错误。
