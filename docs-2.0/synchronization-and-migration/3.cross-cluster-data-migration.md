# 跨集群数据迁移

跨集群数据迁移用于将 NebulaGraph 集群从一套物理机、虚拟机或容器环境迁移到另一套环境。迁移过程中，Meta 服务中记录的分片（partition）副本所在的 Storage 主机地址需要从旧集群主机替换为新集群主机。

本文介绍如何通过 Meta 服务的 `POST /migration/replace` 接口完成主机地址替换，完成整个集群的跨集群迁移。

!!! note

    本文所述接口仅替换 Meta 中分片副本的 Storage 主机地址，不涉及 Tag、Edge、Schema、索引等业务数据的物理搬迁。业务数据的搬迁请通过备份恢复（BR）或底层存储复制完成。

## 适用场景

- 将 NebulaGraph 集群从旧机房迁移到新机房。
- 将集群从旧主机迁移到新主机，且新旧集群的图空间、分片、副本等元数据保持一致。
- 替换故障主机，需要将原主机上的分片副本迁移到新主机。

## 前提条件

- 已部署新集群，且新集群的 NebulaGraph 版本与旧集群一致。
- 已将旧集群的 Meta 数据迁移到新集群的 Meta 服务中，新集群 Meta 中保存了原有的图空间、分片、副本、Zone 等元数据。
- 新旧集群的 Storage 服务端口规划一致，或已明确迁移后的目标主机地址（`host:port`）。
- 建议在迁移前停止旧集群的写入业务，避免迁移期间产生新的数据不一致。
- 已确认新集群的 Meta 服务 leader 节点，`/migration/replace` 请求需要发送到 Meta leader。

## 接口说明

### 请求

```bash
curl -X POST "http://<meta_host>:<meta_http_port>/migration/replace?from=<old_host:port>&to=<new_host:port>"

```
