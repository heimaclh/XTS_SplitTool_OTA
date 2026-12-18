# XTS SplitTool · KaihongOS 更新日志

## v1.15.0 (2026-12-18)

- 新增原生「检查更新」页面与 OTA 服务：
  - 从 GitCode OTA 仓库 `kaihongos/latest.json` 获取版本清单（支持自定义/镜像更新源）；
  - 对比 `versionName` / `versionCode`，展示更新说明、发布时间、大小与 SHA-256；
  - 下载 x86_64 + ARM64 统一 HAP，校验大小与 SHA-256；
  - 通过系统保存选择器保存安装包到本机目录（普通签名 HAP 不做系统级静默安装）。
- 原生 ArkTS/ArkUI 离线报告工作台：报告库、报告浏览、拆测生成、合并、5 项一致性校验、结果分析、XLSX/CSV 导出、20 项 parity 自检。
- 统一 HAP 同时支持 x86_64 与 ARM64，无 WebView、无内嵌 Python、无原生 `.so`。
