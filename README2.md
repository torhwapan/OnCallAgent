# SuperBizAgent 项目详细说明文档

## 项目概述

SuperBizAgent 是一个基于 Spring Boot + AI Agent 的智能问答与运维系统。该项目旨在通过人工智能技术提升企业级业务系统的运维效率，包含两大核心功能模块：RAG 智能问答和 AIOps 智能运维。

### 项目目标
- 实现智能化的运维问题解答
- 自动化告警分析与处理
- 提供基于知识库的智能问答能力
- 减少人工运维工作量，提高故障响应速度

## 技术架构

### 核心技术栈
| 技术 | 版本/说明 | 作用 |
|------|-----------|------|
| Java | 17 | 主开发语言 |
| Spring Boot | 3.2.0 | 应用框架 |
| Spring AI | - | AI Agent 框架 |
| DashScope | 2.17.0 | 阿里云 AI 服务 |
| Milvus | 2.6.10 | 向量数据库 |
| OkHttp | - | HTTP 客户端 |
| Lombok | - | 代码简化工具 |

### 系统架构图
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   用户界面      │────│   REST API      │────│   AI Agent      │
│   (Web UI)     │    │  (Controller)   │    │   (Service)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                                     │
        ┌─────────────────────────────────────────────┼─────────────────────────────────────┐
        │                                             │                                     │
┌───────▼────────┐                           ┌────────▼────────┐                 ┌─────────▼────────┐
│  RAG 服务      │                           │  AIOps 服务     │                 │  工具集          │
│  (检索增强生成) │                           │  (智能运维)     │                 │  (Tools)        │
└────────────────┘                           └─────────────────┘                 └─────────────────┘
        │                                               │                                     │
        │                                      ┌────────▼────────┐                 ┌─────────▼────────┐
        │                                      │  Planner Agent  │                 │  时间工具        │
        │                                      │  (规划者)       │                 │  (DateTime)      │
        │                                      └─────────────────┘                 └─────────────────┘
        │                                               │                                     │
        │                                      ┌────────▼────────┐                 ┌─────────▼────────┐
        │                                      │  Executor Agent │                 │  文档工具        │
        │                                      │  (执行者)       │                 │  (InternalDocs)  │
        │                                      └─────────────────┘                 └─────────────────┘
        │                                               │                                     │
        │                                      ┌────────▼────────┐                 ┌─────────▼────────┐
        │                                      │  Supervisor Agent│                 │  指标工具        │
        │                                      │  (监督者)       │                 │  (Metrics)       │
        │                                      └─────────────────┘                 └─────────────────┘
        │                                               │                                     │
        │                                      ┌────────▼────────┐                 ┌─────────▼────────┐
        │                                      │  多 Agent 协作   │                 │  日志工具        │
        │                                      │  (协作框架)     │                 │  (Logs)          │
        └──────────────────────────────────────┼─────────────────┘                 └─────────────────┘
                                               │
                                ┌───────────────▼───────────────┐
                                │         数据存储层             │
                                │    ┌─────────────────────────┐ │
                                │    │  Milvus 向量数据库      │ │
                                │    └─────────────────────────┘ │
                                │    ┌─────────────────────────┐ │
                                │    │  Prometheus 指标系统    │ │
                                │    └─────────────────────────┘ │
                                └─────────────────────────────────┘
```

## 功能模块详解

### 1. RAG 智能问答模块

#### 核心组件
- **RagService**: 实现检索增强生成的核心服务
- **VectorEmbeddingService**: 负责向量嵌入处理
- **VectorSearchService**: 向量相似度检索服务
- **ChatService**: 聊天对话管理服务

#### 工作流程
1. 用户提问 → 向量编码
2. 在 Milvus 向量数据库中检索相似文档
3. 结合检索到的信息生成回答
4. 支持多轮对话和上下文记忆

#### 特性
- 向量检索 + 多轮对话 + 流式输出
- 支持文档上传和自动向量化
- 会话管理和上下文维护
- 支持 SSE 流式响应

### 2. AIOps 智能运维模块

#### 核心架构：Planner-Executor-Supervisor 三元组
- **Planner Agent**: 负责分析问题、规划解决步骤
- **Executor Agent**: 负责执行具体的工具调用
- **Supervisor Agent**: 负责协调两个 Agent 的协作

#### 工作流程
1. 接收告警分析任务
2. Planner 制定分析计划
3. Executor 执行具体步骤（查询指标、日志、文档等）
4. Planner 根据执行结果调整计划
5. 循环执行直到完成
6. 生成标准化的告警分析报告

#### 支持的运维场景
- CPU使用率过高
- 内存使用率过高
- 磁盘使用率过高
- 服务不可用
- 响应时间过长

### 3. AI Agent 工具集

#### 已实现的工具
- **DateTimeTools**: 获取当前时间信息
- **InternalDocsTools**: 查询内部文档知识库
- **QueryMetricsTools**: 查询 Prometheus 告警指标
- **QueryLogsTools**: 查询系统日志（可选，通过 MCP 服务）

#### 工具特点
- 面向 AI Agent 设计，具备清晰的描述
- 支持 Mock 模式，便于测试
- 统一的错误处理和响应格式

## 系统配置

### application.yml 配置说明
```yaml
server:
  port: 9900  # 服务端口

