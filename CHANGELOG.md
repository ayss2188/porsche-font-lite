# 保时捷字体 v4.7.5

## 版本

- 模块版本：`v4.7.5`（versionCode `470500`）。
- 本版汇总 v4.7.4 之后的更新，包含 FontBridge Hook、FontBridge Native（Zygisk）、字体更新、完整报告、开机保护 / 救援、KernelSU 提示和界面改动。
- 保留保时捷三套内置配色、单配色包、字体包、时钟字体插件、lite 包和四种变体更新通道。

## FontBridge Hook 1.1

### 它是什么，能干什么

FontBridge Hook 是一个通过 LSPosed 加载的应用内字体替换组件。它不修改 APK，也不替换系统字体文件，而是在目标 App 的 Java 字体加载流程里接管 Typeface 的创建，让 App 内置的 GoogleSans、ProductSans 等字体改用用户选择的字体。

传统字体模块一般只能挂载 `system/fonts` 等系统字体文件，对 App 自己打包在 APK 里的字体通常无能为力；Hook 解决的就是这一类应用内字体。它适合那些系统字体已经换了、但 App 内部仍然用自己字体的场景。

### 本次更新

- 新增扫描和接管：
  - `androidx.core.content.res.ResourcesCompat.getFont`
  - `Typeface.Builder`
  - `Typeface.CustomFallbackBuilder.build`
  - `FontFamily.Builder.build`
- 正常替换流程补齐 `ResourcesCompat` 和 `CustomFallbackBuilder` 的接管，不再只依赖旧的 Typeface 入口。
- 移除 Hook 内置的 WebViewHooks，应用内字体和网页字体不再由 Hook 重复处理。
- 保留旧版 wxalite 文件备份恢复清理，升级后不会留下旧的备份文件。
- 模块发布包不内置 Hook APK；Hook 安装和更新只能选择本地 ZIP，或从阿里云 / GitHub 下载 ZIP，安装前会校验包签名。
- 修复 Hook 状态脚本读取失败，导致界面显示“当前版本读取失败 / LSPosed 检测中”的问题。
- Hook 在线安装每次从 `hook.json` 实时获取版本和下载地址，更新判断优先比较 `versionCode`。
- Hook 进入界面、切回前台时会自动检测更新；网络不可用时读取随包附带的 `HOOK-META.json` 兜底。

### X、Telegram 等应用

X、Telegram 这类应用会把字体打包在应用内部，并走比普通 `Typeface.create` 更隐蔽的加载路径。以前常规字体模块很难直接替换它们的应用内字体，本版新增 `ResourcesCompat`、`CustomFallbackBuilder` 和 `FontFamily` 路径后，这类应用可以正常扫描并尝试接管。

这类覆盖在通用字体模块里并不常见，可以说是本次更新里比较有代表性的一项改进；但是否属于“第一个做到”难以用公开资料严格证明，所以这里只说明实际能力和适用范围。

## FontBridge Native（Zygisk）

### 它是什么

FontBridge Native 是一个通过 Zygisk 注入到 App 进程里的原生组件，是 FontBridge 的可选搭配组件。

它和 FontBridge Hook 的分工不同：

```text
Hook：应用内 Java 字体替换
Native：进程级系统字体文件重定向，以及 WebView / XWeb 调试支持
```

Hook 只能处理走 Java Typeface 的字体；有些 App 会直接读取系统字体文件，或者使用原生渲染流程，这时需要 Native 在进程里拦截文件打开操作，把系统字体文件重定向到用户选择的字体。两者同时安装时是增强模式，只安装 Hook 时是基础模式。

### 能做什么

- 系统字体文件重定向：在目标 App 进程里接管字体文件读取，让直接读取系统字体文件的应用也使用用户字体。
- 强制开启 WebView debugging，并尽力开启 XWeb debugging，为网页字体处理提供调试基础。
- 不处理 Flutter 专用字体、Skyline 字体测量或旧版 wxalite 文件替换，这些适配线已经移除，Native 保持精简。

### 为什么需要 Zygisk

Native 是 Zygisk 模块，必须由 Zygisk 注入：

- Magisk：可以开启 Magisk 内置的 Zygisk；也可以使用 Zygisk Next / ReZygisk。
- KernelSU / APatch：没有内置 Zygisk，需要另外安装 Zygisk Next 或 ReZygisk 之类的 Zygisk 提供者。
- 只装本模块、没有启用的 Zygisk 提供者时，Native 不会注入，但 Hook 仍可独立工作。

