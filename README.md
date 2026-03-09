# 调度系统总体方案（2026 可用，跨平台）

本文基于你给出的四大组成部分与七条原则，给出一个可落地的技术架构草案。目标是：

- **以 C++ 为核心实现语言**（关键服务优先 C++）
- **Web 作为主要图形界面**
- **Windows + Linux 双平台部署**
- **尽量采用成熟开源技术，面向 2026 年可持续演进**

---

## 1. 系统分层与职责

| 层级 | 组成 | 主要职责 |
| --- | --- | --- |
| 通信层 | 网络 | 节点与应用间通信、服务发现、流控与安全 |
| 控制层 | 系统管理 | 应用调度、节点资源状态监控、配置与发布 |
| 数据层 | 实时库 | 实时点位/事件/告警存储、历史归档 |
| 业务层 | 应用 | SCADA、前端（FE）、算法应用、业务流程 |

建议采用“**控制面(Control Plane) + 数据面(Data Plane)**”思路：

- **控制面**：系统管理、配置中心、任务编排、运维观测。
- **数据面**：实时数据采集、消息分发、应用处理链路。

---

## 2. 技术选型（优先成熟开源）

### 2.1 核心后端（C++）

- **语言标准**：C++20（2026 年主流编译器支持成熟）
- **构建系统**：CMake + Ninja
- **包管理**：vcpkg（Windows/Linux 一致性较好）
- **RPC 通信**：gRPC + Protocol Buffers
- **高性能网络**：asio（standalone 或 Boost.Asio）
- **日志**：spdlog
- **配置**：yaml-cpp（静态配置）+ etcd/Consul（动态配置可选）

### 2.2 数据与消息

- **消息总线（实时）**：NATS（轻量、易运维）或 Kafka（超大规模场景）
- **时序数据**：TimescaleDB / InfluxDB（二选一）
- **关系数据**：PostgreSQL（权限、元数据、审计）
- **缓存**：Redis（会话、热点状态）

### 2.3 Web 图形界面

- **前端框架**：React + TypeScript + Vite
- **组件库**：Ant Design 或 MUI
- **可视化**：ECharts（监控、SCADA 趋势图）
- **网关**：Nginx（静态资源 + API 反向代理）

### 2.4 运维与部署

- **容器化**：Docker
- **编排（可选）**：Kubernetes（规模化场景）
- **可观测性**：Prometheus + Grafana + Loki + OpenTelemetry
- **CI/CD**：GitHub Actions / GitLab CI（跨平台构建矩阵）

---

## 3. 模块化设计建议

### 3.1 网络模块

职责：

- 节点注册与发现
- 心跳与故障检测
- 节点间安全通信（TLS/mTLS）
- 应用消息路由

建议子模块：

- `net-gateway`：外部入口与认证
- `node-agent`：部署在每个节点上，汇报状态与执行命令
- `service-registry`：服务发现与健康状态

### 3.2 系统管理模块

职责：

- 应用生命周期管理（部署、启动、停止、升级、回滚）
- 资源管理（CPU、内存、磁盘、网络）
- 告警策略与通知
- 用户权限与审计

建议子模块：

- `scheduler`：调度决策引擎
- `resource-manager`：资源采集与配额管理
- `iam`：认证鉴权（RBAC）
- `ops-api`：管理 API

### 3.3 实时库模块

职责：

- 实时点位写入与读取
- 事件流处理（状态变化、告警）
- 历史归档与检索

建议：

- 热数据放消息系统 + 缓存
- 冷数据落时序数据库
- 统一数据模型（点位、设备、测点、质量位）

### 3.4 应用模块（SCADA/FE）

职责：

- 面向业务的可视化与操作
- 规则引擎/报表/告警联动
- 与系统管理和实时库解耦（通过 API 与事件订阅）

建议：

- 应用容器化，按能力拆分微服务
- 核心实时处理链路保持 C++，业务编排可混合使用其他语言

---

## 4. AI 辅助编程落地方式

符合“尽量使用 AI 辅助编程”的建议：

1. **代码生成**：使用 AI 生成 gRPC 接口草案、样板代码、测试模板。
2. **代码评审辅助**：AI 做静态检查建议（命名、复杂度、异常路径）。
3. **文档同步**：接口变更后自动生成 API 文档与变更记录。
4. **测试生成**：根据接口定义自动生成单元测试与契约测试样例。

> 原则：AI 负责提效，人类负责最终架构决策与质量兜底。

---

## 5. 代码规范（Google 风格）

- C++ 代码遵循 **Google C++ Style Guide**
- 强制启用格式化与静态检查：
  - `clang-format`（Google 风格）
  - `clang-tidy`
  - `cppcheck`（可选）
- 工程约束：
  - 开启 `-Wall -Wextra -Werror`
  - 核心模块要求单元测试覆盖率门槛（如 70%+）

---

## 6. 跨平台策略（Windows + Linux）

1. **统一构建入口**：CMake Presets（`windows-msvc`、`linux-gcc/clang`）
2. **避免平台耦合 API**：文件、线程、网络优先使用跨平台库封装。
3. **依赖一致性**：通过 vcpkg 锁定依赖版本。
4. **CI 矩阵**：每次提交同时跑 Windows/Linux 编译与测试。
5. **发布策略**：
   - Linux：deb/rpm 或容器镜像
   - Windows：MSI/ZIP + 服务安装脚本

---

## 7. 建议实施路线（2026 可用）

### 阶段 1（0~3 个月）：MVP

- 打通节点通信、基础调度、实时数据入库、基础 Web 看板
- 建立 CI/CD、日志、监控、告警链路

### 阶段 2（3~6 个月）：稳定性增强

- 增加高可用（主备/集群）
- 完成权限审计、灰度发布、回滚机制
- 完成跨平台安装包与自动化部署

### 阶段 3（6~12 个月）：规模化与生态

- 支持插件化应用接入
- 性能优化（低延迟链路、批量写入）
- 建立运维 SOP 和容量规划体系

---

## 8. 推荐的仓库结构（示例）

```text
project/
  cmake/
  third_party/
  docs/
  services/
    net-gateway/
    node-agent/
    scheduler/
    resource-manager/
    realtime-store/
  web/
    console-fe/
  proto/
  tests/
  tools/
```

---

## 9. 最小可行技术栈（建议首选）

- 后端：C++20 + gRPC + spdlog + CMake + vcpkg
- 数据：PostgreSQL + TimescaleDB + Redis + NATS
- 前端：React + TypeScript + ECharts
- 运维：Docker + Prometheus + Grafana + GitHub Actions

该组合成熟度高、社区活跃、跨平台实践多，适合作为 2026 年可持续迭代的基础。
