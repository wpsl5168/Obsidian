---
title: "企业IT与数字化"
created: 2026-09-09
updated: 2026-12-06
type: meta
tags: [meta]
status: stable
---


# 企业IT与数字化

> 2026-09-09 目录重组。文件位置与阅读顺序已整理；文中旧日期、建议和项目状态不因此变成最新事实。

[[index|知识库首页]] · [[40-调研报告/README|上级入口]]

## 专题调研

- [[40-调研报告/企业IT与数字化/2026-12-06-钉钉官方MCP群搜索与消息读写边界|钉钉官方MCP群搜索与消息读写边界]] — 官方远程工具已核：搜索我的群、机器人入群后发送；不承诺全量群枚举或读取历史正文，CLI另行区分。

- [[40-调研报告/企业IT与数字化/2026-12-06-Teams-Copilot通过MCP调用钉钉的可行性与接入方案|Teams Copilot通过MCP调用钉钉]] — 微软当前支持写动作；优先验证钉钉官方远程MCP直连，身份隔离或工具不足再适配；客户租户未联调。

- [[40-调研报告/企业IT与数字化/2026-10-18-Copilot-Studio与Dataverse业务Lab设计|Copilot Studio与Dataverse业务Lab设计]] — 客户问题处理场景，查历史、对话建单、跨角色跟进；官方能力已核，客户租户未搭建验证。

- [[40-调研报告/企业IT与数字化/2026-09-23-Azure-App-Service托管现有MCP可行性|Azure App Service 托管现有 MCP 可行性]] — SQL 容器可迁；飞书版需处理 loopback 监听、本地状态与文件锁；仅核查，未云端部署。

- [[40-调研报告/企业IT与数字化/2026-09-22-Copilot-Studio网页读取与自定义解析选型|Copilot Studio 网页读取与自定义解析选型]] — HTTP、内联 C#、Flow、外部 API、MCP 与浏览器自动化；区分代码宿主、联网和解析能力。

- [[40-调研报告/企业IT与数字化/2026-09-22-飞书文档MCP与Copilot-Connector实现选型|飞书文档 MCP 与 Copilot Connector 实现选型]] — 个人托管 MCP Token 下线范围；推荐复用 SQL 接入层、直接封装 REST；未部署。

- [[40-调研报告/企业IT与数字化/2026-09-18-Azure-SQL-MCP代码审查与M365接入评估|Azure SQL MCP代码审查与M365接入评估]] — 启动与APIM编译阻塞、SQL防护复现、Connector官方边界与第三方写入实验分层；未部署。

- [[40-调研报告/企业IT与数字化/2026-09-17-官方MCP服务与M365-Connector选型|官方 MCP 服务与 M365 Connector 选型]] — 官方托管、OAuth、读写与预览资格；未做租户实连。

## 分区

- [[40-调研报告/企业IT与数字化/银行业AI转型/README|银行业AI转型]] — 7份现有正文/记录
