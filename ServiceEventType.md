`ServiceEventType`是定义发布`ServiceEvent`事件的类型，表示本次发布`ServiceEvent`事件用于维护客户端服务状态的业务逻辑，目前`ServiceEventType`枚举定义内容如下所示：

- **REGISTER**
- **HEART_BEAT**
- **RESET_INSTANCE**
- **EXPIRE**

## REGISTER（注册客户端）

该类型用于处理 **注册新客户端** 业务逻辑。

使用 **Grpc** 方式启动客户端（`Client`）时，会根据配置服务端的`IP地址`、`Port端口号`进行发送注册请求，而服务端接收到注册请求后发布`ServiceEventType#REGISTER`类型的`ServiceEvent`事件。

## HEART_BEAT（心跳检查）

该类型用于处理客户端 **上报心跳** 业务逻辑。

使用 **Grpc** 方式启动客户端（`Client`）时，默认每间隔 10秒上报一次心跳请求，服务端接收到心跳上报请求后发布`ServiceEventType#HEART_BEAT`类型的`ServiceEvent`事件。

## RESET_INSTANCE（重置客户端列表缓存）

## EXPIRE（客户端过期处理）