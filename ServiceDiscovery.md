`ServiceDiscovery`提供了获取通过负载均衡策略筛选后的客户端实例。

默认实现类`ClientServiceDiscovery`内部实现了监听`ServiceEvent`服务事件，缓存客户端列表以及处理客户端的上下线状态，过期设置等。

## 1. 获取客户端

`ServiceDiscovery`接口仅对外提供了一个获取客户端的方法`#lookup(String pipeNamePattern)`，通过该方法可以健康在线的客户端，如果并有则会返回 **null** .

### 1.1 表达式匹配

```java
/**
  * Use regular expressions to obtain ClientIds
  *
  * @param pipeName The {@link MessagePipe} specific name
  * @return The {@link MessagePipe} binding clientIds
  */
protected Set<String> regexGetClientIds(String pipeName) {
  Iterator<String> iterator = PIPE_CLIENTS.keySet().iterator();
  while (iterator.hasNext()) {
    // PipeName when the client is registered，May be a regular expression
    String pipeNamePattern = iterator.next();
    boolean isMatch = Pattern.compile(pipeNamePattern).matcher(pipeName).matches();
    if (isMatch) {
      return PIPE_CLIENTS.get(pipeNamePattern);
    }
  }
  return null;
}
```

由于消息管道（`MessagePipe`）名称支持正则表达式的方式配置，所以我们通过管道名称获取绑定的客户端时需要支持正则表达式匹配验证通过后进行筛选，

## 2. ServiceEvent监听

### 2.1 注册客户端

### 2.2 心跳检查

### 2.3 重置缓存客户端列表

### 2.4 设置客户端过期

