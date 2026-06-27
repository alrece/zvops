---
title: "文档中心 | 蓝鲸智云"
source: "https://bk.tencent.com/docs/markdown/ZH/BCS/6.1/%E4%BA%A7%E5%93%81%E7%99%BD%E7%9A%AE%E4%B9%A6/Scenes/Bcs_deploy_nginx_cluster.md"
author:
published:
created: 2026-03-29
description:
tags:
  - "clippings"
---
## 快速构建 Nginx 集群

## 情景

传统的 Nginx 集群要先部署多个 Nginx 节点，然后通过 `upstream` 统一一个入口提供给用户访问。

该过程操作繁琐，接下来看 BCS（容器管理平台） 如何通过 **容器调度** 快速构建 Nginx 集群。

## 前提条件

- K 8 S 基本概念，包含 Deployment、Services。
- 完成 BCS 部署
- 准备 2 台云主机：4 核 8 G，不低于 CentOS 7，K 8 s Master 和 Node 各 1 台
- 完成上述 2 台云主机的 Agent 安装 ，并分配至 CMDB 业务下

## 操作步骤

## 新建集群

### 启用容器服务

在 BCS 首页，点击 `新建项目` ，如 `欢乐游戏(demo)` 。

![[baec7f5bfd2fa8f9c0912d47372d24f7_MD5.jpg]]

然后选择容器编排类型为 `Kubernetes` ，关联 *前提条件* 中提到的 CMDB 业务，点击 `启用容器服务` 。

![[cd3ee851a84dea8525177beb4a8b7a04_MD5.jpg]]

### 新建集群

`启用容器服务` 后，进入容器服务欢迎页，点击 `创建容器集群` 。

![[2ed1d02b2564f4b619ac383da10e5fbb_MD5.jpg]]

按提示填写集群的基本信息。

![[715eb5559dfb40efd7b29099f995af12_MD5.jpg]]

> 容器服务的集群划分和 传统单体应用在 CMDB 中的集群划分很类似，可以按照 `地域（如华北区）` 或者 `完全独立的应用集合（微信区）` 来划分。

选择 1 台云主机作为 Master。

![[594d0790e1019b5b175178e1af6c28e3_MD5.jpg]]

点击 `确定` 后，集群开始初始化。

![[e793f5f0ef64420774bbd199ac2d3018_MD5.jpg]]

点击 `节点管理`

![[1c1b5adae125a5df7c1b0998c78f2dbc_MD5.jpg]]

点击 `添加节点` ，按提示节点添加。

![[d70cde75291dbde0169b90341d92f5c8_MD5.jpg]]

至此，新建集群完毕。可以看到集群的基础信息。

![[bd20bf96976bbde9d9e945b4bc7a6cd8_MD5.jpg]]

另外，在集群的设置(**⋮**)下拉菜单中，可以看到集群主要性能指标。

![[ebc373789eeb8f88f44ccee84d26c278_MD5.jpg]]

## BCS 快速构建 Nginx 集群

### 新建命名空间

新建命名空间 `dev` 。

![[f4ae9986ad2052606b31f0e64e48466e_MD5.jpg]]

### 新建模板集

模板集，可以类比为 K 8 S 中 **Helm** 的 `Charts` ，在 K 8 S 编排中，是 K 8 S 对象的集合： `Deployment（无状态）` 、 `StatefulSet（有状态）` 、 `DaemonSet（守护进程集）` 、 `Job（定时任务）` 、 `Configmap（配置项）` 、 `Secret（保密字典）` ，具体参见 模板集使用介绍 。

打开菜单 `[模板集]` ，新建模板集 `web-nginx` 。

![[ddcc80427acd99ed91b23b73e2a4d31d_MD5.jpg]]

按提示，填写 `Deployment`

![[839eacce685c1d73045fda2f71fd8311_MD5.jpg]]

![[4f0920b1bb1c24a10ae23cdc160bfcbe_MD5.jpg]]

填写 `Service`

![[f9cb5d12f4c9b0ca6c3d3e41a8862172_MD5.jpg]]

### 实例化

![[40c43b85f8169ba721ca8dec974307a7_MD5.jpg]]

![[4da942060982b87c3e6a4588d3cb1a26_MD5.jpg]]

### 检查部署效果

在菜单 `网络` -> `Services` 中，找到刚实例化的 Service `web-nginx` 。

![[2a10706ad07fe0e1970aad3e3c0459ea_MD5.jpg]]

在菜单 `[应用]` -> `[Deployment]` 中可以找到 `web-nginx` 。

![[ca32bb5efd91beccebe162cac5d766d4_MD5.jpg]]

以及其运行指标：

![[a88abe4558afc29c825d99f72b7773a2_MD5.jpg]]

通过访问 `Node+NodePort` ，可以查看刚刚部署 Nginx 集群的版本号。

```bash
[root@ip-10-0-5-94-n-bcs-k8s-40015 ~]# curl 10.0.5.94:30008 -I
HTTP/1.1 200 OK
Server: nginx/1.12.2
Date: Thu, 08 Aug 2019 09:11:42 GMT
```

通过访问 `Service IP + Port` ，也可以查看刚部署 Nginx 的版本号。

```bash
[root@ip-10-0-5-94-n-bcs-k8s-40015 ~]# curl 10.254.11.4:8088 -I
HTTP/1.1 200 OK
Server: nginx/1.12.2
Date: Thu, 08 Aug 2019 09:12:33 GMT
Content-Type: text/html
Content-Length: 612
Last-Modified: Tue, 11 Jul 2017 13:29:18 GMT
Connection: keep-alive
ETag: "5964d2ae-264"
Accept-Ranges: bytes
```