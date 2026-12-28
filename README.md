# QQChatbot

一个本地运行的简易 QQ 群聊机器人管理端：包括人设、记忆、跑团、小游戏等功能模块。

基于 DeepSeek V4.1 Flash、GLM 5.4 开发。

> 完整中文使用手册见 [README.txt](README.txt)。  
> 当前版本：0.4.1

## 开发说明

本项目在 AI 辅助下开发，代码经过人工测试与审核。使用前请自行评估是否符合你的使用场景。

## 功能

- QQ 官方机器人网关（WebSocket），支持 @ 消息与群内全部消息
- 人设、禁止事项、回复风格、人设锚点和人设自检；自检报告内容可编辑、可删除，支持手动立即自检
- 全局回复设置与按群覆盖，支持提示词/回复/关键词导入导出
- 自动长期记忆与手动整理，最多保留 10 条，按群、按人、按模式隔离
- 群聊监听、主动发起话题、复读与接梗
- 跑团规则包：COC7th、DND5e、妄想症 2e / 25th
- 小游戏：21 点、每日 Boss、文字地牢、钓鱼、每日运势、猜成语
- 插件模式：规则包、代码插件、自定义模式
- 本地管理界面（FastAPI + pywebview），无外部服务依赖
- 点 X 缩到托盘，可设置点 X 直接退出；最小化保留在任务栏

## 环境

- Windows 10 / 11，64 位
- Python 3.11+（开发和打包使用 3.15）

## 直接使用

下载 Release 里的 `QQChatbot-0.4.1-win64.zip`，解压后双击 `QQChatbot.exe`。
第一次启动会生成 `config`、`data`、`logs` 等目录，请不要删除。

## 从源码运行

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\run-dev.ps1
```

## 打包

```powershell
.\build.ps1
```

产物在 `dist\QQChatbot\`。打包脚本会保留 `config`、`data`、`logs`、`runtime`、`profiles`、`plugins` 里的用户数据。

## 数据与安全

- 所有数据都保存在程序目录，不上传第三方服务器
- AppSecret、模型 Key 使用 Windows DPAPI 加密保存在本机
- 管理界面只监听 `127.0.0.1`，接口需要本地会话 Token
- `config/`、`data/`、`logs/`、`runtime/`、`profiles/` 已加入 `.gitignore`，不会进入仓库

## 第三方依赖

主要依赖及许可证见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

需要特别说明：

- `pystray` 使用 LGPL-3.0，发布打包程序时应保留其许可证和源码地址
- `PyInstaller` 使用 GPL-2.0-or-later（含 bootloader 例外）
- WebView2 Runtime 使用系统已安装的微软组件，不随压缩包分发

## 版权与规则包

跑团规则包是对游戏规则的原创实现，只包含机制、字段、数值和简短说明，不包含规则书原文、表格或美术。  
游戏名称、商标和规则书版权归各自权利人所有，本项目与各游戏发行商无关。

## 测试

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s tests
```

## 许可证

- 本项目代码：[MIT](LICENSE)
- 第三方组件：见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
- 跑团规则包中的游戏名称与商标归各自权利人所有
