# XTS SplitTool · KaihongOS OTA

KaihongOS（OpenHarmony API 23）原生 HAP 的更新源目录。

## 最新版本

- 版本：`1.17.4`（`versionCode 1170004`）
- 发布日期：`2026-12-30`
- 安装包：`XTS_SplitTool_KaihongOS_v1.17.4.hap`（55,087,373 字节，SHA-256 `f8288092c30a65a3a184c65b8f231355fabe182db0bd58a7489c8a70040624c5`）
- 默认客户端清单（内网）：`http://10.71.1.61/kaihongos/latest.json`
- GitHub Pages 备用：`https://heimaclh.github.io/XTS_SplitTool_OTA/kaihongos/latest.json`
- GitHub Raw 备用：`https://raw.githubusercontent.com/heimaclh/XTS_SplitTool_OTA/main/kaihongos/latest.json`
- GitCode 备用：`https://api.gitcode.com/api/v5/repos/m0_74311562/XTS_SplitTool_OTA/raw/kaihongos/latest.json?ref=main`

## 下载源优先级

1. 公司内网 `http://10.71.1.61/kaihongos/XTS_SplitTool_KaihongOS_v1.17.4.hap`
2. GitHub Release `https://github.com/heimaclh/XTS_SplitTool_OTA/releases/download/kaihongos-v1.17.4/XTS_SplitTool_KaihongOS_v1.17.4.hap`
3. GitHub Pages `https://heimaclh.github.io/XTS_SplitTool_OTA/kaihongos/XTS_SplitTool_KaihongOS_v1.17.4.hap`
4. GitHub Raw `https://raw.githubusercontent.com/heimaclh/XTS_SplitTool_OTA/main/kaihongos/XTS_SplitTool_KaihongOS_v1.17.4.hap`
5. GitCode OTA 清单（GitCode 仓库仅保留清单与说明，不存放大包，避免配额耗尽）

## 客户端行为

- 打开“检查更新”自动检查清单，5 分钟内复用缓存；检查失败时回退上次结果并提示；
- 支持清单 `urls` / `mirrors` 多源与相对地址，按顺序回退；429/403/404/超时/持续低速自动切换下一源；
- 流式下载到应用沙箱并实时显示百分比与字节进度，下载完成后校验大小与 SHA-256；
- 普通签名 HAP 不申请系统级安装权限，不会像 Windows 一样静默覆盖安装；校验通过后保存安装包，由系统/应用市场完成升级。

## 更新说明

1.17.4：【新增】OTA 检查更新改为打开页面自动检查，与 Windows 控制台体验对齐；支持当前/最新版本对比卡片、更新说明与“检查→下载→校验→保存安装”步骤条。；【新增】OTA 下载改为流式写盘并实时显示下载百分比、已下载/总大小；下载源限流(429)、403/404、超时或持续低于 64KB/s 时自动切换备用源。；【新增】OTA 检查支持 5 分钟缓存与失败时回退上次结果，支持清单 `urls`/`mirrors` 多源与相对地址解析，并提供 429 友好提示。；【调整】默认 OTA 更新源切换为公司内网 `http://10.71.1.61/kaihongos/latest.json`，依次回退 GitHub Pages、GitHub Raw 与 GitCode。；【调整】发布当前版本 1.17.4 至内网 OTA、GitHub 与 GitCode 清单，不再停留在 1.15.0。；【调整】升级后 What's New 按上次运行版本汇总跨版本更新说明，关闭后持久化确认状态。；【版本说明】上游同步基线：Windows XTS_SplitTool v1.21.0（仅作同步记录，不作为本应用版本号）。；【版本说明】本版本内嵌后端、脚本与原生界面均使用 KaihongOS 独立版本号 1.17.4。；【版本说明】KaihongOS 普通签名 HAP 不申请系统级安装权限，无法像 Windows 一样静默覆盖安装；下载校验后保存安装包并通过系统/应用市场升级。。
