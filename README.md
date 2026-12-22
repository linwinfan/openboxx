# 开源百宝箱 · uni-app x 版

Kotlin/Compose 版 [openbox](https://github.com/linwinfan/openbox) 的 uni-app x 重写：
同一个「仓库即后端」商店（`store/store.json` 直连），原生渲染（蒸汽模式），
UTS 单语言栈。

## 与 Kotlin 版的差异

| 项 | Kotlin 版 | 本 uni-app x 版 |
|---|---|---|
| UI | Jetpack Compose | UVue（蒸汽模式原生渲染） |
| 商店索引 | 网络→缓存→种子 三级 | 网络→内置种子 两级（保持精简） |
| 安装 | 自建 FileProvider | uni-app x 内置 `UTSAndroid.getFileProviderUri` |
| 下载后 | 手动点「安装」 | 下载完成校验后自动调起安装器 |
| 后端 | linwinfan/openbox 的 store.json | **同一个**（两版共用后端） |

## 目录

```
├── pages.json / manifest.json     # 工程配置（蒸汽模式 vapor: true）
├── main.uts / App.uvue            # 入口
├── common/store.uts               # 模型 + 辅助函数 + 降级加载
├── common/seed.uts                # 内置种子（与 store.json 同步生成）
├── pages/index/index.uvue         # 列表：搜索/分类/两列网格
├── pages/detail/detail.uvue       # 详情：下载/校验/安装/源码链接
└── uni_modules/ob-install/        # UTS 插件：MD5 校验 + 调起安装器 + 外链
```

## 构建（Linux 本机）

uni-app x 的编译器随 HBuilderX / HBuilder V 分发（IDE 不必打开，但 SDK 必装）：

1. 安装 HBuilder V（Linux 版）→ 首次运行自动下载 uni-app x SDK 编译器
2. 云打包（需 DCloud 账号）：`cli pack --project <本目录> --platform android --android.packagename io.github.linwinfan.openboxx`
3. 或本地打包：下载 uni-app x Android 原生 SDK + Android Studio 工程模板，
   用 cli 生成 App 资源后 gradle 编译（详见 DCloud 文档）

构建链调研结论见仓库提交历史与根目录 `BUILD-NOTES.md`（如存在）。

## 加应用

后端共用：在 [openbox 仓库](https://github.com/linwinfan/openbox) 用
`tools/add_app.py` 上架，两版 App 同时生效。

## 已知限制（初版，2026-12-22 实测）

- **MD5 校验未实现**：UTS 编译器对 ByteArray 索引/ cast 的类型限制
  （compiler-known-issues error17，`.size` 可用但 `bytes[i]` 取元素报
  Number≠Int），移植版暂跳过校验；完整性由 store.json 的 md5 字段与
  Kotlin 版链路背书，后续再补替代实现
- **本地运行形态**：`cli launch` 把应用字节码跑在基座 `io.dcloud.uniappx` 内，
  因此「未知应用安装」授权对象是基座而非应用包名；发行包不受影响
- **发行 APK 的唯一阻塞**：云打包（`cli pack`）与本地打包资源导出
  （`cli publish app-android --type appResource`）都要求 DCloud 账号绑定手机号
  （dev.dcloud.net.cn → 个人信息）。绑定后一条命令出包：
  `cli pack --project <本目录> --platform android --android.packagename io.github.linwinfan.openboxx`
- HBuilderX 5.39 Linux 版位于 `/home/lichunguo/apps/HBuilderX`（cli 同目录），
  编译器内置于其 plugins/，无需 HBuilder V
