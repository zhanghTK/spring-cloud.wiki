### 使用
#### 服务注册
1. 配置 @EnableDiscoveryClient
2. 配置 eureka.client.serviceUrl.defaultZone

#### 声明 Eureka Server
配置 @EnableEurekaServer

### Eureka 相关 UML

#### Eureka Client 实现

![Eureka 继承关系.jpg](https://ooo.0o0.ooo/2017/10/10/59dc2bc93f565.jpg)

左边是 Spring 的接口及调用，右边是 Netflix Eureka 的接口及具体实现，关于 Eureka 的实现集中在 DiscoveryClient。

#### Eureka Server 调用时序
![eureka-server-register.png](https://i.loli.net/2017/10/10/59dc3c2de72ef.png)

### 核心实现

#### Client
DiscoveryClient 实现 EurekaClient 接口。EurekaClient 协助与 Eureka Server 协作，具体包括：
0. 加载 Eureka Server URL 列表，支持 Region, Zone 实现区域性故障容错集群
1. 向 Eureka Server 注册服务实例，更具体的实现：InstanceInfoReplicator
2. 向 Eureka Server 服务续约，更具体的显示: HeartbeatThread, TimedSupervisorTask
3. 获取 Eureka Server 中的服务实例列表，更具体的实现：CacheRefreshThread, TimedSupervisorTask
4. 当服务关闭向 Eureka Server 取消续约

#### Server
1. ApplicationResource 接收请求，验证信息
2. 调用 PeerAwareInstanceRegistryImpl.register 方法注册
3. PeerAwareInstanceRegistryImpl 依赖父类的 register 完成注册逻辑
4. PeerAwareInstanceRegistryImpl 调用 replicateToPeers 向其它 Eureka Server 节点做状态同步

#### 总结
- Client：Eureka Server URL 列表支持 Region, Zone 实现区域性故障容错集群，注册的管理依赖定时任务
- Server：验证信息，完成注册，同步状态

#### 参考：
[Spring Cloud Eureka服务注册源码分析](http://xujin.org/sc/sc-eureka-register/)