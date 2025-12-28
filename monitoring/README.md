# 监控配置说明

## Prometheus

Prometheus用于收集和存储监控指标数据。

### 配置说明

- `prometheus.yml`: Prometheus主配置文件
- 监控后端服务的Spring Boot Actuator指标
- 抓取间隔：15秒

### 访问

- Prometheus UI: http://localhost:9090
- 查询示例: `http_server_requests_seconds_count`

## Grafana

Grafana用于可视化监控数据。

### 默认配置

- 用户名: admin
- 密码: admin123
- 端口: 3000

### 数据源配置

1. 登录Grafana
2. 添加数据源：Prometheus
3. URL: http://prometheus:9090
4. 保存并测试连接

### 仪表板

可以导入以下预配置的仪表板：
- Spring Boot 2.1 Statistics (ID: 11378)
- MySQL Overview (ID: 7362)

## 监控指标

### 后端服务指标

- `http_server_requests_seconds`: HTTP请求耗时
- `jvm_memory_used_bytes`: JVM内存使用
- `jvm_gc_pause_seconds`: GC暂停时间
- `hikari_connections_active`: 数据库连接池活跃连接数

### 自定义指标

可以在后端代码中添加自定义业务指标，例如：
- 商品查询次数
- API调用频率
- 错误率统计

