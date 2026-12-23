# APMI — Azur Promilia Model Importer

《蓝色星原：旅谣》的模型导入器包（APMIv1 INI 框架 + 模组目录），由 [APManager](https://github.com/xiaoyi36c/APManager) 通过内置注入器加载，游戏目录零文件。

> ⚠️ 游戏带有 ACE 反作弊，使用存在封号风险，请自行评估。

## 包结构

| 路径 | 说明 |
| --- | --- |
| `d3dx.ini` | 3DMigoto 配置（引入 `Core\APMI\main.ini` 与 `Mods`） |
| `Core/APMI/` | APMIv1 核心框架 |
| `Core/Debugger/` | 内置调试器（可选，`d3dx.ini` 中取消注释启用） |
| `Mods/` | 模组目录（递归加载，`DISABLED_` 前缀 = 停用） |

## 游戏内快捷键

| 键 | 功能 |
| --- | --- |
| F10 | 重载 APMI 并保存 mod 设置 |
| F11 | 显示/隐藏 mod |
| F12 | 显示/隐藏本指南 |
| 小键盘 0 | 狩猎模式软开关 |
| Ctrl+F12 | 狩猎模式详细指南 |

## 部署

- 默认由 APManager 自动下载并同步，无需手动部署。
- 使用 SSMT4 等外部加载器时，把本目录作为其 3Dmigoto 目录，并在 `d3dx.ini` 的 `[Loader]` 填入游戏完整路径与 `launch_args = -start=azurpromilia_launcher`。

## 来源与许可

fork 自 EFMI（XXMI 生态），运行时引擎为 XXMI Libs 1.3.3（3DMigoto fork）。派生代码遵循 [GPLv3](LICENSE)。