模块发布包不内置 `zygisk/`、Native 运行文件和安装包；只有用户在界面里选择本地 ZIP 或在线 ZIP 安装 Native 后，才会把 Native 写入模块。安装 Native 后，如果 Magisk 的 Zygisk 未开启，Magisk 会提示“此模块暂停加载”；只想要 Hook 时不安装 Native 即可，也可以之后在界面里执行“卸载 Native”，重启后会移除 `zygisk/` 和 Native 文件。

### 本次更新

- 新增 FontBridge Native（Zygisk）组件：提供系统字体文件重定向、WebView / XWeb debugging 和 CDP 网页字体接管；支持本地 ZIP、阿里云 OSS、GitHub 安装、更新检测和卸载，Hook + Native 同时就绪后进入增强模式。
- Native 精简为系统字体文件重定向和 WebView / XWeb debugging，WebView debugging 通过 Native + JNI 尽早强制开启。
- 移除 AAssetManager、Skyline / TxtMeasure、Flutter / wxalite、FreeType、libmmskia、inline Hook 等旧适配线，移除 Hook 独立 Native 的加载方式，统一由 Zygisk 组件管理。
- 模块发布包不内置 `zygisk/`、Native 运行文件和安装包；Native 只能通过界面本地 ZIP 或线上 ZIP 安装，安装前校验包签名。
- Native 在线更新检测和更新日志接入阿里云；下载支持阿里云 OSS / GitHub；进入界面自动检测一次最新版本，检测结果会保留，不被后续状态刷新覆盖成“未检查”；当前版本不低于线上版本时，“安装 / 更新”按钮直接打开本地 ZIP 选择器，不再弹出三选一窗口。
- Native 在线安装每次从 `native.json` 实时获取版本和下载地址；更新判断优先比较 `versionCode`；“最新版本”可更新时使用强调色；安装完成后“当前版本”立即显示新版本（待重启），重启后按实际挂载版本刷新。
- 模块更新会保留已安装的 Native；卸载 Native 时写入清理标记，重启后移除 `zygisk/` 和相关运行文件，并兼容旧的独立 `fontbridge_native` 模块。
- Native v1.1（versionCode 10003）只对已开启适配的应用启用字体文件重定向：开机时将适配状态为已开启（`fontbridge_allow` 且无 `fontbridge_off`）的应用写入 Native 名单，配置固定为 `all=0`；没有勾选应用或当前没有活动字体时不启用 Native 字体 Hook，勾选 / 取消勾选后需重启生效。
- Firefox / Firefox Beta / Fenix / Focus / Klar / Fennec / Tor Browser / Waterfox 等 Gecko 浏览器：WebView 接管开启且应用位于接管名单中时，启用 Native 系统字体重定向，不依赖字体 Hook 名单或 LSPosed Hook。
- WebView / XWeb 的全局接管开关切换时同步写入模块的 `system/etc/fontbridge_native.conf`，`post-fs-data.sh` 在管理器挂载前提前同步配置，重启一次即可生效。
- WebUI 接管列表以模块启动时的实际生效配置为基线：保存勾选变化后，列表顶部和底部持续显示“重启后生效”，刷新或重新打开页面仍保留待重启状态；未重启前改回启动时的配置并保存，提示自动消失。
- “Zygisk 增强”按 Hook 和 Native 是否都已安装并处于就绪状态判断：两者都就绪显示“增强模式”，只装 Hook 时显示“基础模式”。
- Native 不向 child zygote、`webview_zygote`、`app_zygote` 等预 fork 进程启用字体 Hook 或启动刷新线程；WebView / XWeb debugging 只在目标应用进程中按名单启用，避免预 fork 进程崩溃导致浏览器和 KSU WebUI 白屏 / 打不开。
- 界面增加 Zygisk / Zygisk Next 状态检测；缺少 Zygisk 提供者时 Native 不会注入，Hook 仍可独立工作。
- Native 服务会识别当前字体模块的 `active_font` 与适配状态，Native ZIP 重装和模块更新时会保留对应配置；Native 已安装但服务未启动时，界面会刷新 `font_hook` 状态。

## WebUI 替换 / 应用适配

