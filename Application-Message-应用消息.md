[1]:https://github.com/morn-team/morn-boot-projects/wiki/Bean-Enhance-%E5%AE%9E%E4%BE%8B%E5%A2%9E%E5%BC%BA

MornBoot提供快速构建应用提示消息和应用异常的工具类。

### 必要配置
SpringBootApplication

```
@EnableCaching // 开启缓存
```

### 推荐配置

```
#开启国际化（默认）
morn.translator.enabled=true
#国际化资源文件
spring.messages.basename=morn/exception
```

### Build Message

使用`ApplicationMessages`生成应用消息

```
@Slf4j
public class ApplicationMessagesTest {

  public void message() {
    ApplicationMessage message = ApplicationMessages.translateMessage("login.password-is-null");
    log.info(message.toString());
    // ApplicationMessage(code=login.password-is-null, message=登录密码不能为空, solution=请输入登录密码)
  }
}
```

在`exception.properties`中录入国际化信息

```
error.login.password-is-null.message=登录密码不能为空
error.login.password-is-null.solution=请输入登录密码
```

### Build Exception

使用`ApplicationMessages`生成应用异常

```
@Slf4j
public class ApplicationMessagesTest {

  public void thrown() {
    try {
      ApplicationMessage message = ApplicationMessages.translateMessage("login.password-is-null");
      message.thrown();
    } catch (ApplicationExceptin e) {
      log.error("状态码：{}", e.getCode());
      // 状态码：login.password-is-null
      
      log.error("解决方案：{}", e.getSolution());
      // 解决方案：请输入登录密码
      
      log.error(e.getMessage(), e);
      // site.morn.exception.ApplicationExceptin: 登录密码不能为空
    }
  }
}
```

如果担心`thrown()`影响代码可读性，则可以使用`throw`关键字抛出异常

```
try {
  ApplicationMessage message = ApplicationMessages.translateMessage("login.password-is-null");
  throw message.exception();
} catch (ApplicationExceptin e) {
  log.error("状态码：{}", e.getCode());
  // 状态码：login.password-is-null
  
  log.error("解决方案：{}", e.getSolution());
  // 解决方案：请输入登录密码
  
  log.error(e.getMessage(), e);
  // site.morn.exception.ApplicationExceptin: 登录密码不能为空
}
```

### Message Changer

MornBoot默认使用`Translator`生成应用消息内容，你可以写个类似的Bean覆盖它。

**注意**：必须使用Target注解，否则[Bean Enhance][1]不会扫描该Bean。

```
@Component
@Target(ApplicationMessage.class)
public class TestApplicationMessageChanger implements TranslateChanger<ApplicationMessage> {

  @Override
  public ApplicationMessage change(Transfer transfer) {
    // 构建应用消息
    return ApplicationMessages
        .buildMessage(transfer.getCode(), "This is message.", "This is solution.");
  }
}
```

### Source Code

源码参考

```
/**
 * 默认应用消息转换器
 *
 * @author timely-rain
 * @since 1.0.0, 2018/12/10
 */
@RequiredArgsConstructor
@Target(ApplicationMessage.class)
public class DefaultApplicationMessageChanger implements TranslateChanger<ApplicationMessage> {

  /**
   * 警告前缀
   */
  private static final String PREFIX = "error";

  /**
   * 消息后缀
   */
  private static final String MESSAGE_SUFFIX = "message";

  /**
   * 解决方案后缀
   */
  private static final String SOLUTION_SUFFIX = "solution";

  /**
   * 翻译器
   */
  private final Translator translator;

  @Override
  public ApplicationMessage change(Transfer transfer) {
    String code = transfer.getCode();
    // 格式化国际编码
    String messageCode = Translators.formatCode(PREFIX, code, MESSAGE_SUFFIX);
    String solutionCode = Translators.formatCode(PREFIX, code, SOLUTION_SUFFIX);
    // 翻译
    String message = translator.translate(messageCode, transfer.getArgs());
    String solution = translator.translate(solutionCode, transfer.getArgs());
    // 构建应用消息
    return ApplicationMessage.builder().code(code).message(message).solution(solution).build();
  }
}

```