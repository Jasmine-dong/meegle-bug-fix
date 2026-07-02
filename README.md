# Meegle 修复 Skill

这个 skill 用于读取 Meegle 缺陷工单，定位关联项目，完成代码分析、最小修复和验证，并在使用者确认后提交代码、补充 Meegle 备注、将状态改为 `进行中`。

## 能力范围

- 读取 Meegle issue、task、bug 单和评论。
- 提取工单标题、描述、复现步骤、优先级、当前状态、负责人、附件和关联需求。
- 识别描述或附件中的图片；MCP 图片不可直接访问时，可通过已登录 Chrome 辅助查看。
- 定位项目代码，分析缺陷原因并做最小范围修复。
- 运行项目内可用的验证命令或手动 UI 验证。
- 在使用者确认后提交代码，并向 Meegle 写入修复备注。
- 默认只把 Meegle 状态改为 `进行中`，不自动改为已解决或关闭。

## MCP 配置

Meegle MCP 服务地址：

```text
https://project.larksuite.com/mcp_server/v1
```

示例配置：

```json
{
  "mcpServers": {
    "Meegle": {
      "url": "https://project.larksuite.com/mcp_server/v1",
      "headers": {
        "X-Mcp-Token": "<MEGGLE_MCP_TOKEN>"
      }
    }
  }
}
```

不要把真实 token 写入仓库或 skill 文件。

## 使用方式

重启 Codex 后，可以这样调用：

```text
使用 $meegle-fix 处理这个 Meegle bug：https://project.larksuite.com/<space>/issue/detail/<id>
```

也可以直接给出工单 ID、Meegle 链接或明确的缺陷描述。

## 关键门禁

1. 读取并理解 Meegle 工单。
2. 定位项目和代码。
3. 分析原因并修复代码。
4. 运行验证。
5. 验证通过后，向使用者展示修改文件、代码行数变化、验证结果和拟提交 commit。
6. 使用者明确确认后，才允许提交代码、补充 Meegle 备注和修改 Meegle 状态。

## 提交与备注规范

commit 信息必须包含当前 bug 信息和改动信息。推荐格式：

```text
fix: <Meegle bug 标题或简短问题描述>

Bug: <Meegle 条目标识或链接>
Change: <1-3 句说明核心改动>
Files: <主要修改文件列表>
Validation: <实际运行的验证命令或手动验证场景>
```

Meegle 备注至少包含：

- commit hash 和 commit 标题。
- 修改文件。
- 代码变更行数，例如 `+12 / -4`。
- 修复内容。
- 缺陷原因。
- 验证结果。
- 影响范围。

## 注意事项

- 不要在验证通过前补充成功备注。
- 不要在使用者确认前提交代码或更新 Meegle。
- 不要使用 `git add .` 盲目提交。
- 不要提交与当前缺陷无关的用户改动。
- 默认不推送代码，除非使用者明确要求。
- 默认不把工单改为已解决、完成或关闭。

## 文件说明

- `SKILL.md`：Codex 实际加载的工作流程。
- `agents/openai.yaml`：Codex UI 展示和 MCP 依赖元数据。
- `README.md`：给使用者看的说明文档。
