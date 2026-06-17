# ScholarMind

ScholarMind 是一个面向科研工作流的多端协同 AI 辅助系统，目标是把文献调研、研究空白识别、想法生成、代码生成、实验设计、实验执行、结果分析和论文写作串成可追踪、可复用的自动化流程。

本仓库包含同一套系统的三个主要部分：

- `backend/`: FastAPI 后端，负责科研流水线、任务状态、运行时配置和 WebSocket 通信。
- `react-client/`: 桌面 Web 工作台，负责项目管理、任务编排和结果可视化。
- `mobile/`: Expo / React Native 移动端，支持连接同一后端并进行移动场景下的任务访问。

## 核心能力

- 九阶段科研流水线：研究主题、文献调研、研究空白、Idea 生成、代码生成、实验设计、实验执行、结果分析、论文写作与评审。
- 多端共用同一后端：Web 端和移动端都通过 REST / WebSocket 接入 `backend/`。
- 多 Agent 运行时：支持协调器/工作器结构、任务事件流、状态同步和运行结果追踪。
- Docker 化开发环境：提供后端、Web 端、Redis 和缓存卷配置，方便快速启动。
- Aider / AIDE 独立运行环境：将主后端依赖和代码生成、实验执行工具隔离，降低环境冲突。

## 目录结构

```text
ScholarMind/
  backend/       FastAPI 后端与科研流水线模块
  react-client/  React + Vite 桌面 Web 客户端
  mobile/        Expo / React Native 移动端
  docs/          架构、部署和通信机制文档
```

## 快速开始

### 使用 Docker 启动后端和 Web 端

```powershell
Copy-Item .\backend\.env.example .\backend\.env
docker compose up --build backend web
```

访问地址：

- Backend: `http://localhost:8000`
- Web: `http://localhost:5173`
- API Docs: `http://localhost:8000/docs`

### 本地启动后端

```powershell
cd .\backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
Copy-Item .env.example .env
python -m uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```

常用环境变量：

```dotenv
OPENAI_API_KEY=...
OPENAI_BASE_URL=...
OPENAI_MODEL=...
BRAVE_API_KEY=...
```

### 本地启动 Web 端

```powershell
cd .\react-client
npm install
npm run dev
```

### 本地启动移动端

```powershell
cd .\mobile
pnpm install
pnpm dev:metro
pnpm android -- --no-bundler
```

## 主要技术栈

- Backend: FastAPI, SQLAlchemy, SQLite, Redis, WebSocket, OpenAI API
- Web: React, TypeScript, Vite, Zustand, React Router
- Mobile: Expo, React Native
- DevOps: Docker Compose, isolated Python virtual environments

## 文档入口

- `docs/backend-architecture.md`: 后端架构和工具调用说明
- `docs/Design.md`: 系统设计与模块说明
- `docs/communication mechanism.md`: 多端通信协议与数据模型
- `docs/docker.md`: Docker 部署说明
- `mobile/README.md`: 移动端联调、打包和局域网发现说明

## Portfolio Notes

This repository is organized as a graduate-application portfolio project. The current cleanup focuses on making the project entry point readable, documenting the system architecture, and preserving a reproducible development workflow.
