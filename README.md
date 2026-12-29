# moriha 商城

> 基于 **Spring Cloud Alibaba** 的前后端分离微服务电商平台：商家端（权限管理、商品管理、广告管理）+ 用户端（注册登录、商品搜索、购物车、下单支付、秒杀）。

<p>
  <img src="https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 17">
  <img src="https://img.shields.io/badge/Spring_Boot-3.0-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot">
  <img src="https://img.shields.io/badge/Spring_Cloud_Alibaba-2022-FF6A00?style=flat-square&logo=alibabacloud&logoColor=white" alt="Spring Cloud Alibaba">
  <img src="https://img.shields.io/badge/Dubbo-3.2-2E7D32?style=flat-square" alt="Dubbo">
  <img src="https://img.shields.io/badge/Vue.js-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue.js">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis">
  <img src="https://img.shields.io/badge/Elasticsearch-8-005571?style=flat-square&logo=elasticsearch&logoColor=white" alt="Elasticsearch">
</p>

## 项目简介

moriha 商城是一款基于 Vue.js 和 Spring Cloud Alibaba 技术栈开发的电商平台，采用前后端分离架构。项目实现了商家端（权限管理、商品管理、广告管理）和用户端（用户注册与登录、商品搜索、购物车管理、下单支付、秒杀等功能）的核心功能，涵盖了电商平台的基本操作流程。通过该项目，深入理解了电商系统的架构设计、分布式开发和性能优化，提升了系统的可扩展性和开发效率。

## 系统架构

```mermaid
flowchart TB
    U[用户端 Vue] --> GW[Higress 网关]
    M[商家端 Vue] --> GW
    GW --> API[Customer API 层<br/>user / goods / search / cart / order / pay / seckill]
    API -->|Dubbo RPC| SVC[业务服务层<br/>user / goods / category / search / cart / order / pay / seckill / admin / file / message]
    SVC --> DB[(MySQL)]
    SVC --> RD[(Redis / Redisson)]
    SVC --> ES[(Elasticsearch)]
    SVC --> MQ[RocketMQ]
    SVC --> FS[FastDFS 文件存储]
    NACOS[Nacos 注册与配置中心] -.-> API
    NACOS -.-> SVC
```

## 功能一览

| 端 | 功能 |
|---|---|
| 用户端 | 用户注册与登录 · 商品浏览与详情 · 商品搜索 · 购物车管理 · 商品下单 · 在线支付（支付宝） · 商品秒杀 |
| 商家端 | 商品管理 · 权限管理 · 广告管理 |

## 技术栈

| 类别 | 技术 |
|---|---|
| 后端基础 | Java 17 · Spring Boot 3 · Spring MVC · MyBatis-Plus · Spring Security · JWT |
| 微服务与分布式 | Nacos（注册/配置中心）· Dubbo（RPC）· Seata（分布式事务）· Redisson（分布式锁）· Sentinel（流控熔断） |
| 数据存储与搜索 | MySQL · Redis · Elasticsearch 8 · Kibana 8 |
| 中间件 | RocketMQ（消息队列）· FastDFS（分布式文件存储） |
| 基础设施 | Higress（云原生网关）· Nginx（反向代理）· Docker（容器化部署）· CentOS 7 |
| 其他 | 阿里云短信服务 · 支付宝支付 · Lombok |

## 模块划分

项目按「业务服务 + 对外 API」拆分，共 20 个 Maven 子模块：

| 领域 | 服务模块 | API 模块 |
|---|---|---|
| 通用 | `shopping_common`（实体、服务接口、工具类） | — |
| 商品 | `shopping_goods_service` | `shopping_manager_api` |
| 类目/广告 | `shopping_category_service` | `shopping_category_customer_api` |
| 搜索 | `shopping_search_service` | `shopping_search_customer_api` |
| 用户 | `shopping_user_service` | `shopping_user_customer_api` |
| 购物车 | `shopping_cart_service` | `shopping_cart_customer_api` |
| 订单 | `shopping_order_service` | `shopping_order_customer_api` |
| 支付 | `shopping_pay_service` | — |
| 秒杀 | `shopping_seckill_service` | `shopping_seckill_customer_api` |
| 商家/权限 | `shopping_admin_service` | — |
| 客服 | `shopping_custcare_service` | `shopping_custcare_customer_api` |
| 文件/短信 | `shopping_file_service` · `shopping_message_service` | — |
| 回调 | `shopping_webhooks` | — |

## 运行说明

1. 准备中间件：MySQL、Redis、Elasticsearch、RocketMQ、Nacos、FastDFS；
2. 按各模块的配置文件修改数据库与中间件连接信息；
3. 在根目录执行 `mvn clean install -DskipTests` 构建全部模块；
4. 依次启动各业务服务与 API 模块，经 Higress 网关访问。

> 本项目为学习型完整电商系统，重点在微服务拆分与分布式组件的落地实践。
