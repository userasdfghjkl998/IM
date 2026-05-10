# IM Server - 即时通讯服务端

基于 Go 语言构建的全功能即时通讯服务端，采用模块化架构设计，集成聊天、音视频通话、直播、短视频、AI 机器人等功能。

---

## 目录

- [技术栈](#技术栈)
- [系统架构](#系统架构)
- [功能模块总览](#功能模块总览)
- [核心功能](#核心功能)
- [扩展模块](#扩展模块)
- [WebSocket 实时通信](#websocket-实时通信)
- [数据库模型](#数据库模型)
- [API 接口文档](#api-接口文档)
- [环境变量配置](#环境变量配置)
- [功能开关](#功能开关)
- [中间件](#中间件)
- [国际化](#国际化-i18n)
- [错误码规范](#错误码规范)
- [构建与运行](#构建与运行)
  - [编译 Linux 服务端（详细步骤）](#编译-linux-服务端详细步骤)
  - [编译参数详解](#编译参数详解)
  - [常见编译问题排查](#常见编译问题排查)
- [宝塔面板部署方案](#宝塔面板部署方案)

---

## 技术栈

| 组件 | 技术 | 版本 |
|------|------|------|
| 语言 | Go | 1.24.4 |
| Web 框架 | Gin | 1.9.1 |
| WebSocket | Gorilla WebSocket | 1.5.4 |
| ORM | GORM | 1.25.5 |
| 数据库 | MySQL | 5.7+ / 8.0+ |
| 缓存 | Redis | 6.0+ |
| JWT 认证 | golang-jwt | 5.2.0 |
| 流媒体服务器 | SRS | 5.0 |
| WebRTC SFU | LiveKit | latest |
| 对象存储 | 本地 / 阿里云 OSS / AWS S3 / MinIO | - |
| 容器编排 | Docker Compose | 3.x |

### 主要依赖

```
github.com/gin-gonic/gin          — HTTP 框架
github.com/gorilla/websocket      — WebSocket 连接
gorm.io/gorm + gorm.io/driver/mysql — ORM + MySQL 驱动
github.com/redis/go-redis/v9      — Redis 客户端
github.com/golang-jwt/jwt/v5      — JWT 令牌
github.com/livekit/server-sdk-go/v2 — LiveKit SFU SDK
github.com/livekit/protocol       — LiveKit 协议
github.com/aliyun/aliyun-oss-go-sdk — 阿里云 OSS
github.com/aws/aws-sdk-go-v2      — AWS S3
github.com/minio/minio-go/v7      — MinIO
golang.org/x/crypto               — 密码加密
```

---

## 系统架构

```
┌─────────────────────────────────────────────────────────┐
│                      客户端 (Flutter / Web)               │
└──────────┬─────────────────┬────────────────┬───────────┘
           │ HTTP REST API   │ WebSocket      │ WebRTC
           ▼                 ▼                ▼
┌──────────────────────────────────────────────────────────┐
│                    IM Server (Go/Gin)                     │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────────┐  │
│  │ Handlers │ │ WebSocket│ │ Services │ │ Middleware  │  │
│  │ (路由层) │ │  Hub     │ │ (业务层) │ │ (中间件)    │  │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────────────┘  │
│       │            │            │                         │
│  ┌────┴─────┐ ┌────┴─────┐ ┌───┴──────┐                │
│  │Repository│ │  Cache   │ │ Storage  │                 │
│  │ (数据层) │ │ (缓存层) │ │ (存储层) │                 │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘                │
└───────┼────────────┼────────────┼───────────────────────┘
        ▼            ▼            ▼
   ┌─────────┐  ┌─────────┐  ┌──────────────────┐
   │  MySQL  │  │  Redis  │  │ Local/OSS/S3/MinIO│
   └─────────┘  └─────────┘  └──────────────────┘

   ┌─────────────────────────────────────────┐
   │         流媒体基础设施 (Docker)           │
   │  ┌─────┐   ┌────────┐   ┌────────────┐  │
   │  │ SRS │   │LiveKit │   │LiveKit     │  │
   │  │RTMP │   │WebRTC  │   │Egress      │  │
   │  │/HLS │   │SFU     │   │(混流)      │  │
   │  └─────┘   └────────┘   └────────────┘  │
   └─────────────────────────────────────────┘
```

### 目录结构

```
server/
├── cmd/server/main.go          # 入口文件，启动序列
├── internal/
│   ├── config/                 # 配置加载、功能开关
│   ├── middleware/              # JWT认证、CORS、限流、权限
│   ├── handlers/               # HTTP 请求处理器
│   ├── services/               # 业务逻辑层 + 服务容器
│   ├── repository/             # 数据访问层
│   ├── models/                 # GORM 数据模型
│   ├── websocket/              # WebSocket Hub + Client
│   ├── cache/                  # Redis 缓存管理
│   ├── storage/                # 文件存储抽象层
│   ├── events/                 # 事件总线
│   ├── routes/                 # 路由注册
│   ├── dto/                    # 数据传输对象
│   └── modules/                # 扩展模块 (模块化架构)
│       ├── smallvideo/         #   短视频模块
│       ├── livestream/         #   直播模块
│       ├── aibot/              #   AI 机器人模块
│       └── proxy/              #   代理池模块
├── pkg/
│   ├── errors/                 # 统一错误码
│   └── i18n/                   # 国际化 (5 种语言)
├── srs/                        # SRS 流媒体配置
├── docker-compose.srs.yml      # Docker Compose 编排
├── .env.example                # 环境变量模板
└── docs/                       # 设计文档
```

---

## 功能模块总览

| 模块 | 说明 | 默认状态 |
|------|------|---------|
| 用户系统 | 注册/登录/资料/设备管理/等级体系 | 开启 |
| 好友系统 | 好友请求/分组/黑名单/标签 | 开启 |
| 群组系统 | 创群/管理/公告/邀请链接 | 开启 |
| 消息系统 | 私聊/群聊/已读回执/消息撤回/离线消息 | 开启 |
| 音视频通话 | 1v1 语音/视频 (WebRTC) | 开启 |
| 群通话 | 多人语音/视频 (WebRTC Mesh) | 开启 |
| 朋友圈 | 动态发布/评论/点赞 | 开启 |
| 树洞 | 匿名发帖/评论 | 开启 |
| 漂流瓶 | 随机社交/捡瓶子 | 开启 |
| 附近的人 | 地理位置社交 | 开启 |
| 频道 | 公共频道/订阅/发布 | 开启 |
| 红包 | 个人/群红包/拼手气 | 开启 |
| 转账 | 好友间转账 | 开启 |
| 钱包 | 余额管理/充值/提现 | 开启 |
| 短视频 | 抖音风格推荐算法/评论/收藏 | 开启 |
| 直播 | RTMP推流/连麦/礼物/PK/弹幕 | 开启 |
| AI 机器人 | 主动式社交机器人/多 AI 供应商 | 开启 |
| 代理池 | 视频中继/健康检查/熔断 | 开启 |
| 表情包 | 表情商店/自定义表情 | 开启 |
| 客服系统 | 在线客服/FAQ/帮助中心 | 开启 |
| 管理后台 | 仪表盘/用户管理/内容审核/权限体系 | 开启 |

---

## 核心功能

### 1. 用户系统

- 多方式注册登录：用户名 / 手机号 / 邮箱
- 短信验证码：支持腾讯云、阿里云、UniSMS、互亿无线、Textbelt 五大服务商
- JWT Token 认证，支持自定义过期时间
- 用户资料管理：头像、昵称、签名、性别、生日
- 设备管理与多端登录控制
- 等级体系：10 级用户等级，经验值升降级
- 签到系统：每日签到获得金豆/积分
- 二维码名片：个人/群组 QR Code
- 邀请码系统

### 2. 社交系统

**好友模块**：
- 好友请求 / 接受 / 拒绝
- 自定义好友分组
- 好友备注与标签
- 黑名单管理

**群组模块**：
- 创建群组（可设上限）
- 群主/管理员/成员 三级权限
- 群公告管理
- 群邀请链接（带过期时间）
- 群成员踢出/禁言
- 群主转让
- 加群审核

### 3. 消息系统

- 私聊 / 群聊消息
- 消息类型：文本、图片、语音、视频、文件、位置、红包、转账
- 已读回执（私聊 + 群聊）
- 消息撤回（2 分钟内）
- 离线消息存储与推送
- 消息收藏
- 消息搜索
- 输入状态提示

### 4. 音视频通话

**1v1 通话**：
- WebRTC 点对点
- 语音 / 视频通话
- STUN/TURN 穿透
- 来电通知 + 铃声

**群通话**：
- WebRTC Mesh 拓扑（最多 9 人）
- 群语音 / 视频
- 麦克风/摄像头独立控制
- 来电横幅通知

### 5. 支付系统

**红包**：
- 个人红包 / 群红包
- 拼手气红包
- 24 小时未领取自动退款

**转账**：好友间即时转账，转账记录

**钱包**：余额查询、充值 / 提现、交易记录、管理端余额调整

### 6. 内容社区

**朋友圈**：图文/视频动态、评论/点赞、可见范围控制

**树洞**：匿名发帖/评论、热门/置顶

**漂流瓶**：扔瓶子 / 捡瓶子、随机社交

**附近的人**：GPS 位置发现、距离排序、隐私控制

**频道**：创建/订阅、频道消息发布、管理员管理、消息置顶

---

## 扩展模块

### 短视频模块 (`modules/smallvideo/`)

抖音风格短视频平台，内置推荐算法。

**核心特性**：
- 视频发布 / 删除 / 搜索
- 点赞 / 评论 / 收藏 / 分享
- 关注创作者
- 付费视频（预览 + 购买）
- 内容举报 / 审核

**推荐算法（4 层）**：

| 层级 | 说明 |
|------|------|
| 评分层 | `总分 = (点赞×1.2 + 评论×2.0 + 收藏×3.0 + 分享×4.0 + 观看深度×3.0 + 完播率×5.0 + 停留深度×6.0) × 时间衰减 × 质量因子` |
| 分发池 | 初级(300曝光) → 二级(3000) → 三级(30000) → 全量 |
| Feed 组装 | 60% 兴趣推荐 + 20% 热门 + 10% 探索 + 10% 关注 |
| 用户画像 | 基于观看、点赞、评论行为动态更新标签权重 |

**晋级条件**：初级→二级 互动率>5%，二级→三级 互动率>3%，三级→全量 互动率>2%

**后台任务（3 个协程）**：
- 30 分钟：批量重算视频评分
- 24 小时：衰减用户兴趣 + 清理旧观看记录
- 5 分钟：构建标签召回缓存

**数据库表（19 张）**：
`small_videos` `small_video_categories` `small_video_musics` `small_video_tags` `small_video_tag_relations` `small_video_likes` `small_video_comments` `small_video_comment_likes` `small_video_collects` `small_video_collect_folders` `small_video_shares` `small_video_views` `small_video_follows` `small_video_reports` `small_video_scores` `small_video_user_interests` `small_video_distributions` `small_video_watch_history` `small_video_purchases`

---

### 直播模块 (`modules/livestream/`)

完整直播平台，支持 RTMP 推流、LiveKit SFU 连麦、礼物打赏、PK 对战。

**核心特性**：
- RTMP 推流到 SRS，HTTP-FLV / HLS 拉流
- LiveKit SFU 连麦（最多 1 主播 + 6 嘉宾）
- Egress 混流（多路视频合成一路推 SRS）
- 弹幕系统（滚动/顶部/底部）
- 礼物打赏（26 种礼物，4 种动画等级：横幅/居中/全屏/连击）
- NFT 虚拟礼物（限量/可交易/稀有度等级）
- PK 对战（双方主播积分比拼）
- 付费直播（单次/月卡票价，预览模式）
- 付费连线（1v1 语音/视频，按分钟计费）
- 房管系统（禁言/踢出/封禁）
- 敏感词过滤（Trie 树匹配）
- 主播收入仪表盘
- 预约直播 + 开播通知
- 直播回放录制

**流媒体架构**：

```
主播 OBS/手机
    │ RTMP push
    ▼
┌─────────┐    HTTP-FLV / HLS    ┌────────┐
│   SRS   │ ──────────────────── │ 观众端  │
│ :1935   │                      └────────┘
└─────────┘
    ▲ callback
    │ on_publish / on_unpublish / on_play
    ▼
┌──────────────┐
│  IM Server   │
│  :8080       │
└──────┬───────┘
       │ LiveKit SDK
       ▼
┌──────────────┐    Egress RTMP    ┌─────────┐
│   LiveKit    │ ─────────────────│   SRS   │
│   :7880      │  (混流推送)       │ _mix.flv│
└──────────────┘                   └─────────┘
```

**数据库表（16 张）**：
`livestreams` `livestream_categories` `livestream_viewers` `livestream_gifts` `livestream_gift_records` `livestream_danmakus` `livestream_bans` `livestream_records` `livestream_tickets` `livestream_co_hosts` `livestream_pks` `livestream_paid_sessions` `livestream_nft_gifts` `livestream_nft_transfers` `livestream_moderators` `sensitive_words`

---

### AI 机器人模块 (`modules/aibot/`)

主动式社交机器人系统，模拟真人社交行为。

**核心特性**：
- 6 种人设：友善型、知性型、幽默型、暖心型、创意型、佛系型
- 10 个社交圈：大学生、游戏、夜猫子、上班族、健身、艺术、美食、旅游、父母、阅读
- 关系评分（0-100）：热络 → 温暖 → 冷淡 → 疏远 → 休眠
- 行为节律：活跃/忙碌/离开/睡眠 四种状态
- 5 种生活类型调度：学生、上班族、夜猫子、自由职业者、家长
- 注意力预算系统
- 延迟回复（"刚看到"消息，1-3 天后发送）

**AI 多供应商支持（7 家）**：

| 供应商 | 环境变量前缀 | 特点 |
|--------|-------------|------|
| OpenAI | `OPENAI_*` | GPT 系列 |
| Anthropic | `ANTHROPIC_*` | Claude 系列 |
| DeepSeek | `DEEPSEEK_*` | 中文聊天极强，低价格 |
| Gemini | `GEMINI_*` | 免费 1000 次/天 |
| Groq | `GROQ_*` | 完全免费，30 RPM |
| SiliconFlow | `SILICONFLOW_*` | 注册送 $1 额度 |
| 豆包 | `DOUBAO_*` | 字节跳动，中文优秀 |

**5 个 AI 功能模块**：CHAT（聊天）、FLIRT（情感对话）、COMMENT（评论生成）、SUPPORT（客服）、MOD（内容审核）

**配置优先级**：Bot 个体配置 > 模块级 (`AI_<MODULE>_*`) > 全局 (`AIBOT_*`) > 自动推断 > 硬编码默认

**后台引擎（9 个并发协程）**：

| 协程 | 周期 | 功能 |
|------|------|------|
| taskPollLoop | 5 秒 | 轮询任务队列，执行 16 种任务 |
| contentSchedulerLoop | 2 小时 | 触发朋友圈/树洞发帖 |
| videoSchedulerLoop | 30 分钟 | 抓取视频、匹配兴趣发布 |
| globalEngagementLoop | 1 小时 | 随机互动（点赞、评论） |
| botSocialLoop | 3 小时 | Bot 间社交（70% 同圈偏好） |
| relationshipDecayLoop | 6 小时 | 关系分衰减 + 再激活 |
| lifeDrivenContentLoop | 30 分钟 | 基于生活节律的活动调度 |
| livestreamSchedulerLoop | 15 分钟 | 自动开播（3 场/天，120 分钟/场） |

**16 种任务类型**：好友请求、初次聊天、回复消息、发朋友圈、发树洞、发视频、点赞朋友圈、评论朋友圈、点赞视频、评论视频、观看视频、收藏视频、分享视频、Bot 互赞、Bot 互评、延迟跟进

---

### 代理池模块 (`modules/proxy/`)

代理池管理系统，用于视频中继和爬虫代理。

**核心特性**：
- 代理评分：`score = 成功率×0.4 + 延迟分×0.3 + 新鲜度×0.3`
- 熔断机制：连续 5 次失败 → Dead（30 分钟冷却）→ 恢复
- 视频中继端点：`GET /api/video/relay?url=<encoded>` 支持 Range 请求
- 浏览器指纹伪装 / SSRF 防护
- 代理源 API 管理（JSON/Text 格式解析）

**后台任务（3 个协程）**：proxyRefreshLoop(30分钟)、healthCheckLoop(15分钟)、cleanupLoop(1小时)

**数据库表（3 张）**：`proxy_records` `proxy_sources` `proxy_usage_logs`

---

## WebSocket 实时通信

连接地址：`ws://<host>:<port>/ws?token=<JWT>&device=<web|android|ios>`

### 消息类型

#### 聊天消息

| 类型 | 方向 | 说明 |
|------|------|------|
| `chat` | 双向 | 聊天消息（私聊/群聊） |
| `read` | 双向 | 已读回执 |
| `typing` | C→S | 正在输入提示 |
| `recall` | 双向 | 消息撤回 |

#### 状态通知

| 类型 | 方向 | 说明 |
|------|------|------|
| `online` | S→C | 用户上线通知 |
| `offline` | S→C | 用户离线通知 |
| `notification` | S→C | 系统通知 |
| `red_packet` | S→C | 红包通知 |
| `group_settings_update` | S→C | 群设置变更 |
| `group_join_request` | S→C | 入群申请通知 |

#### 1v1 通话

| 类型 | 方向 | 说明 |
|------|------|------|
| `call` | 双向 | 通话控制 |
| `signal` | 双向 | WebRTC 信令 |
| `call_offer` | C→S | 发起通话 |
| `call_answer` | C→S | 接听通话 |
| `call_candidate` | C→S | ICE 候选 |
| `call_hangup` | C→S | 挂断 |

#### 群通话

| 类型 | 方向 | 说明 |
|------|------|------|
| `group_call` | C→S | 群通话控制 |
| `group_call_signal` | C→S | 群通话 WebRTC 信令 |

#### 短视频

| 类型 | 方向 | 说明 |
|------|------|------|
| `video_feed_request` | C→S | 请求推荐 Feed |
| `video_feed` | S→C | 返回推荐视频列表 |

#### 直播

| 类型 | 方向 | 说明 |
|------|------|------|
| `livestream_join` | C→S | 加入直播间 |
| `livestream_leave` | C→S | 离开直播间 |
| `livestream_danmaku` | S→C | 弹幕消息 |
| `livestream_gift` | S→C | 礼物通知 |
| `livestream_viewer_update` | S→C | 观众数更新 |
| `livestream_like` | S→C | 点赞通知 |
| `livestream_ban` | S→C | 禁言通知 |
| `livestream_end` | S→C | 直播结束 |
| `livestream_cohost_request` | S→C | 连麦请求 |
| `livestream_cohost_accept` | S→C | 连麦接受 |
| `livestream_cohost_reject` | S→C | 连麦拒绝 |
| `livestream_cohost_end` | S→C | 连麦结束 |
| `livestream_cohost_token` | S→C | LiveKit Token 推送 |
| `livestream_cohost_mute` | 双向 | 连麦静音控制 |
| `livestream_stream_switch` | S→C | 流地址切换通知 |
| `livestream_pk_*` | S→C | PK 对战事件 |
| `livestream_paid_signal` | 双向 | 付费连线信令 |

---

## 数据库模型

### 核心表（41+ 张自动迁移）

#### 用户相关

| 表名 | 说明 |
|------|------|
| `users` | 用户账号（用户名/邮箱/手机/密码/角色/等级） |
| `user_settings` | 用户设置（语言/通知/隐私） |
| `user_online_status` | 在线状态 |
| `user_levels` | 等级定义（1-10 级，经验/权益） |
| `devices` | 登录设备记录 |

#### 社交关系

| 表名 | 说明 |
|------|------|
| `friends` | 好友关系 |
| `friend_requests` | 好友请求 |
| `friend_groups` | 好友分组 |
| `blacklists` | 黑名单 |

#### 群组相关

| 表名 | 说明 |
|------|------|
| `groups` | 群信息 |
| `group_members` | 群成员 |
| `group_requests` | 入群请求 |
| `group_calls` | 群通话记录 |
| `group_share_links` | 邀请链接 |

#### 消息相关

| 表名 | 说明 |
|------|------|
| `messages` | 聊天消息 |
| `conversations` | 会话列表 |
| `message_ext` | 消息扩展 |
| `message_favorites` | 收藏消息 |
| `message_logs` | 消息审计日志 |
| `message_read_receipts` | 已读回执 |

#### 金融交易

| 表名 | 说明 |
|------|------|
| `wallets` | 用户钱包 |
| `wallet_logs` | 交易流水 |
| `red_packets` | 红包记录 |
| `transfers` | 转账记录 |

#### 内容社区

| 表名 | 说明 |
|------|------|
| `moments` | 朋友圈 |
| `moment_comments` | 朋友圈评论 |
| `moment_likes` | 朋友圈点赞 |
| `tree_holes` | 树洞 |
| `tree_hole_comments` | 树洞评论 |
| `drift_bottles` | 漂流瓶 |

#### 其他

| 表名 | 说明 |
|------|------|
| `calls` | 1v1 通话记录 |
| `emojis` / `emoji_packs` | 表情包 |
| `notifications` | 系统通知 |
| `admins` | 管理员 |
| `system_configs` | 动态系统配置 |

### 模块表

- **短视频**：19 张表
- **直播**：16 张表
- **AI 机器人**：8 张表
- **代理池**：3 张表

---

## API 接口文档

### 公开接口（无需认证）

#### 认证

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/auth/register` | 注册 |
| POST | `/api/auth/login` | 登录 |
| POST | `/api/auth/send-code` | 发送验证码 |
| POST | `/api/auth/verify-code` | 验证验证码 |
| POST | `/api/auth/reset-password` | 重置密码 |
| POST | `/api/auth/refresh-token` | 刷新 Token |
| POST | `/api/admin/login` | 管理员登录 |
| GET | `/api/system/features` | 功能开关列表 |

#### 短视频（公开）

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/smallvideo/hot` | 热门视频 |
| GET | `/api/smallvideo/search` | 搜索视频 |
| GET | `/api/smallvideo/categories` | 分类列表 |
| GET | `/api/smallvideo/tags/hot` | 热门话题 |
| GET | `/api/smallvideo/:id` | 视频详情 |
| GET | `/api/smallvideo/:id/comments` | 视频评论 |
| GET | `/api/smallvideo/user/:user_id` | 用户视频列表 |

#### 直播（公开）

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/livestream/live` | 正在直播列表 |
| GET | `/api/livestream/search` | 搜索直播 |
| GET | `/api/livestream/categories` | 分类列表 |
| GET | `/api/livestream/gifts` | 礼物列表 |
| GET | `/api/livestream/:id` | 直播详情 |
| POST | `/api/livestream/callback/*` | SRS 流事件回调 |

### 需认证接口（Authorization: Bearer Token）

#### 用户

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/user/profile` | 获取个人资料 |
| PUT | `/api/user/profile` | 更新资料 |
| PUT | `/api/user/avatar` | 更新头像 |
| PUT | `/api/user/password` | 修改密码 |
| GET | `/api/user/settings` | 获取设置 |
| PUT | `/api/user/settings` | 更新设置 |
| GET | `/api/user/:id` | 查看他人资料 |
| GET | `/api/user/search` | 搜索用户 |
| POST | `/api/user/checkin` | 每日签到 |
| GET | `/api/user/level` | 等级信息 |

#### 好友

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/friends` | 好友列表 |
| POST | `/api/friends/request` | 发送好友请求 |
| POST | `/api/friends/handle` | 处理好友请求 |
| DELETE | `/api/friends/:id` | 删除好友 |
| POST | `/api/blacklist` | 拉黑 |
| DELETE | `/api/blacklist/:id` | 取消拉黑 |

#### 群组

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/groups` | 创建群 |
| GET | `/api/groups` | 我的群列表 |
| GET | `/api/groups/:id` | 群详情 |
| PUT | `/api/groups/:id` | 更新群信息 |
| POST | `/api/groups/:id/join` | 加入群 |
| POST | `/api/groups/:id/leave` | 退出群 |
| POST | `/api/groups/:id/kick` | 踢出成员 |
| POST | `/api/groups/:id/transfer` | 转让群主 |

#### 消息

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/messages` | 消息列表 |
| POST | `/api/messages` | 发送消息 |
| POST | `/api/messages/recall` | 撤回消息 |
| POST | `/api/messages/read` | 标记已读 |
| GET | `/api/messages/search` | 搜索消息 |
| GET | `/api/conversations` | 会话列表 |

#### 短视频（认证）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/smallvideo` | 发布视频 |
| DELETE | `/api/smallvideo/:id` | 删除视频 |
| GET | `/api/smallvideo/feed` | 推荐 Feed |
| GET | `/api/smallvideo/following` | 关注 Feed |
| POST | `/api/smallvideo/:id/like` | 点赞 |
| POST | `/api/smallvideo/:id/comment` | 评论 |
| POST | `/api/smallvideo/:id/collect` | 收藏 |
| POST | `/api/smallvideo/:id/view` | 记录观看 |
| POST | `/api/smallvideo/creator/:id/follow` | 关注创作者 |

#### 直播（认证）

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/livestream` | 创建直播 |
| POST | `/api/livestream/:id/start` | 开始直播 |
| POST | `/api/livestream/:id/end` | 结束直播 |
| POST | `/api/livestream/:id/join` | 进入直播间 |
| POST | `/api/livestream/:id/gift` | 送礼物 |
| POST | `/api/livestream/:id/danmaku` | 发弹幕 |
| POST | `/api/livestream/:id/cohost/request` | 连麦请求 |
| POST | `/api/livestream/:id/cohost/accept` | 接受连麦 |
| POST | `/api/livestream/:id/cohost/end` | 结束连麦 |
| POST | `/api/livestream/:id/pk/invite` | 邀请 PK |
| POST | `/api/livestream/:id/ban` | 禁言/踢人 |
| POST | `/api/livestream/:id/ticket` | 购买门票 |
| POST | `/api/livestream/:id/paid-session/request` | 请求付费连线 |

#### 文件上传

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/upload/image` | 上传图片 |
| POST | `/api/upload/avatar` | 上传头像 |
| POST | `/api/upload/video` | 上传视频 |
| POST | `/api/upload/file` | 上传文件 |

#### 其他

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/call` | 发起通话 |
| GET | `/api/call/records` | 通话记录 |
| GET/POST | `/api/moments/*` | 朋友圈 CRUD |
| GET/POST | `/api/tree-holes/*` | 树洞 CRUD |
| GET/POST | `/api/drift-bottles/*` | 漂流瓶 CRUD |
| GET/POST | `/api/nearby/*` | 附近的人 |
| GET/POST | `/api/channel/*` | 频道 |
| GET/POST | `/api/wallet/*` | 钱包 |
| GET/POST | `/api/red-packet/*` | 红包 |
| GET/POST | `/api/qrcode/*` | 二维码 |

### 管理后台接口 (`/admin`)

> 所有管理接口需 Admin JWT Token

#### 仪表盘与统计

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/admin/dashboard` | 总览数据 |
| GET | `/admin/dashboard/system` | 系统指标 |
| GET | `/admin/stats/overview` | 统计概览 |
| GET | `/admin/stats/users` | 用户统计 |
| GET | `/admin/stats/messages` | 消息统计 |

#### 核心管理

| 模块 | 路径前缀 | 操作 |
|------|---------|------|
| 用户管理 | `/admin/users` | 列表/创建/详情/编辑/禁用/删除/警告 |
| 群组管理 | `/admin/groups` | 列表/详情/编辑/删除 |
| 消息管理 | `/admin/messages` | 列表/删除 |
| 聊天记录 | `/admin/chat-logs` | 列表/统计/导出/详情 |
| 朋友圈 | `/admin/moments` | 列表/删除 |
| 树洞 | `/admin/tree-holes` | 列表/详情/状态/置顶/删除 |
| 漂流瓶 | `/admin/drift-bottles` | 列表/统计/状态/删除 |
| 附近的人 | `/admin/nearby` | 用户位置/配置/清理 |
| 通话管理 | `/admin/call` | 统计/列表/删除 |

#### RBAC 权限体系

| 模块 | 路径前缀 | 操作 |
|------|---------|------|
| 管理员 | `/admin/admins` | CRUD + 重置密码 |
| 角色 | `/admin/roles` | CRUD + 权限分配 + 菜单分配 |
| 权限 | `/admin/permissions` | CRUD + 模块列表 |
| 菜单 | `/admin/menus` | CRUD |
| 操作日志 | `/admin/logs` | 列表/清除 |

#### 系统配置

| 方法 | 路径 | 说明 |
|------|------|------|
| GET/PUT | `/admin/settings` | 系统设置 |
| GET/POST/PUT/DELETE | `/admin/config/*` | 动态配置 CRUD |
| POST | `/admin/config/reload` | 重载缓存配置 |
| GET/PUT | `/admin/sms/*` | 短信服务商管理 |

#### 运营管理

| 模块 | 路径前缀 | 操作 |
|------|---------|------|
| 表情包 | `/admin/emoji-packs` + `/admin/emojis` | CRUD + 排序 + 批量 |
| 客服 | `/admin/customer-services` | CRUD |
| FAQ | `/admin/customer-service-faqs` | CRUD + 分类 |
| 帮助中心 | `/admin/help-*` | 分类/文章/反馈 |
| 钱包 | `/admin/wallet` | 配置/统计/余额调整/充值提现审核 |
| 等级 | `/admin/levels` | 配置/降级日志 |
| 通知 | `/admin/notifications` | 系统公告/活动通知 |

#### 模块管理

| 模块 | 路径前缀 | 操作 |
|------|---------|------|
| AI 机器人 | `/admin/proactive-bots` | 列表/批量创建/统计/社交圈/引擎控制 |
| 代理池 | `/admin/proxy` | 状态/列表/代理源/刷新/健康检测 |
| 短视频 | 通过模块路由 | 后台审核管理 |
| 直播 | 通过模块路由 | 后台审核管理 |
| 爬虫 | `/admin/crawler` | 状态/触发/启停 |

---

## 环境变量配置

> 完整配置参考 `.env.example`

### 应用与服务器

```bash
APP_ENV=development          # development | production
SERVER_HOST=0.0.0.0          # 监听地址
SERVER_PORT=8080             # 监听端口
SERVER_MODE=debug            # debug | release | test
```

### 数据库

```bash
# 单机模式
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=im_db
DB_MAX_IDLE_CONNS=10
DB_MAX_OPEN_CONNS=100
DB_CONN_MAX_LIFETIME=3600    # 秒

# 读写分离（可选）
DB_ENABLE_REPLICA=false
DB_MASTER_HOST / DB_SLAVE1_HOST / DB_SLAVE2_HOST ...
```

### Redis

```bash
# 单机模式
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0
REDIS_POOL_SIZE=100

# 模式选择: standalone | replica | sentinel | cluster
REDIS_MODE=standalone
# 哨兵: REDIS_SENTINEL_ADDRS / REDIS_SENTINEL_MASTER
# 集群: REDIS_CLUSTER_ADDRS
```

### JWT

```bash
JWT_SECRET=your-secret-change-in-production
JWT_EXPIRE_HOURS=168         # 7 天
```

### WebRTC

```bash
STUN_SERVER=stun:stun.l.google.com:19302
TURN_SERVER=                 # 可选
TURN_USER=
TURN_PASS=
```

### LiveKit（连麦 SFU）

```bash
LIVEKIT_URL=ws://localhost:7880
LIVEKIT_API_KEY=devkey
LIVEKIT_API_SECRET=secret
LIVEKIT_MIXER_ENABLED=true
```

### 文件上传

```bash
UPLOAD_PATH=./uploads
MAX_UPLOAD_SIZE=50           # MB
ALLOWED_FILE_TYPES=jpg,jpeg,png,gif,mp4,mp3,wav,pdf,doc,docx
```

### 邮件

```bash
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_app_password
SMTP_FROM_NAME=IM System
```

### AI 机器人

```bash
AIBOT_PROVIDER=deepseek     # openai|anthropic|deepseek|gemini|groq|siliconflow|doubao
AIBOT_MODEL=deepseek-chat
AIBOT_API_KEY=your_api_key
AIBOT_TEMPERATURE=0.8
AIBOT_MAX_TOKENS=500

# 模块级覆盖（可选）
# AI_CHAT_PROVIDER / AI_FLIRT_PROVIDER / AI_COMMENT_PROVIDER / AI_SUPPORT_PROVIDER / AI_MOD_PROVIDER
```

---

## 功能开关

所有功能开关可在运行时通过管理后台动态切换：

| 功能 | 配置键 | 默认 |
|------|--------|------|
| 开放注册 | `registration` | true |
| 手机号登录 | `phone_login` | true |
| 邮箱登录 | `email_login` | true |
| 朋友圈 | `moment` | true |
| 树洞 | `tree_hole` | true |
| 漂流瓶 | `drift_bottle` | true |
| 附近的人 | `nearby` | true |
| 红包 | `red_packet` | true |
| 转账 | `transfer` | true |
| 钱包 | `wallet` | true |
| 短视频 | `small_video` | true |
| 直播 | `livestream` | true |
| AI 机器人 | `ai_bot` | false |
| 主动式机器人 | `proactive_bot` | true |
| 语音通话 | `voice_call` | true |
| 视频通话 | `video_call` | true |
| 频道 | `channel` | true |
| Stories | `story` | true |
| 代理池 | `proxy` | true |

---

## 中间件

| 中间件 | 说明 |
|--------|------|
| JWT 认证 | 验证 `Authorization: Bearer <token>`，提取 user_id |
| 管理员认证 | JWT + IsAdmin 标识验证 |
| CORS | 跨域请求处理 |
| 全局限流 | 100 次/分钟/IP |
| 认证限流 | 10 次/分钟/IP（防暴力破解） |
| 上传限流 | 30 次/分钟/IP |
| 消息限流 | 5 条/秒/用户 |
| 权限检查 | RBAC 权限模型 |
| 操作日志 | 记录管理员 API 调用 |

限流后端：内存模式（sync.Map）/ Redis 模式（分布式）

---

## 国际化 (i18n)

支持 5 种语言，200+ 翻译键：

| 语言 | 文件 |
|------|------|
| English | `pkg/i18n/lang_en.go` |
| 简体中文 | `pkg/i18n/lang_zh_cn.go` |
| 繁體中文 | `pkg/i18n/lang_zh_tw.go` |
| Français | `pkg/i18n/lang_fr.go` |
| हिन्दी | `pkg/i18n/lang_hi.go` |

---

## 错误码规范

| 范围 | 模块 | 示例 |
|------|------|------|
| 1000-1999 | 通用 | 参数错误、未授权、服务器错误 |
| 2000-2999 | 用户 | 用户不存在、密码错误、Token 过期 |
| 3000-3999 | 好友 | 已是好友、被拉黑、好友数上限 |
| 4000-4999 | 群组 | 群不存在、非群成员、群已满 |
| 5000-5999 | 消息 | 消息不存在、发送失败、撤回超时 |
| 6000-6999 | 钱包 | 余额不足、钱包不存在 |
| 7000-7999 | 直播 | 直播不存在、直播已结束 |
| 8000-8999 | 视频 | 视频不存在、上传失败 |
| 9000-9999 | AI | Bot 不存在、额度超限 |

---

## 构建与运行

### 环境要求

| 依赖 | 版本 | 说明 |
|------|------|------|
| Go | 1.24.4+ | 编译器，本项目使用 `go 1.24.4` |
| Git | 2.0+ | 拉取依赖需要 |
| GCC | 可选 | 本项目纯 Go（CGO_ENABLED=0），无需 C 编译器 |

> **关键信息**：本项目**不依赖 CGO**，所有依赖均为纯 Go 实现（MySQL 驱动 `go-sql-driver/mysql`、无 SQLite），因此可以直接交叉编译，无需目标平台的 C 工具链。

### 快速开始（本地开发）

```bash
cd server
cp .env.example .env        # 复制并编辑配置文件
go mod download              # 下载所有依赖
go run ./cmd/server/main.go  # 直接运行（开发模式）
```

### 编译 Linux 服务端（详细步骤）

#### 方式一：本地交叉编译（推荐，无需 Linux 环境）

Go 天生支持交叉编译，在 Windows / macOS 上即可直接编译出 Linux 二进制文件。

**Windows（CMD）：**

```cmd
cd E:\env\project\im\server

:: 设置环境变量（当前会话生效）
set GOOS=linux
set GOARCH=amd64
set CGO_ENABLED=0

:: 编译（输出文件无 .exe 后缀）
go build -o im-server -ldflags="-s -w" ./cmd/server/main.go

:: 编译完成后还原环境变量（避免影响后续操作）
set GOOS=
set GOARCH=
set CGO_ENABLED=
```

**Windows（PowerShell）：**

```powershell
cd E:\env\project\im\server

# 使用环境变量前缀方式（仅对当前命令生效）
$env:GOOS="linux"; $env:GOARCH="amd64"; $env:CGO_ENABLED="0"
go build -o im-server -ldflags="-s -w" ./cmd/server/main.go

# 清除环境变量
Remove-Item Env:GOOS; Remove-Item Env:GOARCH; Remove-Item Env:CGO_ENABLED
```

**macOS / Linux：**

```bash
cd server

# 单行写法（环境变量仅对当前命令生效）
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -o im-server -ldflags="-s -w" ./cmd/server/main.go
```

**编译不同 CPU 架构：**

```bash
# x86_64 服务器（最常见，阿里云/腾讯云/AWS 默认）
GOOS=linux GOARCH=amd64 go build -o im-server-amd64 -ldflags="-s -w" ./cmd/server/main.go

# ARM64 服务器（华为鲲鹏、AWS Graviton、树莓派等）
GOOS=linux GOARCH=arm64 go build -o im-server-arm64 -ldflags="-s -w" ./cmd/server/main.go
```

> **如何确认服务器架构？** 在服务器上执行 `uname -m`，输出 `x86_64` 选 amd64，输出 `aarch64` 选 arm64。

#### 方式二：在 Linux 服务器上编译

如果不想交叉编译，可以直接在目标服务器上安装 Go 并编译。

**步骤 1：安装 Go 1.24.4**

```bash
# 下载 Go（amd64）
wget https://go.dev/dl/go1.24.4.linux-amd64.tar.gz

# 如果是 ARM64 服务器
# wget https://go.dev/dl/go1.24.4.linux-arm64.tar.gz

# 删除旧版本（如有）并解压
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.24.4.linux-amd64.tar.gz

# 配置环境变量（写入 ~/.bashrc 或 ~/.profile）
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
echo 'export GOPATH=$HOME/go' >> ~/.bashrc
echo 'export PATH=$PATH:$GOPATH/bin' >> ~/.bashrc
source ~/.bashrc

# 验证安装
go version
# 预期输出: go version go1.24.4 linux/amd64
```

**步骤 2：设置 Go 国内代理（国内服务器必须）**

```bash
# 使用七牛云 Go 代理（推荐国内）
go env -w GOPROXY=https://goproxy.cn,direct

# 或阿里云代理
# go env -w GOPROXY=https://mirrors.aliyun.com/goproxy/,direct

# 验证
go env GOPROXY
```

> **注意**：如果不设置代理，国内服务器下载依赖会非常慢甚至超时。

**步骤 3：上传源码并编译**

```bash
# 通过宝塔文件管理器或 scp 上传 server/ 目录
# scp -r ./server/ root@your-server:/www/wwwroot/im-server/

cd /www/wwwroot/im-server

# 下载依赖
go mod download

# 编译（生产环境推荐加 ldflags 缩小体积）
CGO_ENABLED=0 go build -o im-server -ldflags="-s -w" ./cmd/server/main.go

# 赋予执行权限
chmod +x im-server

# 验证编译结果
./im-server --version 2>/dev/null || file im-server
# 预期输出: im-server: ELF 64-bit LSB executable, x86-64 ...
```

### 编译参数详解

| 参数 | 作用 | 推荐 |
|------|------|------|
| `CGO_ENABLED=0` | 禁用 CGO，生成纯静态二进制 | 始终使用 |
| `-ldflags="-s -w"` | 去除符号表和调试信息，减小约 30% 体积 | 生产环境使用 |
| `-trimpath` | 去除编译路径信息，安全 + 可复现 | 可选 |
| `-tags netgo` | 使用纯 Go 网络实现 | 一般不需要 |

**完整生产编译命令（推荐）：**

```bash
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
  go build -o im-server \
  -ldflags="-s -w" \
  -trimpath \
  ./cmd/server/main.go
```

编译产物约 30-50 MB（取决于依赖），加 `-ldflags="-s -w"` 后约 20-35 MB。

### 编译后验证

```bash
# 检查文件类型（确认是 Linux ELF 格式）
file im-server
# ✓ im-server: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked ...

# 检查文件大小
ls -lh im-server
# 约 25-35 MB

# 上传到服务器后测试运行（确保 .env 已配置）
./im-server
# 应看到启动 Logo 和 "[1/5] 加载配置..." 等日志
```

### 上传编译好的二进制到服务器

```bash
# 方式1: scp 上传
scp im-server root@your-server:/www/wwwroot/im-server/

# 方式2: 通过宝塔面板「文件管理」上传

# 方式3: rsync（增量同步，适合频繁更新）
rsync -avz --progress im-server root@your-server:/www/wwwroot/im-server/

# 上传后赋予执行权限
ssh root@your-server "chmod +x /www/wwwroot/im-server/im-server"
```

### 常见编译问题排查

| 问题 | 原因 | 解决 |
|------|------|------|
| `go: module download ... timeout` | 国内网络无法访问 Go 模块源 | 设置 `GOPROXY=https://goproxy.cn,direct` |
| `cannot find package` | 依赖未下载 | 执行 `go mod download` |
| 编译出的文件无法在服务器运行 | GOOS/GOARCH 不匹配 | 检查 `uname -m`，确认使用正确的 GOARCH |
| `permission denied` | 文件无执行权限 | `chmod +x im-server` |
| 编译很慢（>5分钟） | 首次编译需下载+编译所有依赖 | 正常现象，后续增量编译很快 |
| `signal: killed` | 服务器内存不足（<1GB） | 加 swap 或在本地交叉编译 |
| Windows 编译出的文件有 `.exe` 后缀 | 未设置 `GOOS=linux` | 设置环境变量后重新编译 |

### Makefile（可选）

如需频繁编译，可创建 `Makefile` 简化操作：

```makefile
APP_NAME=im-server
MAIN=./cmd/server/main.go
LDFLAGS=-ldflags="-s -w"

.PHONY: build build-linux build-arm64 run clean

build:
	go build -o $(APP_NAME) $(LDFLAGS) $(MAIN)

build-linux:
	CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o $(APP_NAME) $(LDFLAGS) -trimpath $(MAIN)

build-arm64:
	CGO_ENABLED=0 GOOS=linux GOARCH=arm64 go build -o $(APP_NAME)-arm64 $(LDFLAGS) -trimpath $(MAIN)

run:
	go run $(MAIN)

clean:
	rm -f $(APP_NAME) $(APP_NAME)-arm64
```

```bash
make build-linux    # 交叉编译 Linux amd64
make build-arm64    # 交叉编译 Linux arm64
make run            # 本地开发运行
```

### 启动序列

服务启动时按顺序初始化以下组件：

1. 加载 `.env` 配置
2. 初始化 MySQL（支持主从读写分离）+ 自动迁移 41+ 张表
3. 初始化 Redis（支持 standalone/sentinel/cluster）
4. 初始化 WebSocket Hub + 消息日志 + 离线消息
5. 初始化系统配置 + 红包自动退款 + 管理员服务
6. 初始化服务容器 + 直播回调
7. 初始化 AI 机器人引擎（9 个协程）
8. 初始化代理池（3 个协程）+ 爬虫 + 分布式限流
9. 初始化推荐引擎（3 个协程）+ Web Push
10. 注册路由 → 启动 HTTP 服务 → 监听优雅退出（SIGINT/SIGTERM）

### 运行时要求

服务运行依赖以下外部服务（需提前启动）：

| 服务 | 必须 | 端口 | 说明 |
|------|------|------|------|
| MySQL | 是 | 3306 | 主数据库，启动时自动建表 |
| Redis | 是 | 6379 | 缓存 + 在线状态 + 限流 |
| SRS | 否 | 1935/8088 | 直播推拉流（开启直播功能时需要） |
| LiveKit | 否 | 7880-7882 | WebRTC SFU（开启连麦功能时需要） |

---

## 宝塔面板部署方案

### 一、服务器要求

| 项目 | 最低配置 | 推荐配置 |
|------|---------|---------|
| CPU | 2 核 | 4 核+ |
| 内存 | 4 GB | 8 GB+ |
| 硬盘 | 40 GB SSD | 100 GB+ SSD |
| 系统 | CentOS 7+ / Ubuntu 20.04+ / Debian 11+ | Ubuntu 22.04 LTS |
| 带宽 | 5 Mbps | 10 Mbps+（直播建议 50 Mbps+） |

### 二、安装宝塔面板

```bash
# CentOS
yum install -y wget && wget -O install.sh https://download.bt.cn/install/install_6.0.sh && sh install.sh ed8484bec

# Ubuntu / Debian
wget -O install.sh https://download.bt.cn/install/install-ubuntu_6.0.sh && sudo bash install.sh ed8484bec
```

安装完成后记录面板地址、用户名、密码。

### 三、通过宝塔安装依赖软件

在宝塔「软件商店」中安装：

1. **Nginx** 1.24+（反向代理 + SSL）
2. **MySQL** 5.7 或 8.0（推荐 8.0）
3. **Redis** 6.0+
4. **Docker** + **Docker Compose**（直播所需 SRS/LiveKit）

### 四、创建数据库

在宝塔「数据库」中添加：

- 数据库名：`im_db`
- 字符集：`utf8mb4`
- 访问权限：本地服务器

或通过命令行：

```sql
CREATE DATABASE im_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'im_user'@'localhost' IDENTIFIED BY 'your_strong_password';
GRANT ALL PRIVILEGES ON im_db.* TO 'im_user'@'localhost';
FLUSH PRIVILEGES;
```

### 五、上传与编译

> 详细编译步骤请参考上方 [构建与运行](#构建与运行) 章节。以下为部署场景的快速参考。

#### 方式一：本地交叉编译后上传（推荐）

在开发机上编译，上传单个二进制文件即可，无需在服务器安装 Go。

```bash
# Windows CMD
cd E:\env\project\im\server
set GOOS=linux&& set GOARCH=amd64&& set CGO_ENABLED=0&& go build -o im-server -ldflags="-s -w" -trimpath ./cmd/server/main.go

# macOS / Linux
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -o im-server -ldflags="-s -w" -trimpath ./cmd/server/main.go

# 上传到服务器
scp im-server root@your-server:/www/wwwroot/im-server/
ssh root@your-server "chmod +x /www/wwwroot/im-server/im-server"
```

同时需要上传以下资源文件到服务器（通过宝塔文件管理器或 scp）：

```
/www/wwwroot/im-server/
├── im-server              # 编译好的二进制
├── .env                   # 从 .env.example 复制并编辑
├── srs/                   # SRS 配置（直播功能需要）
│   └── conf/srs.conf
├── docker-compose.srs.yml # Docker 编排（直播功能需要）
└── uploads/               # 上传目录（会自动创建）
```

#### 方式二：服务器上编译

适合有良好网络的服务器，或需要频繁修改代码的场景。

```bash
# 1. 安装 Go（详见上方"编译 Linux 服务端 - 方式二"）
wget https://go.dev/dl/go1.24.4.linux-amd64.tar.gz
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.24.4.linux-amd64.tar.gz
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
source ~/.bashrc

# 2. 设置国内代理（国内服务器必须）
go env -w GOPROXY=https://goproxy.cn,direct

# 3. 上传完整 server/ 源码到 /www/wwwroot/im-server/

# 4. 编译
cd /www/wwwroot/im-server
go mod download
CGO_ENABLED=0 go build -o im-server -ldflags="-s -w" ./cmd/server/main.go
chmod +x im-server

# 5. 验证
file im-server   # 应显示 ELF 64-bit LSB executable
```

### 六、配置环境变量

```bash
cd /www/wwwroot/im-server
cp .env.example .env
```

编辑 `.env`，重点修改：

```bash
APP_ENV=production
SERVER_MODE=release

DB_HOST=127.0.0.1
DB_USER=im_user
DB_PASSWORD=your_strong_password
DB_NAME=im_db

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=your_redis_password

JWT_SECRET=your_random_64_char_secret

UPLOAD_PATH=/www/wwwroot/im-server/uploads
```

### 七、启动流媒体服务（直播功能需要）

```bash
cd /www/wwwroot/im-server

# 修改 SRS 回调地址
# 编辑 srs/conf/srs.conf
# 将 host.docker.internal:8081 改为 172.17.0.1:8080
#   on_publish   http://172.17.0.1:8080/api/livestream/callback/on_publish;
#   on_unpublish http://172.17.0.1:8080/api/livestream/callback/on_unpublish;
#   on_play      http://172.17.0.1:8080/api/livestream/callback/on_play;

# 启动容器
docker-compose -f docker-compose.srs.yml up -d
```

端口说明：

| 服务 | 端口 | 用途 |
|------|------|------|
| SRS | 1935 | RTMP 推流 |
| SRS | 1985 | SRS API |
| SRS | 8088 | HTTP-FLV/HLS 拉流 |
| LiveKit | 7880 | WebRTC 信令 |
| LiveKit | 7881 | ICE TCP |
| LiveKit | 7882/udp | TURN/UDP |

### 八、配置 Systemd 守护进程

```bash
sudo vim /etc/systemd/system/im-server.service
```

```ini
[Unit]
Description=IM Server
After=network.target mysql.service redis.service
Wants=mysql.service redis.service

[Service]
Type=simple
User=www
Group=www
WorkingDirectory=/www/wwwroot/im-server
ExecStart=/www/wwwroot/im-server/im-server
Restart=always
RestartSec=5
LimitNOFILE=65535
EnvironmentFile=/www/wwwroot/im-server/.env

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable im-server
sudo systemctl start im-server
sudo systemctl status im-server
```

### 九、配置 Nginx 反向代理

在宝塔「网站」中添加站点，配置 SSL 后修改 Nginx 配置：

```nginx
server {
    listen 80;
    listen 443 ssl http2;
    server_name im.example.com;

    # SSL（宝塔自动配置）
    ssl_certificate    /www/server/panel/vhost/cert/im.example.com/fullchain.pem;
    ssl_certificate_key /www/server/panel/vhost/cert/im.example.com/privkey.pem;

    if ($scheme = http) {
        return 301 https://$host$request_uri;
    }

    client_max_body_size 100m;

    # 静态文件
    location /uploads/ {
        alias /www/wwwroot/im-server/uploads/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # WebSocket
    location /ws {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }

    # API
    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# 直播拉流代理（可选）
server {
    listen 443 ssl http2;
    server_name live.example.com;

    ssl_certificate    /www/server/panel/vhost/cert/live.example.com/fullchain.pem;
    ssl_certificate_key /www/server/panel/vhost/cert/live.example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8088;
        proxy_set_header Host $host;
        proxy_buffering off;
    }
}
```

### 十、防火墙与安全

在宝塔「安全」→「防火墙」放行端口：

| 端口 | 说明 |
|------|------|
| 80 / 443 | HTTP / HTTPS |
| 1935 | RTMP 推流（直播） |
| 7880-7882 | LiveKit（连麦） |

安全建议：
- MySQL 绑定 `127.0.0.1`，禁止外部访问
- Redis 绑定 `127.0.0.1` 并设置密码
- JWT Secret 使用 64 位以上随机字符串
- 8080 端口不对外开放，通过 Nginx 反代

### 十一、部署验证

```bash
# 检查服务状态
sudo systemctl status im-server

# 检查端口
ss -tlnp | grep 8080

# 测试 API
curl https://im.example.com/api/system/features

# 测试 WebSocket
wscat -c "wss://im.example.com/ws?token=your_token&device=web"

# 检查数据库
mysql -u im_user -p im_db -e "SHOW TABLES;"

# 检查 Docker 容器
docker ps
```

### 十二、日常运维

#### 更新部署

```bash
# 上传新二进制文件
sudo systemctl restart im-server
# 数据库表变更在启动时自动迁移
```

#### 日志查看

```bash
journalctl -u im-server -f --lines=100     # 服务日志
tail -f /www/wwwlogs/im.example.com.log    # Nginx 日志
docker logs -f srs                          # SRS 日志
docker logs -f livekit                      # LiveKit 日志
```

#### 数据库备份

在宝塔「计划任务」添加：
- 任务类型：备份数据库
- 执行周期：每天凌晨 3:00
- 数据库：im_db
- 保留份数：7

### 十三、架构参考

#### 单机部署

```
                    ┌─────────────────┐
                    │    Nginx        │
  用户 ────────────►│  :80 / :443     │
                    │  SSL + 反向代理  │
                    └───────┬─────────┘
                            │
              ┌─────────────┼─────────────┐
              │             │             │
              ▼             ▼             ▼
        ┌──────────┐ ┌──────────┐ ┌──────────┐
        │IM Server │ │ uploads/ │ │ SRS      │
        │  :8080   │ │ 静态文件  │ │ :8088    │
        └────┬─────┘ └──────────┘ └──────────┘
             │
     ┌───────┼───────┐
     ▼       ▼       ▼
  ┌──────┐┌──────┐┌────────┐
  │MySQL ││Redis ││LiveKit │
  │:3306 ││:6379 ││:7880   │
  └──────┘└──────┘└────────┘
```

#### 集群部署（高可用）

```
                      负载均衡 (SLB)
                          │
            ┌─────────────┼─────────────┐
            ▼             ▼             ▼
      ┌──────────┐ ┌──────────┐ ┌──────────┐
      │IM Server │ │IM Server │ │IM Server │
      │  Node 1  │ │  Node 2  │ │  Node 3  │
      └────┬─────┘ └────┬─────┘ └────┬─────┘
           └──────┬──────┘──────┬─────┘
                  ▼             ▼
          ┌──────────────┐ ┌────────────────┐
          │ MySQL 主从    │ │ Redis Sentinel │
          │ Master+Slave │ │ / Cluster      │
          └──────────────┘ └────────────────┘
                  │
                  ▼
          ┌──────────────┐
          │ OSS / S3     │
          │ 文件存储      │
          └──────────────┘
```
