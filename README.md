查看安装的plugin: `copilot plugin list`

安装plugin: `copilot plugin install ./plugins/requirements-analyst`

运行agent: 
```bash
copilot --silent --output-format json --agent requirements-analyst/requirements-analyst -p "开发一个应用开发需求输入的功能"
```