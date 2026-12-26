# TokeyZz Dalamud 自定义插件库

这是一个聚合型 Dalamud 插件安装源。以后新增或更新任何自研/二开插件，只需修改本仓库的 `repo.json` 即可自动推送更新给所有订阅用户。

## 一键安装源地址（Custom Plugin Repository）

```
https://raw.githubusercontent.com/TokeyZz/DalamudPlugins/main/repo.json
```

### 使用方法
1. 游戏内输入 `/xlsettings`，打开 **实验性（Experimental）** 标签页；
2. 在 **自定义插件库（Custom Plugin Repositories）** 中粘贴上面的地址并点击 `+` 添加，然后点击保存；
3. 输入 `/xlplugins` 打开插件安装器，搜索 **Pulsar(EXTRA)** 或 **SubGuard** 直接点击安装即可（若此前安装过原版 Pulsar，请先卸载原版）。

---

## 收录插件

| 插件名称 | 版本 | 说明 | 源码仓库 |
| :--- | :--- | :--- | :--- |
| **Pulsar(EXTRA)** | `1.5.1.0` | 32-bit 浮点 Hi-Fi 实时内录（最高 510 kbps / 30 秒静音休眠）+ 全新工作室级 UI 与 4 款封面取色无边框悬浮控制条（支持 GPose 自动隐藏 & 收听条常驻）+ 3D 实时歌词投影 + Cloudflare 官方今日额度显示 + HTTP/SOCKS5 代理 + 切耳机自动跟随 + 简体中文（[含免费 Cloudflare 中继自建教程与源码](https://github.com/TokeyZz/Pulsar#自建免费-cloudflare-workers-中继部署教程含完整源码)） | [TokeyZz/Pulsar](https://github.com/TokeyZz/Pulsar) |
| **SubGuard (潜水艇自动管家)** | `1.0.0.0` | 部队潜水艇全自动托管：游玩常驻归航提醒（副本自动暂隐）+ 一键回工房联动 Lifestream/AutoRetainer 自动收艇修艇 + 国服青磷水确认框自动点「是」+ 实时配置体检 + 配套低占用桌面端 `SubGuardManager.exe`（不抢焦点离线弹窗、定时冷启动、离线一键修复插件配置） | [TokeyZz/SubGuard](https://github.com/TokeyZz/SubGuard) |

## 以后如何添加新插件或发新版本

1. 在对应插件仓库发布 GitHub Release 并上传 `插件名.zip`；
2. 编辑本仓库的 `repo.json`：
   - **更新现有插件**：修改 `AssemblyVersion`、`DownloadLinkInstall`、`DownloadLinkUpdate`、`DownloadLinkTesting`、`Changelog` 和 `LastUpdate`；
   - **新增其他插件**：在 `repo.json` 最外层的 `[ ... ]` 数组中追加一个新的插件 JSON 对象即可。
3. 提交并推送到 `main` 分支，Dalamud 刷新后即可自动检测到新版本或新插件。
