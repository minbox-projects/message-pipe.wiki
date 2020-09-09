消息管道服务端（`Server`）目前集成了两种启动服务监听的方式，分别是：`Nacos`、`Grpc`。

## 了解 @EnableMessagePipeServer

无论我们使用哪一种的方式来启动服务监听，都需要通过`@EnableMessagePipeServer`注解进行配置，而该注解都进行了什么工作呢？

我们可以来查看下该注解的源码，`@EnableMessagePipeServer`注解源码如下所示：

```java
/**
 * Enable message pipe server
 * <p>
 * Register the internal configuration classes required by the server to spring ioc through @import annotation
 *
 * @author 恒宇少年
 */
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
@Import({MessagePipeServerImportBeanDefinitionRegistrar.class, ServerApplicationServiceSelector.class})
public @interface EnableMessagePipeServer {
    /**
     * Configure the way to pull the client
     *
     * @return {@link ServerServiceType} instance
     * @see org.minbox.framework.message.pipe.client.registrar.RegistrarService
     * @see org.minbox.framework.message.pipe.client.registrar.support.GRpcRegistrarService
     * @see org.minbox.framework.message.pipe.client.registrar.support.NacosRegistrarService
     */
    ServerServiceType serverType() default ServerServiceType.GRPC;
}
```

`@EnableMessagePipeServer`注解上可以看到添加了`@Import`引入配置，其中一个则是选择使用具体哪一种方式来启动服务的配置类，类名为：`ServerApplicationServiceSelector`，它实现了`ImportSelector`接口。

在`ServerApplicationServiceSelector`内会根据`ServerServiceType`配置的值来进行选择实例化不同的`ServerApplicationService`。

## Nacos

`Nacos`的方式并不是在本地启动一个指定端口号的服务监听，而是通过订阅（`subscribe`）NamingService的服务列表变动监听来实现服务端本地缓存的客户端列表与`Nacos Server`服务列表实现实时同步。

### 启用Nacos服务监听

```java
@Configuration
@EnableMessagePipeServer(serverType = ServerServiceType.NACOS)
public class MessagePipeServerConfiguration {
  // ...
}
```





## Grpc