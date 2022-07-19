# 降级治理

当微服务请求量过大，导致服务器压力承受不住，我们可以选择拒绝一些请求或者延缓一些请求的响应时间来实现微服务降级治理。

[spring-cloud-huawei](https://github.com/huaweicloud/spring-cloud-huawei)采用如下方式来实现这两种功能。

## 治理策略
治理策略分两部分进行描述，一部分描述降级标记， 一部分描述治理规则。

### 降级标记
可以根据请求的特征进行降级标记，示例如下：
```yaml
servicecomb:
  matchGroup:
    userLoginAction: |
      matches:
        - apiPath:
            exact: "/login"
          servicename: "yourServiceName"

```
示例定义了一个流量特征userLoginAction，如果流量的apiPath=/login， 并且请求的下游微服务名字是yourServiceName，那么认为这个流量是一个需要降级治理的操作。


一个流量对应一个Key，userLoginAction为Key的名称。 一个流量可以定义多个标记规则，每个标记规则里面可以定义apiPath，method，headers匹配规则。 不同标记规则是或的关系，匹配规则是与的关系。

在match中提供了一系列的算子来对apiPath或者headers进行匹配：

+ exact : 精确匹配。
+ prefix: 前缀匹配。
+ suffix: 后缀匹配。
+ contains: 包含， 目标字符串是否包含模式字符串。
+ compare: 比较，支持>、<、>=、<=、=、!=符号匹配。处理时会把模式字符串和目标字符串转化为Double类型进行比较，支持的数据范围为Double的数据范围。在进行=和!=判断时，如果二者的差值小于1e-6就视为相等。例如模式串为>-10，会对大于-10以上的目标串匹配成功。

流量标记可以在不同的应用层实现，比如：在提供REST接口的服务端，可以通过HttpServletRequest获取流量信息；在RestTemplate调用的客户端，可以从RestTemplate获取流量信息。

不同的框架和应用层，提取信息的方式不一样。实现层通过将特征映射到GovernanceRequest来屏蔽差异。使得在不同的框架、不同的应用层都可以使用治理。

### 降级规则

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
当上述配置开启时降级标记的接口在请求时会被阻拦并返回错误码为507的FaultInjectionException。


***
从降级治理规则的配置可以看出，降级治理的原理其实是利用了servicecomb中[故障注入](https://huaweicse.github.io/servicecomb-java-chassis-doc/java-chassis/zh_CN/references-handlers/fault-injection.html)abort模式中的百分百报错。