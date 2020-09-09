`MessagePipeConfiguration`用于配置消息管道（`MessagePipe`）内部逻辑所需要一些的参数，每个消息管道（`MessagePipe`）都可以进行单独配置，也可以全局配置。

### 1. 分布式锁时间

消息管道（`MessagePipe`）内每次获取、写入消息（`Message`）时，都会调用`Redisson`提供的`RLock`分布式重入锁来实现消息处理的安全性、顺序性。

而`获取锁`以及`持有锁`的 **时间** 是需要进行配置的，当然也有对应的默认值，如果我们不使用默认值，配置方式如下所示：

```java
MessagePipeConfiguration.LockTime lockTime = new MessagePipeConfiguration.LockTime()
  // 配置线程获取等待锁的时长
  .setWaitTime(5)
  // 配置线程持有锁的时长
  .setLeaseTime(10)
  // 配置获取、持有锁的时间单位
  .setTimeUnit(TimeUnit.SECONDS);
```

#### 1.1 等待获取锁时长

通过`LockTime#waitTime`字段进行配置每次`拿出`、`放入`消息（`Message`）时获取分布式锁的等待时间，单位以`LockTime#timeUnit`为主，如果超时没有获取到锁，则会进入线程等待状态。

默认为：3秒。

#### 1.2 拥有锁的时长

通过`LockTime#leaseTime`字段进行配置线程获取锁后，持有的时长，单位以`LockTime#timeUnit`为主，如果线程处理消息完成后并且等待时间超过了持有时长，则会自动解锁。

默认为：5秒。

#### 1.3 锁相关时间单位

配置线程获取分布式锁等待时间、持有时间的单。

默认为：秒（`TimeUnit.SECONDS`）。

### 2. 异常处理器

异常处理器（`ExceptionHandler`）配置分发消息时遇到异常后的处理方式，默认为：`ConsoleExceptionHandler`（仅在控制台输出异常堆栈信息）。

#### 2.1 自定义异常处理器

我们可以通过实现`ExceptionHandler`接口来自定义遇到消息处理异常后的业务逻辑，如下所示：

```java
/**
 * 自定义邮件通知{@link ExceptionHandler}
 *
 * @author 恒宇少年
 */
@Component
@Slf4j
public class EmailNotificationExceptionHandler implements ExceptionHandler {
    @Override
    public void handleException(Exception exception, Object target) {
        // 处理的消息对象，该对象可能为空
        if (!ObjectUtils.isEmpty(target)) {
            Message message = (Message) target;
            log.info("消息内容：{}", JsonUtils.objectToJson(message));
        }
        // 输出异常堆栈
        log.error(exception.getMessage(), exception);
        // 处理邮件通知逻辑
    }
}
```

#### 2.2 替换默认异常处理器

````java
@Configuration
@EnableMessagePipeServer(serverType = ServerServiceType.NACOS)
public class MessagePipeServerConfiguration {
    /**
     * 邮件通知异常处理
     */
    @Autowired
    private EmailNotificationExceptionHandler emailNotificationExceptionHandler;

    /**
     * 实例化消息管道全局配置
     *
     * @return The {@link MessagePipeConfiguration} instance
     */
    @Bean
    public MessagePipeConfiguration messagePipeConfiguration() {
        MessagePipeConfiguration configuration = MessagePipeConfiguration.defaultConfiguration();
        // 配置替换默认的异常处理器
        configuration
                .setExceptionHandler(emailNotificationExceptionHandler)
        return configuration;
    }
}
````



### 3. 客户端负载均衡

### 4. 请求ID生成器

### 5. 监控执行间隔时间

### 6. 编解码器