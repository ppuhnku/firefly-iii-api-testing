# Firefly III 接口测试项目

> 对开源自托管财务管理软件 **Firefly III** 的 REST API v1 进行系统化接口测试：覆盖鉴权、账目、交易的 CRUD，以及边界、异常与安全场景。

## 📌 项目简介

本项目以 **Firefly III（v6.7.17）** 为被测系统，独立完成了一次完整的接口测试流程：

**测试计划 → 环境搭建 → 用例设计 → 测试执行 → 缺陷管理 → 测试报告**

共设计并执行 **47 条测试用例**，发现 **3 个缺陷**，通过率 **95.7%**。

## 🎯 被测系统

| 项 | 内容 |
|---|---|
| 系统 | Firefly III（开源自托管个人财务管理系统） |
| 版本 | v6.7.17 |
| 部署方式 | Docker Compose（`fireflyiii/core` + `mariadb` + `cron`） |
| 接口 | REST API v1（JSON:API 风格） |
| 认证 | OAuth2 Personal Access Token（`Authorization: Bearer <token>`） |
| 接口文档 | [api-docs.firefly-iii.org](https://api-docs.firefly-iii.org) |

## 🧪 测试范围

| 优先级 | 模块 | 接口 | 覆盖 |
|---|---|---|---|
| P0 | 鉴权 | `/api/v1/about`、OAuth | ✅ |
| P0 | 账目 Accounts | `/api/v1/accounts` CRUD | ✅ |
| P0 | 交易 Transactions | `/api/v1/transactions` CRUD | ✅ |
| P1 | 安全与健壮性 | SQL 注入 / XSS / 未授权 | ✅ |
| P1 | 预算 / 分类 | `/api/v1/budgets`、`/categories` | ⏳ 后续扩展 |
| ❌ | 前端 UI / 性能压测 | — | 不在范围 |

## 🔧 测试方法

- **等价类划分**：无效 ID、非法类型等归一类，取代表值
- **边界值分析**：limit=0 / -1、ID=0、超长名称、极大金额
- **场景法**：创建 → 查询 → 更新 → 再查 → 删除 → 再查
- **错误推测法**：SQL 注入、XSS、特殊字符、未授权访问
- **10 问清单**：正常 / 必填 / 类型 / 范围 / 业务规则 / 不存在 / 权限 / 特殊字符 / 数据量 / 重复

## 📊 执行结果

| 指标 | 数值 |
|---|---|
| 测试用例 | **47** |
| 通过 | **45** |
| 失败 | **2** |
| 通过率 | **95.7%** |
| 发现缺陷 | **3** |

### 缺陷汇总

| 编号 | 标题 | 严重等级 |
|---|---|---|
| **D-003** | **删除有交易的账户会级联删除交易（数据丢失风险）** | **P2** |
| D-001 | 创建账户接口返回 200 而非 201 | P3 |
| D-002 | 缺少/错误 Accept 头时返回 HTML 而非 JSON | P3 |
| S-001 | 账户名称无长度上限 | P4（建议） |
| S-002 | 账户期初余额无上限 | P4（建议） |

> 详细复现步骤与预期/实际结果见 [缺陷记录](./docs/03-缺陷记录.md)。

## 📁 目录结构

```
firefly-iii-api-testing/
├── README.md                       # 项目说明（本文件）
├── docs/
│   ├── 01-测试计划.md               # 测试目标、范围、策略、风险
│   ├── 02-测试用例.md               # 47 条用例 + 执行结果
│   ├── 03-缺陷记录.md               # 缺陷报告（含复现步骤）
│   └── 04-测试报告.md               # 执行统计、结论与建议
├── postman/
│   ├── Firefly-III-API.postman_collection.json   # 接口测试集合
│   ├── Firefly-III-Env.postman_environment.json  # 环境变量
│   └── README.md                   # 导入说明
├── scripts/                        # （预留）pytest 自动化脚本
└── .gitignore
```

## 🚀 如何复现

### 1. 启动被测系统

```bash
git clone https://github.com/firefly-iii/docker.git
cd docker
# 按官方文档配置 .env / .db.env 后：
docker compose up -d
```

> 也可参考本项目 [测试计划](./docs/01-测试计划.md) 中的 Docker Compose 配置。

### 2. 初始化账号

浏览器打开 `http://localhost:8080`，注册第一个管理员账号。

### 3. 生成 API Token

登录后：**Options → Profile → OAuth → Personal Access Tokens → Create new token**，复制 token。

### 4. 导入 Postman 集合

1. 导入 `postman/Firefly-III-API.postman_collection.json`
2. 导入 `postman/Firefly-III-Env.postman_environment.json`
3. 在环境变量中填入你的 `token`
4. 选择环境后，逐个请求执行

### 5. 查看结果

执行结果与预期对照见 [测试用例](./docs/02-测试用例.md)。

## 🛠 技术栈

- **Postman**：接口调试与自动化集合
- **Docker / Docker Compose**：被测系统部署
- **REST API / JSON:API**：接口协议
- **Markdown**：测试文档

## 📎 相关文档

- [测试计划](./docs/01-测试计划.md)
- [测试用例（47 条）](./docs/02-测试用例.md)
- [缺陷记录](./docs/03-缺陷记录.md)
- [测试报告](./docs/04-测试报告.md)

## 👤 作者

- 2026 届软件工程专业应届生
- 求职方向：软件测试 / 测试开发
