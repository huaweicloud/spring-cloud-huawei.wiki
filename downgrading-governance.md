# 客户端降级

降级治理是在业务高峰期时，需要临时减少对于目标服务的访问，达到降低目标服务负载；或者屏蔽对于非关键服务的访问，保持本服务的核心处理能力的治理措施。

Spring Cloud Huawei的客户端降级可以用下图表示：

```text
          请求
consumer ------REST---|   provider（instance1)              
            响应
        <-------------|
            
```

[spring-cloud-huawei](https://github.com/huaweicloud/spring-cloud-huawei)采用如下方式来实现这种功能。

## 治理策略
治理策略分两部分进行描述，一部分描述降级标记， 一部分描述治理规则。

### 降级标记
降级标记与其他微服务治理是同样配置，在本文中不多加描述，详情可以参考[服务端限流](https://github.com/huaweicloud/spring-cloud-huawei/wiki/rate-limiting-server)

### 降级规则
1. 开启降级， 配置如下：
```yaml
spring:
  cloud:
    servicecomb: 
      discovery:
        fallback:
          enabled: true
```
```yaml
servicecomb:
  faultInjection:
    lbcdwfw: |
      type: abort
      percentage: 100
      errorCode: 507
```
当上述配置开启时降级标记的接口在请求时会被阻拦并返回错误码为507的FaultInjectionException,默认降级开启的配置是false。

2.  关闭降级， 配置如下：
```yaml
spring:
  cloud:
    servicecomb: 
      discovery:
        fallback:
          enabled: false
```
治理规则可以注释掉也可以不管。
