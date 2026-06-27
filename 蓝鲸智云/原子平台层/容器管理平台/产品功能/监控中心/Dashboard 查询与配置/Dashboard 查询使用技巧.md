---
title: 文档中心 | 蓝鲸智云
source: https://bk.tencent.com/docs/markdown/ZH/BCS/6.1/%E4%BA%A7%E5%93%81%E7%99%BD%E7%9A%AE%E4%B9%A6/monitor/Dashboard/DashboardSearch.md
author:
published:
created: 2026-03-30
description:
tags:
---
## Dashboard 查询使用技巧

容器的基础性能数据、容器的日志（标准输出日志采集、非标准输出日志采集）、容器内运行的应用程序的自定义 Metric 在采集，清洗完成，且在数据平台生成相应结果表后，即可在 Dashboard 中查询。

> 入口地址： 【监控中心】 -> 【Dashboard】

Dashboard 含默认 和 自定义 2 种。

![[5e2f9389222934b09f57da99feff910e_MD5.jpg]]

注意： `请勿修改默认 Dashboard，默认视图下次升级会覆盖用户修改的配置`

点击 `New Dashboard` 可以添加自定义数据仪表盘，点击 `Import Dashboard` 可以导入自定义数据仪表盘。

## 视图

默认 Dashboard 包含：

### BCS Cluster

呈现集群的 CPU、内存资源的容量以及使用率。

![[72c4f2c589c8331d3f471ce9f98e7df1_MD5.jpg]]

### BCS Node

呈现节点的平均负载以及 CPU、内存使用率。

![[0e0a529b9a29e07e570be70a56050da7_MD5.jpg]]

![[d0183ba0a532f5c3646e4e5013785015_MD5.jpg]]

### BCS Pods

呈现 Pod 的 CPU、内存、网络资源的使用情况。

![[0463c94eb23c023942f28d7d827dd1f0_MD5.jpg]]