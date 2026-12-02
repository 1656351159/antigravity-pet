# Antigravity Pet（个人定制增强版）

![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-blue?style=flat-square)

> 放在 Windows 桌面上的轻量级 Antigravity 桌宠：不用切进反重力就能独立点开设置，双击桌宠即可快速切换「打开 / 最小化」反重力，默认角色也能自由删除。

<p align="center">
  <img src="assets/hero-showcase.gif" alt="Antigravity Pet 主界面预览" width="860" />
</p>

## 功能一览

### 1. 独立程序打开设置，不再依赖反重力面板
支持 `--settings` 启动参数与桌面独立快捷方式，点开即弹出独立设置窗口（优先调用 Chrome App 模式并自动跳过被系统拦截的 Edge）。自定义宠物和默认内置宠物都支持悬停 `×` 一键删除，界面清爽不臃肿。

<p align="center">
  <img src="docs/screenshots/02-standalone-settings.jpg" alt="独立设置窗口与角色管理" width="480" />
</p>

### 2. 双击桌宠：一键打开 / 最小化反重力
双击桌面上的宠物本体，反重力在最前时直接最小化，已最小化或被遮挡时立刻拉起并回到当前对话，单手高频切换窗口非常顺手。

<p align="center">
  <img src="docs/screenshots/01-pet-desktop.jpg" alt="桌面宠物实拍" width="380" />
</p>

### 3. 实时状态气泡，点击可靠唤回反重力
后台运行工具或任务完成时，桌宠头顶会弹出实时状态气泡；修复了原版无法唤起最小化窗口的问题，点开气泡稳定拉起反重力并定位到对应会话。

<p align="center">
  <img src="demo/live-awareness.gif" alt="实时状态气泡演示" width="860" />
</p>

## 快速使用

```powershell
# 1. 编译并启动桌宠（Windows）
.\build.ps1 -Launch

# 2. 直接弹出独立设置窗口（可做成桌面快捷方式）
.\app\AntigravityPet.exe --settings
```

---

<details>
<summary>更多说明（改动清单 / 构建细节 / 致谢与协议）</summary>

- **相对原版的核心改动**：
  - 新增 `--settings` 启动参数与 `/control` `settings` 指令，支持桌面快捷方式直接打开独立设置窗口。
  - 独立设置浏览器优先选择 `chrome.exe`，自动检测并跳过被 Windows IFEO 拦截的 `msedge.exe`，同时为本地回环请求禁用系统代理干扰。
  - 修复点击消息气泡打不开最小化 Antigravity 的问题（最小化窗口不再按尺寸过滤，并增加 `SW_RESTORE` + `AttachThreadInput` + 置顶恢复兜底）。
  - 双击桌宠改为智能切换「打开 / 最小化」Antigravity 窗口。
  - 宠物库支持删除默认内置角色（自动保留至少 1 个角色并在删除当前皮肤时无缝切换）。
- **运行环境**：Windows 10 / 11（内置 `.NET Framework 4.x` `csc.exe` 编译）+ Node.js 18+（独立设置服务与钩子桥接）。
- **上游致谢**：Based on [Wlaeg/antigravity-pet](https://github.com/Wlaeg/antigravity-pet) (MIT)
- **License**：MIT（详见 [LICENSE](LICENSE)）

</details>
