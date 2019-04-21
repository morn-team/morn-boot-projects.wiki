MornBoot提供JPA相关辅助功能，以简化JPA标准查询的开发工作。JPA标准查询封装度很高，有利于封装和重用，但代码冗长，可读性较低，而JPA Assist使JPA变得简洁、高效。

> SpringDataJPA标准查询围绕关键接口`JpaSpecificationExecutor<T>`和`Specification<T>`进行，主要构建`Specification<T>`对象后，调用`JpaSpecificationExecutor<T>`相关查询接口完成。JPA Assist的主要职责就是**极简方式**构建`Specification<T>`对象。

### 必要配置

Maven

```
<!--Spring Boot Data JPA-->
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-jpa</artifactId>
  <version>${boot.version}</version>
</dependency>
<!--Morn JPA Assist-->
<dependency>
  <groupId>site.morn.boot</groupId>
  <artifactId>morn-boot-jpa</artifactId>
  <version>${morn.version}</version>
</dependency>
```

### 简易查询


### 高级查询
