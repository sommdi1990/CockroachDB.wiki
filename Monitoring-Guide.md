# راهنمای کامل مانیتورینگ با Prometheus و Grafana

## مقدمه

این راهنما شامل آموزش کامل مانیتورینگ سیستم مدیریت دانشگاه با استفاده از Prometheus و Grafana است. این راهنما بر اساس پروژه واقعی CockroachDB طراحی شده و شامل مثال‌های عملی و کاربردی می‌باشد.

## فهرست مطالب

1. [معرفی سیستم مانیتورینگ](#معرفی-سیستم-مانیتورینگ)
2. [نصب و راه‌اندازی Prometheus](#نصب-و-راه‌اندازی-prometheus)
3. [پیکربندی Grafana](#پیکربندی-grafana)
4. [مانیتورینگ CockroachDB](#مانیتورینگ-cockroachdb)
5. [داشبوردهای پیشرفته](#داشبوردهای-پیشرفته)
6. [آلرت‌ها و هشدارها](#آلرت‌ها-و-هشدارها)
7. [مثال‌های عملی](#مثال‌های-عملی)
8. [بهینه‌سازی عملکرد](#بهینه‌سازی-عملکرد)

## معرفی سیستم مانیتورینگ

### Prometheus چیست؟

Prometheus یک سیستم مانیتورینگ و alerting منبع باز است که برای جمع‌آوری و ذخیره‌سازی metrics استفاده می‌شود. ویژگی‌های کلیدی آن عبارتند از:

- **Time Series Database**: ذخیره‌سازی داده‌های زمانی
- **Query Language (PromQL)**: زبان پرس‌وجوی قدرتمند
- **Service Discovery**: کشف خودکار سرویس‌ها
- **Alerting**: سیستم هشدار پیشرفته

### Grafana چیست؟

Grafana یک پلتفرم تجسم داده‌ها و مانیتورینگ است که:

- **داشبوردهای تعاملی**: ایجاد داشبوردهای زیبا و کاربردی
- **تجسم داده‌ها**: نمودارها، جداول و نقشه‌ها
- **Alerting**: سیستم هشدار بصری
- **Plugin Support**: پشتیبانی از پلاگین‌های مختلف

## نصب و راه‌اندازی Prometheus

### 1. پیکربندی Prometheus

فایل `prometheus.yml` در پروژه ما:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'cockroachdb'
    static_configs:
      - targets: ['cockroachdb:6565']
    metrics_path: '/_status/vars'
    scheme: 'http'
    scrape_interval: 30s
```

### 2. اجرای Prometheus با Docker

```bash
# اجرای سرویس‌های مانیتورینگ
docker-compose up -d prometheus grafana

# بررسی وضعیت سرویس‌ها
docker-compose ps
```

### 3. دسترسی به Prometheus

- **URL**: http://localhost:9090
- **Targets**: http://localhost:9090/targets
- **Graph**: http://localhost:9090/graph

## پیکربندی Grafana

### 1. تنظیمات اولیه Grafana

```yaml
# docker-compose.yml
grafana:
  image: grafana/grafana:latest
  container_name: university_grafana
  ports:
    - "3001:3000"
  volumes:
    - grafana_data:/var/lib/grafana
    - ./monitoring/grafana/provisioning:/etc/grafana/provisioning
  environment:
    - GF_SECURITY_ADMIN_PASSWORD=admin123
    - GF_USERS_ALLOW_SIGN_UP=false
```

### 2. پیکربندی Data Source

فایل `prometheus.yml` در Grafana:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: true
```

### 3. دسترسی به Grafana

- **URL**: http://localhost:3001
- **Username**: admin
- **Password**: admin123

## مانیتورینگ CockroachDB

### 1. Metrics مهم CockroachDB

#### Connection Metrics
```promql
# تعداد اتصالات فعال
sql_conns{job="cockroachdb"}

# حداکثر اتصالات
sql_conns_max{job="cockroachdb"}
```

#### Performance Metrics
```promql
# تعداد کوئری‌های اجرا شده
sql_query_count{job="cockroachdb"}

# زمان اجرای کوئری‌ها
sql_query_duration{job="cockroachdb"}

# تعداد تراکنش‌ها
sql_txn_count{job="cockroachdb"}
```

#### Resource Metrics
```promql
# استفاده از CPU
sys_cpu_user_ns{job="cockroachdb"}

# استفاده از حافظه
sys_mem_alloc{job="cockroachdb"}

# استفاده از دیسک
sys_disk_io_time{job="cockroachdb"}
```

### 2. داشبورد CockroachDB

```json
{
  "dashboard": {
    "id": null,
    "title": "CockroachDB Monitoring",
    "tags": ["cockroachdb"],
    "style": "dark",
    "timezone": "browser",
    "panels": [
      {
        "id": 1,
        "title": "CockroachDB Status",
        "type": "stat",
        "targets": [
          {
            "expr": "up{job=\"cockroachdb\"}",
            "legendFormat": "CockroachDB Status"
          }
        ],
        "fieldConfig": {
          "defaults": {
            "color": {
              "mode": "thresholds"
            },
            "thresholds": {
              "steps": [
                {
                  "color": "red",
                  "value": 0
                },
                {
                  "color": "green",
                  "value": 1
                }
              ]
            }
          }
        },
        "gridPos": {
          "h": 8,
          "w": 12,
          "x": 0,
          "y": 0
        }
      },
      {
        "id": 2,
        "title": "Database Connections",
        "type": "graph",
        "targets": [
          {
            "expr": "sql_conns{job=\"cockroachdb\"}",
            "legendFormat": "Active Connections"
          }
        ],
        "gridPos": {
          "h": 8,
          "w": 12,
          "x": 12,
          "y": 0
        }
      }
    ],
    "time": {
      "from": "now-1h",
      "to": "now"
    },
    "refresh": "30s"
  }
}
```

## داشبوردهای پیشرفته

### 1. داشبورد Performance

```promql
# Query Performance
rate(sql_query_count{job="cockroachdb"}[5m])

# Transaction Rate
rate(sql_txn_count{job="cockroachdb"}[5m])

# Average Query Duration
avg_over_time(sql_query_duration{job="cockroachdb"}[5m])
```

### 2. داشبورد Resource Usage

```promql
# CPU Usage
rate(sys_cpu_user_ns{job="cockroachdb"}[5m]) / 1000000000

# Memory Usage
sys_mem_alloc{job="cockroachdb"} / 1024 / 1024 / 1024

# Disk I/O
rate(sys_disk_io_time{job="cockroachdb"}[5m])
```

### 3. داشبورد Database Health

```promql
# Database Size
sys_disk_usage{job="cockroachdb"}

# Replication Lag
replication_lag{job="cockroachdb"}

# Node Status
up{job="cockroachdb"}
```

## آلرت‌ها و هشدارها

### 1. تنظیم Alert Rules

```yaml
# alert_rules.yml
groups:
  - name: cockroachdb_alerts
    rules:
      - alert: CockroachDBDown
        expr: up{job="cockroachdb"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "CockroachDB is down"
          description: "CockroachDB has been down for more than 1 minute"

      - alert: HighConnectionCount
        expr: sql_conns{job="cockroachdb"} > 100
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High connection count"
          description: "CockroachDB has more than 100 active connections"

      - alert: HighQueryDuration
        expr: avg_over_time(sql_query_duration{job="cockroachdb"}[5m]) > 1000
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High query duration"
          description: "Average query duration is more than 1 second"
```

### 2. پیکربندی Alertmanager

```yaml
# alertmanager.yml
global:
  smtp_smarthost: 'localhost:587'
  smtp_from: 'alerts@university.com'

route:
  group_by: ['alertname']
  group_wait: 10s
  group_interval: 10s
  repeat_interval: 1h
  receiver: 'web.hook'

receivers:
  - name: 'web.hook'
    webhook_configs:
      - url: 'http://localhost:5001/'
```

## مثال‌های عملی

### 1. مانیتورینگ سیستم دانشگاه

#### الف) مانیتورینگ تعداد دانشجویان

```sql
-- کوئری برای شمارش دانشجویان
SELECT COUNT(*) as student_count 
FROM students 
WHERE status = 'active';
```

```promql
# متریک برای تعداد دانشجویان فعال
sql_query_count{job="cockroachdb", query_type="student_count"}
```

#### ب) مانیتورینگ عملکرد کوئری‌ها

```sql
-- کوئری‌های پرکاربرد
SELECT 
    query,
    count(*) as execution_count,
    avg(duration) as avg_duration
FROM query_logs 
WHERE created_at > NOW() - INTERVAL '1 hour'
GROUP BY query
ORDER BY execution_count DESC;
```

### 2. داشبورد عملیاتی

#### الف) داشبورد Real-time

```json
{
  "title": "University System Real-time Dashboard",
  "panels": [
    {
      "title": "Active Students",
      "type": "stat",
      "targets": [
        {
          "expr": "sql_query_count{job=\"cockroachdb\", query=\"student_count\"}",
          "legendFormat": "Active Students"
        }
      ]
    },
    {
      "title": "Database Performance",
      "type": "graph",
      "targets": [
        {
          "expr": "rate(sql_query_count{job=\"cockroachdb\"}[5m])",
          "legendFormat": "Queries/sec"
        },
        {
          "expr": "avg_over_time(sql_query_duration{job=\"cockroachdb\"}[5m])",
          "legendFormat": "Avg Duration (ms)"
        }
      ]
    }
  ]
}
```

#### ب) مانیتورینگ Backup

```bash
#!/bin/bash
# اسکریپت مانیتورینگ Backup

# اجرای Backup
cockroach sql --insecure --host=localhost:26257 --execute="BACKUP DATABASE university_management TO 'nodelocal://1/backup/$(date +%Y%m%d_%H%M%S)';"

# ارسال متریک به Prometheus
curl -X POST http://localhost:9090/api/v1/query -d 'query=backup_success{job="cockroachdb"}'
```

### 3. مثال‌های پیشرفته

#### الف) مانیتورینگ Replication

```promql
# Replication Lag
replication_lag{job="cockroachdb"}

# Replication Status
replication_status{job="cockroachdb"}
```

#### ب) مانیتورینگ Storage

```promql
# Database Size
sys_disk_usage{job="cockroachdb"}

# Available Space
sys_disk_available{job="cockroachdb"}
```

## بهینه‌سازی عملکرد

### 1. تنظیمات Prometheus

```yaml
# prometheus.yml - تنظیمات بهینه
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  external_labels:
    cluster: 'university-cluster'
    replica: 'prometheus-1'

# تنظیمات ذخیره‌سازی
storage:
  tsdb:
    retention.time: 15d
    retention.size: 10GB
```

### 2. تنظیمات Grafana

```ini
# grafana.ini
[server]
http_port = 3000
root_url = http://localhost:3001/

[database]
type = sqlite3
path = grafana.db

[security]
admin_user = admin
admin_password = admin123
```

### 3. بهینه‌سازی کوئری‌ها

```promql
# استفاده از rate() برای محاسبه نرخ
rate(sql_query_count{job="cockroachdb"}[5m])

# استفاده از avg_over_time() برای میانگین
avg_over_time(sql_query_duration{job="cockroachdb"}[5m])

# استفاده از histogram_quantile() برای percentile
histogram_quantile(0.95, sql_query_duration_bucket{job="cockroachdb"})
```

## نتیجه‌گیری

این راهنما شامل تمام جنبه‌های مانیتورینگ سیستم مدیریت دانشگاه با Prometheus و Grafana است. با استفاده از این راهنما می‌توانید:

1. **سیستم مانیتورینگ کامل** راه‌اندازی کنید
2. **داشبوردهای کاربردی** ایجاد کنید
3. **آلرت‌های هوشمند** تنظیم کنید
4. **عملکرد سیستم** را بهینه کنید

### منابع مفید

- [Prometheus Documentation](https://prometheus.io/docs/)
- [Grafana Documentation](https://grafana.com/docs/)
- [CockroachDB Monitoring](https://www.cockroachlabs.com/docs/stable/monitoring-and-alerting.html)

### پشتیبانی

برای سوالات و مشکلات، می‌توانید از بخش Issues پروژه استفاده کنید.
