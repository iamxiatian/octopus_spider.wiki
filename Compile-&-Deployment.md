## 源码编译：

首先安装java, sbt和scala，当前测试的环境为JDK1.8， sbt和scala均为最新版本，可以利用sdkman安装

其次，取出源代码并编译

`git clone https://github.com/iamxiatian/octopus_spider.git octopus`

`cd octopus`

`sbt compile`

打包发布：

`sbt stage`

此时会在当前目录的`target/universal/stage`目录中，保存最新的编译打包结果，直接在stage目录下运行`bin/spider`接口启动

`
