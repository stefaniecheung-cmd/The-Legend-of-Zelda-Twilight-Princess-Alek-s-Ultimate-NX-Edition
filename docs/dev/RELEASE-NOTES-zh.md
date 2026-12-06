# 更新摘要 · Dusklight v1.1.6-cn（Switch 简体中文界面）

| | |
|---|---|
| 上游 | [Alexgg1014/The-Legend-of-Zelda-Twilight-Princess-Alek-s-Ultimate-NX-Edition](https://github.com/Alexgg1014/The-Legend-of-Zelda-Twilight-Princess-Alek-s-Ultimate-NX-Edition) `main`，基线版本 **1.1.6**（合并上游 tag `v1.1.6`） |
| 发布 tag | `v1.1.6-cn`（annotated tag，指向发布时的 `main`） |
| 产物 | `dusklight-1.1.6-cn.nro`，108,146,313 字节（103.2 MiB） |
| SHA256 | `cae0e82bed960c647f6bd89f8944edfda6a8a07809b69153958ea2dac7d3d862`（见 Release 资产旁 `.sha256` 文件） |
| 构建 | GitHub Actions `build-switch.yml` run `47640393275`，head `04cdbec1` |

> 这是上游的个人汉化分支，不是官方版本。只汉化**移植层界面**，游戏内剧情对话、道具名等原版游戏资源不在范围内。

---

## 一、这一版做了什么

1. **对齐上游 1.1.4 / 1.1.5 / 1.1.6 的模组兼容修复。** 三次上游发布全部是运行时/模组 ABI 层面的修复，没有改动任何 i18n 文件：
   - **1.1.4**：Twilit Essentials 3.1.3、Crests of Courage 1.10.1、Majora's Mask、Midna's Lament 可加载；向模组导出环境变量，五个被编译器折叠进其它函数的 Twilit hook 目标恢复为真实函数。
   - **1.1.5**：Twilit Essentials 3.1.5 可加载；导出 `cbrt`/`cbrtf` 与 C++ 流的数值读写符号，恢复设置 hook；Twili Mirror Shield and Great Fairy Sword 1.0.2 需要 `pthread_mutex_trylock`，已提供。
   - **1.1.6**：Twilit Essentials 3.2.1 可完整加载；新增 `getpid` / `kill` 导出，恢复屏幕裁切 pass、存档菜单数据写入与保存、地图声音标志等被折叠的 hook 目标。上游目录检测：2026-12-03 时 89 个模组中 83 个通过检查。
2. **保留并延续此前的汉化管线。** 整句英文键词典 + `[TOKEN]` 词条（`ci/i18n/tokens.json`，233 条全部有中文）+ aurora 的 `TranslateString` 回调；2026-11-20 的程序化 UI 文本修复（`fix/i18n-text-content`）与三批补齐译文都在 `main` 中，中文界面词条 `On`/`Off`/`Auto`/`Custom` 的中文值已同步进 `zh-cn.xml`。
3. **版本标注统一为 `v1.1.6-cn`**：CMake 的 `DUSK_APP_VERSION_OVERRIDE`（菜单与 NACP）、CI artifact 名、产物文件名、README 与本文档。
4. **内置模组包未变**：`randomizer.dusk` 与 `dev.aleks2.cross_save.dusk` 与上游发布包逐字节一致，无需替换。

## 二、汉化方案：不动一处 UI 调用点

RmlUi 渲染每个字符串时会调用 `SystemInterface::TranslateString`，aurora 图形层实现了这个接口但一直原样返回。在那一层挂一个全局回调即可覆盖全部界面文字：

```
RmlUi 渲染文本 → TranslateString → 拿整句英文查 res/i18n/zh-cn.xml
                                 → 查到就换，查不到原样返回英文
                                 → 含 [TOKEN] 时按裸 token 名查同一本词典
```

- 键就是**英文原文整句**，精确匹配（另支持 `标题\n详情` 的首行匹配）。
- 查不到只回落英文，不会空白、不会崩；上游改文案或加新界面也不会编译失败，**不会与上游代码冲突**——这正是三次上游合并都没有触碰 i18n 文件的原因。
- aurora 侧的 `TranslateString` override 由 `ci/patches/aurora-translate-callback.py` 在 CMake 配置期自动注入。
- 引擎做了 XML 实体解码，含 `&`、`'` 的词条也能命中。

### 覆盖率（v1.1.6-cn）

| 口径 | 数量 |
|---|---|
| 抽取到的源串 / `zh-cn.xml` 整句条目 | 1805 |
| `[TOKEN]` 词条（`ci/i18n/tokens.json`，en/zh-cn 各一份） | 233，**全部有中文** |
| 整句中真正换成中文（值 ≠ 键） | **1529（84.7%）** |
| 保持英文的整句 | 276 |

整句 + token 合计：**1762 / 2038（86.5%）**。276 条整句保持英文，逐条审过、理由见 `ci/i18n/not-translated.txt`（协议字段名、运行时拼接片段、加载器日志诊断、RML 模板抽取碎片、英文专名）；按文本节点复核，真实界面文案已全部有中文。

## 三、改动清单（相对 v1.1.3-cn）

| 类别 | 文件 |
|---|---|
| 上游同步 | 合并 `v1.1.4` + `v1.1.5` + `v1.1.6`（16 个文件，主要是 `elf_runtime_policy.cpp`、`mod_abi_pinned.txt`、`elf_audit.py` 与各 hook 目标函数） |
| 版本号 | `.github/workflows/build-switch.yml`（`-DDUSK_APP_VERSION_OVERRIDE=/artifact 名/产物名 = v1.1.6-cn`）、README 中文说明块 |
| 文档 | 本摘要、`docs/dev/i18n-zh.md`（覆盖率与变更记录） |

i18n 词表与翻译代码本次**未改动**——上游三次发布均未触碰 i18n 文件。

## 四、安装与校验

### NRO 本体

1. 把 `dusklight-1.1.6-cn.nro` 放到 **`sdmc:/switch/dusklight/`**（不是 `/switch/` 根下）。游戏盘镜像放同目录或 `sdmc:/switch/dusklight/discs/`。
2. **在 HOME 菜单按住 R 启动任意游戏做 title takeover**，从列表里选本程序。**不要从相册 / hbmenu 启动**——applet 模式内存不足，程序会打印提示后直接退出（上游 `docs/user/install.md`）。
3. 默认就是简体中文；想回英文进设置 → 界面语言 → English。存档与设置沿用上游路径，替换 NRO 不会丢。
4. 首次启动会显示 **Preparing shaders**，属正常现象，可以等它跑完或点 Skip。

### 两个内置模组：两条路，效果相同

Release 的 Assets 里除了 NRO，还单独提供 `randomizer.dusk`（6,483,388 字节，SHA256 `4ed58071…`）与 `dev.aleks2.cross_save.dusk`（2,574,119 字节，SHA256 `dd9fa48c…`），与上游发布的原包逐字节一致。

| | 做法 | 适用 |
|---|---|---|
| A（开箱即用） | 什么都不做，两个包已由 `ALEKS2_BUNDLED_MOD_PACKAGES` 打进 `romfs:/res/mods/` | 新装、或愿意重新下载 NRO |
| B（更快） | 把两个 `.dusk` 拷到 **`sdmc:/switch/dusklight/mods/`** 后重启，无需重下 NRO | 已经装了旧 NRO、或想要更小体积的 NRO |

两点注意：

- 卡上若还留着 beta 期的旧 `randomizer.dusk`，先删掉；旧包会挡住新包。
- 若模组显示 refused / 未激活，进设置 → 诊断 → **Native Mods (H37)** 把模式设为 **Execute**（全新安装默认即为 Execute）。

产物校验：菜单串 `v1.1.6-cn`、NACP `1.1.6-cn`、NRO0 魔数；RomFS 内含两个内置 `.dusk`、i18n 词表（en/zh-cn 各 2038 条目）、中文字体与中文词条。

## 五、已知限制

- **只汉化移植层 UI，不含游戏本体文本。** 剧情对话、道具名、游戏内菜单文字来自原版资源。
- **首次启动要自己编译着色器。** 本分支不打上游的预编译缓存（它们必须在真机上为确切的驱动采集），首次预热数分钟，界面有进度和 Skip。
- **未在真机全面验证。** 编译期与包内容已校验，中文断行、字体渲染、首次预热的实际表现待测。
- 276 条整句保持英文，全部逐条审过、有意为之，原因见 `ci/i18n/not-translated.txt`。
- 词表与英文原文强耦合：上游改写某句提示时，那句会静默回落英文。每次同步上游后跑一次 `tools/extract-ui-strings.py` 重新比对，并跑 `tools/check_i18n_tokens.py` 核对 token 词条。
- 仅面向 Switch；PC 版（AppImage）是另一条线。

## 六、维护与对齐上游

完整流程见 **[i18n-zh.md](i18n-zh.md)**。简要步骤：

```bash
git remote add upstream https://github.com/Alexgg1014/The-Legend-of-Zelda-Twilight-Princess-Alek-s-Ultimate-NX-Edition.git
git fetch upstream main && git merge upstream/v<新版本>
python tools/extract-ui-strings.py          # 找新出现的英文串
python tools/build-i18n.py ci/i18n/source-strings.json ci/i18n/zh-cn.json res/i18n
python tools/check_i18n_tokens.py           # 核对 [TOKEN] 词条
```

上游升版本时，把 workflow 里的 `-DDUSK_APP_VERSION_OVERRIDE=v1.1.6-cn`、产物名与 artifact 名一起改成新版本；同时核对新 Release 的两个 `.dusk` 是否有更新。别用 PC 版包顶替 `randomizer.dusk`，Switch 包里的 `lib/switch-arm64/mod.so` 是必需的。

## 七、为什么比上游 Release 的 NRO 小

上游 v1.1.6 的 `dusklight.nro` 是约 178,993,653 字节（170.7 MiB），本分支约 103 MiB。**不是编译裁剪，也不是压缩差异**，而是上游在发布时额外传入了四个不在 git 里的二进制：

| 文件 | 大小 | 本分支 |
|---|---:|---|
| `initial_dawn_cache.db` | 71.5 MiB | 不打（留给真机生成） |
| `initial_dksh_cache.bin` | 13.6 MiB | 不打（留给真机生成） |
| `res/mods/randomizer.dusk` | 6.2 MiB | **已打进** |
| `res/mods/dev.aleks2.cross_save.dusk` | 2.5 MiB | **已打进** |

本分支则多出三款 HarmonyOS 中文字体、四份 i18n 词表与少量模组资源。

## 八、提交链（v1.1.6-cn）

| 提交 | 内容 |
|---|---|
| `652af97` | 合并上游 v1.1.3（含 v1.1.2） |
| `6ad63b2` | token 词条回收、build-i18n 并入 token、抽取工具 `\xNN` 修复、6 条新译文、词表重建 |
| `75104ef6` / `5f0a3b7e` | `fix/i18n-text-content`：程序化 UI 文本改走 `i18n::tr()`，合并进 `main` |
| `cd4ef0e0` | 补齐遗漏译文、修正抽取工具过滤规则（本机构建替换主包） |
| `697f894a` | 合并上游 v1.1.4 + v1.1.5 模组兼容修复 |
| `7c8bb916` | 版本号标注推进到 v1.1.5-cn |
| `c382e1c2` | 合并上游 v1.1.6 模组兼容修复 |
| `df5e7c2f` | 版本号标注推进到 v1.1.6-cn |
| 文档提交 | 修正 CI artifact/产物文件名、README、本摘要与 i18n 指南 |

---

代码与词表公开，欢迎提 issue 指正译文。
