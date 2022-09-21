# 服务端黑白名单校验

服务端黑白名单校验主要在特定的情况下，用于限制指定的服务名、版本客户端调用服务端。

## 通过服务属性设置黑白名单规则

* 配置服务端黑白名单校验规则

```yaml
spring:
  cloud:
    servicecomb:
      webmvc:
        publicKey:
          providerEnabled: true
          accessControl:
            black:
              - category: property
                propertyName: serviceName
                rule: black1
              - category: property
                propertyName: serviceName
                rule: black2
            white:
              - category: property
                propertyName: serviceName
                rule: order*
```

该策略限制了服务名为black1、black2和非order开头的客户端调用服务端。
black为黑名单对应标签设置，满足一条规则即不允许调用，white为白名单对应标签设置，满足一条规则即许调用；
propertyName是指客户端微服务属性，可以是服务名、propertyName是指客户端微服务属性，可以是服务名、版本号；
rule针对propertyName需要设定的值，支持前缀模糊匹配(hacker*)、后缀模糊匹配(*hacker)和精确匹配，注意所有的值为小写。

* 客户端设置开启黑白名单权限校验

```yaml
spring:
  cloud:
    servicecomb:
      webmvc:
        publicKey:
          consumerEnabled: true
```

客户端开启黑白名单校验是为了生成校验token，如果不开启，则对于开启黑白名单校验的服务端调用不通。

## 通过自定义服务属性和值设置黑名单校验

该方式主要是在客户端设置好自定义的服务属性key-value值，服务端黑白名单中配置与key-value对应的校验规则。

* 配置服务端黑白名单校验规则

```yaml
spring:
  cloud:
    servicecomb:
      webmvc:
        publicKey:
          providerEnabled: true
          accessControl:
            black:
              - category: property
                propertyName: x-test
                rule: x-value
            white:
              - category: property
                propertyName: x-test2
                rule: x-value2*
```

* 客户端设置开启黑白名单权限校验

application.yml增加开启黑白名单校验：

```yaml
spring:
  cloud:
    servicecomb:
      webmvc:
        publicKey:
          consumerEnabled: true
```

bootstrap.yaml中增加自定义属性：

```yaml
spring:
  cloud:
    servicecomb:
      service:
        name: order
        version: 0.0.1
        properties:
          key1: value1
          key2: value2
```

以上服务端、客户端设置的自定义属性该策略限制满足以下其中之一条件的客户端调用服务端：
1、客户端设置的key1、key2其中之一为x-test，且对应value为x-value时，服务端不允许调用；
2、客户端设置的key1、key2其中之一为x-test2，且对应value为x-value2开头时，服务端允许调用，否则不允许调用；

客户端开启黑白名单校验是为了生成校验token，如果不开启，则对于开启黑白名单校验的服务端调用不通。

## 注意事项

* 设置的黑名单、白名单规则是同时生效的。

* 服务属性、自定义服务属性规则同时存在时，优先使用服务属性进行校验。

* 集成Spring Cloud Huawei以后，默认集成了黑白名单校验模块 `spring-cloud-starter-huawei-governance`，只需要通过配置开启具体的黑白名单校验规则。
