# dbtest

数据库事务测试工具。通过模拟银行转账业务验证数据库对事务的支持：账号查询、余额变更、流水写入在同一个事务内完成，可据此观察事务的提交与回滚行为，适用于数据库及分布式数据库的事务能力测试。

## 核心功能

- 卡对卡转账：单笔转账事务。账号不存在或余额不足时转账失败、事务回滚，并在 trans_log 表写入失败流水；成功时同步变更双方余额并写入成功流水
- 一卡对多卡转账：一笔转出同时转入多个账户，任意一个转入失败则整体回滚
- 批量转账：按指定次数循环执行转账，转出卡号依次递增，每笔转账独立提交或回滚
- 账户创建：支持单个创建与批量创建，批量创建时任一账号已存在则整体回滚；转账时账号不存在可在弹窗中即时创建
- 交易流水查询：按转出、转入账号组合过滤，分页返回，按时间倒序排列

账户余额记录在 factor1 表，交易流水记录在 trans_log 表，测试结束后可通过两张表核对事务执行结果。测试场景的详细说明见 [dbtest.md](dbtest.md)。

## 技术栈

| 端 | 技术 |
| --- | --- |
| 后端 | Spring Boot、MyBatis、Druid 连接池、PageHelper、Swagger2 |
| 前端 | Vue 2、Vue Router、Vuex、Element UI、axios |

数据源通过 Spring 配置指定，默认内置 MySQL 驱动，其他数据库引入对应 JDBC 驱动并修改数据源配置即可接入。

## 项目结构

```
dbtest
├── bin/          启动、停止脚本
├── src/          后端源码（Spring Boot）
├── frontend/     前端源码（Vue）
├── pom.xml       Maven 构建配置
├── mvnw          Maven Wrapper
└── dbtest.md     测试场景与使用说明
```

## 快速开始

### 后端

1. 修改 `src/main/resources/application.properties` 中的数据源配置（URL、用户名、密码、驱动类名）
2. 启动服务，默认端口 8088：

```bash
./mvnw spring-boot:run
```

启动后访问 `http://localhost:8088/swagger-ui.html` 查看 API 文档。

### 前端

```bash
cd frontend
npm install
npm run dev
```

开发服务器默认端口 8080，页面中的接口请求指向同主机 8088 端口的后端服务。

### 部署

```bash
./mvnw clean package
```

构建在 `target/` 目录生成 tar.gz 发行包，包含应用 jar、依赖库与 conf、bin、logs 目录，解压后使用 `bin/start.sh` 与 `bin/stop.sh` 启停服务。
