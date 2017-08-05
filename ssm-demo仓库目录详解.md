### 目录详解

###### 简介

```
ssm-demo
    ├── ssm-demo
    ├── ssm-login
    └── ssm-maven
```
ssm-demo仓库下会有三个项目，如上图，**ssm-demo为普通的JavaWeb工程，并没有引入maven管理项目， 而ssm-maven则为maven改造后的项目**，使用maven统一管理项目jar包及项目构建，后续的优化都在这个项目里做。

由于一开始没有做好目录结构，导致几个项目耦合在一个仓库中，给有些朋友带来一些困扰，因此后续会重新创建一个仓库。

###### 目录结构

详细目录结构如下：

```
ssm-demo
    ├── ssm-demo
         ├── WebRoot
         ├── db
         └── src
    ├── ssm-login
         ├── WebRoot
         ├── db
         └── src
    ├── ssm-maven
         ├── src/main/java
         ├── src/main/resources
         ├── src/main/webapp
         └── pom.xml
    └──README.md
```

对应为：

```
ssm-demo
    ├── ssm-demo
         ├── 静态网页文件及配置文件
         ├── 数据库文件
         └── java代码
    ├── ssm-login
         ├── 静态网页文件及配置文件
         ├── 数据库文件
         └── java代码
    ├── ssm-maven
         ├── java代码
         ├── 配置文件
         ├── 网站静态资源
         └── pom.xml
    └──README.md等文件

```
