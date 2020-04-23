[1]:https://github.com/morn-team/morn-boot-projects/wiki/Bean-Enhance-%E5%AE%9E%E4%BE%8B%E5%A2%9E%E5%BC%BA
[2]:https://github.com/morn-team/morn-boot-projects/wiki/Bean-Enhance-%E5%AE%9E%E4%BE%8B%E5%A2%9E%E5%BC%BA#%E5%AE%9E%E4%BE%8B%E6%B3%A8%E8%A7%A3

MornBoot提供通用的注解及处理器，完成对操作日志的监听和处理。

> Since：v1.0.0

### 必要配置

application.properties

```properties
#开启操作日志
morn.operate.enabled=true
```

### 推荐配置

```properties
#开启操作日志默认转换器
morn.operate.default-converter.enabled=true
#开启国际化
morn.translator.enabled=true
#国际化资源文件
spring.messages.basename=morn/operation
```

### Operate Annotation

使用注解及线程变量描述操作日志

```java
@Component // Spring容器扫描
@OperateGroup("user") // 描述操作模块，此处为用户模块
class TestUserController {

  @OperateAction("add") // 描述操作类型，此处为新增用户
  Map<String, Object> addUser(Map<String, Object> user) {
    OperateArguments.add(user.get("username")); // 记录日志参数
    return user;
  }

  @OperateAction("update") // 描述操作类型，此处为更新用户
  Map<String, Object> updateUser(Map<String, Object> user) {
    OperateArguments.add(user.get("username")); // 记录日志参数
    OperateArguments.add(user.get("password")); // 记录日志参数
    throw new RuntimeException("异常测试"); // 抛出异常后，日志会记录为操作失败
  }
}
```

### Operation Processor

实现`OperationProcessor`接口，以处理操作日志。`Morn Boot`会监听操作结果，并完善操作内容。

> `success`：默认`true`，业务代码抛出异常时，值为：`false` \
> `content`：默认从国际化资源文件中获取，`key`为`log.[group].[action]`

**注意**：必须使用[实例注解][2]，否则[Bean Enhance][1]不会扫描该Bean

```java
@Slf4j
@Component
@Objective
public class TestOperationProcessor implements OperationProcessor {

  @Override
  public void accept(Operation operation) {
    log.info(operation);
    // 持久化操作日志
    // ...
  }
}
```

例一：`addUser`的操作日志

```text
Operation(success=true, module=user, operator=null, content=新增用户：timely, date=Wed Dec 05 22:48:56 CST 2018)
```

例二：`updateUser`的操作日志

```text
Operation(success=false, module=user, operator=null, content=修改用户：rain, date=Wed Dec 05 22:48:56 CST 2018)
```

国际化资源文件：

```properties
log.user.add=新增用户：{0}
log.user.update=修改用户：{0}
```

### Operation Converter

`Morn Boot`默认使用`Translator`生成操作内容，你也可以自定义操作日志。

application.properties

```properties
#关闭操作日志默认转换器
morn.operate.default-converter.enabled=false
```

参考以下代码编写新的转换器

**注意**：必须使用[实例注解][2]，否则[Bean Enhance][1]不会扫描该Bean

```java
@Objective
public class DefaultOperationConverter implements OperationConverter {

  /**
   * 翻译器
   */
  private final Translator translator;

  public DefaultOperationConverter(Translator translator) {
    this.translator = translator;
  }

  @Override
  public Operation generic(OperateMeta operateMeta) {
    // 拼接国际化编码
    String messageCode = "log." + operateMeta.getModule() + "." + operateMeta.getName();
    // 生成操作内容
    String content = translator.translate(messageCode, operateMeta.getArguments());
    // 操作时间
    Date date = new Date();
    // 构建操作日志实例
    return Operation.builder().success(operateMeta.isSuccess())
        .module(operateMeta.getModule()).content(content).date(date).build();
  }
}
```