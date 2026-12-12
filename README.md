# Melodio — 微服务音乐播放平台

Melodio 是一个基于 Spring Cloud 微服务架构的在线音乐播放平台。前端为 Vue 3 单页应用，后端由 7 个微服务组成（注册中心、配置中心、网关、用户、音乐、AI、排行榜），音乐数据来自 [NeteaseCloudMusicApi](https://github.com/Binaryify/NeteaseCloudMusicApi)（网易云 API），并集成了基于 LangChain4j + DeepSeek 的 AI 音乐助手和基于真实播放历史的全站排行榜。

## 整体架构

```
                        ┌──────────────────────┐
                        │   Frontend (Vue 3)   │
                        │      Port: 5173      │
                        └──────────┬───────────┘
                                   │ HTTP
                                   ▼
                        ┌──────────────────────┐
                        │    Zuul Gateway      │
                        │      Port: 8080      │
                        └──────────┬───────────┘
                 ┌─────────────┬────┴────────┬─────────────┐
                 ▼             ▼             ▼             ▼
         ┌────────────┐ ┌────────────┐ ┌───────────┐ ┌────────────┐
         │user-service│ │music-service│ │ai-service │ │rank-service│
         │   :8082    │ │   :8083     │ │  :8084    │ │   :8085    │
         └─────┬──────┘ └──────┬──────┘ └─────┬─────┘ └─────┬──────┘
               │   Feign ↑     │              │             │
               └───────┴───────┴──────┬───────┴─────────────┘
                                      │
                    ┌─────────────────┼──────────────┐
                    ▼                 ▼              ▼
              ┌──────────┐     ┌──────────┐   ┌──────────────┐
              │  MySQL   │     │  Redis   │   │ NeteaseCloud │
              │  :3306   │     │  :6379   │   │ MusicApi:3000│
              └──────────┘     └──────────┘   └──────────────┘

    基础设施：Eureka Server (:8761)  │  Config Server (:8888)
              Spring Cloud Bus ←→ RabbitMQ (:5672)
```

## 技术栈

| 层 | 技术 |
|---|---|
| 后端框架 | Spring Boot 2.3.12 + Spring Cloud Hoxton.SR12（Java 11） |
| AI 服务 | Spring Boot 3.4.5 + Spring Cloud 2024.0.0（Java 21）+ LangChain4j 0.36.2 + DeepSeek |
| 服务注册 | Netflix Eureka |
| 配置中心 | Spring Cloud Config（native 模式，本地文件）+ Spring Cloud Bus（RabbitMQ 刷新） |
| API 网关 | Netflix Zuul + Hystrix + Ribbon + 限流（zuul-ratelimit） |
| 服务间通信 | OpenFeign（含 Fallback 降级） |
| 数据层 | MyBatis + MySQL（`music_agent` 库）+ Redis（缓存） |
| 前端 | Vue 3.5 + Vite 8 + vue-router 4 + Pinia + Axios |
| 中间件 | RabbitMQ、Redis |

## 目录结构

```
melodio-microservices/
├── backend/
│   ├── eureka-server/     # 服务注册中心 (8761)
│   ├── config-server/     # 配置中心 (8888)，native 模式读取本地 msconfigs/
│   ├── zuul-gateway/      # API 网关 (8080)
│   ├── user-service/      # 用户认证服务 (8082)
│   ├── music-service/     # 音乐功能服务 (8083)
│   ├── ai-service/        # AI 智能服务 (8084)
│   └── rank-service/      # 排行榜服务 (8085)
├── frontend/              # Vue 3 前端应用
├── msconfigs/             # 各服务配置文件（Config Server 读取的配置源）
└── *.md                   # 启动指南 / 端口表 / 排行榜设计等文档
```

## 服务说明

### eureka-server（8761）
服务注册中心，单机模式。控制台地址：http://localhost:8761

### config-server（8888）
配置中心，`native` 模式从本地目录读取各服务配置文件（`application.yml` 中的 `spring.cloud.config.server.native.search-locations`）。
通过 Spring Cloud Bus（RabbitMQ）广播 `bus-refresh`，配合业务服务中的 `@RefreshScope` 实现配置热更新。

> ⚠️ **注意**：当前 `backend/config-server/src/main/resources/application.yml` 中的搜索路径指向 `file:///E:/Desktop/msMelo/MS_Melodio/msconfigs/`，请按本机实际情况修改为本仓库的 `msconfigs/` 绝对路径。

### zuul-gateway（8080）
API 网关，前端所有请求的唯一入口。集成 Hystrix 熔断、Ribbon 负载均衡、请求限流。路由规则（配置见 `msconfigs/zuul-gateway.yml`，`stripPrefix: false`）：

| 前端请求路径 | 目标服务 |
|---|---|
| `/api/user/**` | user-service |
| `/api/rank/**` | rank-service |
| `/api/music/chat`、`/api/music/greeting`、`/api/music/genre`、`/api/music/genres/batch`、`/api/music/knowledge/**` | ai-service |
| `/api/ai/**` | ai-service |
| `/api/music/**` | music-service |

> AI 相关路由配置在 music-service 路由之前，避免前缀覆盖。

### user-service（8082）
用户认证服务。提供自建账号登录/注册，以及网易云账号的三种登录方式（账密、短信验证码、二维码），网易云 Cookie 存入 MySQL `user_cookie` 表并经 Redis 缓存。

主要接口（`/api/user`）：
- `POST /login`、`POST /register` — 账号登录/注册
- 网易云账密/邮箱登录、短信验证码发送与登录
- `GET /qr-key`、`GET /qr-create`、`GET /qr-check`、`POST /qr-login` — 网易云二维码登录
- `GET /cookie-status` — Cookie 校验
- `GET /cookie/{musicUserId}` — 供 music-service Feign 调用获取 Cookie
- 修改昵称

### music-service（8083）
音乐功能服务，通过 RestTemplate 调用 NeteaseCloudMusicApi（搜索、播放链接、歌词），并依赖 user-service（Feign + Fallback 降级）获取用户网易云 Cookie。

主要接口（`/api/music`）：
- `GET /search` — 关键词搜歌
- `GET /play-url` — 获取播放链接
- `GET /lyric/new` — 获取歌词
- `GET /cache-song-id` — 从推荐缓存取歌
- `POST /play-history` / `GET /play-history` / `DELETE /play-history` — 播放历史的记录/查询/清空
- `GET /user-preference` — 用户偏好分析

### ai-service（8084）
AI 智能服务（Spring Boot 3 + Java 21，与其余服务不同代）。基于 **LangChain4j + DeepSeek**（`deepseek-chat`，API Key 通过环境变量 `DEEPSEEK_API_KEY` 注入）：

- `MusicAgent`（`@AiService`）— 中文音乐助手 Agent，可调用工具完成搜歌/播放/推荐
- **RAG 知识库** — 本地 all-MiniLM-L6-v2 嵌入模型 + 内存向量库，知识存 MySQL
- **风格识别** — 三级缓存：Redis → MySQL → AI 推断

主要接口：
- `POST /api/music/chat` — AI 对话
- `GET /api/music/greeting` — 个性化问候 + 推荐
- `GET /api/music/genre`、`POST /api/music/genres/batch` — 歌曲风格识别
- `/api/music/knowledge/add|search|rebuild-index|init-default` — 知识库管理

### rank-service（8085）
全站排行榜服务，直接聚合 MySQL `play_history` 播放历史表计算榜单，Redis 缓存 5 分钟（TTL 到期后自动重算），无需新建表。

| 榜单 | type | 算法 |
|---|---|---|
| 热歌榜 | `hot` | 全时段播放总次数，取前 100 |
| 新歌榜 | `new` | 最近 7 天播放次数，取前 100 |
| 飙升榜 | `rising` | 最近 3 天播放量 / 前 7 天播放量的增长率，取前 100 |

主要接口（`/api/rank`）：
- `GET /list?type=hot|new|rising` — 获取榜单
- `POST /refresh-all`、`POST /refresh?type=` — 手动刷新（清缓存）
- `DELETE /cache?type=` — 管理员清缓存

### Spring Cloud Bus + RabbitMQ
所有服务均引入 `spring-cloud-starter-bus-amqp`，配合 Config Server 的 `bus-refresh` 端点实现**配置热刷新**（RabbitMQ 仅用于配置总线，无业务消息收发）。修改 `msconfigs/` 下配置后执行：

```bash
curl -X POST http://localhost:8888/actuator/bus-refresh
```

## 环境要求

- JDK 11（后端）、JDK 21（ai-service）
- Maven 3.6+
- Node.js 16+（前端）
- MySQL 5.7+（库名 `music_agent`，含 `user_account`、`user_cookie`、`play_history`、音乐知识表等）
- Redis 5.0+
- RabbitMQ
- [NeteaseCloudMusicApi](https://github.com/Binaryify/NeteaseCloudMusicApi) 服务（端口 3000）
- DeepSeek API Key（ai-service 使用，通过环境变量 `DEEPSEEK_API_KEY` 设置）

## 快速启动

### 1. 启动外部依赖

MySQL、Redis（默认密码 `123456`）、RabbitMQ、NeteaseCloudMusicApi（端口 3000）。

### 2. 检查配置

- 修改 `backend/config-server/src/main/resources/application.yml` 中的 `search-locations`，指向本仓库 `msconfigs/` 目录；
- 按需修改 `msconfigs/*.yml` 中的数据库/Redis 连接信息；
- 设置 `DEEPSEEK_API_KEY` 环境变量。

### 3. 按顺序启动后端

```bash
# 1. 注册中心 (8761)
cd backend/eureka-server && mvn spring-boot:run

# 2. 配置中心 (8888)
cd backend/config-server && mvn spring-boot:run

# 3. 用户服务 (8082)
cd backend/user-service && mvn spring-boot:run

# 4. 音乐服务 (8083)
cd backend/music-service && mvn spring-boot:run

# 5. AI 服务 (8084)
cd backend/ai-service && mvn spring-boot:run

# 6. 排行榜服务 (8085)
cd backend/rank-service && mvn spring-boot:run

# 7. 网关 (8080)
cd backend/zuul-gateway && mvn spring-boot:run
```

启动完成后访问 http://localhost:8761 确认 `USER-SERVICE`、`MUSIC-SERVICE`、`AI-SERVICE`、`RANK-SERVICE`、`ZUUL-GATEWAY` 均已注册。

### 4. 启动前端

```bash
cd frontend
npm install
npm run dev
```

前端 API 基础地址通过 `frontend/.env` 中的 `VITE_API_BASE_URL` 配置（默认 `http://localhost:8080`，直连 Zuul 网关）。访问 http://localhost:5173 即可使用。

## 前端功能

| 页面 | 路由 | 功能 |
|---|---|---|
| 主播放器 | `/` | 播放控制、播放队列、canvas 时钟、播放时液态波浪律动背景、歌词抽屉（LYRICS / HISTORY / RANK 三个 Tab） |
| 登录 | `/login` | 自建账号登录/注册 + 网易云二维码登录 |
| 搜索 | `/search` | 歌曲搜索 |
| 个人中心 | `/my` | 修改昵称等 |
| 排行榜 | `/rank` | 热歌榜 / 新歌榜 / 飙升榜切换、手动刷新、点击歌曲经 sessionStorage 传回主页加入队列播放 |
| 设置 | `/settings` | 应用设置 |

状态管理：Pinia（已引入）+ localStorage（`music_userId`、`netease_cookie` 等）+ sessionStorage（排行榜选歌跨页传递）+ composables（`useAudioPlayer`、`useChat`、`useLyrics`、`useTheme`、`useCanvasClock`）。支持 Dark/Light 主题切换。

## 快速验证

```bash
# 账号登录
curl -X POST http://localhost:8080/api/user/login \
  -H "Content-Type: application/json" \
  -d '{"account":"testuser","password":"password123"}'

# 搜索歌曲
curl "http://localhost:8080/api/music/search?keywords=周杰伦&userId=123456"

# 热歌榜
curl "http://localhost:8080/api/rank/list?type=hot"

# 服务健康检查
curl http://localhost:8082/actuator/health
```

## 常见问题

- **服务启动失败（连不上配置）**：确认 Config Server 已启动，且其 `search-locations` 指向的 `msconfigs/` 目录真实存在。
- **Feign 调用 Connection refused**：music-service 依赖 user-service，请先启动 user-service，并在 Eureka 控制台确认其状态为 UP（服务发现有约 30 秒延迟）。
- **Redis 连接失败**：确认密码与 `msconfigs/*.yml` 一致（默认 `123456`）；Redis 不可用时部分服务仍可启动，仅降级为直接读数据库。
- **排行榜无数据**：排行榜数据来自 `play_history` 表，需先播放歌曲产生历史记录。
- **AI 功能不可用**：检查 `DEEPSEEK_API_KEY` 环境变量是否已设置、NeteaseCloudMusicApi 是否运行。

## 更多文档

- [STARTUP_GUIDE.md](STARTUP_GUIDE.md) — 详细启动指南与排查手册
- [PORT_CONFIG.md](PORT_CONFIG.md) — 端口分配与路由映射
- [RANK_FEATURE_DESIGN.md](RANK_FEATURE_DESIGN.md) — 排行榜功能设计
- [SUMMARY.md](SUMMARY.md) / [MIGRATION_REPORT.md](MIGRATION_REPORT.md) — 微服务拆分记录
