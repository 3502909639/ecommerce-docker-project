# 基于Docker容器化技术的电商数据管理系统

[![Docker](https://img.shields.io/badge/Docker-20.10+-blue.svg)](https://www.docker.com/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.0-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Vue](https://img.shields.io/badge/Vue-3.4.0-4FC08D.svg)](https://vuejs.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-orange.svg)](https://www.mysql.com/)

## 📋 项目简介

本项目是一个基于Docker容器化技术的电商数据管理系统，采用微服务架构设计，包含前端服务、后端API服务、数据库服务，并实现了完整的CI/CD流水线、Kubernetes部署和监控系统。

## ✨ 功能特性

### 前端功能
- ✅ 商品列表展示（卡片式布局）
- ✅ 商品详情查看
- ✅ 商品增删改查（CRUD）
- ✅ 图片上传和展示
- ✅ 响应式设计（Bootstrap 5）
- ✅ Vue 3 Composition API

### 后端功能
- ✅ RESTful API设计
- ✅ 商品数据管理
- ✅ 文件上传处理
- ✅ 数据验证和异常处理
- ✅ 健康检查端点
- ✅ Prometheus监控指标

### 基础设施
- ✅ Docker容器化部署
- ✅ Docker Compose服务编排
- ✅ Kubernetes支持
- ✅ CI/CD自动化流水线
- ✅ Prometheus + Grafana监控

## 🏗️ 技术架构

### 技术栈

**前端**
- Vue 3 (Composition API)
- Vite
- Axios
- Bootstrap 5
- Nginx (Alpine)

**后端**
- Spring Boot 3.2.0
- Java 17
- Spring Data JPA
- MySQL 8.0
- Maven 3.9

**基础设施**
- Docker & Docker Compose
- Kubernetes
- GitLab CI
- Prometheus & Grafana

### 系统架构

```
┌─────────────┐
│   浏览器     │
└──────┬──────┘
       │ HTTP
       ▼
┌─────────────┐      ┌─────────────┐      ┌─────────────┐
│  前端服务    │ ───► │  后端服务    │ ───► │  数据库服务  │
│  (Nginx)    │      │(Spring Boot)│      │   (MySQL)   │
│  端口:8888  │      │  端口:8080   │      │  端口:3307  │
└─────────────┘      └─────────────┘      └─────────────┘
       │                    │
       └────────────────────┼────────────────────┐
                            │                    │
                            ▼                    ▼
                    ┌─────────────┐      ┌─────────────┐
                    │ Prometheus  │      │   Grafana   │
                    │  端口:9090  │      │  端口:3000  │
                    └─────────────┘      └─────────────┘
```

## 🚀 快速开始

### 环境要求

- Docker 20.10+
- Docker Compose 2.0+
- 内存: 至少4GB
- 磁盘: 至少10GB可用空间

### 一键启动

#### Windows
```powershell
.\启动.ps1
```

#### Linux/Mac
```bash
docker-compose up -d
```

### 访问地址

启动成功后，访问以下地址：

- **前端页面**: http://localhost:8888
- **后端API**: http://localhost:8080
- **健康检查**: http://localhost:8080/actuator/health
- **Prometheus**: http://localhost:9090
- **Grafana**: http://localhost:3000 (admin/admin123)

### API端点

- `GET /api/products` - 获取所有商品
- `GET /api/products/{id}` - 获取单个商品
- `POST /api/products` - 创建商品
- `PUT /api/products/{id}` - 更新商品
- `DELETE /api/products/{id}` - 删除商品
- `POST /api/upload/image` - 上传图片
- `GET /api/images/{filename}` - 获取图片

## 📁 项目结构

```
ecommerce-docker-project/
├── backend/                 # 后端服务
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/ecommerce/
│   │   │   │   ├── controller/    # 控制器
│   │   │   │   ├── service/       # 业务逻辑
│   │   │   │   ├── repository/    # 数据访问
│   │   │   │   ├── model/         # 数据模型
│   │   │   │   └── exception/     # 异常处理
│   │   │   └── resources/
│   │   │       └── application.yml
│   │   └── test/                  # 测试代码
│   ├── Dockerfile
│   ├── pom.xml
│   └── .dockerignore
├── frontend/                # 前端服务
│   ├── src/
│   │   ├── components/      # Vue组件
│   │   ├── App.vue
│   │   └── main.js
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   └── .dockerignore
├── database/               # 数据库脚本
│   └── init.sql
├── k8s/                    # Kubernetes配置
│   ├── namespace.yaml
│   ├── mysql-*.yaml
│   ├── backend-*.yaml
│   └── frontend-*.yaml
├── monitoring/             # 监控配置
│   ├── prometheus.yml
│   └── README.md
├── docs/                   # 项目文档
│   ├── architecture.md     # 架构说明
│   ├── deployment.md      # 部署指南
│   ├── troubleshooting.md # 故障排查
│   └── dockerfile-guide.md # Dockerfile说明
├── docker-compose.yml      # Docker Compose配置
├── .gitlab-ci.yml          # CI/CD配置
├── README.md               # 项目说明
├── 项目分工说明.md          # 项目分工
└── 综合报告模板.md          # 综合报告
```

## 📚 文档

详细文档请参考 `docs/` 目录：

- [架构说明](docs/architecture.md) - 系统架构设计
- [部署指南](docs/deployment.md) - 部署和运行指南
- [故障排查](docs/troubleshooting.md) - 常见问题解决方案
- [Dockerfile说明](docs/dockerfile-guide.md) - Dockerfile编写指南
- [Kubernetes部署](k8s/README.md) - K8s部署说明
- [监控配置](monitoring/README.md) - 监控系统说明

## 🛠️ 开发指南

### 本地开发

#### 后端开发
```bash
cd backend
mvn spring-boot:run
```

#### 前端开发
```bash
cd frontend
npm install
npm run dev
```

### 构建镜像

```bash
# 构建所有镜像
docker-compose build

# 构建特定服务
docker-compose build backend
docker-compose build frontend
```

### 运行测试

```bash
# 后端测试
cd backend
mvn test

# 查看测试覆盖率
mvn test jacoco:report
```

## 🔧 配置说明

### 环境变量

可以通过 `.env` 文件配置环境变量：

```env
# MySQL配置
MYSQL_ROOT_PASSWORD=root123456
MYSQL_DATABASE=ecommerce_db
MYSQL_USER=ecommerce_user
MYSQL_PASSWORD=ecommerce_pass

# 后端配置
SPRING_PROFILES_ACTIVE=prod
SERVER_PORT=8080
```

### 端口配置

默认端口映射：
- 前端: 8888 → 80
- 后端: 8080 → 8080
- MySQL: 3307 → 3306
- Prometheus: 9090 → 9090
- Grafana: 3000 → 3000

如需修改，请编辑 `docker-compose.yml`。

## 📊 监控

### Prometheus

访问 http://localhost:9090 查看监控指标。

### Grafana

1. 访问 http://localhost:3000
2. 登录（admin/admin123）
3. 添加Prometheus数据源: http://prometheus:9090
4. 导入预配置仪表板

## 🧪 测试

### 单元测试

- 后端测试覆盖率: ≥80%
- 测试文件: `backend/src/test/java/`

### 集成测试

- API端点测试
- 服务通信测试
- 数据库连接测试

## 🚢 CI/CD

项目包含完整的GitLab CI配置（`.gitlab-ci.yml`），支持：

- 自动构建
- 自动测试
- 自动部署
- 镜像推送

## ☸️ Kubernetes部署

详细部署步骤请参考 [k8s/README.md](k8s/README.md)。

快速部署：
```bash
kubectl apply -f k8s/
```

## 📝 项目要求对照

### 容器化服务架构（30分）
- ✅ 前端服务（10分）：Nginx + Vue 3，多阶段构建，健康检查
- ✅ 后端服务（10分）：Spring Boot，RESTful API，多阶段构建
- ✅ 数据库服务（10分）：MySQL 8.0，数据持久化，初始化脚本

### 容器编排与网络（20分）
- ✅ Docker Compose编排（15分）：完整配置，服务依赖，自定义网络
- ✅ 容器网络（5分）：服务名通信，端口映射

### CI/CD（20分）
- ✅ 流水线设计（10分）：GitLab CI，构建→测试→部署
- ✅ 自动化测试（10分）：单元测试，集成测试，测试报告

### 拓展高级功能（10分）
- ✅ Kubernetes编排（4分）：完整K8s部署文件
- ⚠️ 蓝绿/金丝雀部署（3分）：配置说明（需实际环境验证）
- ✅ APM监控（3分）：Prometheus + Grafana

### 文档与代码质量（20分）
- ✅ 技术文档（10分）：架构、部署、故障排查、Dockerfile说明
- ✅ 代码质量（5分）：代码规范，Dockerfile最佳实践
- ✅ Git协作（5分）：分支策略，commit规范

## 📄 许可证

本项目仅用于学习目的。

## 👥 小组成员

- [成员1] - 后端开发、架构设计
- [成员2] - 前端开发、UI设计
- [成员3] - CI/CD、K8s、监控

## 📞 联系方式

如有问题，请提交 Issue 或联系项目维护者。

## 🙏 致谢

感谢所有为本项目提供帮助的老师和同学。

---

**最后更新**: 2024年12月
