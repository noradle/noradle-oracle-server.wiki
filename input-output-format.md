当前 noradle 在 oracle 侧接收的请求的数据格式是 noradle 格式，
他的主要设计考虑是
* 请求头容易是用 oracle UTL_TCP API 读取
* 响应头容易是用 node.js 分解以利用

由于将原始请求(http,websocket,fcgi,scgi) 要和 noradle 标准格式做转换，这个node.js进程就存在着处理消耗，现在考虑一下直接转发上述协议请求包到空间可用的oracle server process上，由 OSP 负责进行进一步的解析，这样可以充分利用oracle多进程处理，同时也基本上做到 node.js的最简化部署。

SCGI
------
SCGI 的格式非常适用于 oracle 读取

### 请求响应处理过程
* noradle-dispatcher 可以开 SCGI 服务端口
* nginx 接收到 http 请求，转换成 SCGI 连接发送请求消息到 noradle-dispatcher
* noradle-dispatcher 选择空闲的 oracle 进程，将该 SCGI 消息转发
* noradle-dispatcher 接受 oracle 的响应然后发送回 nginx

### 推荐部署方式
* 在 nginx 本机部署 noradle-dispatcher
* nginx 适用 unix domain socket 和 noradle-dispatcher 通信，通信处理损耗和延时降到最低
* nginx 配置路由策略，不同的访问地址映射到不同的 noradle-dispatcher 从而访问不同的 oracle instance
* nginx 可以添加变量，让 pl/sql servlet 可以获得更多需要的环境信息

oracle 分析请求中的麻烦
-----------------------
* 确认 header 结束
* header 条目切分
* header name-value 切分
* 重复 header 只留一条
* form submit ( query string) 解析
* JSON data 解析
* post body
* 上传文件，multipart 分割处理