- 新增「WebUI 替换」功能：支持官方 / 社区替换列表、同步、建议、提示和全局接管；列表接口、提示字段和资源配置统一。
- Hook 社区适配列表与 WebUI 替换列表支持管理端给应用设置提示文案，有标记的应用卡片内会显示提示；WebUI 列表官方 / 社区 / 本地 / 默认不替换分组支持展开收起，分组小字提示随列表一起收起。
- 应用字体扫描新增识别 `Typeface.Builder(AssetManager, "fonts/xxx.ttf")` 和 `createFromAsset` 的 APK 内字体路径，修复 Telegram 等应用扫描结果被误判为“没有可用的 Java 字体入口”的问题。
- WebUI 官方替换列表按钮改为「建议」；说明书补充 Hook / Native（Zygisk）详解与更新说明。
- Google 兼容作用域规则：Play 商店和 Play 服务都勾选可直接开启；只勾选 Play 服务不允许开启；只勾选 Play 商店提示可能不完整并允许强开；两者都不勾选不允许开启。
- Hook 社区适配列表与 WebUI 替换列表按线上 `updatedAt` 时间戳自动判断：每次进入列表只读取轻量时间信息，线上比本地新才同步；未变化不再重复下载完整列表。WebUI 时间默认读阿里云，读取失败时才回退 Worker/R2；完整同步仍保留双源取较新。
- 修复 WebUI 列表“建议”按钮点击范围异常：列表行由 `<label>` 改为普通容器，点击按钮以外的行区域不再触发“建议”；“下架”“上传”等按钮的同类误触也一并修复。

## 字体更新

- 修复 `P`、`J` 等大写拉丁字对粘在一起：拉丁 kerning 原本从 Noto Sans KR 采集，韩文字体里的 `J` 带很大的左探针，`P+J`、`F+J`、`T+J` 的字距分别是 −165 / −156 / −143，照搬到本字体后 `P` 的右缘直接压到 `J` 上。现在改用 Noto Sans（拉丁版）重新采集，这三组负字距归零；`A+V`（−11 → −40）、`T+o`（−64 → −70）、`L+T`（−132 → −20）等拉丁字对也按新来源校正；kern 字对由 778 对（44 个左字形）调整为 322 对，只替换原 lookup，特性与脚本挂载保持不变。
- `❗`（U+2757）、`‼`（U+203C）、`❕`（U+2755）、`❓`（U+2753）、`❔`（U+2754）、`⁉`（U+2049）六个 emoji 标点改为字体自带矢量字形：这些码位以前由系统彩色位图 emoji 渲染，小字号容易糊成一块；现在从 Noto Emoji 单色版取轮廓，由 2048 缩放到字体的 1000 upem，字宽统一 1000、图形居中，并按本字体的 150 / 330 / 700 三档字重映射。因此它们和普通 `？`、`！` 一样清晰，字重也会跟随 `wght` 轴变化。烈焰版为这六个字形增加红色图层（COLR 8 → 14），基础版和一点红保持正文色；代价是这六个字符不再由系统彩色 emoji 渲染。
- 更新为 fonts-v10 字体素材。

## 时钟字体生成修复

- 时钟字体生成不再给单个目标套固定的 180 秒超时，界面也不再按 120 秒轮询后直接判超时；改为读取后台任务状态，并检测生成进程是否仍在运行。进程还在跑就继续等待，只有生成进程真正结束或状态变为 `stage=error` 才提示失败，时钟字体较多、生成较慢时不会再被误判成超时。
- 后台生成增加单任务锁，快速连续切换或重复触发时不会同时启动多份生成；生成结果区分成功和失败，有目标失败时写入 `stage=error` 和失败数量，不再把失败也标成完成。

## KernelSU 默认卸载模块提示

这一项单独说明，因为它不是字体替换失败，而是 KernelSU 的一个设置会让普通 App 看不到模块挂载：

- KernelSU 开启“默认卸载模块”（默认非 root profile 的 `.allowlist` 中 `$` 记录的 `umount_modules`）后，模块挂载可能只对 root 应用可见，普通 App 仍然看到系统字体。
- 常见表现是：桌面、设置里的字体已经变了，但普通 App 还是系统字体；只有在 KernelSU 管理器或已授权 root 的 App 里能看到模块。
- 本版在主界面检测到这个状态时会弹窗提示，并说明原因和影响。
- 可以直接点“关闭并重启”，模块会通过 KernelSU 的模块配置接口关闭默认配置里的该选项，不改内核级开关。
- 也可以先点“稍后”；勾选“不再提示”后，本机不会再重复弹出。
- 检测只读默认非 root profile 的 `umount_modules`，不参考 `kernel_umount`（内核级卸载开关）；内核级开关开启或关闭都不会再导致误报，完整报告中只作记录。

