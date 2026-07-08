## GitHub Copilot

### marketplace
- 查看 marketplace: `copilot plugin marketplace list`
- 安装 marketplace: `copilot plugin marketplace add 781574155/copilot-plugins`
- 卸载 marketplace: `copilot plugin marketplace remove lttatt-plugins`

### plugin
- 查看 plugin: `copilot plugin list`
- 安装 plugin: `copilot plugin install lttatt-ground@lttatt-plugins`
- 卸载 plugin: `copilot plugin uninstall lttatt-ground`

### 运行 agent
```bash
copilot --silent --output-format json --agent lttatt-ground/requirements-analyst --prompt "开发一个查看组件构建历史的功能。组件构建对应jenkins的构建，jenkins构建是一个多分支流水线。jenkins会把构建信息推送过来。每个构建历史项有分支名称，事件，状态等参数"
```

## Codex

当前仓库也支持 Codex plugin。Codex 支持只包含 Kun 平台 MCP 相关 skill：

- `qsyy-kun`：通过当前环境中的 Kun MCP 创建 Kun 工作项或任务项。

### marketplace
- 查看 marketplace: `codex plugin marketplace list`
- 安装 marketplace: `codex plugin marketplace add 781574155/copilot-plugins`
- 更新 marketplace: `codex plugin marketplace upgrade lttatt-plugins`
- 卸载 marketplace: `codex plugin marketplace remove lttatt-plugins`

### plugin
- 查看 plugin: `codex plugin list`
- 安装 plugin: `codex plugin add lttatt-ground@lttatt-plugins`
- 卸载 plugin: `codex plugin remove lttatt-ground`

### Kun MCP 示例

```text
通过 Kun MCP 给 drama-react 创建一个工作项：登录失败时错误提示不明确，需要优化。
```
