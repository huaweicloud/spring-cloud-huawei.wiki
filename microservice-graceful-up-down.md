# 微服务优雅上线、下线

当容器还未就绪或者服务已下线时，上游服务能通过服务发现调用的都会出现503服务不可用异常情况，针对这种情况，下面介绍spring-cloud-huawei结合spring-boot-actuator实现服务优雅上下线，解决动态K8动态扩缩容总503服务不可用问题。

## 微服务pom依赖

* 注册中心为cse(servicecomb)

```xml
<dependency>
  <groupId>com.huaweicloud</groupId>
  <artifactId>spring-cloud-starter-huawei-service-engine</artifactId>
</dependency>
```

* 注册中心为cse(nacos)

```xml
<dependency>
  <groupId>com.huaweicloud</groupId>
  <artifactId>spring-cloud-starter-huawei-nacos</artifactId>
</dependency>
```

注意：版本要求1.11.2-2021.0.x/1.11.2-2022.0.x及以上。

## 优雅上下线功能使用

* Nacos作为注册中心

微服务启动时，关闭自动注册功能，外部持续检查/health情况，当返回200时，触发服务注册。

关闭自动注册配置：

```yaml
spring:
  cloud:
    nacos:
      discovery:
        register-enabled: false
```

开启优雅上下线功能：

```yaml
spring:
  cloud:
    servicecomb:
      graceful:
        nacosEngine:
          enabled: true
```

配置endpoint管理：

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"
      base-path: /
      path-mapping:
        nacos-service-registry: service-registry/nacos
```

management.endpoints.web.exposure.include内容可以是*，也可以是"health,nacos-service-registry"。
management.endpoints.web.path-mapping.nacos-service-registry配置"nacos-service-registry"Endpoint的调用uri，如上配置，可以通过以下接口调用实现服务注册：

调用url:http://127.0.0.1:8080/actuator/service-registry/nacos，端口为启动服务的端口

调用body内容如下，如果是使用优雅下线功能，参数值写DOWN：

```json
{
  "status": "UP"
}
```

* Servicecomb作为注册中心

微服务启动时，先注册一个DOWN状态实例，外部持续检查/health情况，当返回200时，触发服务状态更新。

关闭自动注册配置：

```yaml
spring:
  cloud:
    servicecomb:
      instance:
        initial-status: DOWN
```

开启优雅上下线功能：

```yaml
spring:
  cloud:
    servicecomb:
      graceful:
        servicecombEngine:
          enabled: true
```

配置endpoint管理：

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"
      base-path: /
      path-mapping:
        servicecomb-service-registry: service-registry/servicecomb
```

management.endpoints.web.exposure.include内容可以是*，也可以是"health,servicecomb-service-registry"。
management.endpoints.web.path-mapping.servicecomb-service-registry配置"servicecomb-service-registry"Endpoint的调用uri，如上配置，可以通过以下接口调用实现服务注册：

调用url:http://127.0.0.1:8080/actuator/service-registry/servicecomb，端口为启动服务的端口

调用body内容如下，如果是使用优雅下线功能，参数值写DOWN：

```json
{
  "status": "UP"
}
```
