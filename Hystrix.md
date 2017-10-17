依赖隔离框架，帮助解决服务治理和监控

### 使用
1. 启用 @EnableCircuitBreaker
2. 使用 @HystrixCommand

### 核心实现
1. @EnableCircuitBreaker 注解指定 EnableCircuitBreakerImportSelector 加载 Spring.factories 中的 EnableCircuitBreaker=HystrixCircuitBreakerConfiguration
2. HystrixCommandAspect 创建 @HystrixCommand 注解切面
3. 根据方法信息创建 MetaHolder 实例
  1. 同步方式调用 HystrixCommand.execute
  2. 异步方式调用 HystrixCommand.queue
  3. OBSERVABLE 方式调用 HystrixCommand.observe 或 HystrixCommand.toObservable
4. HystrixCommand 的执行：
![HystrixCommand执行](https://raw.githubusercontent.com/wiki/Netflix/Hystrix/images/hystrix-command-flow-chart.png?_=6803063)
5. 断路器的路基：
![断路器逻辑](https://raw.githubusercontent.com/wiki/Netflix/Hystrix/images/circuit-breaker-1280.png?_=6803063)

### 主要功能
1. 降级
2. 分组
3. 线程池/信号量
4. 请求缓存
5. 请求合并
6. Hystrix-dashboard、Turbine

### 总结
1. 创建 @HystrixCommand 方法切面
2. 将普通方法转换为 HystrixCommand