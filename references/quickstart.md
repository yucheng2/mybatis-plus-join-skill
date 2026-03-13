# 快速开始与介绍

---

## 介绍

**URL:** https://mybatis-plus-join.github.io/pages/quickstart/introduce.html

**Contents:**
- 介绍
- 特性
- 支持数据库
- 代码托管
- 演示工程
- 参与贡献

MyBatis-Plus-Join（简称 MPJ）是一个 MyBatis-Plus 的增强工具，在 MyBatis-Plus 的基础上添加了连表功能，只做增强不做改变，为简化开发、提高效率而生。

任何能使用 MyBatis-Plus 进行查询，并且支持标准 SQL 的数据库应该都在 MyBatis-Plus-Join 的支持范围内。

---

## 快速开始

**URL:** https://mybatis-plus-join.github.io/pages/quickstart/quickstart.html

**Contents:**
- 快速开始
- 数据库
- 初始化工程
- 添加依赖
- 配置
- 编码
- 开始使用
- 小结

### 数据库准备

```sql
DROP TABLE IF EXISTS user;

CREATE TABLE user
(
    id    BIGINT(20) NOT NULL COMMENT '主键ID',
    name  VARCHAR(30) NULL DEFAULT NULL COMMENT '姓名',
    age   INT(11) NULL DEFAULT NULL COMMENT '年龄',
    email VARCHAR(50) NULL DEFAULT NULL COMMENT '邮箱',
    PRIMARY KEY (id)
);

DROP TABLE IF EXISTS address;

CREATE TABLE address
(
    id      BIGINT(20) NOT NULL COMMENT '主键ID',
    user_id BIGINT(20) NULL DEFAULT NULL COMMENT '用户id',
    city    VARCHAR(50) NULL DEFAULT NULL COMMENT '城市',
    address VARCHAR(50) NULL DEFAULT NULL COMMENT '地址',
    PRIMARY KEY (id)
);
```

### 初始化数据

```sql
DELETE FROM user;

INSERT INTO user (id, name, age, email)
VALUES (1, 'Jone', 18, 'test1@baomidou.com'),
       (2, 'Jack', 20, 'test2@baomidou.com'),
       (3, 'Tom', 28, 'test3@baomidou.com'),
       (4, 'Sandy', 21, 'test4@baomidou.com'),
       (5, 'Billie', 24, 'test5@baomidou.com');

DELETE FROM address;

INSERT INTO address (id, user_id, city, address)
VALUES (1, 1, '北京', '人民广场'),
       (2, 2, '上海', '人民广场'),
       (3, 3, '广州', '人民广场'),
       (4, 4, '上海', '人民广场'),
       (5, 5, '北京', '人民广场');
```

### 添加依赖

**Maven:**
```xml
<dependency>
    <groupId>com.github.yulichang</groupId>
    <artifactId>mybatis-plus-join-boot-starter</artifactId>
    <version>1.5.6</version>
</dependency>
```

**Gradle:**
```groovy
implementation 'com.github.yulichang:mybatis-plus-join-boot-starter:1.5.6'
```

### 配置

在 application.yml 配置文件中添加数据库配置：

```yaml
spring:
  datasource:
    driver-class-name: org.h2.Driver
    url: jdbc:h2:mem:test
    username: root
    password: test
```

### 编码

**启动类添加 @MapperScan 注解：**
```java
@MapperScan("com.example.mapper")
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}
```

**实体类：**
```java
@Data
@TableName("user")
public class User {
    @TableId
    private Long id;
    private String name;
    private Integer age;
    private String email;
}

@Data
@TableName("address")
public class Address {
    @TableId
    private Long id;
    private Long userId;
    private String city;
    private String address;
}

@Data
public class UserDTO {
    private Long id;
    private String name;
    private Integer age;
    private String email;
    private String city;
    private String address;
}
```

**Mapper 接口：**
```java
public interface UserMapper extends BaseMapper<User> {
}
```

### 开始使用

```java
@SpringBootTest
class DemoTest {
    @Resource
    private UserMapper userMapper;

    @Test
    void test() {
        List<UserDTO> list = userMapper.selectJoinList(UserDTO.class,
                new MPJLambdaWrapper<User>()
                        .selectAll(User.class)
                        .select(Address::getCity, Address::getAddress)
                        .leftJoin(Address.class, Address::getUserId, User::getId));
        list.forEach(System.out::println);
    }
}
```

**注意事项：**
- MPJLambdaWrapper类的泛型必须是主表类型
- 要用主表对应的Mapper调用
- 最新版 MyBatis-Plus-Join 需要配合 MyBatis-Plus 3.1.2 及以上的版本使用
