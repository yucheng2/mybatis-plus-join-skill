# Lambda 查询 - Join

---

## 连表查询

**URL:** https://mybatis-plus-join.github.io/pages/core/lambda/join.html

### left join

```java
wrapper.leftJoin(Address.class, Address::getUserId, User::getId)
```

### right join

```java
wrapper.rightJoin(Address.class, Address::getUserId, User::getId)
```

### inner join

```java
wrapper.innerJoin(Address.class, Address::getUserId, User::getId)
```

### 自定义表别名

```java
wrapper.leftJoin(Address.class, "a", Address::getUserId, User::getId)
```

### 多条件示例

```java
wrapper.leftJoin(Address.class, on -> on
        .eq(Address::getUserId, User::getId)
        .eq(Address::getCity, "北京"))
```

---

## 关联同一张表多次

**URL:** https://mybatis-plus-join.github.io/pages/core/other/join-same-table-many.html

需要 mybatis-plus-join 版本 1.4.0+

### MPJQueryWrapper 方式

```java
MPJQueryWrapper<User> wrapper = new MPJQueryWrapper<User>()
        .selectAll(User.class)
        .select("a.`name` as createName1")
        .select("b.`name` as createName2")
        .leftJoin("address a on a.id = t.address_id1")
        .leftJoin("address b on b.id = t.address_id2");
List<UserDTO> dtos = userMapper.selectJoinList(UserDTO.class, wrapper);
```

### MPJLambdaWrapper 方式

```java
MPJLambdaWrapper<User> wrapper = new MPJLambdaWrapper<User>()
        .selectAll(User.class)
        .selectAs("a", Address::getName, UserDTO::getCreateName1)
        .selectAs("b", Address::getName, UserDTO::getCreateName2)
        .leftJoin(Address.class, "a", Address::getId, User::getAddressId1)
        .leftJoin(Address.class, "b", Address::getId, User::getAddressId2);
List<UserDTO> dtos = userMapper.selectJoinList(UserDTO.class, wrapper);
```

### 扩展方式

```java
MPJLambdaWrapper<User> wrapper = new MPJLambdaWrapper<User>()
        .selectAll(User.class)
        .leftJoin(Address.class, Address::getId, User::getAddressId1, ext -> ext
                .selectAs(Address::getName, UserDTO::getAddressId1)
                .like(Address::getName, "abc"))
        .leftJoin(Address.class, Address::getId, User::getAddressId2, ext -> ext
                .selectAs(Address::getName, UserDTO::getAddressId2)
                .like(Address::getName, "abc"));
List<UserDTO> dtos = userMapper.selectJoinList(UserDTO.class, wrapper);
```

---

## 自连接

**URL:** https://mybatis-plus-join.github.io/pages/core/other/self-join.html

以父子关系为例，查询子 User 的 name 到父 User 的 createName 中。

需要 mybatis-plus-join 版本 1.4.0+

### MPJLambdaWrapper 方式

```java
MPJLambdaWrapper<User> wrapper = new MPJLambdaWrapper<User>()
        .selectAll(User.class)
        .select("u.`name` as createName")
        .leftJoin("`user` u on u.pid = t.id");
List<User> dtos = userMapper.selectJoinList(User.class, wrapper);
```

### Lambda 方式

```java
MPJLambdaWrapper<User> wrapper = new MPJLambdaWrapper<User>()
        .selectAll(User.class)
        .selectAs("u", User::getName, User::getCreateName)
        .leftJoin(User.class, "u", User::getPid, User::getId);
List<User> dtos = userMapper.selectJoinList(User.class, wrapper);
```

### 扩展方式

```java
MPJLambdaWrapper<User> wrapper = new MPJLambdaWrapper<User>()
        .selectAll(User.class)
        .leftJoin(User.class, User::getPid, User::getId, ext -> ext
                .selectAs(User::getName, User::getCreateName))
        .lt(User::getId, 5);
List<User> dtos = userMapper.selectJoinList(User.class, wrapper);
```

**注意：** on 语句两个参数都是 User，第一个为副表条件，第二个为主表条件，不要弄混了。

---

## 动态表名

**URL:** https://mybatis-plus-join.github.io/pages/core/other/dynamic-table-name.html

wrapper 动态表名版本需要 1.4.4+，使用动态表名有 SQL 注入风险，使用时需自行把控。

### wrapper 动态表名

```java
MPJLambdaWrapper<User> wrapper = new MPJLambdaWrapper<User>()
        .select(User::getId)
        .leftJoin(Address.class, on -> on
                .eq(Address::getUserId, User::getId)
                .setTableName(name -> name + "_2023"))
        .setTableName(name -> name + "_2023");
```

### 配置 @DynamicTableName

主表需要添加 @DynamicTableName 注解启用动态表名：

```java
@DynamicTableName
public class User {
}
```

**注意：** 动态表名不是表别名！动态表名和别名没有任何关系。
