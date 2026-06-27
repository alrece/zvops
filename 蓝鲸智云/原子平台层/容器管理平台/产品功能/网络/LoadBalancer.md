---
title: 文档中心 | 蓝鲸智云
source: https://bk.tencent.com/docs/markdown/ZH/BCS/6.1/%E4%BA%A7%E5%93%81%E7%99%BD%E7%9A%AE%E4%B9%A6/Function/k8s/network/LoadBalancer.md
author:
published:
created: 2026-03-29
description:
tags:
---
## LoadBalancer

容器服务 LoadBalancer 采用 K 8 S 官方维护的 nginx ingress controller 方案，通过 Helm Chart 的方式进行部署管理。LoadBalancer 主要包含两部分: nginx 和 nginx controller，其中，nginx controller 主要负责监听 Ingress 规则，最终转换成 nginx 配置。

如下图所示，用户通过 LoadBalancer 管理的 ingress 配置，访问对应的服务。

![[bd3ec6671eadef73ee60ecbd35084e38_MD5.jpg]]

## 部署 LoadBalancer

选择集群，【添加节点】，调整 Values 中 `replicaCount` 的值和节点数量相同，部署 LoadBalancer。

![[83d40359a07ce5ba65a98d3f26740f2d_MD5.jpg]]

## LoadBalancer 列表

展示集群、命名空间(默认为 bcs-system )及对应的 chart 和版本

![[a68b594614fd562b088ec3823e56b10a_MD5.jpg]]

## 更新 LoadBalancer

调整部署节点及 Values 配置，更新集群 LoadBalancer。

![[ec87d78ae9fa0b9a6f4f3b1c4c51bcca_MD5.jpg]]

![[4d37f3128bb61a7d5ef78946f557dcd8_MD5.jpg]]