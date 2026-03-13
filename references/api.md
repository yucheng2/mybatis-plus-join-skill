# 核心 API

---

## selectJoinList - 连表查询返回 List

**URL:** https://mybatis-plus-join.github.io/pages/core/api/selectJoinList.html

连表查询所有命中记录，返回 List 集合。

```java
List<UserDTO> list = userMapper.selectJoinList(UserDTO.class,
        new MPJLambdaWrapper<User>()
                .selectAll(User.class)
                .select(Address::getCity)
                .leftJoin(Address.class, Address::getUserId, User::getId));
```

---

## selectJoinPage - 连表分页查询

**URL:** https://mybatis-plus-join.github.io/pages/core/api/selectJoinPage.html

连表分页查询，返回 Page 对象。

```java
IPage<UserDTO> page = userMapper.selectJoinPage(new Page<>(1, 10), UserDTO.class,
        new MPJLambdaWrapper<User>()
                .selectAll(User.class)
                .select(Address::getCity)
                .leftJoin(Address.class, Address::getUserId, User::getId));
```

---

## selectJoinOne - 连表查询一条记录

**URL:** https://mybatis-plus-join.github.io/pages/core/api/selectJoinOne.html

连表查询一条记录，返回实体对象。

```java
UserDTO user = userMapper.selectJoinOne(UserDTO.class,
        new MPJLambdaWrapper<User>()
                .selectAll(User.class)
                .select(Address::getCity)
                .leftJoin(Address.class, Address::getUserId, User::getId)
                .eq(User::getId, 1));
```

---

## selectJoinMap - 连表查询返回 Map

**URL:** https://mybatis-plus-join.github.io/pages/core/api/selectJoinMap.html

用法与 selectJoinOne 类似，区别是不需要传 resultType 类，返回一个 Map 对象。

```java
Map<String, Object> map = userMapper.selectJoinMap(
        new MPJLambdaWrapper<User>()
                .selectAll(User.class)
                .select(Address::getCity)
                .leftJoin(Address.class, Address::getUserId, User::getId)
                .eq(User::getId, 1));
```

---

## selectJoinMaps - 连表查询返回 List<Map>

**URL:** https://mybatis-plus-join.github.io/pages/core/api/selectJoinMaps.html

用法与 selectJoinList 类似，区别是不需要传 resultType 类，返回一个 List<Map> 对象。

```java
List<Map<String, Object>> list = userMapper.selectJoinMaps(
        new MPJLambdaWrapper<User>()
                .selectAll(User.class)
                .select(Address::getCity)
                .leftJoin(Address.class, Address::getUserId, User::getId));
```

---

## selectJoinMapsPage - 连表分页查询返回 Page<Map>

**URL:** https://mybatis-plus-join.github.io/pages/core/api/selectJoinMapsPage.html

用法与 selectJoinPage 类似，区别是不需要传 resultType 类，返回一个 Page<Map> 对象。

```java
IPage<Map<String, Object>> page = userMapper.selectJoinMapsPage(new Page<>(1, 10),
        new MPJLambdaWrapper<User>()
                .selectAll(User.class)
                .select(Address::getCity)
                .leftJoin(Address.class, Address::getUserId, User::getId));
```

---

## 链式调用

**URL:** https://mybatis-plus-join.github.io/pages/core/other/chain.html

通过 wrapper 直接查询，参考 MP 的 LambdaQueryChainWrapper。

### one()

返回主表实体，当命中多条数据时会抛出异常。

```java
User user = wrapper.one();
```

### one(class)

返回自定义实体。

```java
UserDTO dto = wrapper.one(UserDTO.class);
```

### first()

返回第一个主表实体，允许命中多条数据。

```java
User user = wrapper.first();
```

### first(class)

返回第一个自定义实体。

```java
UserDTO dto = wrapper.first(UserDTO.class);
```

### list()

返回主表实体列表。

```java
List<User> list = wrapper.list();
```

### list(class)

返回自定义实体列表。

```java
List<UserDTO> list = wrapper.list(UserDTO.class);
```

### page(page)

返回主表实体分页。

```java
IPage<User> page = wrapper.page(new Page<>(1, 10));
```

### page(page, class)

返回自定义实体分页。

```java
IPage<UserDTO> page = wrapper.page(new Page<>(1, 10), UserDTO.class);
```

### mapOne()

返回一个 Map<String, Object> 对象，使用分页逻辑 Page(1,1)。

```java
Map<String, Object> map = wrapper.mapOne();
```

### mapList()

返回一个 List<Map<String, Object>> 对象。

```java
List<Map<String, Object>> list = wrapper.mapList();
```
