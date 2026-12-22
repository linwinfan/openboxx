# ob-install

开源百宝箱 uni-app x 版配套 UTS 插件（仅 Android）：

- `installApk({ path, md5 })`：可选 MD5 校验后，经 uni-app x 内置 FileProvider
  生成 content:// URI，调起系统安装器
- `openUrl(url)`：系统浏览器打开外链（源码仓库 / 应用主页）

权限 `REQUEST_INSTALL_PACKAGES` 由本插件的 AndroidManifest.xml 自动合并声明。
