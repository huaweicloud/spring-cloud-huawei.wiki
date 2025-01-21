# 客户端熔断

客户端熔断也被称为实例隔离。在客户端请求服务端的某个实例多次失败以后，后续请求不再访问这个实例。

Spring Cloud Huawei的客户端熔断可以用下图表示：

```text
            请求
consumer ------REST----X---> provider（instance1)
               <-------X---
         ------REST----X---> provider（instance1)
               <-------X---
         ------REST----Y---> provider（instance2)
               <-------Y---
         ------REST----Y---> provider（instance2)
               <-------Y---
         ------REST----Y---> provider（instance2)
               <-------Y---
```

客户端熔断在无损升级等场景被广泛使用。在升级场景，由于客户端无法及时感知服务端的实例下线，会存在
短暂的服务调用失败。客户端熔断通常会搭配[客户端重试](retry-client)来达到无损升级的目的。

## 配置客户端熔断策略

```yaml
servicecomb:
  matchGroup:
    AllOperation: |
      matches:
        - apiPath:
            prefix: "/"
  instanceIsolation:
    AllOperation: |
      minimumNumberOfCalls: 10
      slidingWindowSize: 10
      slidingWindowType: COUNT_BASED
      failureRateThreshold: 20
```

上述配置对所有实例启用了客户端熔断策略。 该策略采用COUNT_BASED滑动窗口策略，窗口大小为10个请求，到达
10个请求的时候，开始计算错误率，如果错误率达到20%，就会对后续请求进行熔断。默认的滑动窗口策略是
TIME_BASED。

可以针对不同的微服务设置差异化的熔断策略：

```yaml
servicecomb:
  matchGroup:
    PrivderAllOperation: |
      matches:
        - apiPath:
            prefix: "/"
          serviceName: privder
  instanceIsolation:
    PrivderAllOperation: |
      minimumNumberOfCalls: 10
      slidingWindowSize: 10
      slidingWindowType: COUNT_BASED
      failureRateThreshold: 20
```

上述配置的熔断策略应用于consumer调用provider的情况。调用其他服务端的时候，不会生效。

## Spring Cloud Gateway
可以在 Spring Cloud Gateway 使用客户端熔断策略。

## 客户端熔断其他参数及其默认值

```yaml
servicecomb:
  instanceIsolation:
    PrivderAllOperation: |
      # 最小统计请求数，当请求大于等于当前minimumNumberOfCalls时，统计滑动窗口中的失败率、慢请求率，默认值100
      minimumNumberOfCalls: 100
      # 如果slidingWindowType为TIME_BASED时，slidingWindowSize为对应的滑动时间，单位秒，默认值100
      slidingWindowSize: 100
      # 滑动窗口类型，COUNT_BASED请求数滑动窗，TIME_BASED时间滑动窗，默认为TIME_BASED
      slidingWindowType: TIME_BASED
      # 请求错误率阀值，当滑动窗口中错误率大于等于failureRateThreshold设置的值时，熔断打开，默认值50
      failureRateThreshold: 50
      # 慢请求率阀值，当滑动窗口中慢请求率大于等于slowCallRateThreshold设置的值时，熔断打开，默认值100
      slowCallRateThreshold: 100
      # 熔断时间，当熔断开关打开后，waitDurationInOpenState设置的时间内的请求直接错误返回，单位毫秒，默认值60000
      waitDurationInOpenState: 60000
      # 慢请求消耗时间阀值，当一个请求从接收到响应的时间大于此时间时，统计为慢请求，默认值60000
      slowCallDurationThreshold: 60000
      # 熔断统计错误码，只有请求响应码满足设定值时才会进行错误率统计，默认值502、503
      recordFailureStatus:
        - 502
        - 503
      # 熔断开关半开时，允许permittedNumberOfCallsInHalfOpenState个请求通过
      permittedNumberOfCallsInHalfOpenState: 10
      # 强制关闭策略开关，为true时，所有请求不执行熔断策略，默认值为false
      forceClosed: false
      # 强制开启策略开关，为true时，所有能匹配上matches的请求直接错误返回，默认值为false
      forceOpen: false
```

## 错误检查方式

可以配置 `recordFailureStatus` 来指定错误， 也可以通过自定义 `AbstractInstanceIsolationExtension`
覆盖默认的 `SpringCloudInstanceIsolationExtension` 来定制错误异常检查机制。 默认的错误类型主要包括
代表网络错误的异常，比如ConnectionException等。 

## 注意事项

>>> 版本要求：1.10.11-2021.0.x及以上版本。

>>> 集成Spring Cloud Huawei以后，默认集成了客户端熔断模块 `spring-cloud-starter-huawei-governance`，
只需要通过配置开启具体的客户端熔断策略。

>>> 客户端熔断是针对某个实例上面的业务，即如果这个实例访问该业务错误率超过限制，那么不再访问这个实例，如果该业务其他实例该仍然可用，
那么可以继续访问其他实例的接口；当该业务的所有实例均被隔离时，将不作隔离处理，继续访问其中一个实例。
