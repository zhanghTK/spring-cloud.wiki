### Eureka
Eureka 实现服务的注册与发现，由服务端和客户端组成。服务端是注册中心，支持高可用配置、支持集群配置、支持分区、支持自我保护模式；客户端负责服务的注册与发现，支持自动心跳更新服务租约，支持查询（并缓存、周期刷新）服务信息。所有的节点及时服务提供方，也是服务消费方。

### 服务治理机制
#### 服务提供者
- 服务注册，服务通过 REST 请求将自己注册到 Eureka Server
- 服务同步，当两个服务注册中心之间互相注册为服务时，某个服务提供者向其中一个服务注册中心注册时，该请求会被转发给集群中其它注册中心
- 服务续约，服务提供者维护与注册中心的心跳
#### 服务消费者
- 获取服务，通过 REST 请求获取服务清单，清单会被缓存，并周期性更新
- 服务调用，使用 Ribbon 调用以实现负载均衡
- 服务下线：正常下线的服务发送 REST 请求给 注册中心告知自己下线了
#### 服务注册中心
- 失效剔除：每隔一段时间从服务清单中剔除没有续约的服务
- 自我保护：当 Eureka Server 节点在短时间内丢失过多客户端时,会保护服务注册表中的信息，不再剔除服务注册表中的数据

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
1. 加载 Eureka Server URL 列表，支持 Region, Zone 实现区域性故障容错集群
2. 向 Eureka Server 注册服务实例，更具体的实现：InstanceInfoReplicator
3. 向 Eureka Server 服务续约，更具体的显示: HeartbeatThread, TimedSupervisorTask
4. 获取 Eureka Server 中的服务实例列表，更具体的实现：CacheRefreshThread, TimedSupervisorTask
5. 当服务关闭向 Eureka Server 取消续约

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