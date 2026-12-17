# 更新摘要 · Dusklight v1.2.0-cn（Switch 简体中文界面）

| | |
|---|---|
| 上游 | [Alexgg1014 NX Edition](https://github.com/Alexgg1014/The-Legend-of-Zelda-Twilight-Princess-Alek-s-Ultimate-NX-Edition) `v1.2.0`（`9b9c1256`，2026-12-15 发布） |
| 发布 tag | `v1.2.0-cn` |
| 构建 | GitHub Actions `build-switch.yml`，head 见 Release 页面 |
| 产物 | `dusklight-1.2.0-cn.nro`；大小与 SHA256 以同名 `.sha256` 资产为准 |

> 这是上游的个人汉化分支，不是官方版本。只汉化移植层界面，游戏内剧情对话、道具名等原版游戏资源不在范围内。

## 一、本版变化

1. **对齐上游 v1.2.0。** 合并 16 个上游提交、59 个 compare 文件，并更新 Aurora 子模块到 `2a35b6567946f4b625984dd23419799990cbd33f`。
2. **引入 720p60 异步 end-frame 与性能分析改进。** 包括 frame-kind 等待、GPU 分组报告、power probe、渲染工作队列与相关诊断工具；PR #19 已在上游合并。
3. **保留中文汉化层。** 既有整句英文键词典、233 条 `[TOKEN]` 中文词条、程序化 UI 文本修复、三款 HarmonyOS 字体与 aurora 翻译回调均继续保留。
4. **版本标注统一为 `v1.2.0-cn`。** 菜单、NACP、CI artifact、产物文件名与 Release 名称一致。
5. **内置模组包保持可用。** `dev.aleks2.cross_save.dusk` 与上游 v1.2.0 发布包哈希一致；`randomizer.dusk` 沿用既有 Switch 包。

## 二、安装

1. 将 `dusklight-1.2.0-cn.nro` 放到 `sdmc:/switch/dusklight/`。
2. 在 HOME 菜单按住 R 启动任意游戏做 title takeover，再从列表选择本程序；不要从相册或 hbmenu 启动。
3. 默认简体中文，可进设置 → 界面语言 → English 切回英文。存档与设置沿用上游路径。
4. 首次启动的 Preparing shaders 属正常现象，可等待完成或选择 Skip。

## 三、校验与范围

- 构建后校验 NRO0 魔数、`v1.2.0-cn` 版本串、中文词表及两个内置 `.dusk` 包名。
- Release 提供 NRO、同名 `.sha256`、`randomizer.dusk` 与 `dev.aleks2.cross_save.dusk`。
- 本次更新 Switch NRO 产品线；PC AppImage 仍由 `snnh/dusk-cn` 独立维护。
- 未在多种机型与系统环境全面验证；720p60 实际帧率与模组兼容性以真机测试为准。

## 四、已知提示

- 构建日志可能出现 `dev.remiafterdark.coop_mod` 缺少 `uname` 导入的模组兼容提示；不影响本 NRO 生成，但是该模组的潜在兼容风险。
- 上游 v1.2.0 的预编译着色器缓存不随本分支打包，首次启动需在真机生成。
