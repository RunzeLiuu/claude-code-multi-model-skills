---
name: gemini
description: "Gemini 协作模式: 用 Google Gemini 3.1 Pro 做重活来节省 Claude 的上下文和 token。两种模式: (1) Gemini 审代码/计划 → Claude 根据反馈修改; (2) Gemini 写代码 → Claude 审核修复。触发词: gemini, gemini review, gemini write, 让gemini写, gemini审一下, 交给gemini, 或当 Claude 判断可以用 Gemini 分担工作时主动使用。"
---

# Gemini 协作模式

**Gemini 干活，Claude 审核。** Gemini 3.1 Pro 能独立完成大量工作。繁重任务交给 Gemini，Claude 只看最终汇报做审核/修复，节省上下文和 token。

## 什么时候用

| 用 Gemini | Claude 自己做 |
|-----------|--------------|
| 写 3+ 文件或 100+ 行代码 | <50 行，直接写更快 |
| 需求明确，有设计文档可参考 | 需要跟用户逐行迭代 |
| 代码/计划独立审查 | 微妙的架构判断 |
| 安全/金融代码交叉审查 | 需要密切讨论的决策 |
| 需要查最新文档验证 | |

## Gemini 的能力

- **文件读取** — 能读取项目目录内所有文件
- **文件写入** — `--approval-mode yolo` 下可写项目目录内的文件
- **网络搜索** — 能搜索最新文档、API 参考
- **Shell 命令** — 需要 `-y` 或 `--approval-mode yolo` 才能执行

**与 Codex 的区别:**
- Gemini 写文件限制在项目目录和 `~/.gemini/tmp/` 内，不能写 `/tmp/`
- Gemini 用 `-p` 而不是 `codex exec`
- Gemini 没有 `-o` flag，输出直接到 stdout，用重定向捕获
- Gemini 没有独立的沙箱模式，用 `--approval-mode` 控制权限

## 通用命令结构

**审查（只读）:**
```bash
gemini \
  -m gemini-3.1-pro-preview \
  --approval-mode default \
  -p "<审查 prompt>" \
  2>/dev/null | tee /tmp/gemini-review-$(date +%s).md
```

**写代码:**
```bash
gemini \
  -m gemini-3.1-pro-preview \
  --approval-mode yolo \
  -p "<实现 prompt>" \
  2>/dev/null | tee /tmp/gemini-write-$(date +%s).md
```

- `-m gemini-3.1-pro-preview`: 使用最强的 Gemini 3.1 Pro
- `-p`: 非交互模式，直接执行 prompt
- `--approval-mode default`: 审查时只读，不自动执行操作
- `--approval-mode yolo`: 写代码时自动批准所有操作（读写文件、执行命令）
- `2>/dev/null`: 过滤 stderr 杂音（加载提示等）
- `tee`: 同时输出到终端和文件，方便 Claude 用 Read 读取

---

## 模式一: Gemini 审 → Claude 改

approval-mode: `default`（只读）

### 审查 prompt 模板

**审计划:**
```
Read {文件路径}. 你是独立评审者，评估这个实现计划:
1. 可行性 — 步骤是否现实？技术障碍？
2. 完整性 — 缺失步骤、边界情况、未考虑的依赖？
3. 风险评估 — 最高风险组件？
4. 阶段排序 — 实施顺序合理吗？
5. 替代方案 — 有更好的方法吗？
如果需要，上网搜索最新文档来验证技术可行性。
引用具体章节。用 [S1]/[I1]/[M1] 编号标注发现。
总评: 可执行 / 需小改 / 需大改。用中文回答。
```

**审代码:**
```
Read these files: {文件列表}. 你是独立代码审查者:
- [S] 严重 — Bug、安全漏洞、数据丢失、竞态
- [I] 重要 — 逻辑错误、错误处理缺失、性能
- [M] 建议 — 更好实现、缺少测试、可读性
每个问题用 [S1]/[I1]/[M1] 编号，指出文件:行号+修复建议。
如果不确定某个 SDK/API 用法是否正确，上网搜索官方文档验证。
没问题就说没问题，别编。用中文回答。
```

### 审查后流程

1. Read tee 输出的文件
2. 按编号逐条评估 — [S] 必须修，[I] 应该修，[M] 酌情
3. Claude 和 Gemini 意见不同 → 呈现给用户决定
4. 总结改了什么

---

## 模式二: Gemini 写 → Claude 审

approval-mode: `yolo`（自动批准读写和命令）

### 实现 prompt 模板

```
你是高级开发者。任务: {任务描述}。

先读这些文件了解上下文:
- {参考文件列表}
- {接口/类型文件}
- {设计文档 if any}

创建/修改这些文件:
- {文件1路径}: {功能描述}
- {文件2路径}: {功能描述}

要求:
- 遵循 {参考文件} 的代码风格
- 使用 {类型文件} 中定义的接口
- 如果不确定某个 API 用法，上网搜索官方文档确认
- {其他具体要求}

用以下格式结束你的回复（会被另一个 AI 读取）:

## 工作总结
### 文件变更
- `path/to/file.ts` — [新建/修改] 功能简述

### 设计决策
- 决策: 原因

### 已知局限
- 需要后续处理的事项

### 依赖变更
- 新装了什么包（如果有）
```

**`tee` 会捕获 Gemini 的完整输出（含结构化总结）到文件。** Claude 只读这一个文件就掌握全貌。

### 写完后审核流程

1. **Read tee 输出文件** — Gemini 的工作总结
2. **类型检查** — TypeScript: `npx tsc --noEmit`; 其他语言用对应工具
3. **按文件列表** Read 关键文件审查
4. **Fix 常见问题**: 类型错误、Import 路径、逻辑遗漏
5. **集成** — 更新入口文件等
6. **汇报用户** — Gemini 写了什么、Claude 改了什么

---

## 超时与执行

| 场景 | timeout | 方式 |
|------|---------|------|
| 审查 | 300000 (5min) | 前台等 |
| 写代码 | 600000 (10min) | `run_in_background: true` |
| 大任务 (10+ 文件) | 拆成 2-3 次调用 | 每次 10min 上限 |

## 错误处理

| 错误 | 处理 |
|------|------|
| 超时 | 拆分成更小的子任务重试 |
| 模型 404 | 检查 model ID 是否仍为 `gemini-3.1-pro-preview` |
| 写文件到项目外被拒 | Gemini 只能写项目目录内的文件，调整路径 |
| stderr 报错但有输出 | `2>/dev/null` 已过滤，检查 tee 文件是否有内容 |
| 质量差 | prompt 不够具体；换 Codex 或 Claude 自己做 |

