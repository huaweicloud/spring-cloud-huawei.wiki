# 上报治理状态到CSE仪表盘

可以将[客户端熔断](circuit-breaker-client)和服务端熔断的状态上报到CSE仪表盘。
通过仪表盘可以看到服务的如下状态：

* 请求总数：微服务的总请求数，从启动开始计数。
* 错误请求数：微服务的总错误请求数，从启动开始计数。错误数不包括熔断的请求数。
* 错误率：错误请求数 / 请求总数
* 时延：请求的平均时延
* QPS: 请求总数 / 时延
* 超时请求数：慢请求数量。
* 熔断器状态：开启/关闭
* 熔断请求数：熔断的请求数。

***注意*** ：CSE仪表盘的指标描述和Spring Cloud Huawei实际的含义可能不同。 以Spring Cloud Huawei
实际上报的数据为准。 Spring Cloud Huawei当前的数据，基于[客户端熔断](circuit-breaker-client)和服务端
熔断的状态上报。后续可能基于其他机制上报，不同上报机制，数据在语义上可能存在差异。

## 开启客户端熔断和服务端熔断

```yaml
servicecomb:
  matchGroup:
    AllOperation: |
      matches:
        - apiPath:
            prefix: "/"
  # 服务端熔断
  circuitBreaker:
    AllOperation: |
      minimumNumberOfCalls: 5
      slidingWindowSize: 10
      slidingWindowType: COUNT_BASED
      failureRateThreshold: 20
  # 客户端熔断
  instanceIsolation:
    AllOperation: |
      minimumNumberOfCalls: 5
      slidingWindowSize: 10
      slidingWindowType: COUNT_BASED
      failureRateThreshold: 20
```

## 配置仪表盘

```yaml
spring:
  cloud:
    servicecomb:
      dashboard:
        enabled: true
        address: https://cse.cn-south-1.myhuaweicloud.com
```

如果需要上报数据，需要开启上报开关并配置上报地址。

## Spring Cloud Gateway
可以在 Spring Cloud Gateway 使用上报仪表盘功能。

## 注意事项

集成Spring Cloud Huawei以后，默认集成了上报仪表盘模块 `spring-cloud-starter-huawei-dashboard`，
只需要通过配置就可以上报数据。
