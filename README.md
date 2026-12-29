# 房屋租赁与房源管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/49723) · [GitHub](https://github.com/ouyangxiaobai/manland-rent-boot) · [Gitee](https://gitee.com/asdfasdasdfe/manland-rent-boot)

用户可以查找房源并查看房屋详情，后台处理分类、订单、财务记录和公告。OrderController 与 FinanceRecordController 便于对照租赁订单和收支记录。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 房源搜索

![房源搜索](docs/1.png)

### 房源列表

![房源列表](docs/2.png)

### 房屋详情

![房屋详情](docs/3.png)

### 公告列表

![公告列表](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 11 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE manland CHARACTER SET utf8mb4;
USE manland;
SOURCE schema.sql;
~~~

## 部署应用

项目同时保留 [yml 配置](src/main/resources/application.yml) 与 [yaml 配置](src/main/resources/application.yaml)。本地只启用一份，设置数据源和缓存连接后，使用 JDK 8、Maven 启动 com.example.sens.Application，访问 http://localhost:8080/ 。

请勿将本机数据库口令提交到仓库。

## 功能检查

用虚构地址发布房源，按条件搜索并进入详情。创建测试订单后核对房源状态和订单信息，不发起实际付款。原收款码已移除。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
