# 高级功能

---

## 逻辑删除

**URL:** https://mybatis-plus-join.github.io/pages/core/other/logic-delete.html

如果使用 MP 逻辑删除，MPJ 默认也会带上逻辑删除。

### 关闭逻辑删除

全局配置：

```yaml
mybatis-plus-join:
  sub-table-logic: false
```

本次查询关闭：

```java
wrapper.disableSubLogicDel()
wrapper.disableLogicDel()
```

### 改变逻辑删除条件位置

全局配置（1.4.8+）：

```yaml
mybatis-plus-join:
  logic-del-type: on
```

本次查询：

```java
wrapper.logicDelToOn()
wrapper.logicDelToWhere()
```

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

---

## 自连接

**URL:** https://mybatis-plus-join.github.io/pages/core/other/self-join.html

以父子关系为例，查询子 User 的 name 到父 User 的 createName 中。

需要 mybatis-plus-join 版本 1.4.0+

### Lambda 方式

```java
MPJLambdaWrapper<User> wrapper = new MPJLambdaWrapper<User>()
        .selectAll(User.class)
        .selectAs("u", User::getName, User::getCreateName)
        .leftJoin(User.class, "u", User::getPid, User::getId);
List<User> dtos = userMapper.selectJoinList(User.class, wrapper);
```

**注意：** on 语句两个参数都是 User，第一个为副表条件，第二个为主表条件，不要弄混了。

---

## 链式调用

**URL:** https://mybatis-plus-join.github.io/pages/core/other/chain.html

通过 wrapper 直接查询，参考 MP 的 LambdaQueryChainWrapper。

### one()

返回主表实体，当命中多条数据时会抛出异常。

```java
User user = wrapper.one();
```

### first()

返回第一个主表实体，允许命中多条数据。

```java
User user = wrapper.first();
```

### list()

返回主表实体列表。

```java
List<User> list = wrapper.list();
```

### page()

返回主表实体分页。

```java
IPage<User> page = wrapper.page(new Page<>(1, 10));
```

### mapOne()

返回一个 Map<String, Object> 对象。

```java
Map<String, Object> map = wrapper.mapOne();
```

### mapList()

返回一个 List<Map<String, Object>> 对象。

```java
List<Map<String, Object>> list = wrapper.mapList();
```
