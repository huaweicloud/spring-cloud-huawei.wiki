# 访问日志

假设有如下调用场景：

```text
Browser  ->  Spring Cloud Gateway -> Consumer -> Provider
```

当某次Browser调用出现异常的时候，需要快速找到故障所在的位置，并且快速检索出相关的日志，特别是
每个微服务的实例比较多的情况下。 

请求调用链追踪日志开启后，会在各个服务日志里面打印trace id，结合日志采集系统，检索trace id，
能够把一次业务请求相关的日志上下文圈定出来。 

## 日志格式和含义

|Trace ID|事件名称|来源|目标|HTTP状态|耗时|URL

来源和目标可能为空。

## 开启或者关闭请求日志

```yaml
spring:
  cloud:
    servicecomb:
      context:
        enableTraceInfo: true
```

可以通过配置项开启请求调用追踪日志，配置项可以在程序运行时通过配置中心下发，从而实现按需开启。

开启后，会输出类似如下的日志：

* Spring Cloud Gateway

```text
access_logger                            : 637b47ae32990b90|Gateway|127.0.0.1|order:10.47.8.28|200|151|/checkToken
access_logger                            : 637b47ae32990b90|WebFlux|127.0.0.1||200|155|/order/checkToken
```

* WebFlux

```text
access_logger                            : 637b47b2cabbeba9|WebFlux|127.0.0.1||200|3|/sayHello
```

* WebMVC

```text
access_logger                            : 637b47b214563b7a|Feign||price|200|12|/testPostModel
access_logger                            : 637b47b214563b7a|WebMVC|127.0.0.1||200|16|/testPostModelFeign

access_logger                            : 637b47b227bfd144|RestTemplate||10.47.8.28:9090|200|2|/invocationContext
access_logger                            : 637b47b227bfd144|WebMVC|127.0.0.1||200|3|/invocationContext
```

Access log在一个阶段处理完成记录。比如下面的日志表示WebMVC收到请求，处理完成的时间为16ms，中间发送请求到price服务，耗时12ms。 

```text
access_logger                            : 637b47b214563b7a|Feign||price|200|12|/testPostModel
access_logger                            : 637b47b214563b7a|WebMVC|127.0.0.1||200|16|/testPostModelFeign
```

## 业务自定义日志

在一些关键业务环节，比如访问数据库、发生消息通知等，有时候也需要记录访问日志。

* WebMVC

参考 `AccessLogRequestInterceptor` 代码。 

```java
public class AccessLogRequestInterceptor implements RequestInterceptor {
  private final ContextProperties contextProperties;

  private final AccessLogLogger accessLogLogger;

  public AccessLogRequestInterceptor(ContextProperties contextProperties,
      AccessLogLogger accessLogLogger) {
    this.contextProperties = contextProperties;
    this.accessLogLogger = accessLogLogger;
  }

  @Override
  public void apply(RequestTemplate requestTemplate) {
    if (!contextProperties.isEnableTraceInfo()) {
      return;
    }

    InvocationContext context = InvocationContextHolder.getOrCreateInvocationContext();
    accessLogLogger.log(context, "Feign",
        requestTemplate.request().url(),
        null,
        requestTemplate.feignTarget().name(),
        0, 0);
  }

  @Override
  public int getOrder() {
    return Ordered.HIGHEST_PRECEDENCE + 2;
  }
}
```

* WebFlux

使用 WebFlux ，需要从 `ServerWebExchange` 获取上下文，并显示传递：

```java
  @GetMapping(
      path = "/testWebClientRetry",
      produces = MediaType.APPLICATION_JSON_VALUE)
  public Mono<String> testWebClientRetry(ServerWebExchange exchange,
      @RequestParam(name = "invocationID") String invocationID) {
    return webClientBuilder.build().get()
        .uri("http://webflux/testWebClientRetry?invocationID={1}", invocationID)
        .attribute(InvocationContextHolder.ATTRIBUTE_KEY, exchange.getAttribute(InvocationContextHolder.ATTRIBUTE_KEY))
        .retrieve()
        .bodyToMono(String.class);
  }
```

然后可以参考 `AccessLogExchangeFilterFunction` 代码获取上下文和记录访问日志。

```java
public class AccessLogExchangeFilterFunction implements ExchangeFilterFunction, Ordered {
  private final ContextProperties contextProperties;

  private final AccessLogLogger accessLogLogger;

  public AccessLogExchangeFilterFunction(
      ContextProperties contextProperties, AccessLogLogger accessLogLogger) {
    this.contextProperties = contextProperties;
    this.accessLogLogger = accessLogLogger;
  }

  @Override
  public int getOrder() {
    // after RetryExchangeFilterFunction
    return 10;
  }

  @Override
  public Mono<ClientResponse> filter(ClientRequest request, ExchangeFunction next) {
    if (!contextProperties.isEnableTraceInfo()) {
      return next.exchange(request);
    }

    InvocationContext context = request.attribute(InvocationContextHolder.ATTRIBUTE_KEY).isPresent() ?
        (InvocationContext) request.attribute(InvocationContextHolder.ATTRIBUTE_KEY).get() : new InvocationContext();
    String url = request.url().getPath();
    String target = request.url().getHost() + ":" + request.url().getPort();
    accessLogLogger.log(context,
        "WebClient start request", url,
        null, target, 0, 0);

    long begin = System.currentTimeMillis();
    return next.exchange(request).doOnSuccess(response -> {
      accessLogLogger.log(context, "WebClient finish request", url,
          null, target, response.rawStatusCode(),
          System.currentTimeMillis() - begin);
    }).doOnError(error -> {
      accessLogLogger.log(context, "WebClient finish request", url,
          null, target, -1,
          System.currentTimeMillis() - begin);
    });
  }
}
```
