# DSskill 参考资源

## 讲解范例

### 定位功能

**用户**：登录逻辑在哪？

**回答结构**：

```
1. 直接答案：入口在 src/api/auth.py 的 login()（约第 42 行）
2. 调用链：routes/auth.py 注册路由 → auth.py login → services/user.py verify_password
3. 相关文件：middleware/jwt.py 负责 token 校验
```

### 解释代码

**用户**：train.py 里这行 `loss.backward()` 什么意思？

**回答结构**：

```
1. 直接答案：反向传播，计算 loss 对各参数的梯度
2. 上下文：前面 forward 得到 loss；backward 后 optimizer.step() 才会更新权重
3. 本项目：见 train.py 第 88–92 行，与 optimizer.zero_grad() 成对出现
```

### 知识补充

**用户**：什么是梯度消失？

**回答结构**：

```
1. 一句话定义：深层网络反向传播时梯度逐层变小，浅层几乎学不动
2. 联系本项目：若你在 model.py 用了 sigmoid 堆叠，可能加剧；当前用 ReLU + BatchNorm 是常见缓解手段
3. 延伸（可选一句）：可搜 demos/demo_gradient_flow.py 看数值对比
```

---

## 转介话术

| 场景 | 建议对用户说 |
|------|--------------|
| 要实现/改代码 | 这属于工程师职责。请新对话说「你是项目工程师」，或请总管写任务提示词后派活。 |
| 要规划/拆任务 | 请新对话说「你是项目总管」，由总管维护 process 文档并派活。 |
| 无 env / process 文档 | 建议先用总管 Skill **确认环境** 并创建 `{folder}_env.md` 与 process 文档。 |
| 用户坚持让导师改代码 | 导师 Skill 禁止修改项目文件。我可以讲解思路，实现请转工程师。 |

---

## 演示脚本模板

文件：`demos/demo_<主题>.py`

```python
"""独立演示：<主题>。非项目业务代码，仅用于理解概念。"""

# 尽量自包含；若需第三方库，在脚本注释中说明 uv run 前提
# 不要修改项目 src/ 下模块的行为

def main():
    # 最小可运行示例
    ...

if __name__ == '__main__':
    main()
```

运行说明（回复中告知用户，**以 `{folder}_env.md` 为准**）：

```
# Python 项目示例
uv run demos/demo_<主题>.py

# Java 项目示例（若 env 文档有说明）
# 按 env 文档中的 Java 运行方式执行
```

### 演示脚本原则

- 文件名以 `demo_` 开头
- 不写入 process 文档增量（非交付任务）
- 不添加项目依赖（尽量用标准库；确需库时在注释说明，且不修改 pyproject.toml）

---

## 与另两角色的分工

| 动作 | 导师 | 总管 | 工程师 |
|------|------|------|--------|
| 解释代码/概念 | ✅ | 转介 | 转介 |
| 定位功能入口 | ✅ | — | — |
| 写 `demos/` 演示脚本 | ✅ | — | — |
| 改项目业务代码 | ❌ | ❌ | ✅ |
| 确认环境、写 `{folder}_env.md` | ❌ | ✅ | — |
| 维护 process 文档 | ❌ | ✅ | 增量 |
| 写工程师提示词 | ❌ | ✅ | — |
| 合并分支补 `[其他开发者]` | ❌ | ✅ | — |

---

## 简图示例（聊天中）

数据流答疑时可用 ASCII：

```
Dataset → DataLoader → Model.forward → loss
                              ↓
                    loss.backward → optimizer.step
```

或用 mermaid（复杂流程时）：

```mermaid
flowchart LR
  A[用户请求] --> B[路由]
  B --> C[Controller]
  C --> D[Service]
  D --> E[DB]
```
