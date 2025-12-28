# Kubernetes 部署指南

## 概述

本目录包含将电商数据管理系统部署到Kubernetes集群所需的所有配置文件。

## 文件说明

- `namespace.yaml`: 创建ecommerce命名空间
- `mysql-*.yaml`: MySQL数据库相关配置
- `backend-*.yaml`: 后端API服务相关配置
- `frontend-*.yaml`: 前端服务相关配置

## 部署步骤

### 1. 创建命名空间

```bash
kubectl apply -f namespace.yaml
```

### 2. 部署MySQL

```bash
# 创建ConfigMap和Secret
kubectl apply -f mysql-configmap.yaml
kubectl apply -f mysql-secret.yaml

# 创建PVC
kubectl apply -f mysql-pvc.yaml

# 创建ConfigMap（包含初始化脚本）
kubectl create configmap mysql-init-script --from-file=../database/init.sql -n ecommerce

# 部署MySQL
kubectl apply -f mysql-deployment.yaml
kubectl apply -f mysql-service.yaml
```

### 3. 部署后端服务

```bash
# 创建ConfigMap和Secret
kubectl apply -f backend-configmap.yaml
kubectl apply -f backend-secret.yaml

# 部署后端
kubectl apply -f backend-deployment.yaml
kubectl apply -f backend-service.yaml
```

### 4. 部署前端服务

```bash
kubectl apply -f frontend-deployment.yaml
kubectl apply -f frontend-service.yaml
```

### 5. 验证部署

```bash
# 查看所有Pod状态
kubectl get pods -n ecommerce

# 查看服务状态
kubectl get svc -n ecommerce

# 查看后端日志
kubectl logs -f deployment/backend -n ecommerce
```

## 访问应用

- 前端: http://<NodeIP>:30080
- 后端API: http://backend.ecommerce.svc.cluster.local:8080

## 扩展功能

### 蓝绿部署

使用不同的version标签实现蓝绿部署：

```bash
# 部署新版本（v2）
kubectl set image deployment/backend backend=ecommerce-backend:v2 -n ecommerce

# 切换流量
kubectl patch service backend -p '{"spec":{"selector":{"version":"v2"}}}' -n ecommerce
```

### 金丝雀发布

使用Istio或Nginx Ingress Controller实现金丝雀发布。

