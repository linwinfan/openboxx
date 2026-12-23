# 开源百宝箱 · uni-app x 版（openboxx）

Kotlin/Compose 版 [openbox](https://github.com/linwinfan/openbox) 的 uni-app x 重写。
**代码不入库**：本仓库仅托管发行 APK（GitHub Releases），源码保留在本地。

- 商店后端：共用 linwinfan/openbox 的 `store/store.json`（仓库即后端）
- 构建：HBuilderX 5.39 Linux 云打包（蒸汽模式，公共证书）
- 下载：**永久链接**（始终指向最新版）：
  <https://github.com/linwinfan/openboxx/releases/latest/download/openboxx.apk>
  或 API：`https://api.github.com/repos/linwinfan/openboxx/releases/latest`

## 发版约定（保证 latest 永远有效）

1. 云打包出包后，资产**固定命名 `openboxx.apk`**（不带版本号）：
   `gh release create vX.Y.Z -R linwinfan/openboxx --title ... --notes ... openboxx.apk`
   （同名覆盖用 `gh release upload vX.Y.Z openboxx.apk --clobber`）
2. GitHub 自动把最新非 prerelease 标记为 Latest；`releases/latest/download/openboxx.apk`
   即永久指向它的下载链接
3. 旧版本仍保留在各自 tag 的 release 里（历史资产可带版本名备查）

安装：下载 APK 侧载即可（arm64-v8a / x86_64）。
