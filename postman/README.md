# Postman 集合使用说明

## 文件

| 文件 | 用途 |
|---|---|
| `Firefly-III-API.postman_collection.json` | 接口测试集合（10 个核心请求，含断言） |
| `Firefly-III-Env.postman_environment.json` | 环境变量（base_url / token / account_id） |

## 导入步骤

1. 打开 Postman → 左上角 **Import**
2. 选择这两个 JSON 文件导入
3. 右上角环境下拉框选择 **Firefly III 测试环境**
4. 打开环境变量，把 `token` 的值替换为你自己的 Personal Access Token
5. 确认 `base_url` 指向你的实例（默认 `http://localhost:8080`）

## 执行

- **单个执行**：打开请求 → Send
- **批量执行**：集合右键 → **Run collection**，查看汇总结果

> 请求 06（创建账户）会把新账户 id 写入环境变量 `account_id`，07/08 会自动沿用。

## 注意

- 所有请求都需要 `Accept: application/json`（Firefly III 缺少该头会返回 HTML）
- `token` 属于敏感信息，**不要提交到 GitHub**（本仓库 `.gitignore` 已忽略相关文件）
