# 知识库接口预留（草案）

当前仅为前端原型与接口契约，尚未接入生产后端。建议统一前缀 `/api/knowledge`。

## 页面入口

- 侧边栏新增分组「知识」→ `9 知识库`，页面内两个 Tab：
  - `XTS 豁免库`
  - `使用问题`
- 分析页 / 失败明细增加「已豁免」匹配标识，点击打开豁免详情，并可跳转知识库。

## 预留接口

### 概览

`GET /api/knowledge/summary`

```json
{
  "exemptions": 128,
  "hit_count_30d": 2436,
  "faq_count": 46,
  "pending_review": 6
}
```

### XTS 豁免库

`GET /api/knowledge/exemptions?query=&category=&product=&status=&page=1&page_size=20`

```json
{
  "total": 12,
  "items": [
    {
      "id": "XTS-EX-0042",
      "title": "RK3588 板卡未装配摄像头模组，Camera 用例不适用",
      "category": "device",
      "category_label": "设备问题",
      "status": "active",
      "status_label": "已生效",
      "summary": "...",
      "reason": "硬件能力缺失，不是软件缺陷...",
      "conclusion": "分析报告中直接标注已豁免...",
      "products": ["SNH-IC801"],
      "versions": ["SEHONOS 6.1.0.04+"],
      "modules": ["ActsCameraTest"],
      "suites": ["ActsCameraTest"],
      "cases": [],
      "match_rules": [
        {"field": "module", "op": "eq", "value": "ActsCameraTest"},
        {"field": "message", "op": "contains", "value": "HDF camera init failed"}
      ],
      "hit_count": 18,
      "owner": "硬件测试组",
      "updated_at": "2026-12-28",
      "review_at": "2027-03-28"
    }
  ]
}
```

`GET /api/knowledge/exemptions/{id}`：返回单条完整详情及最近命中记录。

`POST /api/knowledge/exemptions`：新增豁免（后续实现）。

`POST /api/knowledge/exemptions/{id}/review`：复核状态更新（后续实现）。

### 使用问题

`GET /api/knowledge/faq?query=&category=&sort=helpful&page=1&page_size=20`

```json
{
  "total": 46,
  "items": [
    {
      "id": "FAQ-0021",
      "question": "运行了 run.bat，点「重新检测」还是提示 xdevice 不可用怎么办？",
      "answer": "...",
      "steps": "cd /d \"E:\\6_XTS_Packages&Issues\\ws_loong\\acts\"\nrun.bat",
      "category": "environment",
      "category_label": "XTS 环境",
      "tags": ["xdevice", "run.bat"],
      "helpful_count": 23,
      "used_count": 86,
      "updated_at": "2026-12-29"
    }
  ]
}
```

`POST /api/knowledge/faq`：提交使用问题（后续实现，可先保存待整理）。

`POST /api/knowledge/faq/{id}/helpful`：有帮助计数（后续实现）。

### 分析页联动

`POST /api/knowledge/match`

```json
{
  "product": "SNH-IC801",
  "cases": [
    {
      "module": "ActsCameraTest",
      "suite": "ActsCameraTest",
      "case": "ActsCamera_test_0100",
      "status": "Failed",
      "message": "HDF camera init failed: device not found"
    }
  ]
}
```

返回每条用例命中的豁免 id / 理由 / 是否自动豁免，分析页据此展示 `已豁免` 标识和详情抽屉。
