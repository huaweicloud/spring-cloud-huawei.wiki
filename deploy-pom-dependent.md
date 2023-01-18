# pom.xml依赖管理

# 应用pom.xml管理

为了减少在微服务迁移过程中，由于第三方依赖包兼容或者多版本引起的问题，优先在应用pom.xml配置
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

版本依赖：

```
<properties>
  <spring.version>5.3.18</spring.version>
  <spring-boot.version>2.6.13</spring-boot.version>
  <spring-cloud.version>2021.0.5</spring-cloud.version>
  <spring-cloud-huawei.version>1.10.7-2021.0.x</spring-cloud-huawei.version>
</properties>
```

展示的版本依赖仅为示例，对于新项目推荐使用最新版本，具体详情见[Supported Version](https://github.com/huaweicloud/spring-cloud-huawei)

# 客户端、服务端pom.xml管理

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

消费端comsumer若使用feign调用服务端时，直接增加spring-cloud-starter-openfeign即可：

```
<dependencies>
  <dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-openfeign</artifactId>
  </dependency>
</dependencies>
```

* spring-cloud-starter-huawei-service-engine模块包含以下依赖模块：

```
<!--  注册发现模块  -->
<dependency>
  <groupId>com.huaweicloud</groupId>
  <artifactId>spring-cloud-starter-huawei-discovery</artifactId>
<!--  配置中心模块  -->
</dependency><dependency>
  <groupId>com.huaweicloud</groupId>
  <artifactId>spring-cloud-starter-huawei-config</artifactId>
</dependency>
<!--  服务治理模块  -->
<dependency>
  <groupId>com.huaweicloud</groupId>
  <artifactId>spring-cloud-starter-huawei-governance</artifactId>
</dependency>
<!--  灰度发布模块  -->
<dependency>
  <groupId>com.huaweicloud</groupId>
  <artifactId>spring-cloud-starter-huawei-router</artifactId>
</dependency>
```

* 组件spring-cloud-starter-huawei-service-engine包含了服务注册、配置中心、服务治理、灰度发布、契约管理等功能。
其中契约管理对于Spring Cloud微服务应用的运行不是必须的。微服务引擎对契约个数存在数量限制，当微服务应用契约个
数超过限制，会注册失败。如果遗留系统无法进行合理的拆分减少契约个数，可以排除依赖，不使用契约管理功能。

```
<dependency>
  <groupId>com.huaweicloud</groupId>
  <artifactId>spring-cloud-starter-huawei-service-engine</artifactId>
  <exclusions>
	<exclusion>
	  <groupId>com.huaweicloud</groupId>
	  <artifactId>spring-cloud-starter-huawei-swagger</artifactId>
	</exclusion>
  </exclusions>
</dependency>
```

# 网关pom.xml管理

* 使用gatway作网关

使用spring-cloud-huawei框架开发，直接引入以下依赖即可：

```
<dependency>
  <groupId>com.huaweicloud</groupId>
  <artifactId>spring-cloud-starter-huawei-service-engine-gateway</artifactId>
</dependency>
```

* spring-cloud-starter-huawei-service-engine-gateway模块包含以下依赖模块：

```
<!--  注册发现模块  -->
<dependency>
  <groupId>com.huaweicloud</groupId>
  <artifactId>spring-cloud-starter-huawei-discovery</artifactId>
<!--  配置中心模块  -->
</dependency><dependency>
  <groupId>com.huaweicloud</groupId>
  <artifactId>spring-cloud-starter-huawei-config</artifactId>
</dependency>
<!--  服务治理模块  -->
<dependency>
  <groupId>com.huaweicloud</groupId>
  <artifactId>spring-cloud-starter-huawei-governance</artifactId>
</dependency>
<!--  灰度发布模块  -->
<dependency>
  <groupId>com.huaweicloud</groupId>
  <artifactId>spring-cloud-starter-huawei-router</artifactId>
</dependency>
<!--  网关模块  -->
<dependency>
  <groupId>org.springframework.cloud</groupId>
  <artifactId>spring-cloud-starter-gateway</artifactId>
</dependency>
```

* 使用zuul作网关

鉴于很多微服务搬迁仍然延用zuul作为网关的需求，spring-cloud-huawei框架提供1.8.1-Hoxton进行支持使用，具体依赖如下：
  
```
<dependencies>
  <dependency>
	<groupId>org.springframework.cloud</groupId>
	<artifactId>spring-cloud-starter-netflix-zuul</artifactId>
	<version>2.2.10.RELEASE</version>
  </dependency>
  <dependency>
	<groupId>com.huaweicloud</groupId>
	<artifactId>spring-cloud-starter-huawei-service-engine</artifactId>
  </dependency>
</dependencies>
```

推荐版本：

```
<properties>
  <spring-boot.version>2.3.5.RELEASE</spring-boot.version>
  <spring-cloud.version>Hoxton.SR9</spring-cloud.version>
  <spring-cloud-huawei.version>1.8.1-Hoxton</spring-cloud-huawei.version>
</properties>
```



