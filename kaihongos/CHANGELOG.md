# XTS SplitTool · KaihongOS 更新日志

## v1.15.0 (2026-12-22，build 1150001，原生前端重构版)

- 原生 ArkUI 前端对齐原版网页控制台：
  - 网页风格侧边栏（总览 / 流程 1~8 / 数据）、深海/浅色/纸感三主题动态切换、首轮报告使用方式弹窗、环境检查向导、首页 Dashboard、全量测试/拆测/执行/收集/合并/校验/分析/报告浏览全部页面由内嵌后端 `/api/*` 驱动。
  - 首页 Dashboard：首轮报告候选扫描/选择/导入 XML/校验、三路径实时校验与派生路径、XTS 环境状态卡、一键全流程（从零初始全量配置/已报告共享路径、单机/双设备、提取范围、群组/复制/全量底稿/清除断点、六项启动条件）、流程步骤图（含并行执行与运行中高亮）、结果数据条、任务列表与实时日志。
- 前端细节补齐：
  - 分析页新增结果分布环形图、模块问题分布 Top 16 堆叠条形图、suite 筛选、用例耗时列与模块汇总占比条。
  - 全量测试/首页 PCS 选项改由 `/api/pcs/options` 动态加载，支持 5.x/6.x/7.x 版本、标准/小型/轻量系统、对应设备形态与测试分类联动。
  - 任务列表显示步骤进度（x/y）与开始时间，支持删除已结束任务记录（`DELETE /api/jobs/<id>`，带确认弹窗）。
  - 收集页删除/归档零散报告、执行页终止任务/清除断点、全量测试终止任务等危险操作全部增加确认弹窗。
  - 拆测页新增剪贴板复制（CRLF）、首轮报告候选列表选择与本地 XML 导入。
  - 报告浏览页新增每条原始报告的 suites / 失败 / 阻塞即时统计与表头。
  - 新增 OTA 更新后 What's New 弹窗：优先读取 `/api/update/whats-new`，并在 KaihongOS 手动安装升级场景按本地版本/build 变更展示更新说明并持久化确认状态。
- 执行与验证：
  - QEMU USB 直通 + 应用内自启动 hdc server（不依赖 Linux host hdc server、Windows 或 Node 代理）；单模块 `HatsBindTest` 5/5；HATS 最小集 167 模块/1573 用例：1530 passed / 28 failed / 15 ignored / 0 blocked / 0 unavailable（失败：`HatsRtgInterfaceTest` 26 + `HatsOpenPosixTest` 2）。
- 路径与详情对齐：首页 Dashboard 三个路径、环境向导路径、收集页空报告隔离目录统一改用 `PathPicker` 目录浏览弹窗（CustomDialog）；全量测试最小集详情补充 PCS 列、测试套件列（5.x）、来源工作簿与文档目录；收集页结果根表格补充阻塞列与报告时间戳列表；HAP 更新为 49,952,811 字节，SHA-256 `40c807a6bc52a804a99262450f5a7c3973e5906ed93c5e7487e33c2680c6e6bb`。
- 兼容性：`versionName=1.15.0`、`versionCode=1150001`；已安装旧 build（1150000）客户端可通过 versionCode 比较检测到更新。统一 HAP 为 49,952,811 字节，SHA-256 `40c807a6bc52a804a99262450f5a7c3973e5906ed93c5e7487e33c2680c6e6bb`，双 ABI x86_64 + arm64-v8a，仅 `ohos.permission.INTERNET`。

## v1.15.0 (2026-12-21，内嵌执行运行时)

- 原生「执行测试」页面与 NAPI 内嵌执行运行时：
  - 新增 `libruntime.so`（NAPI）在后台线程内嵌 CPython 3.11，运行原版 FastAPI 后端、`scripts/xts_*.py` 与 `xdevice`；
  - 通过 HDC 驱动外部 DUT：环境检查、在线设备/目标 SN、套件任务与模块数、单模块执行、HATS 全量最小集、实时日志轮询与取消；
  - 实测 x86_64 VM 作为 host 驱动外部 32 位 KaihongOS DUT：`HatsBindTest` 5/5 通过（报告 XML `tests=5 failures=0`）；HATS 167 模块最小集计划生成并可取消；
  - 修复 POSIX 任务取消仅终止父进程的问题（终止整个进程组并记录 `cancelled`，清理 orphan xdevice 进程）。
- 双 ABI 统一 HAP：`x86_64` + `arm64-v8a` 原生库与离线报告工作台共用同一 HAP（48,180,395 字节）；rawfile 运行时载荷在应用构建时生成，不入库。
- 保留原生 ArkUI/ArkTS 离线报告工作台（报告库、报告浏览、拆测生成、合并、5 项一致性校验、结果分析、XLSX/CSV 导出、20 项 parity 自检）与原生 OTA 更新流程；仅声明 `ohos.permission.INTERNET`。
- 说明：当前真实执行验证在 x86_64 host 完成；当前 32 位用户态 DUT 需使用匹配的 32 位 HATS 套件（L2-32）；64 位 ARM 设备端到端复测待后续完成。

## v1.15.0 (2026-12-18，纯 ArkTS 离线工作台)

- 新增原生「检查更新」页面与 OTA 服务：
  - 从 GitCode OTA 仓库 `kaihongos/latest.json` 获取版本清单（支持自定义/镜像更新源）；
  - 对比 `versionName` / `versionCode`，展示更新说明、发布时间、大小与 SHA-256；
  - 下载统一 HAP，校验大小与 SHA-256；
  - 通过系统保存选择器保存安装包到本机目录（普通签名 HAP 不做系统级静默安装）。
- 原生 ArkTS/ArkUI 离线报告工作台：报告库、报告浏览、拆测生成、合并、5 项一致性校验、结果分析、XLSX/CSV 导出、20 项 parity 自检。