## 完整报告

### 新增内容

完整报告新增第 24 节“开机救援 / 启动时间线”，并补充以下排查信息：

- `.booting`、`rescued`、`rescue_count`、`rescue_stopped`
- `disable`、`remove`、`update` 状态
- `active_font`、`pending_font`
- `last_selection`、`last_good`
- 救援备份目录、`rescue/info`、备份文件数量和文件清单
- `boot_events.log` 中与 `finish`、`timeout`、`rescue` 有关的关键行
- `mount.log`、`ttc.log`、`cdp.log` 和 logs 分类日志
- Hook 状态文件、Native 状态文件、Native 环境文件、Native 配置
- `FontBridgeNative`、`WebView / XWeb`、`LSPosed`、`Zygisk` 相关 logcat 摘要

诊断报告头部新增 Root 管理器卸载开关状态：分别显示“默认卸载模块”和“卸载模块（内核级）”；默认卸载模块开启时直接提示可能导致普通 App 字体不生效，内核级开关只作记录、不参与该提示判断。

### 改变了什么

- 以前只看到“无字体”时，报告不一定能还原是哪次启动触发了救援；现在能直接看到上一个 boot_id、是否写入了 finish、是否超时、有没有救援备份。
- 插件相关日志统一集中到插件 / 日志区域，CDP 日志和 logs 分类日志也会带上路径或大小说明。
- 日志太大时会显示最后若干行并标注截断，不会把整份报告拖到无法生成。
- 报告构建标记更新为 `2026-12-31.1`，方便确认用户拿到的是新版报告。

## 开机保护 / 救援

这次救援机制保持“一次开机未完成就触发救援”的安全策略：

- 发现上次开机未完成时，不直接删除字体文件：把上次应用的字体文件、挂载文件和 payload 移到隔离备份目录 `/data/adb/custom_font_lib/state/rescue/`，备份包含 `files/`、`manager/`、`payload/`、`slots.applied`、`slots.map`、`slots.boot.map`、`payload.mode` 和 `info`。字体库里的用户字体、内置字体与配色文件保持不动。
- 救援后会清空当前槽位计划，`pending_font=none`、`active_font=none`，下一次开机不会加载坏字体；`last_good` 保留。
- 备份不会自动恢复，也不会在下次开机自动加载；恢复必须由用户明确操作，避免同一个坏字体再次造成卡开机。
- 旧的救援备份改为轮转保留，不直接删除；payload 复制失败时不删除源文件。
- 布局回滚只撤销布局标记，不删除用户字体、内置配色、时钟、备份数据或救援目录。
- 修复连续失败计数过早清零：只有 `boot_completed=1` 且 `active_font` 不是 `none` 时才清 `rescue_count`。
- 修复 600 秒等待超时的 fail-open：只有在 `boot_completed=1` 时才写 `finish`，超时改为写 `timeout boot_completed=0`。
- `post-fs-data` 判断上次开机成功时，现在要求匹配 `finish boot_completed=1`。
- `live.sh status` 增加救援提示和备份位置。

感谢 **Menghua-ovo** 在问题反馈中提出并整理的开机救援分析，包括用移动备份替代硬删除、连续失败计数清零时机以及 600 秒超时判断三个方向。本次改进在这些建议的基础上完成，并结合保时捷字体的字体库、布局回滚与内置字体机制落地。

## 界面

- “界面自定义”从高级设置中移出，放到主界面“高级设置”和“关于与更多”之间。
- 高级设置不再显示“界面自定义”，入口描述同步去掉该词。
- Hook 拆分为入口区和更新区，可分别隐藏，并连带隐藏对应分割线。
- Native 拆分为入口区和更新区，可分别隐藏，并连带隐藏对应分割线。
- 字体工具箱拆分为入口区和更新区，可分别隐藏，并连带隐藏对应分割线。
- WebUI 替换入口可单独隐藏，隐藏时对应分割线一起隐藏。
- Hook / Native 的卸载入口归入口区：隐藏入口时卸载一起隐藏，更新区继续显示。
- 字体工具箱的卸载按钮放在更新区，不在“打开字体工具箱”入口下方；隐藏入口区时更新区仍显示卸载按钮。
- 原有“隐藏模块更新”“隐藏字体包更新”“隐藏 Google 兼容”“隐藏应用字体适配”“隐藏使用说明”等开关继续保留，设置可随界面配置一起导出 / 导入。
- 更新时按明确名单清理开发测试图片，以及超过 60 分钟的 `porsche-font-full.zip.tmp.*` 临时包；只按明确名单和模式清理，不广删 `/data/local/tmp` 里的用户文件。

