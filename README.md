

查看marketplace: `copilot plugin marketplace list`
安装marketplace: `copilot plugin marketplace add .`
卸载marketplace: `copilot plugin marketplace remove lttatt-plugins`

查看plugin: `copilot plugin list`
安装plugin: `copilot plugin install ./plugins/lttatt-ground`
安装plugin: `copilot plugin install lttatt-ground@lttatt-plugins`
卸载plugin: `copilot plugin uninstall lttatt-ground`

运行agent: 
```bash
copilot --silent --output-format json --agent lttatt-ground/requirements-analyst --prompt "开发一个应用开发需求输入的功能"
```