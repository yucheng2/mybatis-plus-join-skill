# Lambda 查询 - Select

---

## selectAll - 查询全部字段

**URL:** https://mybatis-plus-join.github.io/pages/core/lambda/select/selectAll.html

### 查询全部字段

一般一次查询只建议调用一次 selectAll()，因为不同表之间可能会存在相同的字段。

```java
wrapper.selectAll(User.class)
```

若 Wrapper 构造已经传了 class，则可省略：

```java
wrapper.selectAll()
```

### 排除某些字段

查询 User 类的全部字段，除了 name，支持可变参数（1.4.13+）。

```java
wrapper.selectAll(User.class, User::getName)
```

---

## select - 查询指定字段

**URL:** https://mybatis-plus-join.github.io/pages/core/lambda/select/select.html

### 查询主表字段

```java
wrapper.select(User::getId, User::getName)
```

### 查询副表字段

```java
wrapper.select(Address::getCity, Address::getAddress)
```

---

## selectAs - 字段别名

**URL:** https://mybatis-plus-join.github.io/pages/core/lambda/select/selectAs.html

### 主表字段别名

```java
wrapper.selectAs(User::getName, UserDTO::getUserName)
```

### 副表字段别名

```java
wrapper.selectAs(Address::getCity, UserDTO::getCityName)
```

### 指定表别名

```java
wrapper.selectAs("t1", User::getName, UserDTO::getUserName)
```

---

## selectAsClass - 查询整个类的字段

**URL:** https://mybatis-plus-join.github.io/pages/core/lambda/select/selectAsClass.html

查询整个类的字段并映射到 DTO。

```java
wrapper.selectAsClass(User.class, UserDTO.class)
```

---

## SQL 函数

**URL:** https://mybatis-plus-join.github.io/pages/core/lambda/select/selectFunc.html

### 内置函数支持

框架提供了常用的聚合函数：

```java
selectSum(User::getId, UserDTO::getTotal)
selectCount(User::getId, UserDTO::getTotal)
selectAvg(User::getAge, UserDTO::getAvgAge)
selectMax(User::getAge, UserDTO::getMaxAge)
selectMin(User::getAge, UserDTO::getMinAge)
```

### 自定义函数枚举

```java
public enum FuncEnum implements BaseFuncEnum {
    IF_SEX("IF(%s=1,'男','女')"),
    CASE_SEX("CASE %s WHEN 1 THEN '男' ELSE '女' END"),
    LCASE("LCASE(%s)");

    private final String sql;

    FuncEnum(String sql) {
        this.sql = sql;
    }

    @Override
    public String getSql() {
        return this.sql;
    }
}
```

### 使用自定义函数

```java
.selectFunc(FuncEnum.IF_SEX, User::getSex, UserDTO::getSexName)
```

或直接写函数：

```java
.selectFunc(() -> "DATE_FORMAT(%s, '%%Y-%%m-%%d')", User::getCreateTime, UserDTO::getDateStr)
```

### 注意事项

底层实现调用的是 String.format()，会存在占位符与 SQL 冲突的情况。

错误写法：
```java
DATE_FORMAT(%s, '%Y-%m-%d')
```

正确写法（用 %% 代替 %）：
```java
DATE_FORMAT(%s, '%%Y-%%m-%%d')
```

---

## selectSubquery - 子查询

**URL:** https://mybatis-plus-join.github.io/pages/core/lambda/select/selectSubquery.html

### 子查询作为字段

```java
wrapper.selectSubquery(Address::getCity, UserDTO::getCity,
        w -> w.eq(Address::getUserId, User::getId))
```

### 子查询示例

```java
MPJLambdaWrapper<User> wrapper = new MPJLambdaWrapper<User>()
        .selectAll(User.class)
        .selectSubquery(Address::getCity, UserDTO::getCity,
                w -> w.eq(Address::getUserId, User::getId));
```
