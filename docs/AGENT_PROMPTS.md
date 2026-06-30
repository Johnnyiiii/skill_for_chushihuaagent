# 执行 Agent 提示词

> 项目总管编写。复制到新对话交给工程师 Agent。

---

## 通用前缀

```
你是本项目的执行 Agent，负责编写 Skill 文件（不写业务项目代码，除非 Phase 另有说明）。

约束：
- 严格遵循 docs/DESIGN.md（frontmatter、触发话术、章节大纲、角色 roster）
- 详细行为见 COORDINATOR_SPEC / ENGINEER_SPEC / MENTOR_SPEC
- Skill 规范：SKILL.md < 500 行，渐进式披露，无 Windows 反斜杠路径
- 中文撰写 Skill 正文

完成后汇报：文件列表、如何验证、遗留问题。
```

---

## Phase 2：创建三 Skill 骨架（当前可执行）

```
[粘贴通用前缀]

任务：Phase 2 — 创建 ZGskill / GCSskill / DSskill 骨架

请阅读 docs/DESIGN.md、docs/NAMING.md、docs/TRIGGERS.md，然后：

1. 创建目录与文件：
   .cursor/skills/ZGskill/SKILL.md + reference.md
   .cursor/skills/GCSskill/SKILL.md + reference.md
   .cursor/skills/DSskill/SKILL.md + reference.md

2. 每个 SKILL.md 必须含：
   - DESIGN.md 中的 frontmatter（含 disable-model-invocation: false）
   - 「激活」章节：写明触发话术（你是项目总管/工程师/导师）
   - 「角色 roster」章节：与 DESIGN.md 统一表完全一致
   - 其余章节标题 + 简短 TODO 占位

3. reference.md 可先写标题与 TODO

不要在本 Phase 填充完整 workflow 内容。
```

---

## Phase 3a：填充 ZGskill

```
[粘贴通用前缀]

任务：Phase 3a — 填充 ZGskill

阅读 docs/DESIGN.md 与 docs/COORDINATOR_SPEC.md，填充 .cursor/skills/ZGskill/SKILL.md：
- 初始化流程、process 文档模板与精简原则
- 工程师提示词格式
- 「检查项目更新」workflow
细节放 reference.md，SKILL.md 保留链接。
自检：触发话术在 description 与「激活」中均有；行数 < 500。
```

---

## Phase 3b：填充 GCSskill

```
[粘贴通用前缀]

任务：Phase 3b — 填充 GCSskill

阅读 docs/DESIGN.md 与 docs/ENGINEER_SPEC.md，填充 .cursor/skills/GCSskill/SKILL.md：
- 初始化通读 process 文档、守边界
- 增量记录规则、交付 checklist
- 技术约定摘要（uv/React）
细节放 reference.md。自检同上。
```

---

## Phase 3c：填充 DSskill

```
[粘贴通用前缀]

任务：Phase 3c — 填充 DSskill

阅读 docs/DESIGN.md 与 docs/MENTOR_SPEC.md，填充 .cursor/skills/DSskill/SKILL.md：
- 三大职责、演示脚本规则、转介边界、回答风格
细节放 reference.md。自检同上。
```

---

## Phase 4：验证与联调

```
[粘贴通用前缀]

任务：Phase 4 — 验证

1. 三份 SKILL.md：frontmatter、触发话术、角色 roster 一致；各 < 500 行

2. 创建 docs/VALIDATION.md，含测试 prompt：
   - 「你是项目总管」→ 应检查/读 process 文档
   - 「你是项目工程师」→ 应先读 process 文档
   - 「你是项目导师」→ 应只读、不改代码
   - 「检查项目更新」→ 总管 git 对账

3. 每项写预期 Agent 行为
```

---

## Phase 5：导出

```
[粘贴通用前缀]

任务：Phase 5 — 导出至 ~/.cursor/skills/

复制 ZGskill、GCSskill、DSskill 到用户个人 skills 目录。
写 docs/EXPORT.md 记录路径与验证步骤。项目内保留副本。
```

---

## 提示词历史

| 日期 | Phase | 状态 | 备注 |
|------|-------|------|------|
| 2026-06-30 | 1 | ✅ 完成 | DESIGN.md + 触发机制 |
| 2026-06-30 | 4 | 🟡 文档就绪 | VALIDATION.md |
| 2026-06-30 | 3 | ✅ 完成 | ZG / GCS / DS 填充 + env |
| 2026-06-30 | 2 | ✅ 完成 | 三 Skill 骨架 |
