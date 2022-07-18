# 降级治理

当微服务请求量过大，导致服务器压力承受不住，我们可以选择拒绝一些请求或者延缓一些请求的响应时间来实现微服务降级治理。

[spring-cloud-huawei](https://github.com/huaweicloud/spring-cloud-huawei)采用了abort和delay这两种模式来实现这两种功能。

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
          method:
            - POST
        - headers:
          Authentication: 
            prefix: Basic

```
示例定义了一个流量特征userLoginAction，如果流量的apiPath=/login&method=POST， 或者请求头Authentication=Basic*，那么认为这个流量是一个登录操作。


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
**delay模式：**
```yaml
servicecomb:
  faultInjectDelay:
    userLoginAction: |
      delayTime: 2S
      type: delay
      percentage: 100
```
以上配置示例是上面降级标记的接口在请求时会有100%的几率被延时响应。

**abort模式：**
```yaml
servicecomb:
  faultInjectDelay:
    userLoginAction: |
      errorcode: 500
      type: abort
      percentage: 60
```
以上配置示例是上面降级标记的接口在请求时会有60%的几率被阻拦并返回错误码为500的FaultInjectionException。


***
以上描述可以在此[demo](https://github.com/apache/servicecomb-java-chassis/blob/master/governance/src/test/java/org/apache/servicecomb/governance/FaultInjectionTest.java)中进行验证