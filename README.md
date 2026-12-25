# 雨课堂 Agent · Yuketang Teaching Agent

> **把一个学期散落在导出表里的课堂痕迹，变成可分析、可复盘、可复用的教学材料。**
> 全程不索要账号密码、不碰学生端、不替教师点发布——这不是功能上的退让，是给高校教师身份设计的安全底线。

`Python 3.11+` · `MIT` · `WorkBuddy Skill` · `CLI / MCP 同一运行时` · `24 项测试全通过` · `17 个动作 · 7 个领域`

---

## 30 秒速览

| 你关心的 | 答案 |
| --- | --- |
| 要装什么 | Python 3.11+；CSV 零依赖，读 `.xlsx` 才需要 `openpyxl` |
| 要登录雨课堂吗 | **不需要。** 只处理你本人从官方页面导出的文件 |
| 要交账号密码吗 | **永远不要。** 项目从设计上就不接收凭据 |
| 今天能干什么 | 导出表 → 学情指标 → 讨论观点归纳 → 讲义/公告/讨论题草稿 → 人工发布清单 |
| 会不会背着我发布内容 | 不会。默认通道**没有任何写平台的能力** |
| 学校以后开了开放平台 | 填几个环境变量就能升级到官方 API，确认门与回读校验原样保留 |

一句话定位：**它是备课与学情分析的上游生产工具 + 下游数据解读工具，平台本身还是雨课堂。** 学生不用换工具、不用迁移、不用重新认证，教学数据的责任与留痕继续留在校内系统里。

---

## 为什么值得用

高校教师想让 AI 帮忙处理教学数据，通常卡在同一个岔路口：

| 常见痛点 | 粗暴做法的代价 | 本项目的解法 |
| --- | --- | --- |
| 导出表是多工作表 Excel，列名还带中文 | 手工复制粘贴、肉眼数签到 | 逐表识别、中文列名模糊匹配，一次输出结构化 JSON |
| 讨论区观点散在几十条回复里 | 一条条读，读完还得手写复盘 | 话题聚合 → 观点归纳草稿，直接进教学复盘 |
| 想让 Agent "直接发到平台" | 账号密码进聊天框、逆向接口、改版即失效 | **草稿 + 人工发布清单**，动作仍由本人在官方页面完成 |
| AI 说"已发布"其实只是 HTTP 200 | 责任事故 | **不认 200，只认回读证据**；没有证据就明说 `submitted_unverified` |
| 分不清哪些功能是真能用的 | 演示很炫、上课翻车 | `implemented / observed / live_verified` 三级标注，0 就是 0 |
| 学生数据合规说不清 | 第三方工具把名册、成绩、讨论原文拉进模型上下文 | 纯本地读取，不上传、不联网；报告默认聚合与匿名化 |

**核心判断**：Agent 接教学平台，技术上早就不是问题，问题是权限与责任。能力可以慢慢加，边界必须一次划对。

---

## 六个真正拿得出手的设计

### 1. 零凭据通道——默认就能跑，且零风险
数据源是雨课堂网页版「教学日志 → 批量导出数据」的 Excel/CSV，**纯本地只读**。不登录、不抓包、不复用 Cookie、不绕过二次验证。你导出一次，它就能分析一次；没有导出文件，它如实说"没有"，绝不猜数据。

### 2. 三级状态标注——不拿演示当实测
沿用 `chaoxing-agent` 最值得学的工程纪律：

| 状态 | 数量 | 含义 |
| --- | ---: | --- |
| `implemented` | **13** | 本仓库有可调用实现，且带自动测试 |
| `observed` | **4** | 官方开放平台层面存在该能力，端点未配置、未接通 |
| `live_verified` | **0** | 未接入真实实例，绝不标注 |

对会影响真实人员的动作，**不用破坏性操作换取一个漂亮标记**。这条比多几个功能更值钱。

### 3. 一次性确认门——人在回路上，而不是在事后
`write / publish / delete / permission` 统一进入确认门：首次调用只返回令牌、**不执行任何操作**；令牌 5 分钟过期、只能用一次、绑定动作 id 与参数哈希（动作或参数一变即失效）；写操作还必须附上已审阅的草稿正文，否则返回 `draft_required`。

为让「首次调用 → 人工确认 → 再次调用」能跨 CLI 进程完成，令牌以 **SHA-256 哈希**落在 `~/.yuketang-agent/confirmations.json`，不存明文、不进日志、不上传；可用 `YUKETANG_STATE_FILE` 改位置，目录不可写时自动降级为纯内存模式。

### 4. 回读校验——"读到了"不等于"做成了"
本地分析会**重新从磁盘读取文件并比对内容哈希**，不以"内存里还在"冒充校验；官方通道的写动作若没有回读端点，返回 `submitted_unverified` 并提示到网页端人工复核。所有结论都带 `evidence` 字段，可追溯、可审计。

