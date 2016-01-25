dynamic http content service evolution
--------------------------------------

```text
G1        step1              G2               step2             G3
CGI  ------------->   FCGI|LangContainers   ----------->  StoredProcedure
                    (JAVA|PYTHON|RUBY|PHP)                 (ORACLE PL/SQL)

```

### step1
* process launcher ->  pre-started server process, avoid process/thread startup/shutdown/switch
* local -> distributed

### step2

进化到ORACLE存储过程来生产HTTP动态内容，有很多优势：

#### 开发模式
* 各个存储过程可以互相调用，代码不用 include,import，非常方便
* 可以直接在IDE(如pl/sql developer)中模拟http请求环境，进行pl/sql servlet调试和单元测试
* 免去依照库表结构定义语言数据结构的麻烦，免去数据类型对照映射的麻烦，免去处理null的麻烦
* 二代(G2)模型要自己选择使用那种模板来渲染视图，noradle直接输出视图
* 二代(G2)模型要走网络通过db driver获取数据，然后再应用数据，需要管理和使用连接池，处理数据转换、处理异常，可能异步编程，noradle直接访问数据，没有上述麻烦

#### 运行模型
* 进程模型：多进程、同步编程
* 内存管理：存储过程在 shared pool，数据在 db buffer，采用 LRU 算法回收，但是可以 pin 常用程序
* 组件模型：各个存储过程可以互相调用，代码不用 include,import，依赖关系自动维护，自动重新编译
* 部署：支持热升级存储过程
* 优化：非常容易定位到有问题的SQL所在的源码，调优容易，一体化

两层架构/三层架构/多层架构
------------------------

### 对原先两层架构缺点的误解

#### 说两层架构伸缩性差

是因为传统两层架构的客户端连接数据库的方式是直接连接，
导致数据库要直接服务大量客户端，
而数据库服务器进程模型是一个连接一个进程，
也就是 poll 方式的 I/O 模型，
因此会导致最大连接数的限制，
超过一定的连接数，数据库服务进程数会大量增加，导致大量的CPU切换，系统CPU和内存资源被大量浪费。

但是采用了 oracle dispatcher 模式后，
大量的客户端连接到 dispatcher 上，
一组共享服务进程在有完整请求到达本地共享内存后才进行处理，
不会再出现原先大量服务进程大量CPU切换的问题。

#### 两层架构在部署升级客户端的问题

目前的客户端已经进化到 browser-based application，客户端侧代码动态从 web server 上下载执行，没有纯客户端部署升级问题。

### 所谓的三层架构

当初引入如 TUXEDO 这场的中间件，主要就是为了降低 oracle 服务进程数。
这和 oracle shared server through dispatcher 架构设计原理一样。
但是引入了 TUXEDO 后，开发模型都改变了，而使用 dispatcher 架构开发模式完全和直接数据库一样。
TUXEDO 似乎起作用的地方只有如下：

* 限制能访问到的后端数据库服务进程数，其实 dispatcher 也一样，同一个 service 下通过 resource manager 控制最大服务进程数
* 缓存得不到处理资源的请求数据，等待资源具备再执行，这个和上面以一样，oracle 本身就可以控制
* 负载均衡、路由。直接从nginx等web proxy中实现负载均衡也很方便。额且负载均衡只对瓶颈点(也即数据库)有意义，对通道服务根本没意义。
* 客户端必然以浏览器为主，客户端和服务端的界面必然以 http 协议为主，既不会是 xDBC，更不是是其他专有协议，使用 tuxedo/cobra... 等还需要在其上在封装一个 http 服务层，简直是自找麻烦
