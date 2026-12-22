# XTS SplitTool · KaihongOS OTA

KaihongOS（OpenHarmony API 23）原生 HAP 的更新源目录。

- 客户端清单：`kaihongos/latest.json`
- 更新源 URL：`https://api.gitcode.com/api/v5/repos/m0_74311562/XTS_SplitTool_OTA/raw/kaihongos/latest.json?ref=main`
- 当前包：`XTS_SplitTool_KaihongOS_v1.15.0.hap`（49,952,811 字节，versionCode 1150001，SHA-256 `40c807a6bc52a804a99262450f5a7c3973e5906ed93c5e7487e33c2680c6e6bb`；x86_64 + arm64-v8a 双 ABI 原生库；原生 ArkUI + NAPI 内嵌 CPython 执行运行时）
- 客户端行为：检查更新 → 下载 HAP → 校验大小与 SHA-256 → 保存到用户选择目录；
  普通签名 HAP 不申请系统级安装权限，不会静默覆盖安装，请通过系统安装器/应用市场完成升级。

正式上架后建议优先通过开鸿应用市场更新；本目录用于测试/侧载/自托管更新源。
