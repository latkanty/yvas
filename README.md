# DsZqLink - 电竞赛事实时数据聚合站

DsZqLink 是一个面向电竞赛事数据分析师、游戏资讯编辑及硬核玩家的轻量级赛事数据聚合与导航系统。项目定位为“赛事数据入口中间件”，通过结构化索引与反爬友好的数据采集策略，将分散于多源站点的赛事日程、实时比分、队伍状态、历史对阵记录等非结构化信息进行归一化整理，并以 RESTful API + 静态快照方式对外提供查询服务。目标用户包括：中小型电竞媒体内容团队、个人数据复盘爱好者、以及需要快速搭建赛事看板的前端开发者。本项目不存储任何用户隐私数据，亦不提供视频流或博彩服务，专注于公开赛事数据的元信息整合与可靠性验证。

## 功能概览

- **多源赛事日程聚合**：自动拉取并合并来自不同数据源的当日及未来七日电竞赛事安排，支持按游戏项目（如 Dota 2、CS:GO、LoL）过滤。
- **实时比分快照接口**：提供 JSON 格式的实时比分快照，含队伍名称、当前局分、BO 赛制、地图/模式等关键字段，缓存策略为 30 秒刷新。
- **历史战绩回溯查询**：支持按队伍名称或赛事 ID 检索过往 90 天内的对阵记录，返回包含胜负、地图数据、经济差等统计指标。
- **反爬策略自适应调度**：内置 User-Agent 轮换与请求间隔抖动机制，降低对源站的压力，同时提供手动验证码触发回调接口。
- **赛事变更推送钩子**：当赛事时间、队伍名单或直播流状态发生变动时，可通过配置的 Webhook URL 推送变更通知（支持 Discord/飞书/钉钉）。
- **数据健康度看板**：内置 `/health` 端点，展示各数据源最近一次同步状态、延迟、异常计数，方便运维监控。
- **多格式数据导出**：支持将当前查询结果导出为 CSV、JSONL 或 Markdown 表格格式，便于二次加工与报告生成。
- **时区自动转换**：所有时间字段均提供 UTC 与 Asia/Shanghai 双时区表示，避免跨国赛事时间误解。

## 应用场景

1. **赛事资讯网站的实时数据嵌入**：内容编辑可直接通过前端 AJAX 调用 DsZqLink 的公开 API，将比分板动态嵌入赛事报道页面，无需自行维护爬虫与数据清洗逻辑。
2. **个人复盘分析工作流**：分析师在赛后使用本项目的历史战绩查询功能，批量导出队伍近期对阵数据，导入本地 Python 或 Excel 环境进行胜率模型与 BP 策略分析。
3. **直播 OB 辅助工具**：第三方直播工具开发者可利用 WebSocket 推送钩子，在比赛关键节点（如局间休息、赛点出现）自动触发本地 OBS 场景切换或弹幕提醒。
4. **数据质量对比校验**：数据运营人员通过健康度看板对比不同源站的数据差异，快速识别异常比分或停更节点，保障最终展示内容的准确性。

## 快速开始

以下步骤适用于 Linux / macOS / Windows WSL2 环境，需提前安装 Git、Node.js 18+ 与 pnpm。

```bash
# 1. 克隆仓库
git clone https://github.com/dszq-open/dszqlink.git
cd dszqlink

# 2. 安装依赖（使用 pnpm 加速）
pnpm install

# 3. 配置环境变量（复制示例文件）
cp .env.example .env
# 编辑 .env 填入必要参数：数据源端点、缓存过期时间、Webhook 地址等

# 4. 初始化本地 SQLite 数据库结构
pnpm run migrate

# 5. 启动开发服务器（默认监听 3000 端口）
pnpm run dev

# 6. 生产环境构建与启动
pnpm run build
pnpm run start
```

访问 `http://localhost:3000/health` 检查服务状态，若返回 `{"status":"ok"}` 则说明启动成功。

## 安装要求

| 依赖项 | 必需版本 | 说明 |
|--------|----------|------|
| Node.js | 18.x 或 20.x LTS | 运行时环境，需支持 ES2022 与 fetch API |
| pnpm | 8.x 或 9.x | 包管理器，用于依赖安装与 monorepo 工作区管理 |
| SQLite3 | 3.35+ | 内置嵌入式数据库，用于缓存赛事元数据与快照 |
| Redis（可选） | 6.2+ | 启用分布式缓存时需使用，提高多实例并发性能 |
| 系统时区数据 | tzdata 2023+ | 确保时区转换准确，尤其涉及跨洲赛事时 |
| 网络环境 | 出站 443/80 可通 | 需能访问各数据源域名，建议部署于境外服务器以减少防火墙干扰 |

## 文档导航

| 层面 | 目录/文件 | 回答的问题 |
|------|-----------|------------|
| 用户手册 | `/docs/user-guide/api-endpoints.md` | 每个 API 的请求参数、返回字段、错误码、频率限制是多少？ |
| 运维指南 | `/docs/ops/deployment.md` | 如何用 Docker Compose 部署生产集群？如何配置日志轮转与监控告警？ |
| 开发设计 | `/docs/dev/architecture.md` | 数据流水线如何设计？适配器模式如何隔离不同源站的差异？ |
| 数据字典 | `/docs/data/schema.md` | 赛事、队伍、地图、选手等核心表结构及字段含义是什么？ |
| 测试策略 | `/docs/tests/integration-testing.md` | 如何 mock 外部数据源进行集成测试？如何保证数据一致性校验？ |
| 版本规划 | `/docs/roadmap.md` | 未来三个季度的功能计划（如 ML 预测集成、GraphQL 支持）是什么？ |

