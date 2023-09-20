# 标签亲和性路由

## 从1.11.1开始，提供标签亲和性路由功能

增加以下配置开启标签亲和性路由功能：

```yaml
spring:
  cloud:
    servicecomb:
      discovery:
        enabledAffinityTag: true
```

开启后，consumer调用provider时，会优先调用相同**affinity-tag**标签的provider，可以使用以下方式配置**affinity-tag**标签：

```yaml
spring:
  cloud:
    servicecomb:
      instance:
        properties:
          affinity-tag: red
```

该路由的优先级在路由管理之后。