## 更新与下载

- 所有界面内在线更新 / 下载统一为四级备用下载链（curl 优先；失败后依次尝试 Root 管理器自带 busybox 的 wget、系统 wget、toybox wget），覆盖 Hook、Native（Zygisk）在线安装、时钟插件更新、字体包 GitHub 下载和字体工具箱插件更新；模块自身更新原本已使用同一套回退链。
- 字体工具箱插件从最新 `engine.json` 取地址；模块自身更新和字体包更新继续使用各自的元数据地址。
- Native、Hook、字体工具箱插件的更新判断统一改为优先比较 `versionCode`：版本名不变也可以识别更高 versionCode 的更新包；旧版没有记录 versionCode 的 Native 会按版本名兼容判断，并在同版本名出现新 versionCode 时提示一次更新；字体包继续按 versionCode 判断。
- 修复模块更新检查首次打开界面时误报“检查失败”：启动时旧版检查（`update.sh bgcheck`）和界面新版检查同时在跑，旧检查失败后会把已经查到的“最新版本”覆盖成“检查失败”；现在启动时只保留新版检查，自动检查失败会重试一次，检查失败时底部提示同步显示“检查失败，点「检查更新」重试”。手动点「检查更新」也走同一套逻辑。
- 修复字体包更新本地重打包耗时过长、偶发卡在“正在本地打包完整模块…”的问题：重打包不再复制旧的内置字体，校验后的新字体会直接移入临时模块；打包过程会显示进度；后台打包与安装均改为可检测进程状态的独立任务，界面不再被管理器安装阻塞，并防止重复点击或页面刷新时并发启动多个打包/安装任务；重写 ZIP 头与中央目录的字节写入方式，去掉打包时每个字段多次创建子进程的开销，95% 后的收尾阶段明显加快；打包脚本改为批量预取文件大小和 CRC，减少逐文件进程创建，界面会显示打包各阶段耗时；重打包直接复用已验签字体包内已压缩的字体数据，只追加模块文件并生成新的目录，不再解压、重写 190MB 字体，输出模块包也保持压缩体积。模块版本保持不变，字体包版本仍为 v1.3 / 13000。

## 卸载清理

- 卸载清理补齐：Native / CDP 的临时脚本、状态、暂存和下载文件、CDP 进程，以及 Native 写入 Firefox 的 `user.js` 配置现在都会随模块卸载一起清理；同时补清字体库引擎缓存、GMS 克隆和诊断临时文件。

## 其他改进

- 修复 WebUI 全局替换开关的确认弹窗、建议 / 纠正按钮弹窗被 WebUI 面板盖住：弹窗层级提升到面板之上。
- 修复 WebUI 全局替换开关整行可点、点击时整块跳动：只有“已开启 / 已关闭”按钮响应点击，说明区域不再触发按压动画。
- 修复“关于与更多”入口小字缺少“捐赠”；捐赠列表显示每条捐赠的备注。
- 修复原有页面初始化在无批量按钮 / 旧 `checkBtn` 环境下中断的问题，避免刷新流程提前结束。
- 字体库卡片第二行保留字体大小和当前 / 待生效状态，不再显示语言覆盖、可变 / 字重、同族字重数量。
- Hook / Native 更新日志按各自来源读取：Hook 读取 `fontbridge/HOOK-CHANGELOG.md`（缺失时回退直接读文件），Native 走 Native 线上日志页；日志标题正确显示。
- 修复“字体更新日志”本地内容不完整：包内 `fontpack-changelog.md` 之前仍停在 v1.1，现在与 `FONT-CHANGELOG.md` 同步为 v1.3，包含 v1.3 / v1.2 / v1.1 三版；界面读取本地字体日志时优先读 `FONT-CHANGELOG.md`，lite 包只有 `fontpack-changelog.md` 时回退读取它，内容已同步。

# 保时捷字体 v4.7.4

## 适配荣耀 MagicOS

