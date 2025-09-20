# DigitalCrew AI Team - 企业级CrewAI协作平台

<div align="center">

![DigitalCrew Logo](https://img.shields.io/badge/DigitalCrew-AI%20Team-blue?style=for-the-badge&logo=robot)

[![Python Version](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://python.org)
[![CrewAI](https://img.shields.io/badge/CrewAI-Latest-green.svg)](https://crewai.com)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-00D4AA.svg)](https://fastapi.tiangolo.com)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Architecture](https://img.shields.io/badge/Architecture-16%20Layers-orange.svg)](#架构设计)

**基于CrewAI框架的企业级AI代理协作平台，采用16层企业级架构设计**

[功能特性](#功能特性) • [快速开始](#快速开始) • [架构设计](#架构设计) • [文档](#文档) • [贡献指南](#贡献指南)

</div>

## 📋 目录

- [项目概述](#项目概述)
- [功能特性](#功能特性)
- [架构设计](#架构设计)
- [快速开始](#快速开始)
- [安装指南](#安装指南)
- [使用文档](#使用文档)
- [API文档](#api文档)
- [配置说明](#配置说明)
- [部署指南](#部署指南)
- [开发指南](#开发指南)
- [测试](#测试)
- [贡献指南](#贡献指南)
- [版本历史](#版本历史)
- [许可证](#许可证)

## 🌟 项目概述

DigitalCrew AI Team 是一个基于CrewAI框架构建的企业级AI代理协作平台，采用先进的16层企业级架构设计，为企业提供智能化的AI团队协作解决方案。

### 核心价值

- 🤖 **智能协作**: 多个AI代理协同工作，完成复杂任务
- 🏗️ **企业级架构**: 16层分层架构，支持大规模部署
- 🔒 **安全可靠**: 多层安全机制，符合企业安全标准
- 🚀 **高性能**: 异步处理，支持高并发场景
- 📈 **可扩展**: 模块化设计，易于扩展和定制
- 🔧 **易部署**: 容器化部署，支持多种环境

## ✨ 功能特性

- 🎯 **智能体管理**: 创建、配置和管理多种类型的AI智能体
- 🔄 **任务编排**: 灵活的任务调度和工作流管理
- 👥 **团队协作**: 多智能体协作和委派机制
- 🚀 **高性能**: 异步执行和并发处理
- 🔐 **企业安全**: 完整的认证授权体系
- 📊 **监控分析**: 实时性能监控和分析
- 🔧 **可扩展**: 模块化架构，支持自定义扩展
- 🌐 **RESTful API**: 完整的API接口和文档

## 🏗️ 架构概览

```
src/
├── core/                   # 核心业务逻辑
│   ├── engine/            # CrewAI引擎管理
│   ├── models/            # 数据模型
│   ├── database/          # 数据访问层
│   └── services/          # 业务服务
├── api/                   # API接口层
│   ├── routes/            # 路由定义
│   ├── middleware/        # 中间件
│   └── exceptions/        # 异常处理
├── agents/                # 智能体实现
├── tasks/                 # 任务管理
├── crews/                 # 团队管理
└── utils/                 # 工具函数
```

## 🚀 快速开始

### 1. 环境要求

- Python 3.9+
- 推荐使用虚拟环境

### 2. 安装依赖

```bash
# 创建虚拟环境
python -m venv .venv

# 激活虚拟环境
# Windows
.venv\Scripts\activate
# Linux/Mac
source .venv/bin/activate

# 安装依赖
pip install -r requirements.txt
```

### 3. 环境配置

```bash
# 复制环境配置文件
cp .env.example .env

# 编辑配置文件，设置必要的参数
# - OPENAI_API_KEY: OpenAI API密钥
# - DATABASE_URL: 数据库连接字符串
```

### 4. 数据库初始化

```bash
# 运行数据库迁移
alembic upgrade head
```

### 5. 启动服务

```bash
# 运行安装测试
python test_installation.py

# 启动API服务器
python run_server.py
```

### 6. 访问服务

- **API文档**: http://localhost:8000/docs
- **ReDoc文档**: http://localhost:8000/redoc
- **健康检查**: http://localhost:8000/health

## 🔧 开发指南

### 项目结构

#### 核心模块

- **engine/**: CrewAI引擎的包装和管理
  - `crew_manager.py`: Crew生命周期管理
  - `agent_factory.py`: Agent创建和配置
  - `task_scheduler.py`: 任务调度和执行

- **models/**: 数据模型定义
  - `agents.py`: Agent相关模型
  - `tasks.py`: Task相关模型
  - `crews.py`: Crew相关模型

- **database/**: 数据访问层
  - `connection.py`: 数据库连接管理
  - `models.py`: SQLAlchemy模型

### API接口

#### Agent管理
```bash
# 创建Agent
POST /api/v1/agents
{
  "name": "Developer Agent",
  "role": "developer",
  "goal": "Develop high-quality software",
  "backstory": "Experienced software developer"
}

# 获取Agent列表
GET /api/v1/agents

# 获取特定Agent
GET /api/v1/agents/{agent_id}
```

#### 任务管理
```bash
# 创建任务
POST /api/v1/tasks
{
  "name": "Code Review",
  "description": "Review the submitted code",
  "expected_output": "Code review report",
  "task_type": "review"
}

# 执行任务
POST /api/v1/tasks/{task_id}/execute
```

#### 团队管理
```bash
# 创建Crew
POST /api/v1/crews
{
  "name": "Development Team",
  "description": "Software development crew",
  "agent_ids": ["agent_1", "agent_2"]
}

# 执行Crew
POST /api/v1/crews/{crew_id}/execute
```

### 智能体类型

平台支持多种预定义的智能体角色：

- **研究员 (Researcher)**: 信息收集和分析
- **开发者 (Developer)**: 软件开发和编程
- **分析师 (Analyst)**: 数据分析和洞察
- **项目经理 (Manager)**: 项目协调和管理
- **QA测试员 (QA Tester)**: 质量保证和测试
- **运维工程师 (DevOps)**: 部署和运维
- **业务分析师 (Business Analyst)**: 业务需求分析

### 自定义智能体

```python
from src.core.engine.agent_factory import agent_factory, AgentConfig

# 创建自定义Agent配置
config = AgentConfig(
    role="Custom Specialist",
    goal="Execute specialized tasks",
    backstory="Expert in domain-specific knowledge",
    tools=["custom_tool_1", "custom_tool_2"]
)

# 创建Agent
agent = agent_factory.create_agent("custom_agent", config)
```

## 🔬 测试

### 运行测试

```bash
# 运行安装测试
python test_installation.py

# 运行单元测试（如果已配置）
pytest

# 运行代码质量检查
black --check .
isort --check-only .
flake8 .
mypy src/
```

### 测试覆盖

测试覆盖以下方面：
- 模块导入测试
- Agent创建和管理
- 数据库连接和操作
- API端点可访问性

## 📊 监控和日志

### 性能监控

平台提供内置的性能监控功能：
- Agent执行时间追踪
- 任务成功率统计
- 系统资源使用监控
- API请求响应时间

### 日志管理

```python
# 配置日志级别
LOG_LEVEL=INFO

# 日志格式
LOG_FORMAT=json
```

## 🚢 部署

### Docker部署

```bash
# 构建镜像
docker build -t crewai-enterprise .

# 运行容器
docker run -p 8000:8000 crewai-enterprise
```

### 生产环境

1. 使用PostgreSQL数据库
2. 配置Redis缓存
3. 设置负载均衡
4. 启用HTTPS
5. 配置监控和告警

## 🔐 安全

### 认证授权

- JWT令牌认证
- 基于角色的访问控制
- API密钥管理
- 请求限流

### 数据保护

- 敏感数据加密
- 安全的配置管理
- 输入验证和清理
- SQL注入防护

## 🤝 贡献

欢迎贡献代码！请遵循以下步骤：

1. Fork 项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开 Pull Request

### 开发规范

- 遵循PEP 8代码风格
- 编写单元测试
- 更新文档
- 添加类型注解

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🆘 支持

- 📖 [文档](https://docs.crewai-enterprise.com)
- 🐛 [问题反馈](https://github.com/crewai-enterprise/platform/issues)
- 💬 [讨论区](https://github.com/crewai-enterprise/platform/discussions)
- 📧 [邮件支持](mailto:support@crewai-enterprise.com)

## 🙏 致谢

感谢以下开源项目：

- [CrewAI](https://github.com/joaomdmoura/crewAI) - 多智能体框架
- [FastAPI](https://fastapi.tiangolo.com/) - 现代Web框架
- [SQLAlchemy](https://www.sqlalchemy.org/) - ORM框架
- [Pydantic](https://pydantic-docs.helpmanual.io/) - 数据验证

---

⭐ 如果这个项目对您有帮助，请给我们一个星标！#   c e s h i  
 