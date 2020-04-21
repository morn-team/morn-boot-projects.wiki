[SpringCache]:https://spring.io/guides/gs/caching/

MornBoot提供基于[SpringCache][SpringCache]的分组缓存`CacheGroup`，用于缓存的集中控制。适用于对一个`Cache`中不同职责的数据，有分类管理的场景。`CacheGroup`拥有比原生API更为灵活的缓存生成和清除方式，更贴近实际使用环境。

> Since：v1.2.1

### 推荐配置

Maven

> 支持更多的缓存中间件

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
```

### Create Cache Group

使用`CacheGroups`创建缓存组。`CacheGroup`用于保存有一定逻辑关系的数据。

```java
CacheGroup cacheGroup = CacheGroups.cacheGroup("test");
```

> `CacheGroup`支持与[SpringCache][SpringCache]混合使用，同时也默认支持[SpringCache][SpringCache]支持的所有缓存中间件，以及实现`CacheManager`的自定义缓存。

### Save Data

依据`group`、`key`缓存数据，`group`用于区分不同职责的数据，例如：用户的基本信息和头像地址。

```java
cacheGroup.put("name", "1", "Timely");
cacheGroup.put("name", "2", "Rain");
cacheGroup.put("name", "3", "Milk");
cacheGroup.put("iconUrl", "1", 1);
cacheGroup.put("iconUrl", "2", 2);
cacheGroup.put("iconUrl", "3", 3);
```

> 伴随`CacheGroup`会创建名为`test.name`、`test.iconUrl`的`Cache`，因此可以与[SpringCache][SpringCache]提供的`CacheManager`或注解混合使用。

### Update Data

依据`group`、`key`更新数据。

```
cacheGroup.put("name", "1", "Timely Again");
```

### Clear Data

`CacheGroup`拥有比原生API更为灵活的缓存清除方式，更贴近实际使用环境。

```
cacheGroup.clear("name", "1"); // 清除用户1的名称
cacheGroup.clearKey("2"); // 清除用户2的名称及头像地址
cacheGroup.clearGroup("iconUrl"); // 清除所有用户的名称及头像地址
```
