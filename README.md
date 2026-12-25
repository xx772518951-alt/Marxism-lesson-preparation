# 雨课堂 Agent（教学助手）

一个**能立刻用、且能在教师身份下担得起责任**的雨课堂 Agent 骨架。参照 `Cr-GH0/chaoxing-agent` 的工程结构写成，但数据源与权限边界完全不同。

## 为什么不是直接照抄超星 Agent

超星 Agent 的做法是：抓包建模平台内部 HTTP 接口 → 用账号密码模拟登录 → 在 Agent 里直接发布、改成绩、删内容。它工程上做得很漂亮（566 动作、396 实测、一次性确认门、回读校验），但对一位要对学生数据负责的高校教师，有几处不能照搬：

| 超星 Agent | 本项目 | 原因 |
| --- | --- | --- |
| 聊天框输入明文账号密码 | **不索要任何凭据** | 学习通 / 雨课堂账号常关联工号与统一身份认证 |
| 逆向网页 HTTP 接口 | **只用官方导出文件 + 官方开放平台** | 平台改版即失效，服务条款与数据合规不清 |
| 直接 publish / 改成绩 / 删除 | **只产出草稿 + 人工发布清单** | 发布责任与留痕应留在校内系统 |
| 仓库含学生端自动作答、提交、诚信承诺 | **完全不实现学生端动作** | 学风与考试纪律红线 |
| 0 Release、无开源许可证 | MIT，含 SECURITY.md 与测试 | 便于学校信息中心审阅 |

搬过来的是它的**工程骨架**：能力地图三级状态、风险分布、一次性确认门（5 分钟过期、只能一次、参数绑定）、不认 HTTP 200 的回读校验、`observed / implemented / live_verified` 诚实标注、CLI/Skill/MCP 共用同一运行时。

## 现在能做什么

- 导入雨课堂网页版「教学日志 → 批量导出数据」得到的 Excel（多工作表）或 CSV
- 统计到课率、作业得分、课件查阅与课堂互动，输出结构化 JSON
- 列出讨论区话题、读取某话题的全部可见行，交给 WorkBuddy 归纳观点、写教学复盘
- 生成讲义 / 公告 / 讨论题**草稿结构**（正文由 WorkBuddy 在 Skill 层填写）
- 生成**人工发布清单**：逐步操作 + 可见范围确认 + 发布后核验项
- 预留学校官方开放平台接入口：信息中心给文档、填端点即可，不预置任何猜测路径

## 快速开始

需要 Python 3.11+。读 `.xlsx` 需可选依赖 `openpyxl`（`pip install openpyxl`），CSV 零依赖。

```bash
cd yuketang-agent

python -m yuketang_agent.cli capabilities
python -m yuketang_agent.cli ingest examples/sample_export.csv
python -m yuketang_agent.cli summary examples/sample_export.csv
python -m yuketang_agent.cli attendance examples/sample_export.csv
python -m yuketang_agent.cli discussions examples/sample_discussions.csv
python -m yuketang_agent.cli discussion examples/sample_discussions.csv "实践"
python -m yuketang_agent.cli draft --type topic --topic "第三章：实践与认识"
python -m yuketang_agent.cli prepare-publish --type notice --topic "第三周课程安排"
```

所有输出是 UTF-8 JSON，可直接被 WorkBuddy / MCP 消费。

### 确认门演示

高影响动作首次调用会返回令牌，不会执行任何操作：

```bash
python -m yuketang_agent.cli publish --title "第三讲讲义" --body "已审阅正文"
# -> state: confirmation_required, confirmation_token: ..., expires_in_seconds: 300

python -m yuketang_agent.cli publish --title "第三讲讲义" --body "已审阅正文" --confirm <令牌>
# -> state: not_configured（未配置学校端点，如实反馈，不猜接口）
```

令牌 5 分钟过期、只能用一次、参数或动作变化即失效。为支持跨进程确认，令牌以哈希形式落在 `~/.yuketang-agent/confirmations.json`（不存明文），可用 `YUKETANG_STATE_FILE` 改位置。

### 作为 WorkBuddy Skill 载入

把本目录整体放到 WorkBuddy 的用户级技能目录即可（`SKILL.md` 是入口）。之后在对话里直接说「看看这份雨课堂导出表」「帮我拟一个讨论题」，Skill 会按红线约束调用 CLI 并生成草稿。

## 官方 API 通道

学校信息中心开通开放平台后，按文档配置：

| 变量 | 含义 |
| --- | --- |
| `YUKETANG_BASE_URL` | 学校平台域名 |
| `YUKETANG_APP_ID` / `YUKETANG_APP_SECRET` | 开放平台应用凭据 |
| `YUKETANG_TOKEN_URL` | 换取临时 token 的地址 |
| `YUKETANG_ENDPOINT_CONTENT_PUBLISH` 等 | 各业务端点路径 |
| `YUKETANG_ENDPOINTS_JSON` | 也可以一次性用 JSON 给出端点映射 |

`python -m yuketang_agent.cli session` 只检查配置是否齐全，不输出密钥、不发起平台请求。端点未配置时，写动作返回 `not_configured`——**本项目不猜测任何内部接口路径**。

## 验证与测试

```bash
python -m unittest discover -s tests -v
```

## 路线图（需要学校配合才能推进）

1. 信息中心提供开放平台文档 → 填入端点映射，接通 `content.publish` 等写动作（仍保留确认门与回读校验）
2. 若学校有 LTI 1.3 挂载能力，把本助手作为外部工具挂进课程页
3. 讨论区实时读写、成绩回传等，一律走官方接口，不做逆向

## 许可

MIT。详见 `SECURITY.md` 中的使用边界。
