客户端（`Client`）在启动时会根据`@EnableMessagePipeClient`的配置来选择使用不同的方式进行注册客户端服务，注册成功后才可以接受服务端（`Server`）的消息分发。

## 1. 注册服务类型

- **ServerServiceType#NACOS**

  ```java
  @EnableMessagePipeClient(serverType = ServerServiceType.NACOS)
  ```

  将客户端（`Client`）注册到`Nacos Server`服务上，由于服务端（`Server`）针对NamingService有服务变动订阅通知，所以可以在第一时间将客户端缓存到服务端本地，并将客户端与消息管道进行绑定。

- **ServerServiceType#GRPC**

  ```java
  @EnableMessagePipeClient(serverType = ServerServiceType.GRPC)
  ```

  基于Google提供的GRPC服务框架实现，客户端启动时会根据服务端的IP、Port进行注册，注册成功后默认每间隔10秒发送一次心跳包，告知服务端（`Server`）当前自己的运行状态。

## 2. 注册服务选择器

## 3. Nacos方式服务

## 4. GRPC方式服务

