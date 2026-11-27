# APMI — Azur Promilia Model Importer

《蓝色星原：旅谣》（Azur Promilia）的模型导入器包：APMIv1 INI 框架 + 模组目录，
由 **APManager**（配套模组管理器）通过内置原生注入器加载，游戏目录零文件。

> ⚠️ 游戏带有 ACE 反作弊，使用存在封号风险，请自行评估。

## 包结构

```
d3dx.ini         3DMigoto 配置（include = Core\APMI\main.ini，include_recursive = Mods）
Core/APMI/       APMIv1 核心框架（模组注册 API / 骨骼合并 / ShapeKeys / 通知文案）
Core/Debugger/   调试器（可选，d3dx.ini 中取消注释启用）
Mods/            模组目录（递归加载，DISABLED_ 前缀 = 停用）
```

## 游戏内快捷键

| 键 | 功能 |
| --- | --- |
| F10 | 重载 APMI 并保存 mod 设置 |
| F11 | 显示/隐藏 mod |
| F12 | 显示/隐藏本指南 |
| 小键盘 0 | 狩猎模式软开关 |
| Ctrl+F12 | 狩猎模式详细指南 |

## 部署

本包由 APManager 随包分发并同步到工作目录
（`%APPDATA%/APManager/Loader`），无需手动部署。
与 SSMT4 等外部加载器共用时，把整个目录作为其 3Dmigoto 目录，
并在其 d3dx.ini 的 `[Loader]` 段填入游戏完整路径与
`launch_args = -start=azurpromilia_launcher`。

## 来源与许可

框架 fork 自 EFMI（终末地 Model Importer，XXMI 生态）并完成自有化改名
（`namespace = APMIv1`）。运行时引擎 `d3d11.dll` 为 XXMI Libs 1.3.3
（3DMigoto fork 编译版，需 ≥1.3.3 才支持框架的 `SnapshotInitialTextures`、
`ps->srv_*` 特性）。派生代码遵循 [GPLv3](LICENSE)。