- 完成 Honor MagicOS 静态字体适配，主中文四号 `HONORSansVFCN / TC / Normal / Italic` 正常纳入替换范围。
- 静态字体采用完整 `fonts.xml` / `font_fallback.xml` 配置替换，映射 `sans-serif`、`zh-Hans`、`ChineseBigSize` 到 Honor 目标文件，不是只换单个字体文件。
- 目标配置去掉 `supportedAxes` 和 `<axis>`，让静态字形按静态配置读取。
- 窄体、窄斜体、Arabic 一并做静态化处理，统一映射到 CN / TC 目标。
- `HnFont`、Emoji / 符号使用 `sym` 角色，保持图标和符号字体稳定。
- 自带挂载 bind 配置；管理器 / 混合挂载写进模块 `system/etc`，两种方式都覆盖。
- 覆盖安装按当前保护名单重判 `device.list` 角色；`protect.list` 指纹进入计划缓存。
- 额外支持 `$LIB/<id>.ttf`、`$LIB/builtin_<id>.ttf`、`$BUILTINDIR/<id>.ttf` 三种内置字体路径。
- 静态字体配置目录统一到 `conf/`；旧版 `honor/` 在升级时自动迁移模板、已生成配置和计划路径。
- 只在 Honor 生效，不影响其它 ROM。

## 修复切换无字体与软重启

- 修复选择「无字体」时被“计划异常缩小”保护误拦：`pending_font` 已写 `none`，但 `slots.map` / `slots.applied` 仍是旧计划。
- `sel=none` 强制提交空计划，并清空 stage、`slots.map`、`slots.applied`。
- 开机 `pending_font=none` 时清空 `slots.map` / `slots.applied` / `slots.boot.map`，重启后不再显示旧槽位数。
- 待生效无字体显示「重启后恢复系统默认」，不再显示「差 N 个待重启生效」。
- 当前已是无字体时，显示「已替换槽位 0（系统默认）」「实际挂载：无需挂载」「实际生效：无需核对（系统默认）」。
- 当前无字体时时钟行隐藏；待生效无字体时显示「重启后关闭」，不再显示「重启后 8/8」。
- 从无字体切回字体时，正确显示「当前挂载 0 / 新计划 N 个 · 重启后生效」，不再一直停在“无需核对”。
- 无字体时不再显示「计划已更新，重启后变 N 个」的旧计划横幅。
- 移除「变回原字体（免重启）」按钮。
- 无字体统一禁止软重启：自带挂载、管理器挂载、混合挂载都提示必须完整重启；`live.sh` 也加了硬拦截。
- 免重启区域文案明确：免重启只适合换字体；切回无字体必须完整重启一次。
- 覆盖安装同步 `conf/` 新路径；旧 `honor/` 迁移后再删除，避免旧计划指向不存在的配置。

## 首次开机 / 覆盖安装

- 修复管理器 / 混合挂载残留 `skip_mount` 导致第一次开机系统字体不生效的问题。
- 安装管理器模式时删除 `skip_mount`，`post-fs-data` 再兜底。
- lite 包只更新模块代码，不覆盖字体包。

# 保时捷字体 v4.7.3 更新日志

## 字体更新

- 修复：国旗显示成字母、彩色图标变成线稿。
- 原因：字体一旦收录 emoji 字符，排版引擎就会在本字体里找到字形，不再回退到系统的彩色 emoji 字体。
- 国旗（🇨🇳 等）由两个「区域指示符」拼成，依赖 emoji 字体的连字规则；本字体提供了这两个字母，引擎读完即止，渲染成 CN、US。
- 各类彩色图标（☎ ✋ ❤ 😀 ⭐ ✅）同理，被本字体的单色轮廓顶替。
- 更新为 fonts-v9 字体素材：不再收录 emoji 字符，系统可正常回退彩色 emoji，字形数 64,780。

## 版本

- 模块 v4.7.3 / 470300
- 字体包 v1.2 / 12000

---

# 保时捷字体 v4.7.2 更新日志

## UI / 交互

### 「关于与更多」整体重做

- 顶部改为品牌 Hero：
  - 应用图标
  - 「保时捷字体模块」
  - 「Android 系统字体替换模块」
  - 右上角版本胶囊
- 新增开发者卡片：
  - 头像
  - 昵称「暗影双生」
  - `@ayss2188`
  - 点击进入开发者主页
- 「设备与版本」统一为状态列表：
  - 系统版本
  - 应用版本
  - Xposed 框架
  - 设备型号
