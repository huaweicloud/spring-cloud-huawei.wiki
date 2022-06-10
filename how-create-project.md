# 开发一个微服务应用

# 架构背景

Spring Cloud huawei是以Spring Cloud为底座的微服务架构项目，致力于提供微服务开发的一站式解决方案。
此项目包含开发分布式应用微服务的必需组件，方便开发者通过Spring Cloud 编程模型轻松使用
这些组件来开发分布式应用服务。依托 Spring Cloud huawei，您只需要添加一些注解和少量配置，
就可以将Spring Cloud 应用接入华为微服务解决方案，通过servicestage中间件来迅速搭建分布式应用系统。

# 架构组件

* 服务治理：

使用Resilence4j开源组件对服务进行治理，可以在运行时通过servicestage控制台实时修改限流降级规则，
支持查看限流降级Metrics监控

* 服务注册与发现：

基于Spring Cloud服务注册与发现标准，借助CSE进行实现，默认集成了Ribbon支持

* 分布式配置管理：

基于CSE支持分布式系统中的外部化配置，配置更改时自动刷新

* 分布式事务：

引入seata处理分布式事务，使用@GlobalTransactional注解，高效并且对业务零侵入地解决分布式事务问题。

* 分布式任务调度：
提供秒级、精准、高可靠、高可用的定时（基于 Cron 表达式）任务调度服务。

# 应用pom.xml文件

为了减少在微服务迁移过程中，由于第三方以来包兼容或者多版本引起的问题，优先在应用pom.xml配置
dependencyManagement来管理依赖项，具体如下：

```
<dependencyManagement>
	<dependencies>
	  <!-- configure user spring cloud / spring boot versions -->
	  <dependency>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-dependencies</artifactId>
		<version>${spring-boot.version}</version>
		<type>pom</type>
		<scope>import</scope>
	  </dependency>
	  <dependency>
		<groupId>org.springframework.cloud</groupId>
		<artifactId>spring-cloud-dependencies</artifactId>
		<version>${spring-cloud.version}</version>
		<type>pom</type>
		<scope>import</scope>
	  </dependency>

	  <!-- configure spring cloud huawei version -->
	  <dependency>
		<groupId>com.huaweicloud</groupId>
		<artifactId>spring-cloud-huawei-bom</artifactId>
		<version>${spring-cloud-huawei.version}</version>
		<type>pom</type>
		<scope>import</scope>
	  </dependency>
	</dependencies>
</dependencyManagement>

```

推荐版本：

```
<properties>
	<spring.version>5.3.18</spring.version>
	<spring-boot.version>2.6.7</spring-boot.version>
	<spring-cloud.version>2021.0.3</spring-cloud.version>
	<spring-cloud-huawei.version>1.11.0-2021.0.x-SNAPSHOT</spring-cloud-huawei.version>
</properties>
  
```

# 应用组件

一个典型的微服务架构应用，它包括微服务网关、微服务提供者和微服务消费者三个微服务。下面详细介绍每个
微服务的创建过程。

# 微服务提供者开发

* 创建pom.xml文件

引入spring-cloud-starter-huawei-service-engine组件依赖，实现微服务启动，具体如下：

```
<dependencies>
	<dependency>
	  <groupId>org.springframework.boot</groupId>
	  <artifactId>spring-boot-starter-web</artifactId>
	</dependency>
	<dependency>
	  <groupId>com.huaweicloud</groupId>
	  <artifactId>spring-cloud-starter-huawei-service-engine</artifactId>
	</dependency>
</dependencies>
```

* bootstrap.yml配置文件

bootstrap.yml加载的优先级高于application.yaml,通过bootstrap.yml指定了微服务的基本信息：应用ID，微服务名称，
微服务版本(version)，环境(environment)；注册中心和配置中心信息：注册中心地址(discovery.address)，配置中心地址
(config.serverAddr)、配置中心类型(config.serverType，CSE2.0推荐使用kie方式)。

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

* application.yaml配置文件

该配置文件主要是配置服务端口及应用的其他数据源、开关等配置信息。

```
server:
  port: 8080
```

* XXXApplication服务启动类

注意增加的注解为@EnableDiscoveryClient，以实现框架的微服务发现功能，具体编码如下：

```
@SpringBootApplication
@EnableDiscoveryClient
public class ProviderApplication {
  public static void main(String[] args) {
    SpringApplication.run(ProviderApplication.class, args);
  }
}
```

