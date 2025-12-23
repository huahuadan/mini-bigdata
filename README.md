## 使用 Docker Compose 搭建最小 Hadoop + Hive 学习环境（Mac M2 / Apple Silicon）

本项目提供一个用于**本地学习与开发**的大数据最小环境，基于 Docker Compose，**专门适配 Mac M2 / Apple Silicon (arm64)**，并采用经典的**多服务（多容器）架构**，包含：

- **Hadoop NameNode / DataNode**：HDFS 基础存储（`bde2020/hadoop-namenode` + `bde2020/hadoop-datanode`，通过 `platform: linux/amd64` 在 M2 上运行）
- **Hive Metastore**：独立元数据服务（`apache/hive:3.1.3` 以 Metastore 模式运行）
- **HiveServer2**：提供 JDBC / CLI 访问 Hive（`apache/hive:3.1.3` 以 hiveserver2 模式运行）
- **MySQL**：Hive Metastore 的元数据库（`mysql:5.7`）

所有持久化数据统一挂载到项目根目录下的 `data` 目录中，便于统一管理和清理。

### 目录结构（核心）

- `docker-compose.yml`：Mac M2（arm64）大数据环境编排文件（多容器：Hadoop + Hive Metastore + HiveServer2 + MySQL）
- `data/`：所有容器的持久化数据都会挂载到这里
  - `data/hadoop/namenode/`：NameNode 元数据
  - `data/hadoop/datanode/`：DataNode 数据块
  - `data/hive/metastore/`：Hive Metastore 数据
  - `data/hive/server/`：HiveServer2 相关数据
  - `data/hive/warehouse/`：Hive 仓库目录（Hive 表数据，对应容器内 `/user/hive/warehouse`）
  - `data/mysql/`：MySQL 元数据库数据

### 先决条件

- 已安装 **Docker** 和 **Docker Compose / docker compose**
- 能正常从 Docker Hub 或镜像加速服务拉取镜像（若网络有问题，需先确保 `docker pull hello-world` 能成功）

### 第一次使用步骤（Mac M2 / Apple Silicon）

1. 在项目根目录创建数据目录（可选，Docker 会自动创建，但提前建好更清晰）：

   ```bash
   cd /Users/langhuanan/wsdocker/mini-bigdata
   mkdir -p data/hadoop/namenode data/hadoop/datanode data/hive/metastore data/hive/server data/hive/warehouse data/mysql
   ```

2. 启动整个大数据环境（后台运行）：

   ```bash
   docker compose up -d
   # 或老版本:
   # docker-compose up -d
   ```

3. 查看容器状态：

   ```bash
   docker ps
   ```

   正常情况下会看到这些容器：

   - `namenode`
   - `datanode`
   - `hive-metastore`
   - `hive-server`
   - `mysql`

### 进入 Hive 进行开发/学习

1. 进入 HiveServer2 容器：

   ```bash
   docker exec -it hive-server bash
   ```

2. 在容器内使用 Hive CLI：

   ```bash
   hive
   ```

   此时可以执行例如：

   ```sql
   show databases;
   create database test_db;
   use test_db;
   create table t1(id int, name string);
   show tables;
   ```

3. 也可以通过 JDBC 连接 HiveServer2：

   - **JDBC URL**：`jdbc:hive2://localhost:10000/default`

### 停止与清理

- **停止（保留数据）：**

  ```bash
  docker compose down
  ```

- **停止并删除所有数据（重置环境）：**

  ```bash
  docker compose down -v
  rm -rf data/*
  ```

### 注意事项

- 本环境仅用于**本地学习与开发**，配置简单，并未考虑安全性、高可用等生产需求。
- Hadoop 使用的是 `bde2020` 的 x86_64 镜像，通过 `platform: linux/amd64` 在 Mac M2 上运行，性能略低但适合学习。
- Hive 和 MySQL 使用官方镜像：
  - `apache/hive:3.1.3`
  - `mysql:5.7`

后续如果需要加入 Spark、Kafka 等组件，可以继续在同一个 `docker-compose.yml` 中扩展，并依然统一挂载到 `data` 目录下。
