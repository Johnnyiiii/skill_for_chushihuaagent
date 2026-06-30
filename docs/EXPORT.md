# Skill 导出与多机同步

> Phase 5 产出。让 ZGskill / GCSskill / DSskill 在 **任意项目**、**多台电脑** 上可用。

最后更新：2026-06-30

---

## 原理

Cursor 会从两个位置加载 Skill：

| 位置 | 作用域 | 路径 |
|------|--------|------|
| **用户全局** | 本机所有项目 | `~/.cursor/skills/` |
| 项目内 | 仅当前仓库 | `{项目根}/.cursor/skills/` |

要在 **电脑上任何项目** 都用这三 Skill → 放到 **用户全局目录**。

要在 **其它电脑** 也用 → 在每台电脑的全局目录放 **同一份** 三个文件夹。

---

## 本机（Windows）路径

```
C:\Users\zjy\.cursor\skills\
├── ZGskill\
│   ├── SKILL.md
│   └── reference.md
├── GCSskill\
│   ├── SKILL.md
│   └── reference.md
└── DSskill\
    ├── SKILL.md
    └── reference.md
```

macOS / Linux 对应：

```
~/.cursor/skills/ZGskill/
~/.cursor/skills/GCSskill/
~/.cursor/skills/DSskill/
```

---

## 本机已执行（2026-06-30）

已从本项目复制到全局目录：

```
源：d:\WWork\0630\.cursor\skills\
目标：C:\Users\zjy\.cursor\skills\
```

项目内 `.cursor/skills/` **保留副本**，便于在本仓库继续迭代；改完后记得再同步到全局（见下文「更新流程」）。

---

## 其它电脑怎么弄

任选一种方式，保证三台目录结构一致即可。

### 方式 A：手动复制（最简单）

1. 在本机打包 `ZGskill`、`GCSskill`、`DSskill` 三个文件夹（U 盘 / 网盘 / 微信传文件）
2. 在其它电脑创建 `~/.cursor/skills/`（Windows：`C:\Users\<用户名>\.cursor\skills\`）
3. 把三个文件夹粘贴进去
4. **重启 Cursor** 或新开对话验证

### 方式 B：私有 Git 仓库（推荐，多机长期同步）

1. 建一个私有 repo，例如 `my-cursor-skills`，只放三个 Skill 目录
2. 本机：

```bash
git clone git@github.com:你的用户名/my-cursor-skills.git ~/.cursor/skills-personal
# 或 clone 到任意目录后复制/软链到 ~/.cursor/skills/
```

3. 其它电脑同样 `git clone`，把内容放到该机的 `~/.cursor/skills/`
4. 更新 Skill 时：`git pull` 后重启 Cursor 或新开对话

### 方式 C：网盘同步

把 `C:\Users\zjy\.cursor\skills\` 放进 OneDrive / iCloud / 坚果云 等同步目录。**注意**：需确认 Cursor 能正常读取同步盘路径；若有冲突，以 Git 方式更稳。

---

## 验证（任意项目）

1. 打开 **与 0630 无关的任意项目**
2. 新对话 → `@ZGskill` → `你是项目总管`
3. 回复应以 **「大哥，」** 起头，并执行初始化（找 `{folder}_process.md` / `{folder}_env.md`）
4. 对 GCSskill、DSskill 重复测试

若 `@` 列表里看不到 Skill → 检查路径是否正确、重启 Cursor。

---

## 更新流程（改 Skill 之后）

1. 在本项目 `d:\WWork\0630\.cursor\skills\` 修改并验证
2. 再复制到本机全局：

```powershell
$src = "d:\WWork\0630\.cursor\skills"
$dst = "$env:USERPROFILE\.cursor\skills"
Copy-Item "$src\ZGskill" "$dst\ZGskill" -Recurse -Force
Copy-Item "$src\GCSskill" "$dst\GCSskill" -Recurse -Force
Copy-Item "$src\DSskill" "$dst\DSskill" -Recurse -Force
```

3. 若用 Git 多机同步 → commit & push，其它电脑 pull

---

## 触发方式速查

| 你说 | Skill |
|------|-------|
| **你是项目总管** | ZGskill |
| **你是项目工程师** | GCSskill |
| **你是项目导师** | DSskill |

建议始终 **`@Skill名` + 触发话术**，比纯话术更稳定。

总管附加指令（同一对话）：**检查项目更新**

---

## 常见问题

| 问题 | 处理 |
|------|------|
| 任意项目看不到 Skill | 确认在 `~/.cursor/skills/` 而非仅项目内 |
| 改了 Skill 不生效 | 重新复制到全局；新开对话 |
| 回复没有「大哥，」 | Skill 未加载；用 `@Skill名` 重试 |
| 公司电脑权限受限 | 用方式 A 手动复制到用户目录下的 `.cursor/skills/` |

---

## 与项目 docs 的关系

- `docs/`、`0630_process.md` 等 **不会** 随 Skill 自动带走
- Skill 是 **角色行为**；每个项目各自维护 `{folder}_process.md` 与 `{folder}_env.md`
- 上述两文档 **默认加入 `.gitignore`**，不上传仓库（各开发者本地私有）
- 本仓库的 `docs/VALIDATION.md` 仅作开发参考，不必复制到其它电脑
