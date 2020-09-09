消息管道服务端（`Server`）目前集成了两种启动服务监听的方式，分别是：`Nacos`、`Grpc`。

## Nacos

如果我们在集成服务端时使用`Nacos`的方式，则会实例化`org.minbox.framework.message.pipe.server.service.NacosServerApplicationService`服务类。

### 启用Nacos服务监听

```java
@Configuration
@EnableMessagePipeServer(serverType = ServerServiceType.NACOS)
public class MessagePipeServerConfiguration {
  // ...
}
```





## Grpc