- 项目、反馈与建议、支持三个分组重新排列：
  - GitHub
  - 酷安
  - 版本与下载
  - GitHub Issues
  - 文字建议
  - 日志 / 上报
  - 支持开发
  - 捐赠列表
  - 使用教程
  - 相关资源

### 首页与导航

- 首页入口重新分组，减少重复入口。
- 日志 / 上报、使用说明等入口收进「关于与更多」，首页只保留主功能入口。
- 卡片、分割线、入口顺序统一整理。
- 高级设置入口改为整行开关样式，和上下区块的分割线联动。
- 首页底部版本号、构建号恢复显示。
- 深色 / 浅色模式和壁纸背景下的文字、卡片、按钮对比度统一。

## 上报通道

- 上报改为 **OSS 直传**，不再依赖 FC 默认公网入口。
- 以下入口全部切到 OSS 直传：
  - 链接自检
  - 一键上报 / 快速报告
  - 完整报告
  - 抓取崩溃日志
  - 纯文字建议
- 报告保存到：
  - `oss://cfs-reports-q2188366745/reports/`
- 上传成功后仍显示报告编号。
- Cloudflare R2 通道保留，可继续作为备用线路。

---

# 保时捷字体 v4.7.0 更新日志

适用范围：v4.6.0 → v4.7.0（完整包 / lite 包同步）

## 一、Google Play 商店字体兼容

- 普通字体模块负责系统字体槽位，Google 兼容负责 GMS 字体提供器，FontBridge Hook 在 Play 商店进程内接管字体读取。
- Hook 接管 `Typeface.create`、`FontsContract`、`ContentResolver.query`、`Typeface.Builder`、`Resources.getFont` 等入口。
- 运行中替换 Typeface 静态字段。
- 模块把当前字体同步到目标应用私有目录，Hook 从应用进程读取，不直接跨 SELinux 读模块目录。
- 使用 NotoSansCJK 作为 CJK fallback，避免 Play 商店中文缺字。
- Google 兼容增加安全检查：
  - 未安装 Hook 时不允许开启；
  - 未启用 LSPosed 或未勾选 Play 商店 / Google Play 服务时拦截；
  - Hook 或 LSPosed 状态不完整时自动关闭兼容，避免 Play 商店停用 provider 后空白。
- 卸载 Hook 时自动关闭 Google 兼容。
- 开启/关闭 Google 兼容都会强制结束 GMS、Play 商店、Chrome、Gmail、Maps、Gemini、Google 搜索等字体消费者，避免后台进程继续使用旧字体。
- 不再限制“同一开机最多清 4 次、间隔 60 秒”，反复开关也会每次都清进程。

## 二、FontBridge Hook

- 模块不内置 FontBridge APK，Hook 通过 ZIP 安装/更新。
- FontBridge 卡片显示当前版本、最新版本、LSPosed 状态。
- 支持检测更新、查看更新日志、安装/更新、打开 LSPosed、卸载 FontBridge。
- 安装来源：
  - 本地 ZIP 选择器；
  - 阿里云 OSS；
  - GitHub Release。
- 已是最新版本时不再打开 OSS/GitHub，直接打开本地 ZIP 选择器。
- ZIP 安装流程：解压到临时目录、查找 APK、`pm install -r`、清理临时目录。
- 安装完成后提示重启生效，并清除旧状态。
- 检测 LSPosed 增加“检测中…”反馈，两个入口都使用异步检测，不再点了没反应。
- 状态支持：未安装、未启用、未勾选 Play/GMS、已就绪、读取失败。
- 打开 LSPosed 兼容不同 manager 包名、主用户/分身用户、secret code、manager.apk 自动安装等兜底。

## 三、应用字体适配

- 分类顺序固定为：官方适配、社区适配、本地适配、未适配。下架和移除都归本地适配。
- 同一应用只显示在一个分类中。
- 未适配应用先检测 LSPosed，未勾选目标 App 时提示并可直接打开 LSPosed。
- 扫描按钮改成动态按钮：开始扫描时自动打开目标 App，扫描中显示完成扫描。
- 扫描结果为空时明确说明“该应用暂不支持字体 Hook 注入”，不再静默保存。
- 显示应用真实名称和图标。
- 适配列表支持展开/收起。
- 搜索：
  - 输入时只更新列表，不重建搜索框；
  - 120ms 防抖，输入法不会自动收起。
