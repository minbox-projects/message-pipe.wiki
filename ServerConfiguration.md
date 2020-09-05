**ServerConfiguration** 类提供了定制配置消息处理服务端（`Server`）的一些相关参数。

## 配置示例

我们在项目中使用也很简单，只需要将实例化后的配置对象注册到`IOC`容器内即可，当然注册的方式有很多种，下面我们以`@Bean`注解为例：

```java
/**
  * 实例化服务端配置
  *
  * @return The {@link ServerConfiguration} instance
  */
@Bean
public ServerConfiguration serverConfiguration() {
  return new ServerConfiguration()
    .setExpiredExcludeThresholdSeconds(10)
    .setCheckClientExpiredIntervalSeconds(5);
}
```



## 配置参数

### serverPort

### expiredPoolSize

### expiredExcludeThresholdSeconds

### checkClientExpiredIntervalSeconds

### maxMessagePipeCount