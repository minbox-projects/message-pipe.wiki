消息管道服务端（`Server`）目前集成了两种启动服务监听的方式，分别是：`Nacos`、`Grpc`。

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