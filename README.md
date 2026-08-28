# Ragent AI

面向 Java 生态的 Agentic RAG 平台，提供文档入库、混合检索、智能问答、模型路由、MCP 工具调用与管理控制台。

## 功能概览

- 向量、关键词、知识图谱和联网搜索等检索通道
- 可编排的文档入库 Pipeline 与知识库管理
- 会话记忆、来源引用、用户反馈和链路追踪
- 多模型路由、首包探测与故障降级
- 基于 React 的用户端与管理后台

## 项目结构

| 目录 | 说明 |
| --- | --- |
| `bootstrap` | 应用启动模块 |
| `framework` | 通用框架能力 |
| `infra-ai` | 模型与 AI 基础设施 |
| `rag` | RAG、知识库和入库业务 |
| `agent` | Agent 能力 |
| `mcp-server` | MCP 服务端 |
| `frontend` | Web 控制台 |
| `resources` | 数据库、初始化与部署资源 |

## 本地启动

后端：

```bash
./mvnw spring-boot:run -pl bootstrap -am
```

前端：

```bash
cd frontend
npm install
npm run dev
```

部署前请按环境更新 `bootstrap/src/main/resources/application.yaml` 中的数据库、缓存、对象存储和模型配置。

## 许可证

本项目采用 [Apache License 2.0](LICENSE)；发布衍生版本时请保留适用的许可证与版权声明。