* controller类

```
@RestController
public class ProviderController {
  // a very simple service to echo the request parameter
  @GetMapping("/sayHello")
  public String sayHello(@RequestParam("name") String name) {
    return "Hello " + name;
  }
}
```

# RestTemplate调用方式微服务消费者开发

* pom.xml文件、application.yaml配置文件、bootstrap.yml配置文件参考服务提供者作同样处理。

* XXXApplication服务启动类

同样引用注解@EnableDiscoveryClient，以实现框架的微服务发现功能，

```
@SpringBootApplication
@EnableDiscoveryClient
public class ConsumerApplication {
  public static void main(String[] args) {
    SpringApplication.run(ConsumerApplication.class, args);
  }

  //注入RestTemplate类
  @LoadBalanced
  @Bean
  public RestTemplate restTemplate() {
    return new RestTemplate();
  }
}
```

* controller类

URL格式为：http://basic-provider/sayHello。以用SpringMVC开发微服务中定义的服务提供者为例，其微服务名称是basic-provider，
请求Path是/sayHello，具体代码示例如下：

```
@RestController
public class ConsumerController {
  @Autowired
  private RestTemplate restTemplate;

  // consumer service which delegate the implementation to provider service.
  @GetMapping("/sayHello")
  public String sayHello(@RequestParam("name") String name) {
    return restTemplate.getForObject("http://basic-provider/sayHello?name={1}", String.class, name);
  }
}
```

# Feign调用方式微服务消费者开发

* pom.xml文件

采用Feign调用时，pom.xml需要额外增加feign依赖：

```
<dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-openfeign</artifactId>
</dependency>
```

* application.yaml配置文件、bootstrap.yml配置文件参考服务提供者作同样处理。

* XXXApplication服务启动类

同样引用注解@EnableDiscoveryClient，以实现框架的微服务发现功能，并且需要增加@EnableDiscoveryClient以实现feing调用。

```
@SpringBootApplication
@EnableDiscoveryClient
@EnableDiscoveryClient
public class ConsumerApplication {
  public static void main(String[] args) {
    SpringApplication.run(ConsumerApplication.class, args);
  }

  //注入RestTemplate类
  @LoadBalanced
  @Bean
  public RestTemplate restTemplate() {
    return new RestTemplate();
  }
}
```

* controller类

```
@RestController
public class ConsumerController {
  @Autowired
  private RestTemplate restTemplate;
  
  @Autowired
  private FeignConsumerService feignConsumerService;

  @GetMapping("/sayHelloFeign")
  public String sayHelloFeign(@RequestParam("name") String name) {
    return feignConsumerService.sayHelloFeign(name);
  }
}
```

* feign调用的接口类

增加对应的feignClient调用服务接口，标识需要调用的服务名称。

```
@FeignClient(value = "basic-provider")
public interface FeignConsumerService {

    @GetMapping("/sayHelloFeign")
    String sayHelloFeign(@RequestParam("name") String name);
}
```

# 微服务网关开发

spring cloud huawei框架默认集成的是gateway作为网关，微服务网关是请求的入口，也是实现弹性架构最常用的组件。
引入微服务网关，既可以通过限制请求的入口 达到提升应用安全的目的，也可以通过屏蔽内部微服务应用的架构细节，
实现微服务的持续重构（拆分和合并等）。 微服务网关在解决跨子系统访问等其他应用场景也有非常重要的作用。

* pom.xml文件

```
<dependencies>
	<dependency>
	  <groupId>com.huaweicloud</groupId>
	  <artifactId>spring-cloud-starter-huawei-service-engine-gateway</artifactId>
	</dependency>
</dependencies>
```

* application.yaml配置路由规则

```
spring:
  cloud:
    gateway:
      routes:
        - id: consumer
          uri: lb://basic-consumer
          predicates:
            - Path=/**
```

该路由规则将所有请求 /** 转发到 basic-consumer 微服务,如果想在网关作治理功能，Spring Cloud Huawei提供的服务治理名称为governance，
在路由的规则中仅需增加对应的filters即可，具体如下：

```
spring:
  cloud:
    gateway:
      routes:
        - id: consumer
          uri: lb://basic-consumer
          filters:
            - name: governance
          predicates:
            - Path=/**
```

详细的治理功能配置见[流量特征治理]


