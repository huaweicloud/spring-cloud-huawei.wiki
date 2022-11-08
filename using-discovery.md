# 服务注册发现

服务注册和发现是两个独立的功能，Spring Cloud提供了 `ServiceRegistry` 管理服务注册，提供了 `DiscoveryClient` 和 `ReactiveDiscoveryClient` 管理服务发现。 `ServiceRegistry` 只能存在一个实现，但是`DiscoveryClient` 和 `ReactiveDiscoveryClient` 可以有多个实现。 

## 服务注册

Spring Cloud Huawei 实现了 `servicecomb-service-center` 的服务注册。 服务注册需要提供基础的服务信息与注册中心的地址信息。

```yaml
spring:
  application:
    # 微服务名称。 微服务名称定义好以后，后续不能变更。
    name: mesh-gateway
  cloud:
    servicecomb:
      # 微服务的基本信息
      service:
        # 微服务名称，和spring.application.name保持一致。
        name: ${spring.application.name}
        # 微服务版本号，本示例使用ServiceStage环境变量。建议保留这种配置方式，
        # 部署的时候，不用手工修改版本号，防止契约注册失败。
        version: ${CAS_INSTANCE_VERSION:0.0.1}
        # 应用名称。默认情况下只有应用名称相同的微服务之间才可以相互发现。
        application: ${CAS_APPLICATION_NAME:mesh-application}
        # 环境名称。只有环境名称相同的微服务之间才可以相互发现。
        # 可以取值 development, testing, acceptance, production
        environment: production

      discovery:
        enabled: true
        order: 100
        address: http://127.0.0.1:30100
```

## 服务发现

Spring Cloud的服务发现支持多个实现，Spring Cloud Huawei默认包含 `simple`, `servicecomb` 和 `mesh` 3个实现。 当存在多个注册发现的时候，会根据 `order` 进行排序， 优先使用 `order` 小的注册发现，如果没找到就找下一个。 默认情况下只有`servicecomb`工作，使用 `servicecomb`发现只需要启用注册即可。 每个注册发现都提供了 `enabled` 属性关闭和开启功能，`order`来定义他们的优先级。 

下面列举一些其他常见的使用注册发现的场景。 

### 调用第三方服务

在调用第三方服务的时候，一个常见的做法是在 `FeignClient` 指定 url，比如:

```java
@FeignClient(name = "thirdParty", url = "http://host:port")
public interface FeignService {
  
}
```

这种方式不好的地方是需要关闭 Spring Cloud Huawei的治理能力。 为了保留治理能力，并且将第三方等同对待，可以采用 `simple` 注册发现：

```yaml
spring:
  cloud:
    discovery:
      client:
        simple: 
          enabled: true
          order: 0
          instances:
            thirdParty:
              - host: "host"
                port: 8080
                instanceId: thirdParty01
```

Feign不需要指定 URL:

```java
@FeignClient(name = "thirdParty")
public interface FeignService {
  
}
```

### 使用 mesh 方式发现服务

在使用 Service Mesh 的场景，微服务会将所有请求发到代理，由代理做服务发现，这个时候，可以使用 `mesh` 注册发现：

```yaml
spring:
  cloud:
    discovery:
      client:
        mesh: 
          enabled: true
          order: 200
          host: 127.0.0.1
          port: 8080
```

使用 `mesh` 注册发现的场景，通常会关闭 `servicecomb` 注册发现。 
