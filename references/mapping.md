# 注解映射

---

## 介绍 @EntityMapping, @FieldMapping

**URL:** https://mybatis-plus-join.github.io/pages/core/mapping/intro.html

@EntityMapping 和 @FieldMapping 两个注解早在 1.2.0 版本就已经发布，1.4.5 对这两个注解进行了小升级。

### 使用方式

注解查询的调用方式由之前的 Mapper 层改成了 Service 层。

修改 service，service 由 MP 的 IService<T> 改为 MPJDeepService<T>：

```java
public interface UserService extends MPJDeepService<User> {
}
```

### 实体类示例

```java
@Data
@TableName("user")
public class User {

    @TableId
    private Integer id;
    private Integer pid;

    @TableField(exist = false)
    @EntityMapping(thisField = "pid", joinField = "id")
    private User parentUser;

    @TableField(exist = false)
    @EntityMapping(thisField = "id", joinField = "pid")
    private List<User> childUser;

    @TableField(exist = false)
    @EntityMapping(thisField = "id", joinField = "pid",
            condition = {
                    @Condition(column = "sex", value = "0"),
                    @Condition(column = "name", value = "张三", keyWord = SqlKeyword.LIKE)
            },
            apply = @Apply(value = "id between 1 and 20"))
    private List<User> childUserCondition;

    @TableField(exist = false)
    @EntityMapping(thisField = "id", joinField = "userId")
    private List<Address> addressList;

    @TableField(exist = false)
    @FieldMapping(tag = User.class, thisField = "id", joinField = "pid", select = "id")
    private List<Integer> childIds;
}
```

### 查询方法

以 Deep 结尾的方法会进行映射查询：

```java
@SpringBootTest
class MappingTest {
    @Resource
    private UserService userService;

    @Test
    void test1() {
        User user = userService.getByIdDeep(2);
    }

    @Test
    void test2() {
        List<User> list = userService.listDeep(Wrappers.emptyWrapper());
    }

    @Test
    void test3() {
        Page<User> page = new Page<>(2, 2);
        Page<User> result = userService.pageDeep(page, Wrappers.emptyWrapper());
    }
}
```

### lombok 优化

使用 lombok 的 @FieldNameConstants 注解生成字段常量：

```java
@Data
@FieldNameConstants
@TableName("user")
public class User {
    @TableId
    private Integer id;
    private Integer pid;
}
```

### 多级查询

映射查询默认只查询两层。开启多级查询（不建议在父子关系表中使用，可能造成死循环）：

```java
userService.listDeep(Wrappers.emptyWrapper(), conf -> conf.loop(true));
```
