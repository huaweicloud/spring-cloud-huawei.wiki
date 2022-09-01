# 请求上下文

请求上下文用于在调用链中传递公共信息，比如trace id、微服务名称、实例ID等。 

使用如下典型的微服务架构：

```text
    Spring Cloud Gateway --> Consumer --> Provider
```

在Spring Cloud Gateway添加一个上下文信息，可以在Consumer和Provider获取到上下文。

## WebMVC 添加和读取上下文

可以通过如下代码获取和添加上下文

```java
InvocationContext context = InvocationContextHolder.getOrCreateInvocationContext();
// 读取
context.getContext(InvocationContext.CONTEXT_TRACE_ID);
// 设置
context.putContext(InvocationContext.CONTEXT_TRACE_ID, InvocationContext.generateTraceId());
```

## WebFlux 添加和读取上下文

在 `WebFilter` 中可以通过如下代码获取和添加上下文

```java
InvocationContext context = exchange.getAttribute(InvocationContextHolder.ATTRIBUTE_KEY);
// 读取
context.getContext(InvocationContext.CONTEXT_TRACE_ID);
// 设置
context.putContext(InvocationContext.CONTEXT_TRACE_ID, InvocationContext.generateTraceId());
```

如果是 Spring Cloud Gateway，也可以在 `GlobalFilter`, `GatewayFilter` 中通过如下代码获取和添加上下文

```java
InvocationContext context = exchange.getAttribute(InvocationContextHolder.ATTRIBUTE_KEY);
// 读取
context.getContext(InvocationContext.CONTEXT_TRACE_ID);
// 设置
context.putContext(InvocationContext.CONTEXT_TRACE_ID, InvocationContext.generateTraceId());
```

## 将请求 header 或者 query 设置到上下文中

很多场景需要从系统外部传递一些信息，比如JS端生成trace-id， 需要将trace-id在整个请求过程中传递。 可以在网关或者微服务
应用配置哪些 header 或者 query 参数需要添加到上下文中，并指定上下文的键名称。

```yaml
spring:
  cloud:
    servicecomb:
      context:
        headerContextMapper:
          header-context: x-header-context
          trace-id: x-trace-id
        queryContextMapper:
          query-context: x-query-context
          trace-id: x-trace-id
```
