MornBoot提供更多的注解对实例进行描述，使用`IdentifiedBeanCache`实例缓存检索需要的实例。 \
`IdentifiedBeanCache`依赖`CacheManager`，使用时需开启缓存功能。

```
@SpringBootApplication
@EnableCaching // 开启缓存
public class ApplicationLauncher {

  public static void main(String[] args) {
    SpringApplication.run(TestApplicationLauncher.class, args);
  }
}
```

### <a name="描述增强">描述增强</a>

Spring对Bean的描述只有name和type，并且name还是是全局唯一的。 \
MornBoot提供更丰富的注解，用于精准检索所需的Bean，而且基本没有限制。

<a href="#restConverter">更多用法</a>

#### 示例

```
/**
 * 数据绑定异常解释器
 */
@Name("bindExceptionInterpreter") // 命名，通常是唯一的
@Tag("subClass") // 标签，描述Bean的某一特点
@Target(BindException.class) // 目标，描述处理的目标类型
public class BindExceptionInterpreter implements ExceptionInterpreter {
}
```

### 实例缓存

实例增强设计的使用场景是频繁的检索有共性的Bean。为了避免检索耗费时间，检索操作默认使用`IdentifiedBeanCache`完成。

#### 示例

```
// 获取可处理`BindException`异常的解释器
List<ExceptionInterpreter> exceptionInterpreters = beanCache
    .beans(ExceptionInterpreter.class, BindException.getClass());
```

#### API

```
/**
 * 按名称检索实例
 *
 * @param name 名称
 * @param <T> 实例类型
 * @return 实例
 */
default <T> T bean(Class<T> type, String name)

/**
 * 按标签检索实例
 *
 * @param tags 标签
 * @param <T> 实例类型
 * @return 实例集合
 */
default <T> List<T> beans(Class<T> type, String... tags)

/**
 * 按目标检索实例
 *
 * @param target 目标
 * @param <T> 实例类型
 * @return 实例集合
 */
default <T> List<T> beans(Class<T> type, Class<?> target)
```

### <a name="restConverter">混合检索</a>

同时按多种条件检索Bean。

```
// 构建检索条件，按标签和目标检索
BeanIdentify beanIdentify = BeanIdentify.builder().tags(ArrayUtils.merge("tag1", "tag2"))
    .target(Foo.class)
    .build();
List<Object> beans= identifiedBeanCache.beans(Object.class, beanIdentify);
```