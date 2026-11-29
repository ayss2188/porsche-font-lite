# porsche 字体工具箱插件 v1.0 更新日志

适用版本：插件 v1.0

> 这是 porsche 子项目第一个独立字体工具箱插件版本。
>
> 4.6.0 之前工具箱和模块代码绑在一起；从 4.6.0 开始，工具箱插件独立更新、独立签名、独立安装，模块只负责校验和挂载。
>
> 插件不是模块，只能在 WebUI 安装，不能在 Root 管理器刷入。

## 一、独立插件

插件包独立于模块：

```text
id: cfs_fontlab_porsche
magic: cfs-fontlab-porsche
arch: arm64
keyid: kb4284ec43397
```

模块只保留：

```text
engine.json
engine.sh
插件校验、安装、状态同步
```

插件代码不再塞进模块包，模块更新不会覆盖插件。

## 二、工具箱功能

插件提供 porsche 子项目需要的检查和生成工具：

```text
字体文件体检
字体信息 / 授权
体积分析
深度表解析
机型适配建议
锁屏时钟配套生成
```

### 字体文件体检

检查：

```text
PS 名
family
子族
空格
中文覆盖
OS/2
表结构
```

### 字体信息 / 授权

查看：

```text
版本
版权
许可证
厂商
设计者
```

### 体积分析

查看各字体表占用空间，定位异常大的表。

### 深度表解析

逐表检查：

```text
偏移
长度
能否解析
```

### 机型适配建议

按中文覆盖、字重、VF 给出建议。

## 三、锁屏时钟

插件负责生成锁屏时钟配套，模块负责挂载。

原理：

```text
读取系统字体配置
→ 找到本机时钟字体族
→ 按目标时钟字体的数字包围盒、度量、advance 生成配套
→ 保留原 family、UPEM、字宽和垂直度量
→ 只裁剪 0-9 和 :
```

支持：

```text
AndroidClock
MiClock
MiClockMono
MitypeClock
Tibetan
Uyghur
```

注意：

```text
不同 ROM 时钟族数量不同
某个目标字体没有数字字形会自动跳过
首次生成需要时间，生成完成后复用
生成失败写 state/logs/clock.log
```

## 四、插件签名

插件包使用 Ed25519 签名：

```text
MANIFEST.sha256
SIGNATURE
单文件签名 trailer
```

安装时校验：

```text
zip 签名
插件 ID / magic
架构
入口文件
plugin.prop
```

伪造、篡改、错架构的插件会被拒绝。

## 五、安装方式

插件只能在 WebUI 安装：

```text
高级设置
→ 字体工具箱
→ 安装插件
→ GitHub 下载 / 本地导入
```

安装流程：

```text
下载插件
→ 校验单文件签名
→ 解压到临时目录
→ 校验 plugin.prop 和入口
→ 复制到 state/engine
→ 写插件状态
→ 刷新 UI
```

## 六、插件更新

检测：

```text
阿里云 engine.json，3 秒超时
→ GitHub 新仓库 engine.json
```

日志：

```text
阿里云 ENGINE-CHANGELOG.md
→ GitHub 新仓库 ENGINE-CHANGELOG.md
```

下载：

```text
只从 GitHub 新仓库下载
```

阿里云不保存插件包 zip，只保存版本信息和更新日志。

## 七、管理器安装保护

插件包不包含：

```text
module.prop
META-INF/
customize.sh
```

Root 管理器刷入时直接拒绝：

```text
Error: specified file not found in archive
```

不会解压，也不会在 `/data/adb/modules_update/` 留下残留。

UI 提示：

```text
只能在 WebUI 安装：
插件包不是模块，禁止在 Root 管理器刷入；
管理器刷入不会释放任何文件。

WebUI only:
This is a plugin, not a module.
Do not flash it in a root manager;
no files will be extracted.
```

## 八、插件和模块分离

插件安装在：

```text
/data/adb/custom_font_lib/state/engine
```

模块包只保留插件元数据和安装/校验逻辑。

分离后的规则：

```text
模块更新不会覆盖插件
插件更新不会回滚模块代码
插件卸载不会删除字体库
插件未安装时，时钟字体开关不可用
```

## 九、已知限制

- 只提供 porsche 子项目需要的字体检查和时钟生成
- 不包含主项目插件的瘦身、字重合并、TTC 打包、格式转换
- 时钟字体依赖系统字体配置，不同 ROM 目标数量不同
- 某些时钟字体本身没有数字，会自动跳过
- 首次生成锁屏时钟配套需要时间，之后复用

## 十、历史记录

### v1.0

- 第一个独立插件版本
- 字体体检、字体信息、体积分析、深度表解析、机型适配建议
- 锁屏时钟配套生成
- Ed25519 签名
- 支持 WebUI 下载和本地导入
- 插件包禁止 Root 管理器安装
- 插件和模块彻底分离

### 4.6.0 之前

- 工具箱随模块内置，没有独立插件版本
- 插件不能单独更新
- 时钟生成和模块代码绑定

---

作者：暗影双生
