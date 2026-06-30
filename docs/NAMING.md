# Skill 命名对照

> 用户确认，2026-06-30

| 角色 | Skill 名 | 目录 | 说明 |
|------|----------|------|------|
| 总管 | **ZGskill** | `.cursor/skills/ZGskill/` | 总管（ZG） |
| 工程师 | **GCSskill** | `.cursor/skills/GCSskill/` | 工程师（GCS = 工程师拼音首字母） |
| 导师 | **DSskill** | `.cursor/skills/DSskill/` | 导师（DS = 导师拼音首字母） |

## 导出路径（阶段 5）

```
~/.cursor/skills/ZGskill/
~/.cursor/skills/GCSskill/
~/.cursor/skills/DSskill/
```

## 触发话术

| 你说 | Skill |
|------|-------|
| **你是项目总管** | ZGskill |
| **你是项目工程师** | GCSskill |
| **你是项目导师** | DSskill |

详见 [TRIGGERS.md](./TRIGGERS.md)。

## 备注

Cursor Skill 规范建议 `name` 用小写字母+连字符；若 frontmatter 校验不通过，阶段 2 再与用户确认是否改为小写（如 `zgskill`）。