### 5. 一处运行时，多端复用
`ActionRuntime` 是唯一入口：CLI、WorkBuddy Skill、未来的 MCP Server 共用同一套动作目录、风险分级、确认门和状态标注。JSON 输出（UTF-8）可直接被 Agent 消费，不存在"命令行能做、Skill 不能做"的割裂。

### 6. 学生端零动作——把学风红线写进架构
完全不实现自动作答、暂存、提交、重做、自动签到、代签、诚信承诺。这不是漏做，是明确拒绝：教师身份的工具里不该藏着一套替学生答题的代码。

---

## 能力全景

**17 个动作 / 7 个领域**；风险分布 `read` 10、`draft` 3、`publish` 4；数据源分布 `export` 11、`official` 5、`none` 1。完整地图见 [`docs/capability-map.md`](docs/capability-map.md)，或随时跑 `capabilities` 拿运行时真值。

| 领域 | 动作数 | 能做到 |
| --- | ---: | --- |
| `system` | 1 | 动作目录、风险分布、状态分布自检 |
| `export` | 1 | 导入 Excel（多工作表）/ CSV，列出表结构与字段 |
| `courses` | 1 | 列出导出表中的课程与班级 |
| `analytics` | 4 | 到课率、得分分布、课件查阅与互动、学情汇总 |
| `discussions` | 3 | 话题列表、读取全部可见回复、观点归纳（草稿） |
| `content` | 3 | 讲义 / 公告 / 讨论题草稿、人工发布清单 |
| `official` | 5 | 配置检查 + 4 个官方开放平台写动作（`observed`） |

字段按中文列名模糊识别：签到/到课/出勤、得分/总分/成绩/分数、查阅/课件/互动、讨论/话题/帖子/回复。**找不到对应列就返回 `available: false` 并说明，绝不用估算值填充。**

---

## 一次真实的工作流

```text
雨课堂官方导出表            本工具                      WorkBuddy / 你本人
   Excel / CSV      →   结构化 JSON       →    学情分析 · 教学复盘 · 观点归纳
                         ↓                              ↓
                    指标与话题清单              讲义 / 公告 / 讨论题草稿
                                                        ↓
                                              人工发布清单 → 官方页面点发布
```

导出表进来之后，每一步都有可核对的产物：

1. `ingest` 先看表结构，确认字段口径，不猜列名
2. `summary` / `attendance` / `homework` / `engagement` 出指标，全部标注「来自导出表、非实时」
3. `discussions` / `discussion <话题>` 把讨论区读成可归纳的材料
4. `draft` 出结构，正文由 WorkBuddy 在 Skill 层填写，交教师审阅
5. `prepare-publish` 生成逐步清单：粘贴内容、确认可见范围、发布后刷新复核
6. **到清单为止。** 发布动作由教师本人在官方页面完成

**示例数据实测**（仓库自带，可直接复现）：

| 指标 | 结果 |
| --- | --- |
| 导出表识别 | 1 张表、10 条记录、10 个字段、涵盖 2 门课程 |
| 到课率 | 70.0%（7 / 10 签到；请假 / 迟到不自动计入到课） |
| 得分 | 均值 78.8、最高 95、最低 45（满分参照 100） |
| 讨论表 | 6 行、去重后 3 个话题 |
| 回读证据 | `重新读取磁盘文件并比对内容哈希，一致=True` |

---

## 快速开始

```bash
cd yuketang-agent
# 读 .xlsx 才需要：pip install openpyxl

python -m yuketang_agent.cli capabilities                       # 看全部动作与状态
python -m yuketang_agent.cli ingest examples/sample_export.csv  # 看表结构
python -m yuketang_agent.cli summary examples/sample_export.csv
python -m yuketang_agent.cli attendance examples/sample_export.csv
python -m yuketang_agent.cli discussions examples/sample_discussions.csv
python -m yuketang_agent.cli discussion examples/sample_discussions.csv "实践"
python -m yuketang_agent.cli draft --type topic --topic "第三章：实践与认识"
python -m yuketang_agent.cli prepare-publish --type notice --topic "第三周课程安排"
python -m yuketang_agent.cli session                          # 只查配置，不输出密钥
```

所有输出是 UTF-8 JSON，可直接被 WorkBuddy / MCP 消费。

### 确认门演示

```bash
python -m yuketang_agent.cli publish --title "第三讲讲义" --body "已审阅正文"
# -> state: confirmation_required, confirmation_token: ..., expires_in_seconds: 300

python -m yuketang_agent.cli publish --title "第三讲讲义" --body "已审阅正文" --confirm <令牌>
# -> state: not_configured（未配置学校端点，如实反馈，不猜接口）

# 再复用同一个令牌 -> 被拒绝
```

注意第二步：**没配端点就明说没配**，不会偷偷去试内部路径。这种"不假装成功"，正是它敢给教师用的原因。

### 作为 WorkBuddy Skill 载入

把本目录整体放到 WorkBuddy 用户级技能目录即可（`SKILL.md` 是入口）。之后在对话里说人话就行：

