# IM 即时通讯平台 — 全栈技术文档

基于 Go + Flutter + Vue3 构建的全功能即时通讯平台，集成聊天、音视频通话、直播、短视频、AI 机器人、钱包支付等模块。

## 📱 平台支持

✅ iOS  
✅ Android  
✅ Web  
✅ Windows  
✅ macOS  
✅ Linux  

单套技术栈覆盖全平台，减少多端重复开发与维护成本。

---

## ✨ 核心功能

### 🗨️ 完整聊天能力
- 私聊与群聊
- 普通群聊、付费群聊、群管理
- 禁言管理、表情、自定义表情
- 红包、图片、视频消息
- 拍摄、位置、二维码、扫一扫

### 🎥 实时音视频通信
- 语音聊天
- 视频聊天
- 满足客服咨询、社群互动、直播协同等高频沟通场景

### 🎛️ 全链路后台能力
- 完整的后台管理系统
- PC 网页端聊天
- 手机网页端
- 安卓 App & iOS App
- 多业务入口统一管理

---

## 🌐 在线体验

### IM 演示站
https://web.511cdn.com

### 后台管理系统
https://admin.511cdn.com

---

## 📞 联系方式

有任何问题或建议，欢迎通过以下方式联系我们：

🔗 Telegram: https://t.me/nodem_bot?start=start


## 📦 项目架构

## 目录

