# 概述
Forest是一套高性能、易于使用的分布式远程服务调用(RPC)框架。

# 功能

* 支持通过spring配置方式集成，支持注解。
* 支持集成zookeeper等配置服务组件，提供集群环境的服务发现及治理能力。
* 支持动态自定义负载均衡、跨机房流量调整等高级服务调度能力。
* 支持自定义隔离策略，容灾策略
* 通过jersey支持同时暴露restful服务
* 通讯协议层面支持多种序列化方式和压缩方式，
* 基于netty 4.x版本实现

# 文档索引

* [快速入门](https://github.com/dempeZheng/forest/wiki/zh_quick_start)
    * 简单调用示例
    * 集群使用示例
    * 其他调用示例

* [用户指南](https://github.com/dempeZheng/forest/wiki/zh_userguide)
    * 基本介绍
    * 使用Forest
    * 配置说明
    * 第三方服务支持
    * 性能测试
* 开发指南
* 常见问题