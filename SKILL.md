---
name: mybatis-plus-join-skill
description: mybatis-plus-join-skill文档skill
doc_version: 
---

# Mybatis-Plus-Join-Skill Skill

Mybatis-plus-join-skill文档skill, generated from official documentation.

## When to Use This Skill

This skill should be triggered when:
- Working with mybatis-plus-join-skill
- Asking about mybatis-plus-join-skill features or APIs
- Implementing mybatis-plus-join-skill solutions
- Debugging mybatis-plus-join-skill code
- Learning mybatis-plus-join-skill best practices

## Quick Reference

### 核心API

| 方法 | 说明 |
|------|------|
| `selectJoinList` | 连表查询返回 List |
| `selectJoinPage` | 连表分页查询 |
| `selectJoinOne` | 连表查询一条记录 |
| `selectJoinMap` | 连表查询返回 Map |
| `selectJoinMaps` | 连表查询返回 List<Map> |
| `selectJoinMapsPage` | 连表分页查询返回 Page<Map> |

### 常用示例

```java
List<UserDTO> list = userMapper.selectJoinList(UserDTO.class,
        new MPJLambdaWrapper<User>()
                .selectAll(User.class)
                .select(Address::getCity)
                .leftJoin(Address.class, Address::getUserId, User::getId));
```

## Reference Files

This skill includes comprehensive documentation in `references/`:

- **quickstart.md** - 快速开始与介绍
- **api.md** - 核心 API 方法
- **lambda-select.md** - Lambda 查询之 select 相关
- **lambda-join.md** - Lambda 查询之 join 相关
- **mapping.md** - 注解映射功能
- **advanced-features.md** - 高级功能

## Working with This Skill

### For Beginners
Start with `quickstart.md` for foundational concepts.

### For Specific Features
- API 方法参考 `api.md`
- Select 相关操作参考 `lambda-select.md`
- Join 相关操作参考 `lambda-join.md`
- 注解映射参考 `mapping.md`
- 高级功能参考 `advanced-features.md`

### For Code Examples
Each reference file contains detailed code examples with language annotations.

## Notes

- This skill was automatically generated from official documentation
- Reference files preserve the structure and examples from source docs
- Code examples include language detection for better syntax highlighting
