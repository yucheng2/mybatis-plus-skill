---
name: mybatisplus
description: 
doc_version: 
---

# Mybatisplus Skill

, generated from official documentation.

## When to Use This Skill

This skill should be triggered when:
- Working with mybatisplus
- Asking about mybatisplus features or APIs
- Implementing mybatisplus solutions
- Debugging mybatisplus code
- Learning mybatisplus best practices

## Quick Reference

### Common Patterns

*Quick reference patterns will be added as you use the skill.*

### Example Code Patterns

**Example 1** (typescript):
```typescript
<dependency>    <groupId>com.baomidou</groupId>    <artifactId>mybatis-plus-generator</artifactId>    <version>3.5.0</version></dependency>
```

**Example 2** (csharp):
```csharp
public class User {    @TableField(fill = FieldFill.INSERT)    private String createTime;
    @TableField(fill = FieldFill.UPDATE)    private String updateTime;
    // 其他字段...}
```

**Example 3** (typescript):
```typescript
IPage<UserVo> selectPageVo(IPage<?> page, Integer state);// 或者自定义分页类MyPage selectPageVo(MyPage page);// 或者返回 ListList<UserVo> selectPageVo(IPage<UserVo> page, Integer state);
```

**Example 4** (csharp):
```csharp
private transient String noColumn;
```

**Example 5** (csharp):
```csharp
private static String noColumn;
```

## Reference Files

This skill includes comprehensive documentation in `references/`:

- **getting-started.md** - Getting-Started documentation
- **guides.md** - Guides documentation
- **other.md** - Other documentation
- **plugins.md** - Plugins documentation
- **reference.md** - Reference documentation
- **resources.md** - Resources documentation

Use `view` to read specific reference files when detailed information is needed.

## Working with This Skill

### For Beginners
Start with the getting_started or tutorials reference files for foundational concepts.

### For Specific Features
Use the appropriate category reference file (api, guides, etc.) for detailed information.

### For Code Examples
The quick reference section above contains common patterns extracted from the official docs.

## Resources

### references/
Organized documentation extracted from official sources. These files contain:
- Detailed explanations
- Code examples with language annotations
- Links to original documentation
- Table of contents for quick navigation

### scripts/
Add helper scripts here for common automation tasks.

### assets/
Add templates, boilerplate, or example projects here.

## Notes

- This skill was automatically generated from official documentation
- Reference files preserve the structure and examples from source docs
- Code examples include language detection for better syntax highlighting
- Quick reference patterns are extracted from common usage examples in the docs

## Updating

To refresh this skill with updated documentation:
1. Re-run the scraper with the same configuration
2. The skill will be rebuilt with the latest information
