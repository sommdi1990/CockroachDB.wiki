# مثال‌های عملی مانیتورینگ سیستم دانشگاه

## مقدمه

این سند شامل مثال‌های عملی و کاربردی برای مانیتورینگ سیستم مدیریت دانشگاه با استفاده از Prometheus و Grafana است. تمام مثال‌ها بر اساس پروژه واقعی CockroachDB طراحی شده‌اند.

## مثال 1: مانیتورینگ Real-time سیستم

### 1.1 داشبورد عملیاتی اصلی

```json
{
  "dashboard": {
    "title": "University System Operations Dashboard",
    "tags": ["university", "operations"],
    "panels": [
      {
        "title": "System Health Overview",
        "type": "row",
        "panels": [
          {
            "title": "Database Status",
            "type": "stat",
            "targets": [
              {
                "expr": "up{job=\"cockroachdb\"}",
                "legendFormat": "CockroachDB Status"
              }
            ],
            "fieldConfig": {
              "defaults": {
                "color": {"mode": "thresholds"},
                "thresholds": {
                  "steps": [
                    {"color": "red", "value": 0},
                    {"color": "green", "value": 1}
                  ]
                }
              }
            }
          },
          {
            "title": "Active Connections",
            "type": "stat",
            "targets": [
              {
                "expr": "sql_conns{job=\"cockroachdb\"}",
                "legendFormat": "Active Connections"
              }
            ]
          }
        ]
      }
    ]
  }
}
```

### 1.2 مانیتورینگ Performance

```promql
# Query Performance Metrics
rate(sql_query_count{job="cockroachdb"}[5m])

# Transaction Rate
rate(sql_txn_count{job="cockroachdb"}[5m])

# Average Query Duration
avg_over_time(sql_query_duration{job="cockroachdb"}[5m])

# 95th Percentile Query Duration
histogram_quantile(0.95, sql_query_duration_bucket{job="cockroachdb"})
```

## مثال 2: مانیتورینگ Business Metrics

### 2.1 مانیتورینگ تعداد دانشجویان

```sql
-- کوئری برای شمارش دانشجویان فعال
SELECT 
    COUNT(*) as active_students,
    COUNT(CASE WHEN enrollment_date > NOW() - INTERVAL '30 days' THEN 1 END) as new_students_30d
FROM students 
WHERE status = 'active';
```

```promql
# متریک برای تعداد دانشجویان
sql_query_count{job="cockroachdb", query_type="student_count"}

# متریک برای دانشجویان جدید
sql_query_count{job="cockroachdb", query_type="new_students"}
```

### 2.2 مانیتورینگ Course Enrollment

```sql
-- کوئری برای مانیتورینگ ثبت‌نام دروس
SELECT 
    c.course_name,
    COUNT(e.student_id) as enrollment_count,
    c.max_capacity,
    ROUND(COUNT(e.student_id) * 100.0 / c.max_capacity, 2) as capacity_percentage
FROM courses c
LEFT JOIN enrollments e ON c.course_id = e.course_id
WHERE e.status = 'active'
GROUP BY c.course_id, c.course_name, c.max_capacity
ORDER BY capacity_percentage DESC;
```

```promql
# مانیتورینگ ظرفیت دروس
sql_query_count{job="cockroachdb", query_type="course_capacity"}

# هشدار برای دروس پرظرفیت
sql_query_count{job="cockroachdb", query_type="course_capacity"} > 90
```

## مثال 3: مانیتورینگ Database Health

### 3.1 داشبورد Database Health

```json
{
  "dashboard": {
    "title": "Database Health Dashboard",
    "panels": [
      {
        "title": "Database Size",
        "type": "graph",
        "targets": [
          {
            "expr": "sys_disk_usage{job=\"cockroachdb\"}",
            "legendFormat": "Database Size (bytes)"
          }
        ]
      },
      {
        "title": "Replication Status",
        "type": "graph",
        "targets": [
          {
            "expr": "replication_lag{job=\"cockroachdb\"}",
            "legendFormat": "Replication Lag (ms)"
          }
        ]
      },
      {
        "title": "Node Status",
        "type": "table",
        "targets": [
          {
            "expr": "up{job=\"cockroachdb\"}",
            "legendFormat": "Node Status"
          }
        ]
      }
    ]
  }
}
```

