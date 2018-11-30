MornBoot提供通用的注解及处理器，完成对操作日志的监听和处理。[expect]

### 操作日志注解

```
@OperationGroup(name = "user")
public class UserController {

  @OperationAction(action = "add", origin = true)
  @PostMapping
  public Object add(@Valid User user) {
    return Rests.ok();
  }
}
```

### 操作日志处理