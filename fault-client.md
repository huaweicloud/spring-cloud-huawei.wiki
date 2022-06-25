# 客户端容错

客户端调用服务端的时候，通常采用的是REST，服务端故障、网络故障等场景，可能导致短暂失败。
如果服务端存在多个实例，那么就可以通过转移请求的方式保证请求成功。

Spring Cloud Huawei的客户端容错可以用下图表示：

```text
            请求
consumer ------REST----X---> provider（instance1)
                     --Y---> provider（instance2)
            响应
         <-------Y----------
```

## 配置容错策略

```yaml
servicecomb:
  matchGroup:
    AllOperation: |
      matches:
        - apiPath:
            prefix: "/"
  retry:
    AllOperation: |
      maxAttempts: 3
```

上述策略在consumer请求失败的情况下，会重试3次（不包括本次请求，即最多调用4次），重试的过程中，
会根据负载均衡策略尽可能重新选择一个新的实例，不使用请求发起的时候的实例。

```yaml
servicecomb:
  matchGroup:
    AllOperation: |
      matches:
        - apiPath:
            prefix: "/"
          serviceName: privder
  retry:
    AllOperation: |
      maxAttempts: 3
      retryOnSame: 1
```

上述策略在consumer请求失败的情况下，会重试3次（不包括本次请求，即最多调用4次），第一次重试会使用请求发起
的时候的实例，第二次、第三次重试会根据负载均衡策略尽可能重新选择一个新的实例，不使用请求发起的时候的实例。

根据负载均衡策略选择新的实例，可能选择到请求发起的实例，具体取决于负载均衡策略和状态。

## Spring Cloud Gateway 
Spring Cloud Gateway 不能使用客户端容错策略，但是可以使用Spring Cloud Gateway自己实现的重试功能。

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: price
          uri: lb://price
          predicates:
            - Path=/gateway/**
          filters:
            - name: governance
            - name: Retry
              args:
                retries: 3
                series: SERVER_ERROR
```

其中 `Retry` 这个 Filter 集成了Spring Cloud Gateway的重试功能，表示对于5XX错误，进行重试，
最大尝试3次（注意包括第一次请求，和客户端容错策略不同）,Spring Cloud Gateway的重试不支持 `retryOnSame`
设置，每次都会根据负载均衡策略选择一个新的实例。

Spring Cloud Gateway自己实现的重试功能可以[参考代码](https://github.com/spring-cloud/spring-cloud-gateway/blob/main/spring-cloud-gateway-server/src/main/java/org/springframework/cloud/gateway/filter/factory/RetryGatewayFilterFactory.java)。

## 注意事项

集成Spring Cloud Huawei以后，默认集成了客户端容错模块 `spring-cloud-starter-huawei-governance`，
只需要通过配置开启具体的客户端容错策略。