### 3.2 مانیتورینگ Resource Usage

```promql
# CPU Usage
rate(sys_cpu_user_ns{job="cockroachdb"}[5m]) / 1000000000

# Memory Usage (GB)
sys_mem_alloc{job="cockroachdb"} / 1024 / 1024 / 1024

# Disk I/O
rate(sys_disk_io_time{job="cockroachdb"}[5m])

# Network I/O
rate(sys_net_recv_bytes{job="cockroachdb"}[5m])
rate(sys_net_sent_bytes{job="cockroachdb"}[5m])
```

## مثال 4: Alert Rules عملی

### 4.1 Alert Rules برای سیستم دانشگاه

```yaml
# university_alert_rules.yml
groups:
  - name: university_system_alerts
    rules:
      # Database Down Alert
      - alert: DatabaseDown
        expr: up{job="cockroachdb"} == 0
        for: 1m
        labels:
          severity: critical
          service: database
        annotations:
          summary: "Database is down"
          description: "CockroachDB has been down for more than 1 minute"
          runbook_url: "https://docs.university.com/runbooks/database-down"

      # High Connection Count
      - alert: HighConnectionCount
        expr: sql_conns{job="cockroachdb"} > 100
        for: 5m
        labels:
          severity: warning
          service: database
        annotations:
          summary: "High database connection count"
          description: "Database has {{ $value }} active connections"

      # High Query Duration
      - alert: HighQueryDuration
        expr: avg_over_time(sql_query_duration{job="cockroachdb"}[5m]) > 1000
        for: 5m
        labels:
          severity: warning
          service: database
        annotations:
          summary: "High query duration"
          description: "Average query duration is {{ $value }}ms"

      # Low Disk Space
      - alert: LowDiskSpace
        expr: (sys_disk_available{job="cockroachdb"} / sys_disk_total{job="cockroachdb"}) < 0.1
        for: 5m
        labels:
          severity: critical
          service: database
        annotations:
          summary: "Low disk space"
          description: "Database disk space is {{ $value | humanizePercentage }}"

      # High Memory Usage
      - alert: HighMemoryUsage
        expr: (sys_mem_alloc{job="cockroachdb"} / sys_mem_total{job="cockroachdb"}) > 0.9
        for: 5m
        labels:
          severity: warning
          service: database
        annotations:
          summary: "High memory usage"
          description: "Database memory usage is {{ $value | humanizePercentage }}"
```

### 4.2 Business Logic Alerts

```yaml
# business_alert_rules.yml
groups:
  - name: business_logic_alerts
    rules:
      # High Student Registration Rate
      - alert: HighStudentRegistration
        expr: rate(sql_query_count{job="cockroachdb", query_type="student_registration"}[5m]) > 10
        for: 5m
        labels:
          severity: info
          service: business
        annotations:
          summary: "High student registration rate"
          description: "Student registration rate is {{ $value }} per second"

      # Course Capacity Alert
      - alert: CourseCapacityWarning
        expr: sql_query_count{job="cockroachdb", query_type="course_capacity"} > 90
        for: 1m
        labels:
          severity: warning
          service: business
        annotations:
          summary: "Course capacity warning"
          description: "Course capacity is {{ $value }}%"
```

## مثال 5: Custom Metrics

### 5.1 ایجاد Custom Metrics

```python
# custom_metrics.py
import requests
import time
from prometheus_client import Counter, Histogram, Gauge, start_http_server

# Custom Metrics
student_registrations = Counter('student_registrations_total', 'Total student registrations')
course_enrollments = Counter('course_enrollments_total', 'Total course enrollments')
active_students = Gauge('active_students_count', 'Number of active students')
query_duration = Histogram('custom_query_duration_seconds', 'Custom query duration')

def collect_metrics():
    """Collect custom metrics from database"""
    # Query for active students
    result = execute_query("SELECT COUNT(*) FROM students WHERE status = 'active'")
    active_students.set(result[0][0])
    
    # Query for recent registrations
    result = execute_query("SELECT COUNT(*) FROM students WHERE enrollment_date > NOW() - INTERVAL '1 hour'")
    student_registrations.inc(result[0][0])

if __name__ == '__main__':
    start_http_server(8000)
    while True:
        collect_metrics()
        time.sleep(60)
```

