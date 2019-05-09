最近在整合微服务OAuth 2认证过程中，它是基于**Spring Security**之上，而本人对**Spring Security**架构原理并不太熟悉，导致很多配置搞不太清楚，遂咬牙啃完了**Spring Security**核心源码，花了差不多一星期，总体上来说，其代码确实比较晦涩，之前在学习**Apache Shiro**框架之前也曾经在相关论坛里了解过，相比**Spring Security**，**Apache Shiro**真的是相当轻量，代码研读起来容易很多，而**Spring Security**类继承结构复杂，大量使用了其所谓`Builder`和`Configuer`模式，其代码跟踪过程很痛苦，遂记录下，分享给有需要的人。

本人研读的**Spring Security**版本为：`5.1.4.RELEASE`

Spring Security在3.2版本之后支持Java Configuration，即：通过Java编码形式配置Spring Security，可不再依赖XML文件配置，本文采用Java Configuration方式。

