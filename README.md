## marketplace
- 查看marketplace: `copilot plugin marketplace list`
- 安装marketplace: `copilot plugin marketplace add 781574155/copilot-plugins`
- 卸载marketplace: `copilot plugin marketplace remove lttatt-plugins`

## plugin
- 查看plugin: `copilot plugin list`
- 安装plugin: `copilot plugin install lttatt-ground@lttatt-plugins`
- 卸载plugin: `copilot plugin uninstall lttatt-ground`

## 运行agent
```bash
copilot --silent --output-format json --agent lttatt-ground/requirements-analyst --prompt "开发一个查看组件构建历史的功能。组件构建对应jenkins的构建，jenkins构建是一个多分支流水线。jenkins会把构建信息推送过来。每个构建历史项有分支名称，事件，状态等参数"
```

```bash
copilot --silent --output-format json --agent lttatt-ground/implementation-planner --prompt "开发一个查看组件构建历史的功能。组件构建对应jenkins的构建，jenkins构建是一个多分支流水线。jenkins会把构建信息推送过来。每个构建历史项有分支名称，事件，状态等参数"
```