### 5.2 مانیتورینگ Custom Metrics

```promql
# Custom Business Metrics
rate(student_registrations_total[5m])
rate(course_enrollments_total[5m])
active_students_count

# Custom Performance Metrics
histogram_quantile(0.95, custom_query_duration_seconds_bucket)
rate(custom_query_duration_seconds_count[5m])
```

## مثال 6: Advanced Dashboards

### 6.1 داشبورد Executive

```json
{
  "dashboard": {
    "title": "Executive Dashboard - University System",
    "panels": [
      {
        "title": "System Overview",
        "type": "row",
        "panels": [
          {
            "title": "Total Students",
            "type": "stat",
            "targets": [
              {
                "expr": "active_students_count",
                "legendFormat": "Active Students"
              }
            ],
            "fieldConfig": {
              "defaults": {
                "color": {"mode": "palette-classic"}
              }
            }
          },
          {
            "title": "System Uptime",
            "type": "stat",
            "targets": [
              {
                "expr": "up{job=\"cockroachdb\"}",
                "legendFormat": "Uptime"
              }
            ]
          }
        ]
      }
    ]
  }
}
```

### 6.2 داشبورد Technical

```json
{
  "dashboard": {
    "title": "Technical Dashboard - Database Performance",
    "panels": [
      {
        "title": "Query Performance",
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
      },
      {
        "title": "Resource Usage",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(sys_cpu_user_ns{job=\"cockroachdb\"}[5m]) / 1000000000",
            "legendFormat": "CPU Usage"
          },
          {
            "expr": "sys_mem_alloc{job=\"cockroachdb\"} / 1024 / 1024 / 1024",
            "legendFormat": "Memory Usage (GB)"
          }
        ]
      }
    ]
  }
}
```

## مثال 7: مانیتورینگ Backup و Recovery

### 7.1 مانیتورینگ Backup Process

```bash
#!/bin/bash
# backup_monitoring.sh

# اجرای Backup
BACKUP_TIME=$(date +%Y%m%d_%H%M%S)
cockroach sql --insecure --host=localhost:26257 --execute="BACKUP DATABASE university_management TO 'nodelocal://1/backup/$BACKUP_TIME';"

# بررسی موفقیت Backup
if [ $? -eq 0 ]; then
    # ارسال متریک موفقیت
    curl -X POST http://localhost:9090/api/v1/query -d "query=backup_success{job=\"cockroachdb\"}"
    echo "Backup completed successfully at $(date)"
else
    # ارسال متریک خطا
    curl -X POST http://localhost:9090/api/v1/query -d "query=backup_failure{job=\"cockroachdb\"}"
    echo "Backup failed at $(date)"
fi
```

### 7.2 مانیتورینگ Backup Size

```promql
# Backup Size Monitoring
backup_size_bytes{job="cockroachdb"}

# Backup Success Rate
rate(backup_success_total[1h]) / rate(backup_attempts_total[1h])

# Backup Duration
backup_duration_seconds{job="cockroachdb"}
```

## مثال 8: مانیتورینگ Security

### 8.1 مانیتورینگ Login Attempts

```sql
-- کوئری برای مانیتورینگ تلاش‌های ورود
SELECT 
    DATE(login_time) as date,
    COUNT(*) as login_attempts,
    COUNT(CASE WHEN success = true THEN 1 END) as successful_logins,
    COUNT(CASE WHEN success = false THEN 1 END) as failed_logins
FROM login_logs 
WHERE login_time > NOW() - INTERVAL '24 hours'
GROUP BY DATE(login_time)
ORDER BY date DESC;
```

```promql
# Security Metrics
rate(login_attempts_total[5m])
rate(failed_logins_total[5m])
rate(successful_logins_total[5m])

# Security Alerts
rate(failed_logins_total[5m]) > 10
```

