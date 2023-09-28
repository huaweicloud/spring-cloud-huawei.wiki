# 服务端API安全策略鉴权

微服务应用中服务越来越多，调用关系越来越复杂，有些特殊的微服务为了保证安全调用，需要针对特定的API接口作鉴权调用。

## 客户端、服务端注册认证信息

* 服务端

```yaml
spring:
  cloud:
    servicecomb:
      webmvc:
        publicKey:
          securityPolicyEnabled: true
```

* 客户端、微服务网关

```yaml
spring:
  cloud:
    servicecomb:
      webmvc:
        publicKey:
          consumerEnabled: true
```

## 服务端设置鉴权规则

* 设置API鉴权规则

```yaml
spring:
  cloud:
    servicecomb:
      webmvc:
        publicKey:
          acls:
            app: canary                         # 应用名称
            mode: permissive                  # 模式，permissive：宽容模式；enforcing：强制模式
            provider: account                 # 服务端名称
            action:
              allow:                          # 白名单策略
                - id: 1                       # 策略编号
                  method: GET                 # 方法名称
                  consumer: allowService      # 客户端名称
                  uri: /checkTokenSecurity    # 调用接口uri
              deny:                           # 黑名单策略
                - id: 1
                  method: GET
                  consumer: denyService
                  uri: /checkTokenProvider
```

策略分为宽容模式(permissive)和强制模式(enforcing)，宽容模式下未匹配白名单信息或者匹配黑名单信息时，打印告警信息[autoauthz unauthorized request]...，强制模式下请求拒绝。

上述策略为宽容模式策略，主要逻辑：
1、如果请求方法为GET、客户端名称为allowService及接口名称为/checkTokenSecurity，符合白名单规则，再判断黑名单策略，如果方法、客户端名称、接口也能匹配，则打印告警信息，请求通过；
2、如果请求方法、客户端名称、接口名称有一个不匹配白名单策略，打印告警信息，请求通过；

如果策略为强制模式策略，逻辑如下：
1、如果请求方法为GET、客户端名称为allowService及接口名称为/checkTokenSecurity，符合白名单规则，再判断黑名单策略，如果方法、客户端名称、接口也能匹配，请求不通过；
2、如果请求方法、客户端名称、接口名称有一个不匹配白名单策略，请求不通过。

uri支持前缀(xxx/*)、后缀(*/xxx)、精确三种匹配规则。

## 注意事项

* 设置的黑名单、白名单规则是同时生效的。

* 集成Spring Cloud Huawei以后，默认集成了黑白名单校验模块 `spring-cloud-starter-huawei-governance`，只需要通过配置开启具体的黑白名单校验规则。
