# porsche 字体包 v1.0 更新日志

适用版本：字体包 v1.0

> 这是 porsche 子项目第一个独立字体包版本。
>
> 在 4.6.0 之前，三套内置字体是跟着完整模块一起发的；从 4.6.0 开始，字体包和模块代码拆开维护，字体包可以单独更新、单独回滚，不需要重新刷整个模块。
>
> 字体包不是模块，只能在 WebUI 安装，不能在 Root 管理器刷入。

## 一、字体内容

v1.0 包含三套保时捷配色字体：

```text
718 素装版（无色版）
911 经典版（一点红）
GT3 赛道版（烈焰版）
```

三套字体覆盖：

```text
中文
英文
数字
常用符号
韩文
```

字体包安装后，模块的字体库会得到三套完整字体文件：

```text
/data/adb/custom_font_lib/fonts/builtin_none.ttf
/data/adb/custom_font_lib/fonts/builtin_colon.ttf
/data/adb/custom_font_lib/fonts/builtin_flair.ttf
```

字体选择、字体切换、主题字体和锁屏时钟逻辑仍然由模块负责，字体包只负责提供字体文件。

## 二、字体包结构

字体包是一个签名 zip，包含：

```text
font.prop
MANIFEST.sha256
SIGNATURE
builtin/none.ttf
builtin/colon.ttf
builtin/flair.ttf
FONT-CHANGELOG.md
```

其中：

```text
font.prop       版本、变体、字体名、最低模块版本
MANIFEST.sha256 每个字体文件的 SHA-256
SIGNATURE       Ed25519 签名
builtin/*.ttf   三套字体
```

字体包只允许包含清单里的文件，用户自己往 zip 里塞字体会被拒绝。

## 三、签名与安全

字体包使用 porsche 子项目独立的 Ed25519 密钥签名：

```text
keyid: kb4284ec43397
```

安装时校验：

```text
字体包 zip 签名
MANIFEST.sha256
每个字体文件的 SHA-256
字体包变体
最低模块版本
```

任何一项不符都会拒绝安装，不会出现“安装到一半才发现字体被换过”的情况。

## 四、安装流程

字体包只能在 WebUI 安装：

```text
高级设置
→ 字体工具箱 / 字体包
→ 安装字体
→ GitHub 下载 / 本地导入
```

安装过程：

```text
下载字体包
→ 校验单文件签名
→ 解压到临时目录
→ 校验字体清单和字体签名
→ 读取当前模块目录
→ 用当前模块代码 + 新字体在本地重新打包完整模块
→ 交给 Root 管理器安装
```

这样做的好处：

```text
不会运行时替换系统字体
不会出现字体包是新的、模块脚本是旧的
安装失败不会破坏当前字体
不需要为了换字体重启两次
```

## 五、本地导入

支持从本地选择签名 zip：

```text
安装字体
→ 本地安装
→ 选择字体包 zip
```

本地导入的字体包会保留，不会被线上更新清理。

## 六、回滚

支持安装旧版本的签名字体包：

```text
下载旧版本字体包
→ 本地导入
→ 校验签名
→ 安装
```

旧版字体包仍然需要签名有效，不能使用修改过的 zip。

## 七、字体缓存

字体包更新或回滚后，会清理：

```text
TTC 缓存
锁屏时钟配套
计划缓存
字体派生缓存
```

用户字体、壁纸、设置和字体选择不受影响。

## 八、字体包管理器安装保护

字体包不包含：

```text
module.prop
META-INF/
customize.sh
```

Root 管理器刷入时会直接拒绝：

```text
Error: specified file not found in archive
```

不会解压，也不会在 `/data/adb/modules_update/` 留下文件。

UI 提示：

```text
只能在 WebUI 安装：
字体包不是模块，禁止在 Root 管理器刷入；
管理器刷入不会释放任何文件。

WebUI only:
This is a font pack, not a module.
Do not flash it in a root manager;
no files will be extracted.
```

## 九、更新检测

字体包更新检测：

```text
阿里云 font.json，3 秒超时
→ GitHub 新仓库 font-multi.json
```

更新日志：

```text
阿里云 FONT-CHANGELOG.md
→ GitHub 新仓库 FONT-CHANGELOG.md
```

字体包下载只走 GitHub：

```text
ayss2188/porsche-font-lite
```

阿里云不保存字体包 zip，只保存版本信息和更新日志。

## 十、历史记录

### v1.0

- 第一个独立字体包版本
- 三套保时捷配色字体
- 单文件签名 zip
- 本地重新打包完整模块
- 支持 GitHub 下载和本地导入
- 支持旧版本签名包回滚
- 字体包更新/回滚清理 TTC、时钟、计划缓存
- 字体包禁止在 Root 管理器安装

### 4.6.0 之前

- 字体随完整模块内置，没有独立字体包版本
- 字体更新必须重新刷完整模块
- 没有单独的字体包回滚能力

---

作者：暗影双生
