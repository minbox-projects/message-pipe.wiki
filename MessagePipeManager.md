`MessagePipeManager`是消息管道（`MessagePipe`）管理器，提供了创建、获取消息管道实例的方法。

## 1. AbstractMessagePipeManager

它是`MessagePipeManager`接口的抽象实现类，提供了封装处理消息管道的全部方法。

## 2. DefaultMessagePipeManager

抽象消息管道管理器（`AbstractMessagePipeManager`）的默认实现类，该类在项目启动时会通过`@EnableMessagePipeServer`注册到Spring Ioc容器内。

## 3. 新建消息管道

```java
/**
 * 注入消息管道管理对象
 */
@Autowired
private MessagePipeManager manager;

public void test() {
    // 创建消息管道
    MessagePipe messagePipe = manager.createMessagePipe("test");
    Message message = new Message("this is test content".getBytes());
    messagePipe.putLast(message);
}
```

> 注意事项：从v1.0.3版本开始，`MessagePipeManager#createMessagePipe`方法才返回消息管道（`MessagePipe`）实例。

## 4. 获取消息管道

```java
public void test() {
    // 获取消息管道
    MessagePipe messagePipe = manager.getMessagePipe("test");
    Message message = new Message("this is test content".getBytes());
    messagePipe.putLast(message);
}
```

## 5. 消息管道调度器线程池

## 6. 消息管道监控器线程池

