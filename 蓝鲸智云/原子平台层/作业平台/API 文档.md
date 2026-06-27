---
title: 文档中心 | 蓝鲸智云
source: https://bk.tencent.com/docs/markdown/ZH/JOB/3.9/APIDocs/api_docs.md
author:
published:
created: 2026-03-29
description:
tags:
---
## 作业平台 V3 API 简介

**作业平台（Job）是一套运维基础操作管理系统，除了支持脚本执行、文件分发、定时任务等一系列基础运维场景以外，还支持通过流程调度能力将零碎的单个任务组装成一个自动化作业流程；而每个作业都可做为一个原子节点，提供给上层或周边系统/平台使用，实现调度自动化。作业平台通过API的方式向其他系统提供原子能力，当前支持的API资源汇总如下：**

| 资源名称                                   | 资源描述                       |
| -------------------------------------- | -------------------------- |
| batch\_get\_job\_instance\_ip\_log     | 根据主机列表批量查询作业执行日志           |
| callback\_protocol                     | 此组件用于展示回调协议文档              |
| check\_script                          | 高危脚本检测                     |
| create\_account                        | 创建账号（当前仅支持系统账号）            |
| create\_credential                     | 新建凭证                       |
| create\_dangerous\_rule                | 新建高危语句检测规则                 |
| create\_file\_source                   | 新建文件源                      |
| create\_public\_script                 | 新建公共脚本                     |
| create\_public\_script\_version        | 新建公共脚本版本                   |
| create\_script                         | 新建脚本                       |
| create\_script\_version                | 新建脚本版本                     |
| delete\_account                        | 删除账号                       |
| delete\_cron                           | 删除定时任务                     |
| delete\_dangerous\_rule                | 删除高危语句检测规则                 |
| delete\_public\_script                 | 删除公共脚本，同时会删除该脚本下的所有的脚本版本   |
| delete\_public\_script\_version        | 删除公共脚本版本                   |
| delete\_script                         | 删除脚本，同时会删除该脚本下的所有的脚本版本     |
| delete\_script\_version                | 删除脚本版本                     |
| disable\_dangerous\_rule               | 停用高危语句检测规则                 |
| disable\_public\_script\_version       | 禁用公共脚本版本                   |
| disable\_script\_version               | 禁用脚本版本                     |
| enable\_dangerous\_rule                | 启用高危语句检测规则                 |
| execute\_job\_plan                     | 启动作业执行方案                   |
| fast\_execute\_script                  | 快速执行脚本                     |
| fast\_execute\_sql                     | 快速执行SQL脚本                  |
| fast\_transfer\_file                   | 快速分发文件                     |
| generate\_local\_file\_upload\_url     | 生成本地文件上传URL                |
| get\_account\_list                     | 查询业务下用户有权限的执行账号列表          |
| get\_cron\_detail                      | 查询定时作业详情                   |
| get\_cron\_list                        | 查询业务下定时作业信息                |
| get\_dangerous\_rule\_list             | 查看高危语句检测规则列表               |
| get\_job\_instance\_global\_var\_value | 获取作业实例全局变量的值               |
| get\_job\_instance\_ip\_log            | 根据主机查询作业执行日志               |
| get\_job\_instance\_list               | 查询作业实例列表（执行历史)             |
| get\_job\_instance\_status             | 根据作业实例 ID 查询作业执行状态         |
| get\_job\_plan\_detail                 | 根据作业执行方案 ID 查询作业执行方案详情     |
| get\_job\_plan\_list                   | 查询执行方案列表                   |
| get\_job\_template\_list               | 查询作业模版列表                   |
| get\_latest\_service\_version          | 查询作业平台最新的服务版本号             |
| get\_public\_script\_list              | 查询公共脚本列表                   |
| get\_public\_script\_version\_detail   | 查询公共脚本版本详情                 |
| get\_public\_script\_version\_list     | 查询公共脚本版本列表                 |
| get\_script\_list                      | 查询业务脚本列表                   |
| get\_script\_version\_detail           | 查询业务脚本版本详情                 |
| get\_script\_version\_list             | 查询业务脚本版本列表                 |
| operate\_job\_instance                 | 用于对执行的作业实例进行操作，例如终止作业      |
| operate\_step\_instance                | 用于对执行的实例的步骤进行操作，例如重试，忽略错误等 |
| publish\_public\_script\_version       | 上线公共脚本版本                   |
| publish\_script\_version               | 上线脚本版本                     |
| push\_config\_file                     | 分发配置文件，此接口用于分发配置文件等小的纯文本文件 |
| save\_cron                             | 新建或保存定时任务                  |
| update\_credential                     | 更新凭证                       |
| update\_cron\_status                   | 更新定时作业状态，如启动或暂停            |
| update\_dangerous\_rule                | 修改高危语句检测规则                 |
| update\_file\_source                   | 更新文件源                      |
| update\_public\_script\_basic          | 更新公共脚本基础信息                 |
| update\_public\_script\_version        | 修改公共脚本版本                   |
| update\_script\_basic                  | 更新脚本基础信息                   |
| update\_script\_version                | 修改脚本版本信息                   |