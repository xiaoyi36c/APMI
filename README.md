# APMI — Azur Promilia Model Importer

《蓝色星原：旅谣》的模型导入器包（APMIv1 INI 框架 + 模组目录），由 APManager 通过内置注入器加载，游戏目录零文件。

> ⚠️ 游戏带有 ACE 反作弊，使用存在封号风险，请自行评估。

## 包结构

| 路径 | 说明 |
| --- | --- |
| `d3dx.ini` | 3DMigoto 配置（引入 `Core\APMI\main.ini` 与 `Mods`） |
| `Core/APMI/` | APMIv1 核心框架 |
| `Core/Debugger/` | 内置调试器（可选，`d3dx.ini` 中取消注释启用） |
| `Mods/` | 模组目录（递归加载，`DISABLED_` 前缀 = 停用） |