- 图标：
  - 首次后台生成 160×160 PNG；
  - 固定目录缓存；
  - 只按当前可见行加载，展开、搜索时继续补；
  - 不再一次读取 6MB base64。
- 社区适配：
  - 首次没有本地清单时自动同步一次；
  - 之后只读本地缓存，手动点“同步社区列表”才刷新；
  - 上传成功后自动同步并迁移到社区；
  - 上传失败保持本地；
  - 同步时把线上已存在的本地配置迁移到 `profiles/`；
  - manifest 增加 WebView / 本地文件兜底，退出再进不会丢。
- 官方适配只保留使用建议，不显示投票计数。
- 投票改为一设备一票，可改票；改票删除旧票再写入新票。
- 管理端新增：
  - 社区配置 / 官方配置 / 已下架 / 用户反馈；
  - 提升官方、降级社区、下架、取消下架、移除；
  - 官方/社区转换时清空旧投票；
  - 本机应用名和图标显示。

## 四、下架与移除

- 下架：
  - 从线上 manifest 移除；
  - 本地配置从 `profiles/` 回到 `local/`；
  - 本地仍可使用，但隐藏上传社区按钮；
  - 取消下架并同步后恢复。
- 移除：
  - 线上记录移除；
  - 本地配置回到 `local/`；
  - 上传按钮保留，可重新上传。
- 同步时清理线上已删除/已下架的失效 profiles，避免“幽灵社区适配”。

## 五、字体切换与进程重启

- 修复切换字体重启后 FontBridge Hook 仍使用旧字体：
  - 开机先把 `pending_font` 确认为 `active_font`，再同步 Hook；
  - 同步优先读取 `pending_font`；
  - 切换字体成功后立即同步 `fontbridge.ttf`，不再只等开机。
- 同步范围扩展到所有带 `fontbridge_allow` / `fontbridge_profile.conf` 的应用。
- 字体切换后强制结束已适配应用，下次打开重新读取新字体。
- Google 兼容开启/关闭同样强制结束相关进程。

## 六、图标与性能

- 图标 160×160 PNG 本地缓存，固定目录读取。
- 只读当前可见应用图标，不再整文件加载。
- 搜索、展开、显示系统应用时继续补图标。
- 进入页面立即读取状态，不再等字体列表全部加载完。
- FontBridge 检测合并为一次 shell 调用，减少卡顿。
- Google 兼容状态进页面先读本地缓存，不再卡在“正在读取文件列表…”。

## 七、卸载清理

- 卸载模块时清理：
  - `/data/adb/custom_font_lib`；
  - `adapt/`、`local/`、`profiles/`、`icons/`、`manifest.json`；
  - 模块自己的 `webroot/icons`。
- 卸载模块时同时卸载 FontBridge Hook APK 并清除应用数据。
- 如果还有其他保时捷字体变体在使用，保留共享字体库，避免误删另一个模块的数据。

## 八、升级说明

1. 从 v4.6.0 / v4.6.0.1 升级到 v4.7.0，完整包和 lite 包均可。
2. 升级后建议重启一次，让 Hook 同步和服务生效。
3. 第一次进入应用字体适配页会同步一次社区清单。
4. 使用 Google 兼容前：
   - 先安装 FontBridge Hook；
   - 在 LSPosed 启用 FontBridge；
   - 勾选 Play 商店和 Google Play 服务；
   - 回模块点“检测 LSPosed”，确认已就绪。
5. 第三方应用适配需要在 LSPosed 勾选目标 App，再开始扫描。
6. 切换字体后已适配应用会被强制结束，重新打开即可使用新字体。

## 九、已知限制

- Google 兼容依赖 FontBridge Hook 和 LSPosed；没有 Hook 只能提示，不能替换 Google 应用字体。
- Flutter / native 自绘字体不在 Hook 覆盖范围内。
- Gemini 等 Google 应用可能因为字体兼容出现异常，可关闭兼容并重启应用。
- Hook 安装/更新后，系统进程、GMS、Play 商店建议重启手机或强制停止后再生效。
- 社区上传/投票需要访问 Workers，网络不通时需要 VPN。

---

# 历史更新

- v4.6.0：字体库目录重构、内置字体、锁屏时钟、lite 更新和签名云字体包。
- v4.6.0.1：修复插件安装状态误判、精简提示文案、更新线路。
- v4.7.0：Google Play 字体兼容、FontBridge Hook、应用字体适配社区、投票、下架、图标缓存和切换后进程重启。
