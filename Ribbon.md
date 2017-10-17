### 使用
创建一个 @LoadBalanced 注解的 RestTemplate

### Ribbon 相关 UML

![Ribbon.jpg](https://i.loli.net/2017/10/13/59e028770e175.jpg)

左侧是 Spring 的接口以及调用，右边是 Netflix 的主要接口和实现。二者通过 RibbonLoadBalancerClient 与 ILoadBalancer 进行关联。

### 核心实现

Spring Cloud 对 Ribbon 的使用核心逻辑在 RibbonLoadBalancerClient，其完成了 Spring 与 Netflix 的集成

#### 请求拦截, 转换

拦截：LoadBalancerInterceptor 拦截 RestTemplate 请求

服务名 -> HOST 转换：
- 调用时转换（Spring）：
  1. RibbonLoadBalancerClient.execute：调用 LoadBalancerRequest.apply（request 是由 LoadBalancerRequestFactory 创建）
  2. LoadBalancerRequest.apply
  3. LoadBalancerRequestFactory.createRequest：创建 ServiceRequestWrapper（重写 getURI），调用 ClientHttpRequestExecution.execute
  4. ClientHttpRequestExecution.execute：完成转换

- 直接转换（Netflix）:
  RibbonLoadBalancerClient.reconstructURI 调用 LoadBalancerContext.reconstructURIWithServer：获取 Server 实例, 原始 URI(服务名) 拼接成 HOST

#### 负载均衡调用

负载均衡的接口：ILoadBalancer ，默认实现：ZoneAwareLoadBalancer（由 RibbonClientConfiguration 配置）

- AbstractLoadBalancer：增加了新方法
- BaseLoadBalancer：负载均衡器的基础实现
  - 服务实例检测委托给 IPing。定义默认实现 SerialPingStrategy，采用线性遍历。以定时任务形式（PingTask）调用
  - 负载均衡处理规则委托给 IRule。默认实现采用 RoundRobinRule，采用线性遍历
  - 统计信息委托给 LoadBalancerStats
  - 实现了 ILoadBalancer, AbstractLoadBalancer 声明的方法
- DynamicServerListLoadBalancer：服务实例列表动态更新，服务实例列表过滤
  - 服务实例列表获取委托给 ServerList。默认实现采用 DomainExtractingServerList（EurekaRibbonClientConfiguration 中配置），进一步委托为构造时传入的 DiscoveryEnabledNIWSServerList
  - 服务列表更新委托给 ServerListUpdater。默认实现为 PollingServerListUpdater，以定时任务形式进行服务列表更新，更新操作逻辑委托给 ServerList
  - 服务实例列表过滤委托为 ServerListFilter。
- ZoneAwareLoadBalancer: 按区域负载均衡
  - 重新 setServerListForZones：实例列表更新后，为每个区域创建负载均衡器。
  - 重写 chooseServer 方法，筛选服务实例

#### 负载均衡策略实现
- IRule
  - AbstractLoadBalancerRule：定义了 ILoadBalancer，作为负责依据
  - RandomRule：随机策略，无锁退让
  - RoundRobinRule：线性轮询，无锁退让，原子加
  - RetryRule：重试机制策略，在其他策略基础上增加重试
    - WeightedResponseTimeRule：扩展 RoundRobinRule，根据实例运行状况计算权重：定时任务触发计算，权重以区间表示
  - ClientConfigEnabledRobinRule：其他高级策略的基础，实现委托给 RoundRobinRule
    - BestAvailableRule：选取最空间策略，注入 LoadBalancerStats 获得统计信息
    - PredicateBasedRule：抽象策略，基于模板模式实现先过滤实例列表，在轮询
      - AvailabilityFilteringRule：过滤条件：非故障，实例并发请求数小于阀值；对线性轮询的改进：线性抽样直接尝试寻找可用且空闲的实例
      - ZoneAvoidanceRule：使用组合过滤：先过滤区域，再过滤非故障、实例并发请求数小于阀值的实例；


### 配置

#### 配置方式
1. Java Config
2. @RibbonClient(name = "SERVER-NAME", configuration = SERVER_CONFIGURATION.class) 实现对具体客户端的配置
3. 配置文件：
  - 全局配置：ribbon.<key>=<vaalue>
  - 对具体客户端配置：<clientName>.ribbon.<key>=<value>
  - ILoadBalancer：NFLoadBalancerClassName
  - IPing：NFLoadBalancerPingClassName
  - IRule：NFLoadBalancerRuleClassName
  - ServerList：NIWSServerListClassName
  - ServerListFilter：NIWSServerListFilterClassName

#### 总结
1. 拦截 RestTemplate 请求，交给 ILoadBalancer 负载均衡
2. ILoadBalancer 的实现以定时任务形式维护可用服务列表，提供服务获取、过滤，统计调用调用信息、服务状态