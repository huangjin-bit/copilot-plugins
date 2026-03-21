查看安装的plugin: `copilot plugin list`

安装plugin: `copilot plugin install ./plugins/lttatt-ground`

运行agent: 
```bash
copilot --silent --output-format json --agent lttatt-ground/requirements-analyst --prompt "开发一个应用开发需求输入的功能"
```