milvus:
  host: localhost  # 向量数据库地址
  port: 19530      # 端口号

spring:
  ai:
    dashscope:
      api-key: ${DASHSCOPE_API_KEY}  # 阿里云 API 密钥

document:
  chunk:
    max-size: 800  # 文档分块大小
    overlap: 100   # 分块重叠大小

rag:
  top-k: 3         # 检索返回文档数量
  model: "qwen3-max"  # 使用的模型

prometheus:
  base-url: http://localhost:9090  # 监控系统地址
  mock-enabled: false  # 是否启用 Mock 模式
```

### 环境变量
- `DASHSCOPE_API_KEY`: 阿里云 DashScope API 密钥

## API 接口说明

### 1. 智能问答接口

#### 流式对话（推荐）
```
POST /api/chat_stream
Content-Type: application/json

{
  "Id": "session-123",
  "Question": "什么是向量数据库？"
}
```

#### 普通对话
```
POST /api/chat
Content-Type: application/json

{
  "Id": "session-123",
  "Question": "什么是向量数据库？"
}
```

### 2. AIOps 智能运维接口
```
POST /api/ai_ops
```

### 3. 文件管理接口
- `POST /api/upload`: 上传文件并自动向量化
- `GET /milvus/health`: Milvus 健康检查

### 4. 会话管理接口
- `POST /api/chat/clear`: 清空会话历史
- `GET /api/chat/session/{sessionId}`: 获取会话信息

## 运维文档库

项目包含丰富的运维文档，位于 `aiops-docs/` 目录：
- `cpu_high_usage.md`: CPU使用率过高处理方案
- `memory_high_usage.md`: 内存使用率过高处理方案
- `disk_high_usage.md`: 磁盘使用率过高处理方案
- `service_unavailable.md`: 服务不可用处理方案
- `slow_response.md`: 响应时间过长处理方案

这些文档会被自动加载到向量数据库中，供 AI Agent 查询使用。

## 部署与运行

### 环境准备
1. 安装 Docker 和 Docker Compose
2. 获取阿里云 DashScope API Key
3. 配置环境变量

### 启动步骤
```bash
# 设置 API Key
export DASHSCOPE_API_KEY=your-api-key

# 方法一：手动启动
# 1. 启动向量数据库
docker compose up -d -f vector-database.yml

# 2. 启动服务
mvn clean install
mvn spring-boot:run

# 方法二：一键启动
make init  # 自动启动向量数据库并上传运维文档
```

### 访问方式
- Web 界面: `http://localhost:9900`
- API 接口: `http://localhost:9900/api/*`

## 开发指南

### 代码结构
```
src/main/java/org/example/
├── agent/tool/      # AI Agent 工具集
├── controller/      # 控制器层
├── service/         # 服务层
├── config/          # 配置类
├── dto/             # 数据传输对象
└── Main.java        # 应用入口
```

### 扩展工具
要添加新的 AI Agent 工具：
1. 创建工具类，使用 `@Component` 注解
2. 添加 `@Tool` 注解并提供清晰的描述
3. 在 [ChatService](file:///d:/python/智能 OnCall Agent 项目/SuperBizAgent-release-2026-01-02/src/main/java/org/example/service/ChatService.java#L1-L181) 或 [AiOpsService](file:///d:/python/智能 OnCall Agent 项目/SuperBizAgent-release-2026-01-02/src/main/java/org/example/service/AiOpsService.java#L1-L278) 中注入新工具
4. 更新 Agent 的工具列表

### 扩展运维文档
在 `aiops-docs/` 目录下添加新的 `.md` 文件，系统会自动加载到向量数据库中。

## 项目特色

### 1. 多 Agent 协作架构
- 采用 Planner-Executor-Supervisor 模式
- 实现复杂的自动化运维任务
- 支持动态规划和再规划

### 2. 完整的 RAG 流程
- 文档自动向量化
- 语义检索增强
- 上下文感知对话

### 3. 生产就绪设计
- Mock 模式支持测试
- 错误处理和重试机制
- 详细的日志记录

### 4. 模块化设计
- 服务间职责清晰分离
- 易于扩展和维护
- 支持灵活配置

## 注意事项

1. **API Key 安全**: 请妥善保管 DashScope API Key，不要泄露到代码仓库
2. **依赖服务**: 确保 Milvus 向量数据库和 Prometheus 监控系统正常运行
3. **网络连接**: 确保应用能够访问外部 AI 服务
4. **资源限制**: 根据实际需求调整 JVM 内存和 GC 参数

## 总结

SuperBizAgent 是一个功能强大、架构清晰的企业级智能运维系统。它结合了现代 AI 技术和传统运维经验，能够有效提升运维效率，减少人工干预。项目采用了先进的多 Agent 协作架构，具备良好的可扩展性和生产就绪特性，适用于各类企业的智能运维场景。