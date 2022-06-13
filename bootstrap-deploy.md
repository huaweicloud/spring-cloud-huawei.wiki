# bootstrap.yml配置

bootstrap.yml指定了微服务的基本信息：应用ID，微服务名称，微服务版本(version)，环境(environment)；
注册中心和配置中心信息：注册中心地址(discovery.address)，配置中心地址(config.serverAddr)、
配置中心类型(config.serverType，CSE2.0推荐使用kie方式)。

# 常规配置项及解释

| 配置项 | 含义 | 缺省值 | 备注 |
| ---------- | ------------ | ----------- | ----------- |
| server.env | 服务环境  | -  | production，development等 |
| spring.cloud.servicecomb.discovery.enabled | 是否支持服务发现 | true | - |
| spring.cloud.servicecomb.discovery.watch | 是否实时监控 | false | 服务发现中的服务变化会实时通知该服务 |
| spring.cloud.servicecomb.discovery.address | 注册中心地址 | - | - |
| spring.cloud.servicecomb.discovery.appName | 应用名称 | default | - |
| spring.cloud.servicecomb.discovery.serviceName | 服务名称 | - | - |
| spring.cloud.servicecomb.discovery.version | 微服务版本 | - | - |
| spring.cloud.servicecomb.discovery.healthCheckInterval | 心跳间隔时间 | 15 | 单位：秒 |
| spring.cloud.servicecomb.config.enabled | 是否使用配置中心 | true | - |
| spring.cloud.servicecomb.config.serverAddr | 配置中心地址 | - | - |
| spring.cloud.servicecomb.config.serverType | 配置中心类型 | config-center | CSE2.0需要设置为kie |
| spring.cloud.servicecomb.config.kie.customLabel | 自定义配置标签key | public | - |
| spring.cloud.servicecomb.config.kie.customLabel | 自定义配置标签value | default | - |

# bootstrap.yml中配置注册中心、配置中心相关信息如下：

```
server:
  env: production
spring:
  application:
	# 微服务名称，本示例使用ServiceStage组件名称，建议修改为固定值，因为微服务名称会被客户端使用，不能轻易变化。
    name: basic-provider
  cloud:
    servicecomb:
      discovery:
        enabled: true
		# 实时监控发现的微服务是否有异常下线情况，完成剔除
        watch: false
		# 注册中心地址，本示例使用ServiceStage环境变量。建议保留这种配置方式，部署的时候，不用手工修改地址。
        address: ${PAAS_CSE_SC_ENDPOINT:http://127.0.0.1:30100}
		# 应用名称，本示例使用ServiceStage组件名称，建议修改为固定值，因为只有应用名称相同的微服务才能够相互发现，不能轻易变化。
        appName: ${CAS_APPLICATION_NAME:basic-application}
        serviceName: ${spring.application.name}
		# 微服务版本号，本示例使用ServiceStage环境变量。建议保留这种配置方式，部署的时候，不用手工修改版本号，防止契约注册失败。
        version: 0.0.1
		# 微服务向CSE发送心跳间隔时间，单位秒
        healthCheckInterval: 30
      config:
		# 配置中心地址，本示例使用ServiceStage环境变量。建议保留这种配置方式，部署的时候，不用手工修改地址。
        serverAddr: ${PAAS_CSE_CC_ENDPOINT:http://127.0.0.1:30110}
        serverType: kie
        kie:
          customLabel: public# 默认值是public
          customLabelValue: default # 默认值是空字符串

      # 开启安全验证需要增加的配置 Configure AK/SK credentials if needed. Default not enabled.
      credentials:
        enabled: false
        accessKey: your ak
        secretKey: your sk
        akskCustomCipher: defau
```

# （可选）配置安全认证参数credentials

使用微服务引擎专享版，并且启用了安全认证，需要配置，其他场景可以跳过这个步骤。

微服务引擎开启了安全认证之后，所有调用的API都需要先获取token才能调用，认证流程请参考[服务中心RBAC说明](https://service-center.readthedocs.io/en/latest/user-guides/rbac.html)。

使用安全认证首先需要从微服务引擎获取用户名和密码，然后在配置文件中增加如下配置。和配置AK/SK一样，password默认明文存储，
开发者可以自定义password的加密存储算法。

使用RBAC功能，需要1.6.0-Hoxton及以上版本。

* 明文方法

```
spring:
  cloud:
    servicecomb:
      credentials:
        account:
          name:用户名
          password:密码
          cipher: default
```

* 自定义实现加密存储算法

1、定义CustomCipher类，实现com.huaweicloud.common.util.Cipher接口；

2、实现com.huaweicloud.common.util.Cipher接口中的两个方法：
String name()：这个是spring.cloud.servicecomb.credentials.cipher的名称定义，需要配置在配置文件中。
char[] decode(char[] encrypted)：解密接口，对secretKey进行解密后使用。

3、加密解密的实现需要作为BootstrapConfiguration，首先声明CustomCipher为配置类：

```
@Configuration
public class MyCipherConfiguration {
  @Bean
  public Cipher customCipher() {
    return new CustomCipher();
  }
}
```

然后增加文件 META-INF/spring.factories定义配置(如下)，服务启动时完成自动加载，bootstrap.yaml文件中才能使用新增加的解密算法。

```
org.springframework.cloud.bootstrap.BootstrapConfiguration=\
com.huaweicloud.common.transport.MyCipherConfiguration
```

# 服务监控watch

使用微服务引擎专业版，不能使用watch功能，需要在配置文件里面关闭，否则会周期性打印错误日志。服务中心设置watch=false。
1.6.0-Hoxton及以上版本默认没有开启watch功能，需要时设置为true。

```
spring:
  cloud:
    servicecomb:
      discovery:
        watch: false
```


