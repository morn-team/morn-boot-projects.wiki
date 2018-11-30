MornBoot提供全局REST模型，用于系统内部/第三方系统进行交互。支持REST模型与第三方模型相互转换，从而屏蔽数据模型造成的交互障碍。

RestMessage支持国际化，依赖`MessageSource`，需要配置properties路径

```
spring.messages.basename=morn/messages
```

### Rests

使用`Rests`工具类构建REST模型，响应JSON格式的消息。

#### 成功响应

构建一个`Success`消息

```
@RestController
@RequestMapping
public class LoginController {

  @PostMapping("/login")
  public Object login() {
    return Rests.ok();
  }
}
```

`Success`消息

```
{
    "code": "morn.ok",
    "level": "info",
    "success": true,
    "message": "操作成功"
}
```

`Success`携带数据

```
Object data = new Object();
RestMessage restMessage = Rests.ok(data);
```

#### 失败响应

```
// success=false, code=morn.error, level=error, message=操作失败, data=null
RestMessage restMessage = Rests.error();
```

### 国际化

在`spring.messages.basename`指定的资源文件中，添加国际化信息。

```
morn.test.message=测试消息
```

构建国际化消息

```
// success=false, code=morn.test, level=error, message=测试消息, data=null
RestMessage restMessage = Rests.error("morn.test");
```

### 消息转换

#### 模拟Morn开发的项目与百度项目进行系统交互。

```
/**
* 百度REST消息
*/
@Getter
@Setter
@ToString
public class BaiduMessage {

/**
 * 状态码
 */
private String error;

/**
 * 消息内容
 */
private String msg;
}
```

#### 百度消息转为Morn消息

```
BaiduMessage baiduMessage = new BaiduMessage();
baiduMessage.setError("0");
baiduMessage.setMsg("操作成功");
RestMessage restMessage = Rests.from(baiduMessage);
// success=true, code=0, level=null, message=操作成功, data=null
```

#### Morn消息转为百度消息

```
// error=morn.ok, msg=操作成功
BaiduMessage baiduMessage = Rests.buildOk().to(BaiduMessage.class);
```

#### 创建消息转换器

消息转换从根本上杜绝了与第三方系统交互时，极易产生的不健康代码。 \
开发人员不需要关心第三方系统的数据模型，系统使用标准REST模型，完成业务开发即可。

```
/**
* 百度消息转换器
*/
@Component
@Target(BaiduMessage.class)
public class BaiduConverter implements RestConverter<BaiduMessage> {

    @Override
    public BaiduMessage generic(RestMessage restMessage) {
      BaiduMessage baiduMessage = new BaiduMessage();
      baiduMessage.setError(restMessage.code());
      baiduMessage.setMsg(restMessage.message());
      return baiduMessage;
    }
    
    @Override
    public RestMessage prototype(BaiduMessage baiduMessage) {
      RestMessage restMessage = new SimpleRestMessage();
      restMessage.success(isSuccess(baiduMessage));
      restMessage.code(baiduMessage.getError());
      restMessage.message(baiduMessage.getMsg());
      return restMessage;
    }
    
    private boolean isSuccess(BaiduMessage baiduMessage) {
      return Objects.equals(baiduMessage.getError(), "0");
    }
}
```