- [技术栈总览](#技术栈总览)
- [系统架构](#系统架构)
- [项目结构](#项目结构)
- [功能模块](#功能模块)
  - [核心通讯](#1-核心通讯)
  - [社交功能](#2-社交功能)
  - [音视频通话](#3-音视频通话)
  - [直播系统](#4-直播系统)
  - [短视频系统](#5-短视频系统)
  - [AI 机器人](#6-ai-机器人)
  - [钱包支付](#7-钱包支付)
  - [代理池](#8-代理池)
- [数据库设计](#数据库设计)
- [API 接口](#api-接口)
- [WebSocket 协议](#websocket-协议)
- [功能开关](#功能开关)
- [国际化](#国际化-i18n)
- [环境变量配置](#环境变量配置)
- [快速开始（本地开发）](#快速开始本地开发)
- [环境搭建与部署](#环境搭建与部署)
  - [基础依赖安装](#一基础依赖安装)
  - [MySQL 9.0 安装](#二mysql-90-安装)
  - [Redis 安装](#三redis-安装)
  - [Go 环境安装](#四go-环境安装)
  - [Node.js 环境安装](#五nodejs-环境安装)
  - [Flutter 环境安装](#六flutter-环境安装)
  - [Docker 安装](#七docker-安装)
  - [SRS 流媒体服务器](#八srs-流媒体服务器搭建)
  - [LiveKit WebRTC SFU](#九livekit-webrtc-sfu-搭建)
  - [Nginx 反向代理](#十nginx-反向代理配置)
  - [服务端编译部署](#十一服务端编译与部署)
  - [管理端部署](#十二管理端部署)
  - [客户端构建](#十三客户端构建)
- [宝塔面板部署](#宝塔面板一键部署方案)
- [Docker Compose 部署](#docker-compose-部署)
- [架构参考图](#架构参考图)
- [运维与监控](#运维与监控)

---

## 技术栈总览

### 服务端 (Go)

| 组件 | 技术 | 版本 | 用途 |
|------|------|------|------|
| 语言 | Go | 1.24.4 | 服务端开发语言 |
| Web 框架 | Gin | 1.9.1 | HTTP REST API + 路由 |
| WebSocket | Gorilla WebSocket | 1.5.4 | 实时双向通信 |
| ORM | GORM | 1.25.5 | 数据库操作 |
| 数据库 | MySQL | 5.7+ / 8.0+ / 9.0+ | 主数据存储 |
| 缓存 | Redis | 6.0+ | 缓存 + 在线状态 + 限流 |
| JWT | golang-jwt | 5.2.0 | 用户认证 |
| 流媒体 | SRS | 5.0 | RTMP/HTTP-FLV/HLS 直播 |
| WebRTC SFU | LiveKit | latest | 连麦/视频通话 |
| 对象存储 | Local / 阿里云 OSS / AWS S3 / MinIO | — | 文件存储 |
| 容器编排 | Docker Compose | 3.x | 流媒体服务部署 |
| UUID | google/uuid | 1.6.0 | 唯一标识生成 |
| 加密 | golang.org/x/crypto | 0.47.0 | 密码哈希 |

**Go 依赖清单：**
```
github.com/gin-gonic/gin              — HTTP 框架
github.com/gorilla/websocket           — WebSocket 连接
gorm.io/gorm + gorm.io/driver/mysql    — ORM + MySQL 驱动
github.com/redis/go-redis/v9           — Redis 客户端
github.com/golang-jwt/jwt/v5           — JWT 令牌
github.com/livekit/server-sdk-go/v2    — LiveKit SFU SDK
github.com/livekit/protocol            — LiveKit 协议
github.com/aliyun/aliyun-oss-go-sdk    — 阿里云 OSS
github.com/aws/aws-sdk-go-v2           — AWS S3
github.com/minio/minio-go/v7           — MinIO 对象存储
github.com/google/uuid                 — UUID 生成
golang.org/x/crypto                    — 密码加密 (bcrypt)
golang.org/x/net                       — 网络工具
github.com/go-rod/rod                  — Headless Chrome 控制 (无头浏览器爬虫)
github.com/PuerkitoBio/goquery         — HTML 解析 (内容聚合器)
```

### 客户端 (Flutter)

| 组件 | 技术 | 版本 | 用途 |
|------|------|------|------|
| 框架 | Flutter | SDK ^3.7.2 | 跨平台 UI |
| 状态管理 | Provider | ^6.1.1 | 全局状态 |
| 网络请求 | Dio | ^5.4.0 | HTTP 客户端 |
| WebSocket | web_socket_channel | ^3.0.3 | 实时通信 |
| WebRTC | flutter_webrtc | ^1.2.1 | 音视频通话 |
| LiveKit | livekit_client | ^2.3.6 | 连麦 SFU |
| 本地存储 | Hive + SharedPreferences + sqflite | — | 消息缓存 + 设置 + 复杂查询 |
| 图片缓存 | cached_network_image | ^3.3.1 | 网络图片加载 |
| 视频播放 | video_player + chewie | ^2.8.2 / ^1.7.4 | 视频播放器 |
| 音频 | just_audio + record | ^0.10.5 / ^6.2.0 | 语音消息录制/播放 |
| 推送 | firebase_core + firebase_messaging | ^4.4.0 / ^16.1.1 | 消息推送 |
| 二维码 | qr_flutter + mobile_scanner | ^4.1.0 / ^7.1.4 | 二维码生成/扫描 |
| 地图 | flutter_map + latlong2 | ^8.2.2 / ^0.9.0 | 位置展示 |
| 地理定位 | geolocator | ^14.0.2 | GPS 定位 |
| 动画 | lottie | ^3.1.0 | Lottie 礼物动画 |
| 拼音 | lpinyin | ^2.0.3 | 通讯录字母排序 |
| 权限 | permission_handler | ^12.0.1 | 相机/麦克风/位置权限 |
| 安全存储 | flutter_secure_storage | ^10.0.0 | 敏感数据加密存储 |
| 设备信息 | device_info_plus | ^12.3.0 | 设备识别 |
| 图片裁剪 | image_cropper | ^11.0.0 | 头像裁剪 |
| Markdown | flutter_markdown | ^0.7.7+1 | 富文本渲染 |

### 管理端 (Vue3)

| 组件 | 技术 | 版本 | 用途 |
|------|------|------|------|
| 框架 | Vue | ^3.5.27 | 前端框架 |
| 路由 | Vue Router | ^5.0.2 | 页面路由 |
| 状态管理 | Pinia | ^3.0.4 | 全局状态 |
| UI 库 | Element Plus | ^2.5.0 | UI 组件 |
| HTTP | Axios | ^1.6.5 | 网络请求 |
| 构建工具 | Vite | ^7.3.1 | 开发服务器 + 打包 |
| 语言 | TypeScript | ^5.9.3 | 类型安全 |
| CSS | SCSS/Sass | ^1.69.5 | 样式预处理 |
| 图表 | ECharts | ^5.4.3 | 数据可视化 |
| 日期 | dayjs | ^1.11.10 | 日期处理 |

### 基础设施

| 组件 | 技术 | 用途 |
|------|------|------|
| 数据库 | MySQL 5.7+ / 8.0+ / 9.0+ | 主数据存储，41+ 张表 |
| 缓存 | Redis 6.0+ | 缓存/在线状态/分布式限流/发布订阅 |
| 流媒体 | SRS 5.0 | RTMP 推流、HTTP-FLV/HLS 拉流 |
| WebRTC SFU | LiveKit Server | 连麦、付费通话 |
| 混流录制 | LiveKit Egress | 多路合成、RTMP 输出 |
| Web 服务器 | Nginx | 反向代理、SSL、静态文件 |
| 容器 | Docker + Docker Compose | 流媒体服务编排 |
| 推送 | Firebase Cloud Messaging | Android/iOS 消息推送 |
| STUN/TURN | Google STUN / 自建 TURN | WebRTC NAT 穿透 |

---

## 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│              客户端 (Flutter: Android / iOS / Web)            │
└──────────┬──────────────────┬───────────────────┬───────────┘
           │ HTTP REST API    │ WebSocket          │ WebRTC
           ▼                  ▼                    ▼
┌─────────────────────────────────────────────────────────────┐
│                     IM Server (Go / Gin)                      │
│  ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌─────────────┐ │
│  │ Handlers  │ │ WebSocket │ │ Services  │ │ Middleware   │ │
│  │ (路由层)  │ │   Hub     │ │ (业务层)  │ │ (中间件)    │ │
│  └─────┬─────┘ └─────┬─────┘ └─────┬─────┘ └─────────────┘ │
│        │             │             │                         │
│  ┌─────┴──────┐ ┌────┴──────┐ ┌───┴───────┐               │
│  │ Repository │ │  Cache    │ │ Storage   │               │
│  │ (数据层)   │ │ (缓存层)  │ │ (存储层)  │               │
│  └─────┬──────┘ └────┬──────┘ └────┬──────┘               │
└────────┼─────────────┼─────────────┼───────────────────────┘
         ▼             ▼             ▼
    ┌─────────┐   ┌─────────┐   ┌──────────────────┐
    │  MySQL  │   │  Redis  │   │ Local/OSS/S3/MinIO│
    └─────────┘   └─────────┘   └──────────────────┘

    ┌─────────────────────────────────────────────┐
    │          流媒体基础设施 (Docker)               │
    │  ┌───────┐   ┌──────────┐   ┌────────────┐  │
    │  │  SRS  │   │ LiveKit  │   │ LiveKit    │  │
    │  │ RTMP  │   │ WebRTC   │   │ Egress     │  │
    │  │ /HLS  │   │  SFU     │   │ (混流)     │  │
    │  └───────┘   └──────────┘   └────────────┘  │
    └─────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│               管理后台 (Vue3 / Element Plus)                  │
│  ┌──────┐ ┌────────┐ ┌───────┐ ┌──────┐ ┌──────────┐      │
│  │用户  │ │内容审核│ │财务   │ │系统  │ │数据统计  │      │
│  │管理  │ │管理    │ │管理   │ │配置  │ │分析      │      │
│  └──────┘ └────────┘ └───────┘ └──────┘ └──────────┘      │
└─────────────────────────────────────────────────────────────┘
```

---

## 项目结构

```
im/
├── server/                          # Go 服务端
│   ├── cmd/server/main.go           # 入口文件
│   ├── internal/
│   │   ├── config/                  # 配置管理 + 功能开关
│   │   ├── handlers/                # HTTP 路由处理器
│   │   │   ├── auth.go              # 注册/登录/验证码
│   │   │   ├── user.go              # 用户管理
│   │   │   ├── friend.go            # 好友管理
│   │   │   ├── group.go             # 群组管理
│   │   │   ├── message.go           # 消息管理
│   │   │   ├── call.go              # 音视频通话
│   │   │   ├── moment.go            # 朋友圈
│   │   │   ├── wallet.go            # 钱包
│   │   │   ├── red_packet.go        # 红包
│   │   │   └── ...
│   │   ├── middleware/              # 中间件
│   │   │   ├── auth.go              # JWT 认证
│   │   │   ├── cors.go              # 跨域
│   │   │   └── permission.go        # 权限控制
│   │   ├── models/                  # 数据模型 (GORM)
│   │   │   ├── database.go          # 数据库初始化 + AutoMigrate
│   │   │   ├── user.go              # 用户模型
│   │   │   ├── message.go           # 消息模型
│   │   │   ├── system_config.go     # 系统配置
│   │   │   └── ...
│   │   ├── modules/                 # 扩展模块 (自包含)
│   │   │   ├── livestream/          # 直播模块
│   │   │   │   ├── module.go        # 模块初始化
│   │   │   │   ├── models.go        # 直播数据模型
│   │   │   │   ├── service.go       # 业务逻辑
│   │   │   │   ├── handler.go       # HTTP 处理器
│   │   │   │   ├── admin_handler.go # 管理端接口
│   │   │   │   ├── routes.go        # 路由注册
│   │   │   │   ├── livekit.go       # LiveKit Token + Room
│   │   │   │   ├── mixer.go         # Egress 混流
│   │   │   │   ├── recommendation.go# 推荐算法
│   │   │   │   ├── livebot_*.go     # AI 虚拟观众
│   │   │   │   └── srs_handler.go   # SRS 回调
│   │   │   ├── smallvideo/          # 短视频模块
│   │   │   │   ├── module.go
│   │   │   │   ├── recommendation.go# 推荐算法
│   │   │   │   ├── models_algorithm.go
│   │   │   │   └── ...
│   │   │   ├── aibot/               # AI 机器人模块
│   │   │   │   ├── engine.go        # 主动引擎 (8协程)
│   │   │   │   ├── chat.go          # AI 对话路由
│   │   │   │   ├── social_graph.go  # 社交图谱
│   │   │   │   ├── social_circle.go # 社交圈
│   │   │   │   ├── relationship.go  # 关系衰减
│   │   │   │   ├── behavior_rhythm.go
│   │   │   │   ├── human_presence.go
│   │   │   │   └── ...
│   │   │   └── proxy/               # 代理池模块
│   │   │       ├── service.go
│   │   │       ├── scorer.go        # 评分算法
│   │   │       ├── health.go        # 健康检查
│   │   │       └── relay_handler.go # 视频代理
│   │   ├── routes/                  # 路由注册
│   │   ├── services/                # 服务层
│   │   │   └── container.go         # 服务容器 (DI)
│   │   └── websocket/               # WebSocket 核心
│   │       ├── hub.go               # 连接管理 + 消息路由
│   │       └── client.go            # 客户端连接处理
│   ├── pkg/i18n/                    # 国际化
│   │   ├── i18n.go                  # 翻译引擎
│   │   ├── lang_en.go               # 英文
│   │   ├── lang_zh_cn.go            # 简体中文
│   │   ├── lang_zh_tw.go            # 繁体中文
│   │   ├── lang_fr.go               # 法语
│   │   └── lang_hi.go               # 印地语
│   ├── docker-compose.srs.yml       # 流媒体 Docker 编排
│   ├── srs/conf/srs.conf            # SRS 配置
│   ├── .env.example                 # 环境变量模板
│   └── .env                         # 实际环境配置
│
├── client/                          # Flutter 客户端
│   ├── lib/
│   │   ├── main.dart                # 应用入口
│   │   ├── api/                     # API 接口层
│   │   ├── models/                  # 数据模型
│   │   ├── providers/               # 状态管理
│   │   │   ├── auth_provider.dart   # 认证状态
│   │   │   ├── chat_provider.dart   # 聊天状态
│   │   │   ├── group_call_provider.dart
│   │   │   └── locale_provider.dart # 语言
│   │   ├── screens/                 # 页面 (60+ 屏幕)
│   │   ├── services/                # 服务层
│   │   │   ├── websocket_service.dart
│   │   │   ├── webrtc_service.dart  # 1对1 通话
│   │   │   ├── storage_service.dart
│   │   │   └── local_message_service.dart
│   │   ├── modules/                 # 扩展模块
│   │   │   ├── small_video/         # 短视频
│   │   │   └── livestream/          # 直播
│   │   │       ├── services/
│   │   │       │   ├── cohost_service.dart  # LiveKit 连麦
│   │   │       │   └── paid_session_service.dart
│   │   │       └── screens/
│   │   └── l10n/                    # 国际化 (5 语言)
│   └── pubspec.yaml
│
├── admin/                           # Vue3 管理后台
│   ├── src/
│   │   ├── main.ts                  # 入口
│   │   ├── api/                     # API 层 (25 个模块)
│   │   ├── views/                   # 页面 (48+ 页面)
│   │   ├── stores/                  # Pinia 状态
│   │   ├── router/                  # 路由 (35+ 路由)
│   │   └── layouts/Layout.vue       # 主布局
│   └── package.json
│
└── README.md                        # 本文档
```

---

## 功能模块

### 1. 核心通讯

#### 私聊
- **实现**: WebSocket 实时推送 + HTTP 发送消息
- **消息类型**: 文本(1)、图片(2)、语音(3)、视频(4)、文件(5)、位置(6)、名片(7)、合并转发(8)、通话记录(9)、红包(11)、视频分享(13)、直播分享(14)、系统消息(100)
- **消息状态**: 发送中(1) → 已发送(2) → 已撤回(3) / 发送失败(4)
- **消息撤回**: 2 分钟内可撤回，服务端广播 `recall` 类型 WebSocket 消息
- **已读回执**: 客户端发送 `read` 类型消息，服务端转发给对方
- **正在输入**: `typing` 类型消息实时推送
- **离线消息**: 用户不在线时存入 `offline_messages` 表，上线后自动投递并在 1 小时后清理
- **本地缓存**: Hive (NoSQL) 缓存消息，支持 Web 平台

#### 群聊
- **群容量**: 最大 500 人（可配置）
- **加群模式**: 自由加入(1) / 验证加入(2) / 禁止加入(3) / 仅邀请(4)
- **管理角色**: 群主 / 管理员（可设最大管理员数量）
- **群功能**: 群公告、全体禁言、禁言截止时间
- **付费群**: 支持入群收费，群主分成比例可配置
- **群通话**: 群语音/视频通话（WebRTC Mesh，最多 9 人）

#### 好友系统
- **好友请求**: 申请 → 验证 → 同意/拒绝
- **好友分组**: 自定义分组管理
- **黑名单**: 屏蔽用户
- **通讯录排序**: 拼音首字母排序（lpinyin 库）

### 2. 社交功能

#### 朋友圈 (Moments)
- **功能**: 发布图文/视频动态，点赞，评论
- **权限**: 好友可见 / 所有人可见 / 自定义
- **分享**: 支持分享直播间和短视频到朋友圈

#### 树洞 (Tree Hole)
- **功能**: 匿名发帖，评论互动
- **特点**: 完全匿名，无需暴露身份

#### 漂流瓶 (Drift Bottle)
- **功能**: 扔瓶子 → 随机匹配 → 捡瓶子 → 开启对话
- **互动**: 捡到后可开始私聊

#### 附近的人 (Nearby)
- **功能**: 基于 GPS 定位发现附近用户
- **权限**: 可控制是否展示在线状态

#### 故事/状态 (Stories)
- **功能**: 24 小时后自动消失的动态

### 3. 音视频通话

#### 1 对 1 通话 (WebRTC P2P)
- **流程**:
  1. 发起方调用 `POST /api/call/create` 创建通话
  2. 服务端通过 WebSocket 推送 `call_action` 给被叫方
  3. 被叫方接听后，双方通过 `call_signal` 交换 SDP/ICE
  4. 建立 RTCPeerConnection → 音视频流传输
  5. 挂断通过 `call_hangup` 消息
- **超时**: 服务端 60 秒无应答自动挂断，客户端 65 秒
- **ICE 服务器**: STUN (Google 公共 STUN) + 可选 TURN
- **支持**: 语音通话 + 视频通话

#### 群组通话 (WebRTC Mesh)
- **拓扑**: Mesh 全连接（每个参与者与所有其他人建立 P2P 连接）
- **最大人数**: 9 人（服务端限制）
- **信号缓冲**: 信号到达时若 PeerConnection 尚未创建，先缓冲后处理
- **流程**:
  1. `POST /api/group-call/initiate` 创建群通话
  2. 其他成员收到 `group_call_action` 邀请
  3. 加入者 `POST /api/group-call/{callId}/join`
  4. 服务端广播参与者列表
  5. 新加入者与每个已有参与者建立 PeerConnection
  6. 通过 `group_call_signal` 交换 SDP/ICE
- **状态管理**: idle → initiating → joining → inCall → ending

### 4. 直播系统

#### 推流架构

系统支持双模式推流:

**模式一: RTMP + SRS (生产推荐)**
```
主播 (OBS/FFmpeg/客户端)
    │ RTMP Push
    ▼
┌───────────┐
│  SRS 5.0  │ ← Docker 容器
│  :1935     │
└─────┬─────┘
      │
  ┌───┴───────────────┐
  │                   │
  ▼                   ▼
HTTP-FLV (:8088)   HLS (:8088)
  │                   │
  ▼                   ▼
观众拉流             观众拉流
(.flv 低延迟)      (.m3u8 兼容性好)
```

**推流地址**: `rtmp://<服务器IP>:1935/live/<streamID>`
**拉流地址**:
- HTTP-FLV: `http://<服务器IP>:8088/live/<streamID>.flv`
- HLS: `http://<服务器IP>:8088/live/<streamID>.m3u8`

**模式二: WebRTC P2P (低延迟)**
- 主播与观众直接建立 WebRTC 连接
- 延迟 ~200ms，适合小规模
- 通过 `livestream_stream_signal` WebSocket 消息交换信令

**模式切换**: 服务端发送 `livestream_mode_switch` WebSocket 消息通知客户端切换

#### SRS 回调机制

SRS 通过 HTTP Hook 通知 IM Server:
```
on_publish   → POST /api/livestream/callback/on_publish    # 主播开始推流
on_unpublish → POST /api/livestream/callback/on_unpublish  # 主播停止推流
on_play      → POST /api/livestream/callback/on_play       # 观众开始拉流
```

服务端收到回调后更新直播状态、观众计数等。

#### 连麦 (CoHost) — LiveKit SFU

```
                    ┌──────────────────┐
                    │   LiveKit SFU    │
                    │   :7880 (WS)     │
                    │   :7881 (RTC)    │
                    └───┬──────┬───────┘
                        │      │
            ┌───────────┘      └───────────┐
            ▼                              ▼
      ┌──────────┐                  ┌──────────┐
      │  主播    │                  │  连麦者  │
      │ (Anchor) │                  │ (CoHost) │
      └──────────┘                  └──────────┘
                        │
            ┌───────────┘
            ▼
      ┌────────────────┐
      │ LiveKit Egress │
      │ (混流输出)     │
      └───────┬────────┘
              │ RTMP Push
              ▼
      ┌──────────┐
      │   SRS    │ → {streamID}_mix.flv → 观众拉流
      └──────────┘
```

**连麦流程**:
1. 观众请求连麦 → `livestream_cohost_request` WS 消息
2. 主播同意 → 服务端创建 LiveKit Room
3. 服务端生成 Token → 通过 `livestream_cohost_token` 推送给连麦者
4. 连麦者用 Token 连接 LiveKit Room
5. LiveKit Egress 将多路流合成一路 → RTMP 推送到 SRS
6. 服务端发送 `livestream_stream_switch` 通知观众切换到混流地址

**LiveKit Token 生成** (服务端 `livekit.go`):
```go
token := auth.NewAccessToken(apiKey, apiSecret)
grant := &auth.VideoGrant{
    Room:     roomName,
    RoomJoin: true,
}
token.SetVideoGrant(grant).SetIdentity(participantName)
```

#### PK 对战

- **发起**: 主播 A 邀请主播 B (或随机匹配)
- **计分**: 观众送礼转化为分数 (`score_a` / `score_b`)
- **结算**: PK 时间到 → `settlePK()` 判定胜负
- **积分规则**: 胜利 +30 / 失败 +10 / 平局 +20
- **积分门槛**: 双方礼物值需 >= `pk_score_threshold`（默认 100000 金豆）才计入排行积分，独立评估每方
- **排行榜**: 总积分 / 赛季积分 / 最大连胜 三个维度
- **惩罚**: 败方惩罚时间（配置 `pk_punish_time`）

#### 付费直播 / 付费通话

- **付费观看**: 按分钟计费，试看期后自动扣费
- **付费通话**: 一对一付费视频通话（基于 LiveKit）
- **计费逻辑**: 服务端定时发送 `livestream_paid_charge` 扣费通知

#### 弹幕 (Danmaku)
- 6 轨道滚动弹幕
- 通过 WebSocket `livestream_danmaku` 消息实时推送

#### 礼物系统
- 26 种预设礼物（4 个动画等级: banner/center/fullscreen/Lottie）
- NFT 虚拟礼物（可交易）
- 实时打赏通过 WebSocket `livestream_gift` 推送

#### 直播推荐算法
- **构成**: 60% 兴趣匹配 + 20% 热门 + 10% 探索 + 10% 关注
- **分发层级**: 初始(300曝光) → 二级(3000) → 三级(30000) → 全量

#### LiveBot 虚拟观众
- AI 驱动的虚拟观众，模拟真实互动
- 自动弹幕、点赞、送小礼物
- 调度器控制活跃节奏

### 5. 短视频系统

#### 推荐算法 (`recommendation.go`)
- **Feed 构成**: 60% 兴趣 + 20% 热门 + 10% 探索 + 10% 关注
- **分发层级**: Initial(300) → Second(3000) → Third(30000) → Full
- **用户画像**: 基于观看、点赞、评论、收藏行为构建兴趣向量
- **WebSocket 推送**: 客户端发 `video_feed_request` → 服务端推 `video_feed`
- **避免循环依赖**: Hub 通过回调函数调用推荐服务，不直接导入

#### 视频预加载 (`video_preload_manager.dart`)
- 自动预加载下 3 个视频
- LRU 缓存管理
- 滑动时无缝切换

#### 视频功能
- 上传 / 播放 / 搜索
- 点赞 / 评论 / 收藏 / 分享
- 分类标签
- 创作者主页 + 数据分析
- 视频管理 (创作者端)

### 6. AI 机器人

#### 主动式机器人引擎 (`engine.go`)

**8 个后台协程**:

| 协程 | 间隔 | 功能 |
|------|------|------|
| taskPoll | 5s | 轮询任务队列执行 |
| contentScheduler | 2h | 生成朋友圈/评论内容 |
| videoScheduler | 30m | 发布短视频 |
| globalEngagement | 1h | 全局互动(点赞/评论) |
| botSocialLoop | 3h | Bot 间社交互动 |
| relationshipDecayLoop | 6h | 关系分衰减 |
| lifeDrivenContentLoop | 30m | 生活驱动内容 |
| + 并行初始化 | WaitGroup | 社交图谱 + 行为节奏 + 存在感 |

#### AI 路由 (`chat.go`)
- **5 个 AI 模块**: CHAT / FLIRT / COMMENT / SUPPORT / MOD
- **7 个 AI 提供商**: OpenAI / Anthropic / DeepSeek / Gemini / Groq / SiliconFlow / Doubao
- **配置优先级**: Bot 配置 → 模块配置(`AI_<MODULE>_*`) → 全局配置(`AIBOT_*`) → 自动检测 → 硬编码

#### 社交图谱 (`social_graph.go`)
- 10 个预设社交圈
- Bot↔Bot 好友关系 + 跨圈互动（70% 同圈）
- 关系分 0-100，5 个阶段 (hot/warm/cool/cold/dormant)，自动衰减

#### 行为节奏 (`behavior_rhythm.go`)
- 4 种状态: Active(8-15% 忽略) / Busy / Away / Sleeping
- 延迟跟进: 被忽略后 1-3 天发"刚看到"消息 (TaskType 16)

#### 人类存在感 (`human_presence.go`)
- 5 种生活方式类型
- 注意力预算管理
- 忙碌借口生成
- 生活驱动内容创作

### 7. 钱包支付

- **货币**: 金豆 (Gold Beans)
- **充值**: 多渠道充值（管理员审核）
- **提现**: 多级审批流程
- **转账**: 用户间转账
- **红包**: 普通红包 / 拼手气红包，24 小时未领取自动退款
- **礼物打赏**: 直播间送礼自动扣款
- **交易记录**: 完整流水日志
- **支付方式**: 银行卡 / 支付宝 / 微信 / USDT

### 8. 代理池

#### 核心功能 (`proxy/service.go`)
- **3 个后台协程**: 刷新(30min) / 健康检查(15min) / 清理(1h)
- **评分算法**: `success_rate×0.4 + latency_score×0.3 + freshness_score×0.3`
- **熔断器**: 5 次连续失败 → Dead (30min 冷却) → Cooldown → Active/Dead
- **视频代理**: `GET /api/video/relay?url=<encoded>` 支持 Range 请求 + 浏览器指纹
- **动态配置**: SystemConfig 表 `group=proxy`

### 9. 内容聚合器

#### 核心功能 (`aggregator/`)
- **12 个平台**: 抖音、TikTok、快手、小红书、Facebook、YouTube、Pexels、Pixabay、Mixkit、Coverr、Videvo、Openverse
- **调度器**: 各平台独立 goroutine，可配置抓取间隔
- **限流**: 1 req/s/domain，退避策略 1m→5m→30m→2h
- **熔断器**: 10 次连续失败 → 30min 暂停
- **Worker Pool**: 最多 5 个并发抓取 worker
- **解析器**: OpenGraph + JSON-LD + Meta 提取 (goquery)
- **Robots.txt**: 自动检查并遵守爬虫协议
- **AIBot 联动**: `OnContentSaved` 回调自动同步到 BotContentLibrary
- **数据库**: `external_contents` 表 (platform, external_id 唯一索引)
- **管理接口**: `/admin/aggregator/*` (status, pause, resume, trigger, contents, start, stop)

### 10. 无头浏览器爬虫

#### 核心功能 (`aibot/headless_browser.go`)
- **库**: `github.com/go-rod/rod` — Go 原生 Headless Chrome 控制
- **BrowserPool**: 单浏览器实例，信号量控制并发页面 (默认 5 页)，崩溃自动重启
- **CDP 网络拦截**: 使用 `proto.NetworkEnable` + `proto.NetworkResponseReceived` 捕获 XHR/Fetch 响应
- **代理支持**: `SetProxy(proxyURL)` 动态切换代理，自动重启浏览器
- **Chromium**: Rod 首次使用时自动下载 (~170MB 缓存到 `~/.cache/rod/browser/`)

#### TikTok 无头爬虫 (`headless_tiktok.go`)
- 导航到用户主页或 `/foryou` 探索页
- 拦截 `*/api/post/item_list/*`, `*/api/recommend/item_list/*` 等 XHR
- 等待 React 水合 + 滚动 3 次触发懒加载
- 解析 `itemList[].video.playAddr` 提取视频 CDN URL

#### 抖音无头爬虫 (`headless_douyin.go`)
- 导航到 `/jingxuan` 精选页或 `/discover` 发现页
- 拦截 `*/aweme/v1/web/aweme/*`, `*/aweme/v1/web/tab/feed/*` 等 XHR
- 解析 `aweme_list[].video.play_addr.url_list[0]` 提取视频地址

#### 降级策略
- HTTP 爬虫优先; 当结果不足 (< limit/2) 且 BrowserPool 可用时，自动回退到无头浏览器
- 功能开关: `headless_crawler` (默认: true)

---

## 数据库设计

系统启动时通过 GORM `AutoMigrate` 自动创建/更新以下 **41+ 张表**:

### 核心表

| 表名 | 说明 | 关键字段 |
|------|------|----------|
| `users` | 用户账户 | id, username, email, phone, password, avatar, role |
| `user_online_status` | 在线状态 | user_id, is_online, last_seen |
| `user_settings` | 用户设置 | user_id, language, notification, privacy |
| `user_wallets` | 钱包余额 | user_id, balance, gold_beans, frozen |
| `user_payment_accounts` | 支付账户 | user_id, type(bank/alipay/wechat/usdt) |
| `devices` | 设备注册 | user_id, device_id, device_type, push_token |

### 社交关系表

| 表名 | 说明 |
|------|------|
| `friendships` | 好友关系 (user_id, friend_id, remark, status) |
| `friend_requests` | 好友请求 |
| `friend_groups` | 好友分组 |
| `blacklists` | 黑名单 |

### 消息表

| 表名 | 说明 |
|------|------|
| `messages` | 消息记录 (from_user_id, to_user_id, group_id, type, content) |
| `conversations` | 会话列表 |
| `message_reads` | 已读回执 |
| `message_logs` | 消息审计日志 |

### 群组表

| 表名 | 说明 |
|------|------|
| `groups` | 群信息 (name, owner_id, join_mode, paid settings) |
| `group_members` | 群成员 (user_id, group_id, role, status) |
| `group_join_requests` | 入群申请 |
| `group_bans` | 群禁言 |

### 通话表

| 表名 | 说明 |
|------|------|
| `call_records` | 通话记录 (caller_id, callee_id, type, duration) |
| `call_participants` | 群通话参与者 |

### 直播表

| 表名 | 说明 |
|------|------|
| `livestreams` | 直播间 (stream_id, user_id, title, status, viewer_count) |
| `livestream_categories` | 直播分类 |
| `livestream_viewers` | 观众记录 |
| `livestream_gifts` | 打赏记录 |
| `livestream_danmaku` | 弹幕消息 |
| `livestream_pks` | PK 对战 (user_id_a, user_id_b, score_a, score_b, winner_id) |
| `pk_rankings` | PK 排行榜缓存 |
| `livestream_cohosts` | 连麦记录 |
| `livestream_paid_sessions` | 付费会话 |
| `livestream_paid_calls` | 付费通话 |
| `livestream_moderators` | 房管 |
| `livestream_reserved` | 预约直播 |

### 短视频表

| 表名 | 说明 |
|------|------|
| `small_videos` | 视频元数据 |
| `small_video_categories` | 视频分类 |
| `small_video_likes` | 点赞 |
| `small_video_comments` | 评论 |
| `small_video_collections` | 收藏 |
| `small_video_shares` | 分享 |
| `small_video_algorithm_data` | 推荐算法状态 |

### 其他表

| 表名 | 说明 |
|------|------|
| `red_packets` / `red_packet_records` | 红包 |
| `recharge_records` / `transfer_records` | 充值/转账 |
| `moments` / `moment_likes` / `moment_comments` | 朋友圈 |
| `tree_holes` / `tree_hole_comments` | 树洞 |
| `drift_bottles` | 漂流瓶 |
| `nearby_locations` | 附近的人 |
| `stories` | 状态/Stories |
| `notifications` | 系统通知 |
| `system_configs` | 系统配置 (key-value) |
| `admins` / `roles` / `permissions` / `menus` | RBAC 权限 |
| `bot_profiles` / `bot_relationships` / `bot_task_queue` | AI 机器人 |
| `proxy_records` / `proxy_sources` / `proxy_usage_logs` | 代理池 |
| `web_push_subscriptions` | Web Push |
| `emoji` / `emojis_packs` | 表情包 |
| `external_contents` | 外部内容聚合 (platform + external_id 唯一索引) |
| `bot_content_library` | 机器人内容库 (type: moment/treehole/video/bottle/image_text) |
| `bot_crawl_sources` | 爬虫数据源配置 (platform, url, supported_types) |

### MySQL 9.0+ 兼容性

GORM AutoMigrate 兼容 MySQL 5.7 / 8.0 / 9.0+。注意事项:
- 字符集使用 `utf8mb4`，排序规则 `utf8mb4_unicode_ci`
- MySQL 9.0 移除了 `mysql_native_password` 插件，需使用 `caching_sha2_password`
- DSN 连接串需确保驱动支持 `caching_sha2_password`（Go MySQL 驱动默认支持）
- 若从旧版升级，执行: `ALTER USER 'user'@'host' IDENTIFIED WITH caching_sha2_password BY 'password';`

---

## API 接口

**Base URL**: `http://localhost:8080`

### 公开接口 (无需认证)

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/auth/register` | 用户注册 |
| POST | `/api/auth/login` | 用户登录 |
| POST | `/api/auth/login-by-code` | 验证码登录 |
| POST | `/api/auth/refresh` | 刷新 Token |
| POST | `/api/auth/send-code` | 发送验证码 |
| POST | `/api/auth/reset-password` | 重置密码 |
| GET | `/api/config/features` | 获取功能开关 |
| GET | `/api/config/version` | 获取版本信息 |
| GET | `/api/config/languages` | 支持的语言列表 |
| GET | `/api/config/region-codes` | 地区代码 |
| GET | `/api/config/vapid-key` | Web Push 公钥 |
| GET | `/api/country-codes` | 国家代码 |
| GET | `/api/levels` | 用户等级列表 |

### 用户接口 (需认证)

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/user/profile` | 获取个人资料 |
| PUT | `/api/user/profile` | 修改个人资料 |
| POST | `/api/user/settings` | 更新设置 |
| POST | `/api/user/password` | 修改密码 |
| GET | `/api/user/online-status` | 在线状态 |

### 好友接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/friend/list` | 好友列表 |
| POST | `/api/friend/add` | 添加好友 |
| POST | `/api/friend/remove` | 删除好友 |
| GET | `/api/friend/requests` | 好友请求列表 |
| POST | `/api/friend/request/accept` | 接受请求 |
| POST | `/api/friend/request/reject` | 拒绝请求 |

### 消息接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/message/list` | 消息历史 |
| POST | `/api/message/send` | 发送消息 |
| POST | `/api/message/recall` | 撤回消息 |
| GET | `/api/conversation/*` | 会话列表 |

### 群组接口

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/group/create` | 创建群 |
| GET | `/api/group/:id` | 群详情 |
| PUT | `/api/group/:id` | 更新群信息 |
| POST | `/api/group/:id/join` | 加入群 |
| POST | `/api/group/:id/leave` | 退出群 |
| GET | `/api/group/:id/members` | 成员列表 |

### 通话接口

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | `/api/call/create` | 发起通话 |
| POST | `/api/call/answer` | 接听 |
| POST | `/api/call/reject` | 拒接 |
| POST | `/api/call/end` | 挂断 |

### 直播接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/livestream/list` | 直播列表 |
| POST | `/api/livestream/create` | 开始直播 |
| POST | `/api/livestream/:id/end` | 结束直播 |
| POST | `/api/livestream/:id/gift` | 送礼 |
| POST | `/api/livestream/:id/danmaku` | 发弹幕 |
| POST | `/api/livestream/:id/like` | 点赞 |
| POST | `/api/livestream/:id/cohost` | 请求连麦 |
| GET | `/api/livestream/pk/rules` | PK 规则 |
| GET | `/api/livestream/pk/ranking` | PK 排行榜 |

### 短视频接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/smallvideo/feed` | 推荐 Feed |
| POST | `/api/smallvideo/publish` | 发布视频 |
| POST | `/api/smallvideo/:id/like` | 点赞 |
| POST | `/api/smallvideo/:id/comment` | 评论 |
| GET | `/api/smallvideo/:id/comments` | 评论列表 |

### 钱包接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/wallet/balance` | 余额 |
| POST | `/api/wallet/recharge` | 充值 |
| POST | `/api/wallet/transfer` | 转账 |
| POST | `/api/wallet/withdraw` | 提现 |

### 管理端接口

所有管理端接口前缀: `/admin/`
- 用户管理、群组管理、消息管理
- 内容审核（朋友圈/树洞/视频/直播）
- 财务管理（充值/提现审核、钱包配置）
- 系统管理（角色/权限/菜单/日志）
- AI Bot 管理、代理池管理
- 数据统计、通知发送

---

## WebSocket 协议

**连接地址**: `ws://localhost:8080/ws?token={JWT}&device={mobile|web}`

**消息格式**:
```json
{
  "type": "message_type",
  "from_user_id": 123,
  "to_user_id": 456,
  "group_id": 789,
  "data": { }
}
```

### 消息类型列表

| 类型 | 方向 | 说明 |
|------|------|------|
| **基础通讯** | | |
| `chat` | 双向 | 聊天消息 (私聊/群聊) |
| `read` | 双向 | 已读回执 |
| `typing` | 双向 | 正在输入 |
| `recall` | 双向 | 撤回消息 |
| `online` | S→C | 用户上线 |
| `offline` | S→C | 用户下线 |
| `notification` | S→C | 系统通知 |
| **1对1通话** | | |
| `call_offer` | C→S | WebRTC Offer |
| `call_answer` | C→S | WebRTC Answer |
| `call_candidate` | C→S | ICE Candidate |
| `call_hangup` | C→S | 挂断 |
| **群通话** | | |
| `group_call` | 双向 | 群通话通知 |
| `group_call_signal` | 双向 | 群通话信令 (Mesh) |
| **直播基础** | | |
| `livestream_gift` | 双向 | 送礼 |
| `livestream_danmaku` | 双向 | 弹幕 |
| `livestream_viewer_update` | S→C | 观众数更新 |
| `livestream_ended` | S→C | 直播结束 |
| `livestream_join` | 双向 | 进入直播间 |
| `livestream_leave` | 双向 | 离开直播间 |
| `livestream_like` | 双向 | 点赞 |
| **连麦 (LiveKit)** | | |
| `livestream_cohost_request` | C→S | 请求连麦 |
| `livestream_cohost_accept` | S→C | 连麦接受 |
| `livestream_cohost_reject` | S→C | 连麦拒绝 |
| `livestream_cohost_end` | S→C | 连麦结束 |
| `livestream_cohost_token` | S→C | LiveKit Token |
| `livestream_cohost_mute` | S→C | 静音连麦者 |
| `livestream_stream_switch` | S→C | 切换流地址 |
| **PK** | | |
| `livestream_pk_invite` | S→C | PK 邀请 |
| `livestream_pk_start` | S→C | PK 开始 |
| `livestream_pk_score` | S→C | PK 分数更新 |
| `livestream_pk_end` | S→C | PK 结束 |
| **付费直播** | | |
| `livestream_paid_call_apply` | C→S | 申请付费通话 |
| `livestream_paid_call_accept` | S→C | 接受 |
| `livestream_paid_call_token` | S→C | LiveKit Token |
| `livestream_paid_call_charge` | S→C | 扣费通知 |
| `livestream_paid_watch_charge` | S→C | 付费观看扣费 |
| **推流信令** | | |
| `livestream_stream_signal` | 双向 | P2P 推流信令 |
| `livestream_mode_switch` | S→C | 切换推流模式 |
| **短视频** | | |
| `video_feed_request` | C→S | 请求视频 Feed |
| `video_feed` | S→C | 推送视频 Feed |

---

## 功能开关

通过 `config/features.go` 配置，支持运行时动态修改:

| 开关 | 默认 | 说明 |
|------|------|------|
| `enable_registration` | true | 开放注册 |
| `enable_phone_login` | true | 手机号登录 |
| `enable_email_login` | true | 邮箱登录 |
| `enable_moment` | true | 朋友圈 |
| `enable_tree_hole` | true | 树洞 |
| `enable_drift_bottle` | true | 漂流瓶 |
| `enable_nearby` | true | 附近的人 |
| `enable_red_packet` | true | 红包 |
| `enable_transfer` | true | 转账 |
| `enable_wallet` | true | 钱包 |
| `enable_small_video` | true | 短视频 |
| `enable_livestream` | true | 直播 |
| `enable_ai_bot` | false | AI 聊天机器人 |
| `enable_proactive_bot` | true | 主动式 AI 机器人 |
| `enable_voice_call` | true | 语音通话 |
| `enable_video_call` | true | 视频通话 |
| `enable_channel` | true | 频道 |
| `enable_story` | true | 状态/Stories |
| `enable_proxy` | true | 代理池 |
| `enable_aggregator` | true | 内容聚合器 |
| `enable_headless_crawler` | true | 无头浏览器爬虫 (Rod/Chromium) |

客户端通过 `GET /api/config/features` 获取所有开关状态，动态显示/隐藏功能模块。

---

## 国际化 (i18n)

### 支持语言

| 代码 | 语言 | 服务端文件 | 客户端文件 |
|------|------|-----------|-----------|
| `en` | English | `lang_en.go` | `strings_en.dart` |
| `zh_cn` | 简体中文 | `lang_zh_cn.go` | `strings_zh_cn.dart` |
| `zh_tw` | 繁體中文 | `lang_zh_tw.go` | `strings_zh_tw.dart` |
| `fr` | Français | `lang_fr.go` | `strings_fr.dart` |
| `hi` | हिन्दी | `lang_hi.go` | `strings_hi.dart` |

### 语言选择优先级
1. 用户设置 (`UserSettings.Language`)
2. HTTP `Accept-Language` / `X-Language` 请求头
3. 系统默认 (English)

### 实现方式
- **服务端**: `pkg/i18n/` 包，中间件自动从请求头提取语言
- **客户端**: `LocalizationsDelegate` 模式，200+ 翻译 key

---

## 环境变量配置

完整环境变量参考 `server/.env.example`，主要分组:

### 服务器
```bash
APP_ENV=production              # 运行环境: development / production
SERVER_HOST=0.0.0.0             # 监听地址
SERVER_PORT=8080                # 监听端口
SERVER_MODE=release             # Gin 模式: debug / release / test
```

### 数据库
```bash
# 单机模式
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=im_db
DB_MAX_IDLE_CONNS=10            # 空闲连接数
DB_MAX_OPEN_CONNS=100           # 最大连接数
DB_CONN_MAX_LIFETIME=3600       # 连接最大存活时间(秒)

# 主从分离 (可选)
DB_ENABLE_REPLICA=false
DB_MASTER_HOST=127.0.0.1
DB_SLAVE1_HOST=127.0.0.1
DB_SLAVE1_PORT=3307
DB_SLAVE1_WEIGHT=1
```

### Redis
```bash
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
REDIS_PASSWORD=
REDIS_DB=0
REDIS_MODE=standalone           # standalone / sentinel / cluster / replica
REDIS_POOL_SIZE=100
REDIS_MIN_IDLE_CONNS=10

# Sentinel 模式
REDIS_SENTINEL_ADDRS=sentinel1:26379,sentinel2:26379,sentinel3:26379
REDIS_SENTINEL_MASTER=mymaster

# Cluster 模式
REDIS_CLUSTER_ADDRS=node1:7001,node2:7002,node3:7003
```

### JWT
```bash
JWT_SECRET=your_64_char_random_secret   # 生产环境务必修改
JWT_EXPIRE_HOURS=168                     # Token 有效期 (默认 7 天)
```

### WebRTC
```bash
STUN_SERVER=stun:stun.l.google.com:19302
TURN_SERVER=                    # 可选 TURN 服务器
TURN_USER=
TURN_PASS=
```

### LiveKit
```bash
LIVEKIT_URL=ws://localhost:7880
LIVEKIT_API_KEY=devkey
LIVEKIT_API_SECRET=secret
LIVEKIT_MIXER_ENABLED=true      # 是否启用 Egress 混流
```

### 传输加密 (AES-256-GCM)
```bash
ENCRYPT_ENABLED=true            # 是否启用传输加密
ENCRYPT_KEY=your-64-char-hex    # 32 字节密钥 (64 位十六进制字符串)
# 生产环境设置了 ENCRYPT_KEY 后自动启用
# 客户端需内置相同密钥用于解密
```

### 推送通知 (FCM v1)

使用 Firebase Cloud Messaging HTTP v1 API 向离线用户推送消息通知。

```bash
# Service Account JSON 文件路径
# Firebase Console → 项目设置 → 服务帐号 → 生成新的私钥 → 下载 JSON
FCM_SERVICE_ACCOUNT_FILE=./firebase-service-account.json

# 旧版配置（向后兼容，新部署请用上方配置）
FIREBASE_PROJECT_ID=
FIREBASE_CREDENTIALS=
```

**配置步骤：**

1. 进入 [Firebase Console](https://console.firebase.google.com)，创建或选择项目
2. 项目设置 → 服务帐号 → 生成新的私钥 → 下载 JSON 文件
3. 将 JSON 文件放到服务器上，设置 `FCM_SERVICE_ACCOUNT_FILE` 环境变量
4. 客户端配置：
   - **Android**: 将 `google-services.json` 放入 `client/android/app/`，取消 `settings.gradle.kts` 和 `app/build.gradle.kts` 中 google-services 插件的注释
   - **iOS**: 将 `GoogleService-Info.plist` 放入 `client/ios/Runner/`，在 Xcode 中启用 Push Notifications capability

**推送架构：**
```
用户在线 → WebSocket 直接投递消息
用户离线 → saveOfflineMessage + FCM 推送通知
         → FCM v1 API (OAuth2 Bearer Token)
         → Android/iOS 系统通知栏
```

**Android 通知频道：**
| 频道 ID | 名称 | 优先级 | 用途 |
|---------|------|--------|------|
| `im_messages` | 消息通知 | High | 聊天消息 |
| `im_calls` | 来电通知 | Max | 语音/视频来电 |
| `im_system` | 系统通知 | Default | 好友请求、群邀请等 |

> 如果不配置 FCM，推送服务不启动，用户仅在 WebSocket 在线时收到消息。

### 文件存储
```bash
UPLOAD_PATH=./uploads
MAX_UPLOAD_SIZE=50              # MB
STORAGE_TYPE=local              # local / oss / s3 / minio
STORAGE_ENDPOINT=               # OSS/S3/MinIO 地址
STORAGE_ACCESS_KEY_ID=
STORAGE_ACCESS_KEY_SECRET=
STORAGE_BUCKET=
STORAGE_BASE_URL=               # CDN 地址
```

### AI 机器人
```bash
# 全局配置
AIBOT_PROVIDER=openai           # openai/anthropic/deepseek/gemini/groq/siliconflow/doubao
AIBOT_MODEL=gpt-4
AIBOT_ENDPOINT=https://api.openai.com/v1/chat/completions
AIBOT_API_KEY=sk-xxx
AIBOT_TEMPERATURE=0.8
AIBOT_MAX_TOKENS=500

# 模块级配置 (覆盖全局)
AI_CHAT_PROVIDER=deepseek       # 聊天模块
AI_FLIRT_PROVIDER=              # 调情模块
AI_COMMENT_PROVIDER=            # 评论模块
AI_SUPPORT_PROVIDER=            # 客服模块
AI_MOD_PROVIDER=                # 审核模块
```

### 邮件 (SMTP)
```bash
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your@gmail.com
SMTP_PASSWORD=your_app_password
SMTP_FROM_NAME=IM System
```

### 短信服务
```bash
SMS_PROVIDER=unisms             # unisms / tencent / aliyun / ihuyi / textbelt
# UniSMS
SMS_UNISMS_ACCESS_KEY=
SMS_UNISMS_ACCESS_SECRET=
SMS_UNISMS_SIGN_NAME=
SMS_UNISMS_TEMPLATE_ID=
# 腾讯云
SMS_TENCENT_SECRET_ID=
SMS_TENCENT_SECRET_KEY=
SMS_TENCENT_SDK_APP_ID=
# 阿里云
SMS_ALIYUN_ACCESS_KEY=
SMS_ALIYUN_ACCESS_SECRET=
```

---

## 快速开始（本地开发）

> 确保已安装 Go 1.24+、Flutter 3.7+、Node.js 18+，且 MySQL 和 Redis 已运行。

### 1. 克隆项目

```bash
git clone <your-repo-url> im
cd im
```

### 2. 服务端（Go）

```bash
cd server/

# 安装依赖
go mod download

# 配置环境变量
cp .env.example .env
# 编辑 .env 填写 MySQL、Redis 等连接信息

# 运行服务端（开发模式）
go run ./cmd/server/main.go

# 编译为可执行文件
# Windows:
go build -o server.exe ./cmd/server/main.go
# Linux / macOS:
go build -o server ./cmd/server/main.go

# 运行编译后的程序
./server.exe          # Windows
./server              # Linux / macOS

# 默认监听 http://localhost:8080
```

**常用 Go 命令：**

```bash
go mod tidy           # 整理依赖（添加缺失 / 移除多余）
go mod download       # 下载依赖到本地缓存
go vet ./...          # 静态检查
go test ./...         # 运行所有测试
go clean -cache       # 清理构建缓存
```

### 3. 客户端（Flutter）

```bash
cd client/

# 安装依赖
flutter pub get

# 查看可用设备
flutter devices

# 运行到 Chrome 浏览器（Web 模式）
flutter run -d chrome

# 运行到 Chrome 并指定服务端地址
flutter run -d chrome --dart-define=API_BASE_URL=http://localhost:8080

# 运行到 Edge 浏览器
flutter run -d edge

# 运行到 Windows 桌面
flutter run -d windows

# 运行到 macOS 桌面
flutter run -d macos

# 运行到已连接的 Android 设备（通过 USB 或 WiFi）
flutter run -d <device_id>       # device_id 可通过 flutter devices 查看

# 运行到 Android 模拟器
flutter run -d emulator-5554

# 运行到 iOS 模拟器
flutter run -d iPhone            # 需要 macOS + Xcode

# 热重载 / 热重启（运行后在终端中按键）
# r → Hot Reload（保留状态，刷新UI）
# R → Hot Restart（重启应用）
# q → 退出
```

**常用 Flutter 命令：**

```bash
flutter doctor                    # 检查开发环境配置
flutter devices                   # 列出所有可用设备
flutter pub get                   # 安装依赖
flutter pub upgrade               # 升级依赖
flutter clean                     # 清理构建缓存
flutter analyze                   # 代码静态分析
flutter test                      # 运行单元测试

# 生产构建
flutter build apk --release       # Android APK
flutter build ios --release       # iOS（需要 macOS + Xcode）
flutter build web --release       # Web（产物在 build/web/）
flutter build windows --release   # Windows 桌面
flutter build macos --release     # macOS 桌面
```

### 4. 管理端（Vue3）

```bash
cd admin/

# 安装依赖
npm install

# 启动开发服务器
npm run dev
# 访问 http://localhost:3000
# API 代理: /admin → http://127.0.0.1:8080

# 生产构建
npm run build
# 产物: admin/dist/

# 代码格式化
npm run lint
```

### 5. 完整本地启动流程

```bash
# 终端 1 — 启动服务端
cd server/
go run ./cmd/server/main.go

# 终端 2 — 启动客户端（Web 模式）
cd client/
flutter run -d chrome

# 终端 3 — 启动管理端
cd admin/
npm run dev
```

### 6. Docker 流媒体服务（直播/连麦需要）

```bash
cd server/
docker compose -f docker-compose.srs.yml up -d

# 查看容器状态
docker compose -f docker-compose.srs.yml ps

# 查看日志
docker compose -f docker-compose.srs.yml logs -f

# 停止
docker compose -f docker-compose.srs.yml down
```

---

## 环境搭建与部署

> 以下文档适用于 **Linux (Ubuntu 22.04 LTS / CentOS 7+)** 环境。Windows/macOS 开发环境请参考对应工具官方文档。

### 一、基础依赖安装

```bash
# Ubuntu / Debian
sudo apt update && sudo apt upgrade -y
sudo apt install -y curl wget git vim unzip build-essential

# CentOS / RHEL
sudo yum update -y
sudo yum install -y curl wget git vim unzip gcc gcc-c++ make
```

### 二、MySQL 9.0 安装

#### 方式一: APT 安装 (Ubuntu)

```bash
# 1. 添加 MySQL APT 仓库
wget https://dev.mysql.com/get/mysql-apt-config_0.8.33-1_all.deb
sudo dpkg -i mysql-apt-config_0.8.33-1_all.deb
# 选择 MySQL 9.0 (Innovation Release)

# 2. 安装 MySQL Server
sudo apt update
sudo apt install -y mysql-server

# 3. 启动并设置开机启动
sudo systemctl start mysql
sudo systemctl enable mysql

# 4. 安全初始化
sudo mysql_secure_installation
```

#### 方式二: YUM 安装 (CentOS)

```bash
# 1. 添加 MySQL YUM 仓库
sudo rpm -Uvh https://dev.mysql.com/get/mysql84-community-release-el7-1.noarch.rpm
sudo yum-config-manager --enable mysql-innovation-community

# 2. 安装
sudo yum install -y mysql-community-server

# 3. 启动
sudo systemctl start mysqld
sudo systemctl enable mysqld

# 4. 获取初始密码
sudo grep 'temporary password' /var/log/mysqld.log
mysql -u root -p  # 使用初始密码登录后修改
```

#### 方式三: Docker 安装

```bash
docker run -d \
  --name mysql9 \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=your_strong_password \
  -e MYSQL_DATABASE=im_db \
  -e MYSQL_CHARACTER_SET_SERVER=utf8mb4 \
  -e MYSQL_COLLATION_SERVER=utf8mb4_unicode_ci \
  -v mysql_data:/var/lib/mysql \
  --restart always \
  mysql:9.0
```

#### 配置数据库

```sql
-- 创建数据库
CREATE DATABASE im_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- 创建用户 (MySQL 9.0 默认使用 caching_sha2_password)
CREATE USER 'im_user'@'%' IDENTIFIED BY 'your_strong_password';
GRANT ALL PRIVILEGES ON im_db.* TO 'im_user'@'%';
FLUSH PRIVILEGES;
```

#### MySQL 9.0 配置优化 (`/etc/mysql/mysql.conf.d/mysqld.cnf`)

```ini
[mysqld]
# 基础配置
bind-address = 127.0.0.1
port = 3306
default_authentication_plugin = caching_sha2_password

# 字符集
character_set_server = utf8mb4
collation_server = utf8mb4_unicode_ci

# InnoDB 引擎优化
innodb_buffer_pool_size = 1G        # 建议为物理内存的 50-70%
innodb_log_file_size = 256M
innodb_flush_log_at_trx_commit = 2  # 性能优先
innodb_io_capacity = 2000

# 连接数
max_connections = 500
max_connect_errors = 10000

# 查询缓存 (MySQL 9.0 已移除 query_cache)
# 使用 Redis 替代

# 慢查询日志
slow_query_log = 1
slow_query_log_file = /var/log/mysql/slow.log
long_query_time = 2

# 二进制日志 (主从复制需要)
log_bin = mysql-bin
server_id = 1
binlog_format = ROW
expire_logs_days = 7
```

#### MySQL 主从复制配置 (可选)

**主库** (`my.cnf`):
```ini
[mysqld]
server_id = 1
log_bin = mysql-bin
binlog_format = ROW
binlog_do_db = im_db
```

**从库** (`my.cnf`):
```ini
[mysqld]
server_id = 2
relay_log = mysql-relay-bin
read_only = 1
```

**从库执行**:
```sql
CHANGE REPLICATION SOURCE TO
  SOURCE_HOST='master_ip',
  SOURCE_USER='repl_user',
  SOURCE_PASSWORD='repl_pass',
  SOURCE_LOG_FILE='mysql-bin.000001',
  SOURCE_LOG_POS=0;
START REPLICA;
SHOW REPLICA STATUS\G
```

服务端启用读写分离:
```bash
DB_ENABLE_REPLICA=true
DB_MASTER_HOST=master_ip
DB_SLAVE1_HOST=slave_ip
DB_SLAVE1_WEIGHT=1
```

### 三、Redis 安装

#### APT 安装

```bash
# Ubuntu
sudo apt install -y redis-server

# 修改配置
sudo vim /etc/redis/redis.conf
# 修改:
#   bind 127.0.0.1
#   requirepass your_redis_password
#   maxmemory 256mb
#   maxmemory-policy allkeys-lru

sudo systemctl restart redis-server
sudo systemctl enable redis-server

# 验证
redis-cli -a your_redis_password ping
# 输出: PONG
```

#### Docker 安装

```bash
docker run -d \
  --name redis \
  -p 6379:6379 \
  -v redis_data:/data \
  --restart always \
  redis:7 redis-server --requirepass your_redis_password --maxmemory 256mb
```

#### Redis Sentinel 高可用 (可选)

```bash
# sentinel.conf (每个 sentinel 节点)
port 26379
sentinel monitor mymaster 192.168.1.100 6379 2
sentinel auth-pass mymaster your_redis_password
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 60000
```

服务端配置:
```bash
REDIS_MODE=sentinel
REDIS_SENTINEL_ADDRS=sentinel1:26379,sentinel2:26379,sentinel3:26379
REDIS_SENTINEL_MASTER=mymaster
```

### 四、Go 环境安装

```bash
# 1. 下载 Go 1.24.4
wget https://go.dev/dl/go1.24.4.linux-amd64.tar.gz

# 2. 解压安装
sudo rm -rf /usr/local/go
sudo tar -C /usr/local -xzf go1.24.4.linux-amd64.tar.gz

# 3. 配置环境变量
echo 'export PATH=$PATH:/usr/local/go/bin' >> ~/.bashrc
echo 'export GOPATH=$HOME/go' >> ~/.bashrc
echo 'export PATH=$PATH:$GOPATH/bin' >> ~/.bashrc
source ~/.bashrc

# 4. 设置国内代理 (国内服务器必须)
go env -w GOPROXY=https://goproxy.cn,direct

# 5. 验证
go version
# 输出: go version go1.24.4 linux/amd64
```

### 五、Node.js 环境安装

管理端构建需要 Node.js:

```bash
# 1. 安装 NVM
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc

# 2. 安装 Node.js LTS
nvm install 20
nvm use 20

# 3. 验证
node -v   # v20.x.x
npm -v    # 10.x.x

# 4. 设置国内镜像 (可选)
npm config set registry https://registry.npmmirror.com
```

### 六、Flutter 环境安装

客户端构建需要 Flutter:

```bash
# 1. 下载 Flutter SDK
git clone https://github.com/flutter/flutter.git -b stable ~/flutter

# 2. 配置环境变量
echo 'export PATH=$PATH:$HOME/flutter/bin' >> ~/.bashrc
echo 'export PUB_HOSTED_URL=https://pub.flutter-io.cn' >> ~/.bashrc        # 国内镜像
echo 'export FLUTTER_STORAGE_BASE_URL=https://storage.flutter-io.cn' >> ~/.bashrc
source ~/.bashrc

# 3. 检查环境
flutter doctor

# 4. Android 构建还需要:
# - JDK 17+
# - Android SDK (Android Studio 或 cmdline-tools)
# - 设置 ANDROID_HOME 环境变量
```

### 七、Docker 安装

直播功能的 SRS 和 LiveKit 通过 Docker 部署:

```bash
# Ubuntu
sudo apt install -y docker.io docker-compose-plugin
sudo systemctl start docker
sudo systemctl enable docker

# 将当前用户加入 docker 组 (免 sudo)
sudo usermod -aG docker $USER
newgrp docker

# 验证
docker --version
docker compose version
```

### 八、SRS 流媒体服务器搭建

SRS (Simple Realtime Server) 提供 RTMP 推流和 HTTP-FLV/HLS 拉流能力。

#### Docker 部署 (推荐)

项目已提供 `docker-compose.srs.yml`：

```bash
cd /path/to/im/server

# 启动 SRS
docker compose -f docker-compose.srs.yml up -d srs

# 查看日志
docker logs -f srs
```

#### SRS 配置文件 (`srs/conf/srs.conf`)

```conf
listen              1935;           # RTMP 推流端口
max_connections     1000;           # 最大连接数
daemon              off;            # 前台运行 (Docker 模式)

http_server {
    enabled         on;
    listen          8080;           # HTTP-FLV/HLS 端口 (容器内)
}

http_api {
    enabled         on;
    listen          1985;           # SRS API 端口
}

vhost __defaultVhost__ {
    # HTTP-FLV 拉流
    http_remux {
        enabled     on;
        mount       [vhost]/[app]/[stream].flv;
    }

    # HLS 拉流
    hls {
        enabled         on;
        hls_path        ./objs/nginx/html;
        hls_fragment    3;              # 每个 ts 片段 3 秒
        hls_window      60;             # 播放列表窗口 60 秒
    }

    # HTTP 回调 (通知 IM Server)
    http_hooks {
        enabled         on;
        on_publish      http://172.17.0.1:8080/api/livestream/callback/on_publish;
        on_unpublish    http://172.17.0.1:8080/api/livestream/callback/on_unpublish;
        on_play         http://172.17.0.1:8080/api/livestream/callback/on_play;
    }
}
```

> **注意**: Docker 内访问宿主机用 `172.17.0.1`（Linux）或 `host.docker.internal`（macOS/Windows）

#### 端口映射

| 宿主机端口 | 容器端口 | 协议 | 用途 |
|-----------|---------|------|------|
| 1935 | 1935 | RTMP | 主播推流 |
| 1985 | 1985 | HTTP | SRS API |
| 8088 | 8080 | HTTP | HTTP-FLV/HLS 拉流 |

#### 推流测试

```bash
# 使用 FFmpeg 推流测试
ffmpeg -re -i test.mp4 \
  -c:v libx264 -preset veryfast -b:v 1500k \
  -c:a aac -b:a 128k \
  -f flv rtmp://localhost:1935/live/test_stream

# 使用 OBS Studio 推流
# 服务器: rtmp://your_server_ip:1935/live
# 流密钥: your_stream_id
```

#### 拉流地址

```
HTTP-FLV: http://your_server_ip:8088/live/test_stream.flv
HLS:      http://your_server_ip:8088/live/test_stream.m3u8
```

#### SRS 独立安装 (不用 Docker)

```bash
# 编译安装 SRS 5
git clone https://github.com/ossrs/srs.git
cd srs/trunk
./configure
make -j$(nproc)

# 启动
./objs/srs -c conf/srs.conf
```

### 九、LiveKit WebRTC SFU 搭建

LiveKit 提供 WebRTC SFU 能力，用于连麦和付费通话。

#### Docker 部署

```bash
cd /path/to/im/server

# 启动 LiveKit + Egress
docker compose -f docker-compose.srs.yml up -d livekit livekit-egress

# 查看状态
docker ps | grep livekit
```

#### LiveKit 配置

`docker-compose.srs.yml` 中的 LiveKit 配置:
```yaml
livekit:
  image: livekit/livekit-server:latest
  ports:
    - "7880:7880"      # HTTP API + WebSocket 信令
    - "7881:7881"      # RTC (WebRTC/ICE TCP)
    - "7882:7882/udp"  # TURN/UDP (NAT 穿透)
  environment:
    - LIVEKIT_KEYS=devkey:secret
  command: --dev --bind 0.0.0.0
```

#### 生产环境 LiveKit 配置

创建 `livekit.yaml`:
```yaml
port: 7880
rtc:
  tcp_port: 7881
  port_range_start: 50000
  port_range_end: 60000
  use_external_ip: true
keys:
  your_api_key: your_api_secret
turn:
  enabled: true
  domain: turn.example.com
  tls_port: 5349
  udp_port: 7882
logging:
  level: info
```

启动:
```bash
docker run -d \
  --name livekit \
  -p 7880:7880 \
  -p 7881:7881 \
  -p 50000-60000:50000-60000/udp \
  -v $(pwd)/livekit.yaml:/etc/livekit.yaml \
  --restart always \
  livekit/livekit-server \
  --config /etc/livekit.yaml
```

#### LiveKit Egress (混流)

Egress 将多路连麦流合成一路输出:

`srs/egress.yaml`:
```yaml
api_key: devkey
api_secret: secret
ws_url: ws://livekit:7880
insecure: true
```

Egress 合成后的流推送到 SRS:
```
RTMP: rtmp://srs:1935/live/{streamID}_mix
```

观众拉取混流:
```
HTTP-FLV: http://your_server_ip:8088/live/{streamID}_mix.flv
```

#### 端口说明

| 端口 | 协议 | 用途 |
|------|------|------|
| 7880 | TCP | LiveKit HTTP API + WebSocket 信令 |
| 7881 | TCP | WebRTC ICE TCP 传输 |
| 7882 | UDP | TURN/UDP NAT 穿透 |
| 50000-60000 | UDP | WebRTC 媒体端口范围 (生产环境) |

#### 服务端 LiveKit 配置

在 `.env` 中配置:
```bash
LIVEKIT_URL=ws://localhost:7880       # Docker 内部: ws://livekit:7880
LIVEKIT_API_KEY=devkey                # 生产环境替换
LIVEKIT_API_SECRET=secret             # 生产环境替换
LIVEKIT_MIXER_ENABLED=true            # 启用 Egress 混流
```

### 十、Nginx 反向代理配置

Nginx 用于 SSL 终端、反向代理、静态文件服务。

#### 安装

```bash
sudo apt install -y nginx
sudo systemctl enable nginx
```

#### 完整配置

```nginx
# IM Server API + WebSocket
server {
    listen 80;
    listen 443 ssl http2;
    server_name im.example.com;

    # SSL 证书
    ssl_certificate     /etc/nginx/ssl/im.example.com/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/im.example.com/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;

    # HTTP → HTTPS 重定向
    if ($scheme = http) {
        return 301 https://$host$request_uri;
    }

    client_max_body_size 100m;

    # 静态文件 (上传的图片/视频/文件)
    location /uploads/ {
        alias /www/wwwroot/im-server/uploads/;
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # WebSocket 代理
    location /ws {
        proxy_pass http://127.0.0.1:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 3600s;     # WebSocket 长连接
        proxy_send_timeout 3600s;
    }

    # API + Admin 代理
    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# 直播流代理 (可选)
server {
    listen 443 ssl http2;
    server_name live.example.com;

    ssl_certificate     /etc/nginx/ssl/live.example.com/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/live.example.com/privkey.pem;

    # HTTP-FLV 直播流
    location / {
        proxy_pass http://127.0.0.1:8088;
        proxy_set_header Host $host;
        proxy_buffering off;    # 流式传输不缓冲
    }
}

# 管理后台 (Vue3 SPA)
server {
    listen 443 ssl http2;
    server_name admin.example.com;

    ssl_certificate     /etc/nginx/ssl/admin.example.com/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/admin.example.com/privkey.pem;

    root /www/wwwroot/im-admin/dist;
    index index.html;

    # Vue Router History 模式
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API 反代
    location /admin/ {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # 静态资源缓存
    location /assets/ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

#### 防火墙端口

```bash
# 必须开放
sudo ufw allow 80/tcp     # HTTP
sudo ufw allow 443/tcp    # HTTPS

# 直播相关
sudo ufw allow 1935/tcp   # RTMP 推流
sudo ufw allow 8088/tcp   # HTTP-FLV/HLS (如不通过 Nginx 代理)

# LiveKit
sudo ufw allow 7880/tcp   # LiveKit API
sudo ufw allow 7881/tcp   # LiveKit RTC
sudo ufw allow 7882/udp   # LiveKit TURN
```

### 十一、服务端编译与部署

#### 本地交叉编译 (推荐)

在开发机上编译 Linux 二进制，上传到服务器即可运行:

**Windows CMD**:
```cmd
cd E:\env\project\im\server
set GOOS=linux&& set GOARCH=amd64&& set CGO_ENABLED=0&& go build -o im-server -ldflags="-s -w" -trimpath ./cmd/server/main.go
```

**macOS / Linux**:
```bash
cd /path/to/im/server
CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
  go build -o im-server \
  -ldflags="-s -w" \
  -trimpath \
  ./cmd/server/main.go
```

**编译参数说明**:
| 参数 | 作用 |
|------|------|
| `CGO_ENABLED=0` | 纯静态编译，无 C 依赖 |
| `GOOS=linux` | 目标系统 Linux |
| `GOARCH=amd64` | 目标架构 x86_64 |
| `-ldflags="-s -w"` | 去除符号表，减小 ~30% 体积 |
| `-trimpath` | 去除编译路径信息 |

产物: `im-server` 约 25-35 MB

#### 服务器上编译

```bash
# 上传源码到服务器
scp -r server/ root@your-server:/www/wwwroot/im-server/

# SSH 到服务器
cd /www/wwwroot/im-server
go mod download
CGO_ENABLED=0 go build -o im-server -ldflags="-s -w" ./cmd/server/main.go
chmod +x im-server
```

#### 部署文件结构

```
/www/wwwroot/im-server/
├── im-server              # 编译好的二进制
├── .env                   # 环境配置 (从 .env.example 复制)
├── uploads/               # 上传目录 (自动创建)
├── logs/                  # 日志目录
├── srs/                   # SRS 配置
│   ├── conf/srs.conf
│   └── egress.yaml
└── docker-compose.srs.yml # 流媒体 Docker
```

#### 配置 Systemd 守护进程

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

#### 启动序列

服务启动时依次初始化:
1. 加载 `.env` 配置
2. 初始化 MySQL (支持主从) + AutoMigrate 41+ 张表
3. 初始化 Redis (standalone/sentinel/cluster)
4. 初始化 WebSocket Hub + 消息日志 + 离线消息
5. 初始化系统配置 + 红包自动退款 + 管理员服务
6. 初始化服务容器 + 直播回调
7. 初始化 AI 机器人引擎 (8 协程)
8. 初始化代理池 (3 协程) + 爬虫 + 分布式限流
9. 初始化推荐引擎 (3 协程) + Web Push
10. 注册路由 → 启动 HTTP 服务 → 监听优雅退出 (SIGINT/SIGTERM)

### 十二、管理端部署

#### 开发模式

```bash
cd admin/
npm install
npm run dev
# 访问 http://localhost:3000 (Vite 开发服务器)
# API 代理: /admin → http://127.0.0.1:8080
```

#### 生产构建

```bash
cd admin/
npm run build
# 产物: admin/dist/
```

#### 部署到 Nginx

1. 将 `dist/` 上传到服务器 `/www/wwwroot/im-admin/dist/`
2. Nginx 配置参见 [Nginx 反向代理配置](#十nginx-反向代理配置)
3. 确保 `/admin/` 路径正确代理到 IM Server

#### 环境变量

开发环境 (`.env.development`):
```
VITE_APP_NAME=IM管理后台(开发)
VITE_API_BASE_URL=http://127.0.0.1:8080
VITE_API_PREFIX=/admin
VITE_WS_URL=ws://127.0.0.1:8080/ws
VITE_DEBUG=true
VITE_TIMEOUT=30000
```

生产环境 (`.env.production`):
```
VITE_APP_NAME=IM管理后台
VITE_API_BASE_URL=https://im.example.com
VITE_API_PREFIX=/admin
VITE_WS_URL=wss://im.example.com/ws
VITE_DEBUG=false
VITE_TIMEOUT=15000
```

### 十三、客户端构建

#### Android APK

```bash
cd client/
flutter pub get
flutter build apk --release
# 产物: build/app/outputs/flutter-apk/app-release.apk
```

#### iOS IPA

```bash
cd client/
flutter pub get
flutter build ios --release

# 安装 Pod 依赖
cd ios && pod install && cd ..

# 构建 iOS（生成 .app）
flutter build ios --release

# 导出 IPA（需要 Xcode 签名配置）
flutter build ipa --release --export-options-plist=ios/ExportOptions.plist

重要提示： iOS 打包必须在 macOS + Xcode 环境下执行，并且需要：
1. Apple Developer 账号
2. 在 ios/ExportOptions.plist 中把 YOUR_TEAM_ID 替换为你的 Apple Team ID
3. 在 Xcode 中配置签名证书和 Provisioning Profile
# 需要 Xcode + Apple Developer 证书
```

#### Web

```bash
cd client/
flutter pub get
flutter build web --release
# 产物: build/web/
# 部署到 Nginx 的静态文件目录
```

#### API 服务器配置

修改 `client/lib/api/` 中的 base URL:
```dart
// 开发环境
static const String baseUrl = 'http://192.168.1.100:8080';
static const String wsUrl = 'ws://192.168.1.100:8080/ws';

// 生产环境
static const String baseUrl = 'https://im.example.com';
static const String wsUrl = 'wss://im.example.com/ws';
```

---

## 宝塔面板一键部署方案

### 一、服务器要求

| 项目 | 最低配置 | 推荐配置 |
|------|---------|---------|
| CPU | 2 核 | 4 核+ |
| 内存 | 4 GB | 8 GB+ |
| 硬盘 | 40 GB SSD | 100 GB+ SSD |
| 系统 | CentOS 7+ / Ubuntu 20.04+ | Ubuntu 22.04 LTS |
| 带宽 | 5 Mbps | 10 Mbps+ (直播 50 Mbps+) |

### 二、安装宝塔面板

```bash
# CentOS
yum install -y wget && wget -O install.sh https://download.bt.cn/install/install_6.0.sh && sh install.sh ed8484bec

# Ubuntu / Debian
wget -O install.sh https://download.bt.cn/install/install-ubuntu_6.0.sh && sudo bash install.sh ed8484bec
```

安装完成后记录面板地址、用户名、密码。

### 三、通过宝塔安装软件

在宝塔「软件商店」中安装:

1. **Nginx** 1.24+ — 反向代理 + SSL
2. **MySQL** 8.0 / 9.0 — 数据库
3. **Redis** 7.0+ — 缓存
4. **Docker** — SRS/LiveKit 容器

### 四、创建数据库

宝塔「数据库」→ 添加数据库:
- 数据库名: `im_db`
- 字符集: `utf8mb4`
- 访问权限: 本地服务器

### 五、上传与编译

参考 [服务端编译与部署](#十一服务端编译与部署)，推荐本地交叉编译后上传二进制。

通过宝塔「文件管理」上传至 `/www/wwwroot/im-server/`:
- `im-server` (二进制)
- `.env` (配置文件)
- `srs/` (SRS 配置)
- `docker-compose.srs.yml`

### 六、配置 .env

```bash
cd /www/wwwroot/im-server
cp .env.example .env
vim .env
```

必须修改:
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

### 七、启动流媒体

```bash
cd /www/wwwroot/im-server

# 修改 SRS 回调地址 (Docker → 宿主机)
# 编辑 srs/conf/srs.conf
# 将 host.docker.internal:8081 改为 172.17.0.1:8080

docker compose -f docker-compose.srs.yml up -d
```

### 八、配置 Systemd

参考 [配置 Systemd 守护进程](#配置-systemd-守护进程)。

### 九、配置 Nginx

在宝塔「网站」→ 添加站点 → 配置 SSL → 修改 Nginx 配置。

参考 [Nginx 反向代理配置](#十nginx-反向代理配置)。

### 十、防火墙

宝塔「安全」→ 放行端口:

| 端口 | 说明 |
|------|------|
| 80 / 443 | HTTP / HTTPS |
| 1935 | RTMP 推流 |
| 7880-7882 | LiveKit |

安全建议:
- MySQL 绑定 `127.0.0.1`，禁止外部访问
- Redis 绑定 `127.0.0.1` 并设置密码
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

# 检查 Docker 容器
docker ps

# 检查数据库
mysql -u im_user -p im_db -e "SHOW TABLES;"
```

### 十二、日常运维

```bash
# 更新部署
sudo systemctl restart im-server

# 查看日志
journalctl -u im-server -f --lines=100

# Nginx 日志
tail -f /www/wwwlogs/im.example.com.log

# SRS 日志
docker logs -f srs

# LiveKit 日志
docker logs -f livekit
```

宝塔「计划任务」添加数据库备份:
- 任务类型: 备份数据库
- 执行周期: 每天凌晨 3:00
- 数据库: im_db
- 保留份数: 7

---

## Docker Compose 部署

### 完整的 docker-compose.srs.yml

```yaml
version: '3'
services:
  srs:
    image: registry.cn-hangzhou.aliyuncs.com/ossrs/srs:5
    container_name: srs
    ports:
      - "1935:1935"    # RTMP 推流
      - "1985:1985"    # SRS API
      - "8088:8080"    # HTTP-FLV / HLS 拉流
    volumes:
      - ./srs/conf:/usr/local/srs/conf
      - ./srs/objs:/usr/local/srs/objs
    restart: always

  livekit:
    image: livekit/livekit-server:latest
    container_name: livekit
    ports:
      - "7880:7880"      # HTTP API + WebSocket
      - "7881:7881"      # RTC (WebRTC/ICE TCP)
      - "7882:7882/udp"  # TURN/UDP
    environment:
      - LIVEKIT_KEYS=devkey:secret     # 生产环境替换
    command: --dev --bind 0.0.0.0      # 生产环境使用 --config
    restart: always

  livekit-egress:
    image: livekit/egress:latest
    container_name: livekit-egress
    environment:
      - EGRESS_CONFIG_FILE=/etc/egress.yaml
    volumes:
      - ./srs/egress.yaml:/etc/egress.yaml
    depends_on:
      - livekit
    restart: always
```

### 常用操作

```bash
# 启动所有服务
docker compose -f docker-compose.srs.yml up -d

# 查看状态
docker compose -f docker-compose.srs.yml ps

# 停止
docker compose -f docker-compose.srs.yml down

# 重启单个服务
docker compose -f docker-compose.srs.yml restart srs

# 查看日志
docker compose -f docker-compose.srs.yml logs -f srs
```

---

## 架构参考图

### 单机部署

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
        │IM Server │ │ uploads/ │ │   SRS    │
        │  :8080   │ │ 静态文件  │ │  :8088   │
        └────┬─────┘ └──────────┘ └──────────┘
             │
     ┌───────┼───────┐
     ▼       ▼       ▼
  ┌──────┐┌──────┐┌────────┐
  │MySQL ││Redis ││LiveKit │
  │:3306 ││:6379 ││:7880   │
  └──────┘└──────┘└────────┘
```

### 集群部署 (高可用)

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

---

## 运维与监控

### 优雅退出

服务监听 `SIGINT` / `SIGTERM` 信号:
1. 停止接受新连接
2. 等待活跃请求完成（5 秒超时）
3. 关闭 WebSocket 连接
4. 关闭数据库连接池
5. 关闭 Redis 连接
6. 停止后台协程

### 日志

- **控制台**: 启动日志 + 请求日志
- **文件**: `./logs/messages/` (消息审计日志)
- **Systemd**: `journalctl -u im-server`
- **Nginx**: `/var/log/nginx/` 或 `/www/wwwlogs/`

### 健康检查

```bash
# API 健康检查
curl http://localhost:8080/health

# Redis 连通性
redis-cli ping

# MySQL 连通性
mysql -u im_user -p -e "SELECT 1"

# SRS 状态
curl http://localhost:1985/api/v1/summaries

# LiveKit 状态
curl http://localhost:7880
```

### 性能优化建议

1. **MySQL**: innodb_buffer_pool_size 设为物理内存 50-70%
2. **Redis**: maxmemory 256mb+，策略 allkeys-lru
3. **Nginx**: worker_processes auto, keepalive_timeout 65
4. **系统**: `ulimit -n 65535` 提高文件描述符限制
5. **Go**: 默认 GOMAXPROCS=CPU 核数，无需调整
6. **数据库索引**: GORM AutoMigrate 自动创建，复杂查询可手动添加

### 备份策略

| 内容 | 方式 | 周期 |
|------|------|------|
| MySQL | mysqldump / xtrabackup | 每天 |
| Redis | RDB 快照 | 自动 (save 60 1000) |
| uploads/ | rsync / OSS 同步 | 每天 |
| .env | 手动备份 | 修改后 |

---

## 开源协议

本项目仅供学习研究使用。