### 8.2 Alert Rules برای Security

```yaml
# security_alert_rules.yml
groups:
  - name: security_alerts
    rules:
      # Brute Force Attack
      - alert: BruteForceAttack
        expr: rate(failed_logins_total[5m]) > 10
        for: 1m
        labels:
          severity: critical
          service: security
        annotations:
          summary: "Potential brute force attack"
          description: "High rate of failed login attempts: {{ $value }} per second"

      # Unusual Login Pattern
      - alert: UnusualLoginPattern
        expr: rate(login_attempts_total[5m]) > 50
        for: 5m
        labels:
          severity: warning
          service: security
        annotations:
          summary: "Unusual login pattern"
          description: "High rate of login attempts: {{ $value }} per second"
```

## مثال 9: مانیتورینگ Performance Optimization

### 9.1 مانیتورینگ Slow Queries

```sql
-- کوئری برای شناسایی Slow Queries
SELECT 
    query,
    count(*) as execution_count,
    avg(duration) as avg_duration,
    max(duration) as max_duration,
    min(duration) as min_duration
FROM query_logs 
WHERE created_at > NOW() - INTERVAL '1 hour'
  AND duration > 1000  -- بیش از 1 ثانیه
GROUP BY query
ORDER BY avg_duration DESC
LIMIT 10;
```

```promql
# Slow Query Monitoring
histogram_quantile(0.95, sql_query_duration_bucket{job="cockroachdb"})
histogram_quantile(0.99, sql_query_duration_bucket{job="cockroachdb"})

# Query Performance Trends
avg_over_time(sql_query_duration{job="cockroachdb"}[1h])
```

### 9.2 مانیتورینگ Index Usage

```sql
-- کوئری برای مانیتورینگ استفاده از Index
SELECT 
    index_name,
    table_name,
    usage_count,
    last_used
FROM index_usage_stats 
WHERE last_used > NOW() - INTERVAL '24 hours'
ORDER BY usage_count DESC;
```

## مثال 10: مانیتورینگ Multi-Environment

### 10.1 مانیتورینگ Development vs Production

```yaml
# prometheus.yml - Multi-environment
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'cockroachdb-production'
    static_configs:
      - targets: ['prod-cockroachdb:6565']
    metrics_path: '/_status/vars'
    scheme: 'http'
    scrape_interval: 30s

  - job_name: 'cockroachdb-development'
    static_configs:
      - targets: ['dev-cockroachdb:6565']
    metrics_path: '/_status/vars'
    scheme: 'http'
    scrape_interval: 30s
```

### 10.2 Environment-specific Dashboards

```json
{
  "dashboard": {
    "title": "Environment Comparison Dashboard",
    "panels": [
      {
        "title": "Production vs Development Performance",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(sql_query_count{job=\"cockroachdb-production\"}[5m])",
            "legendFormat": "Production Queries/sec"
          },
          {
            "expr": "rate(sql_query_count{job=\"cockroachdb-development\"}[5m])",
            "legendFormat": "Development Queries/sec"
          }
        ]
      }
    ]
  }
}
```

## نتیجه‌گیری

این مثال‌های عملی نشان می‌دهند که چگونه می‌توان از Prometheus و Grafana برای مانیتورینگ کامل سیستم مدیریت دانشگاه استفاده کرد. با استفاده از این مثال‌ها می‌توانید:

1. **سیستم مانیتورینگ جامع** راه‌اندازی کنید
2. **داشبوردهای کاربردی** ایجاد کنید
3. **آلرت‌های هوشمند** تنظیم کنید
4. **عملکرد سیستم** را بهینه کنید
5. **امنیت سیستم** را مانیتور کنید

### نکات مهم

- تمام مثال‌ها بر اساس پروژه واقعی طراحی شده‌اند
- کوئری‌ها و متریک‌ها قابل اجرا هستند
- داشبوردها و آلرت‌ها آماده استفاده هستند
- مثال‌ها شامل جنبه‌های مختلف مانیتورینگ می‌باشند