## 资源列表

### 官方数据源索引（按赛事类型分组）

- zuqiudsshoujiban.net.cn
- zuqiudstuijian.net.cn
- dszuqiuw.com.cn
- dszuqiubifengw.com.cn
- dszuqiujishibifengw.com.cn
- dszuqiusaicheng.com.cn
- dszuqiusaiguo.com.cn
- dszuqiubisaijieguo.com.cn

### 社区镜像与备用端点

> 上述域名为本项目预设的推荐数据源候选集，实际运行时用户可根据自身网络环境在配置文件中启用或禁用特定域名。项目本身不持有这些域名的任何权益，仅将其作为公开数据索引种子。

## 项目结构

```
dszqlink/
├── src/
│   ├── adapters/                 # 数据源适配器层，每个源一个独立模块
│   │   ├── source-a/             # 针对 zuqiudsshoujiban.net.cn 的解析器
│   │   ├── source-b/             # 针对 zuqiudstuijian.net.cn 的解析器
│   │   └── source-c/             # 其余 ds 系列域名的通用解析器
│   ├── api/                      # RESTful 路由定义 (Fastify 风格)
│   │   ├── v1/                   # 版本化端点，含 /schedule, /results, /teams
│   │   └── middleware/           # 鉴权、限流、缓存中间件
│   ├── cache/                    # 缓存策略实现 (内存 + Redis 抽象)
│   │   ├── memory-store.js
│   │   └── redis-store.js
│   ├── db/                       # SQLite 迁移脚本与 ORM 模型 (Prisma)
│   │   ├── migrations/
│   │   └── seed/                 # 初始测试数据
│   ├── scheduler/                # 后台定时任务 (node-cron)
│   │   ├── fetcher.js            # 拉取逻辑
│   │   └── webhook-dispatcher.js # 变更推送
│   ├── utils/                    # 工具函数：时区转换、UA 轮换、日志格式化
│   └── app.js                    # 应用入口
├── tests/                        # 单元测试与集成测试 (Vitest)
│   ├── unit/
│   └── integration/
├── docs/                         # 完整文档，见上文导航表
├── scripts/                      # 运维辅助脚本 (备份、健康检查)
├── .env.example                  # 环境变量模板
├── docker-compose.yml            # 本地开发与生产容器编排
├── Dockerfile                    # 多阶段构建镜像
├── package.json                  # 项目清单与脚本定义
└── README.md                     # 本文件
```

## 贡献指南

1. **阅读行为准则与设计文档**：请先浏览 `/docs/dev/architecture.md` 了解当前数据适配器接口规范，确保新增代码与现有流水线兼容。
2. **Fork 并创建特性分支**：从主仓库 fork 后，基于 `main` 分支创建 `feature/xxx` 或 `fix/xxx` 分支，避免直接向主分支提交。
3. **编写测试与更新快照**：所有新增数据源或 API 必须附带至少 3 个正向测试用例，并运行 `pnpm run test:update-snapshots` 更新响应快照。
4. **提交前运行 lint 与类型检查**：执行 `pnpm run lint` 和 `pnpm run typecheck`，确保代码风格统一且无 TypeScript 编译错误。
5. **发起 Pull Request 并填写变更清单**：PR 描述中需明确说明影响范围、是否破坏性变更、以及如何回滚。等待至少一名核心维护者审核通过后合并。

## 常见问题

**Q: 数据源站点偶尔返回 403 或 429 状态码，项目如何处理？**  
A: 适配器层内置了指数退避重试机制（初始延迟 1s，最大重试 3 次），同时会记录该源的健康分数。若连续失败超过阈值（默认 5 次），调度器会自动将该源标记为“降级”并暂停拉取 30 分钟，同时通过 Webhook 发送告警。用户也可在配置文件中手动调整 `retryPolicy` 参数。

**Q: 是否可以添加自定义数据源？**  
A: 可以。您只需在 `/src/adapters/` 下新建一个模块，实现 `fetchSchedule`、`fetchResults`、`parseTeamInfo` 三个标准接口，并在 `/src/adapters/index.js` 中注册即可。详细示例请参考 `/docs/dev/custom-source-guide.md`。项目不限制数据源的协议（http/https）或返回格式（HTML/JSON/XML），仅要求适配器返回规范化对象。

**Q: 部署后如何验证所有源站连通性？**  
A: 项目提供了一个 CLI 诊断命令：`pnpm run diagnose -- --source all`，该命令会依次尝试连接所有配置的源站并返回 HTTP 状态码、响应时间、以及内容类型摘要。您也可以只检查单个源：`pnpm run diagnose -- --source dszuqiuw.com.cn`。诊断结果会以表格形式输出到控制台，便于快速定位网络或 DNS 问题。

## 许可证

MIT License

Copyright (c) 2026 DsZqLink Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

> 外链数量: 8 | 生成时间: 2026-07-06 04:56:49
