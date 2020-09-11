**ClientConfiguration** 提供了一些定制配置消息处理客户端（`Client`）的相关参数。

## 配置示例

我们只需要将`ClientConfiguration`配置类注册到Spring IOC容器就可以了，注册的方式有多种，下面是`@Bean`方式：

```java
/**
 * 实例化{@link ClientConfiguration}配置对象
 *
 * @return The {@link ClientConfiguration} instance
 */
@Bean
public ClientConfiguration clientConfiguration() {
    return new ClientConfiguration()
      			// 配置Server地址
            .setServerAddress("127.0.0.1")
      			// 配置Server端口号
            .setServerPort(5200)
      			// 配置本地客户端端口号
            .setLocalPort(5201);
}
```

## 配置参数

### localPort

本地客户端（`Client`）的端口号，默认为：**5201**。

### localHost

本地客户端（`Client`）的IP地址，默认读取网卡的Ipv4地址。

### serverAddress

配置连接到服务端（`Server`）的Ipv4地址，默认为：**localhost**

> 注意事项：该参数仅在GRPC方式启动客户端时生效

### serverPort

配置连接到服务端（`Server`）的端口号，默认为：**5200**

> 注意事项：该参数仅在GRPC方式启动客户端时生效

### retryRegisterTimes

客户端（`Client`）如果连接到服务端（`Server`）失败，该参数是配置重试的次数，默认为：**3**

> 注意事项：该参数仅在GRPC方式启动客户端时生效

### retryRegisterIntervalMilliSeconds

每次重试连接到服务端（`Server`）的间隔时间，单位：`毫秒`，默认为：**1000**

> 注意事项：该参数仅在GRPC方式启动客户端时生效

### heartBeatIntervalSeconds

向服务端（`Server`）发送心跳的时间间隔，单位：`秒`，默认为：**10**