| 你说 | 它做 |
| --- | --- |
| 「看看这份雨课堂导出表」 | `export.ingest` |
| 「这学期到课率怎么样」 | `analytics.attendance` |
| 「把第三章讨论区的观点归纳一下」 | `discussions.read` → `discussions.summarize` |
| 「帮我拟一个本周公告」 | `content.draft`（kind=notice） |
| 「给我发布步骤」 | `publish.prepare` |

Skill 内置 7 条硬性红线，见 [`SKILL.md`](SKILL.md)；完整安全边界见 [`SECURITY.md`](SECURITY.md)。

---

## 官方 API 通道：留好的升级口

学校信息中心开通开放平台后，**不需要改架构**，按文档填环境变量即可把 4 个 `observed` 写动作接通，确认门与回读校验原样生效：

| 变量 | 含义 |
| --- | --- |
| `YUKETANG_BASE_URL` | 学校平台域名 |
| `YUKETANG_APP_ID` / `YUKETANG_APP_SECRET` | 开放平台应用凭据 |
| `YUKETANG_TOKEN_URL` | 换取临时 token 的地址 |
| `YUKETANG_ENDPOINT_CONTENT_PUBLISH` 等 | 各业务端点路径 |
| `YUKETANG_ENDPOINTS_JSON` | 也可一次性用 JSON 给出端点映射 |

`session` 只检查配置是否齐全，不输出密钥、不发起平台请求、不代表平台连通。端点未配置时写动作返回 `not_configured`——**本项目不猜测任何内部接口路径**，没有学校官方文档就不编接口。

---

## 与 `Cr-GH0/chaoxing-agent` 的关系：仿骨架，不仿认证层

参照它的工程结构写成，但数据源与权限边界完全不同。

| 超星 Agent | 本项目 | 为什么这么改 |
| --- | --- | --- |
| 聊天框输入明文账号密码 | **不索要任何凭据** | 高校账号常关联工号与统一身份认证 |
| 逆向网页 HTTP 接口 | **官方导出文件 + 官方开放平台** | 平台改版即失效，服务条款与数据合规不清 |
| 直接 publish / 改成绩 / 删除 | **草稿 + 人工发布清单** | 发布责任与留痕应留在校内系统 |
| 仓库含学生端自动作答、提交、诚信承诺 | **完全不实现学生端动作** | 学风与考试纪律红线 |
| 0 Release、无开源许可证 | MIT，含 SECURITY.md 与 24 项测试 | 便于学校信息中心审阅 |

**搬过来的**：能力地图三级状态、风险分布、一次性确认门、不认 HTTP 200 的回读校验、CLI/Skill/MCP 共用运行时。
**没搬的**：明文密码、逆向抓包、代发布改成绩、以及整套学生端自动提交动作。

它证明了"教学平台 + Agent"技术上完全可行；本项目要证明的是，**同一套工程能力可以在不越界的前提下落地到真实课堂**。

---

## 工程质量

```bash
python -m unittest discover -s tests -v
# Ran 24 tests ... OK
```

已验证的不只是单元测试：`capabilities / summary / attendance / homework / engagement / discussions / discussion / draft / prepare-publish / session / ingest` 全部跑通；确认门完整流程也实测过——首次调用返回令牌、**新进程**携带令牌确认成功、令牌复用被拒、未配置端点如实返回 `not_configured`。

目录一览：`yuketang_agent/`（`capabilities.py` 动作目录、`runtime.py` 统一运行时与确认门、`adapters.py` 导出适配器与官方 API 骨架、`cli.py` JSON 命令行）、`docs/capability-map.md`、`SKILL.md`、`SECURITY.md`、`tests/`、`examples/`（2 个样例 CSV）、`pyproject.toml`。

---

## 边界即承诺

明确**不做**的事，和明确能做的事同样重要：

- 账号密码登录、逆向抓包、Cookie 复用、绕过二次验证
- 代发布、代删除、代改成绩或权限；预置任何内部接口路径
- 学生端自动作答 / 暂存 / 提交 / 重做 / 自动签到 / 代签 / 诚信承诺
- 读取未导出的讨论内容、平台实时成绩册、实时状态

**目前不做的**：实时查询雨课堂、读取未导出的讨论内容、发布或删除平台内容。这些需要学校侧开放权限，不是靠一段代码能绕过去的——绕过去的部分恰恰是最不该写的部分。

## 路线图（需要学校配合）

1. 信息中心提供开放平台文档 → 填入端点映射，接通 `content.publish` 等写动作（仍保留确认门与回读校验）
2. 若学校有 LTI 1.3 挂载能力，把本助手作为外部工具挂进课程页
3. 讨论区实时读写、成绩回传等，一律走官方接口，不做逆向

---

## 许可

MIT。使用边界详见 `SECURITY.md`。本项目不隶属于雨课堂 / 学堂在线 / 超星，也不代表其官方立场；功能可用性取决于学校采购的服务与账号权限，使用者对最终发布行为负责。
