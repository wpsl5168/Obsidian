---
title: Teams Copilot通过MCP调用钉钉的可行性与接入方案
created: 2026-12-06
updated: 2026-12-06
type: research
tags: [mcp, architecture, security, tooling]
status: draft
---

# Teams Copilot通过MCP调用钉钉的可行性与接入方案

> 核验日期：2026-12-06。已核微软、钉钉官方文档及钉钉官方npm发布包；未登录客户租户、配置Connector、获取真实key或发送消息。本文区分“官方支持”“架构建议”和“待联调”。
>
> 时效更新：本报告更新了[[40-调研报告/企业IT与数字化/2026-09-17-官方MCP服务与M365-Connector选型]]中普通federated Connector只读的历史边界。旧SQL实验仅作历史，不再需要将写工具错标为只读。

## 1. 结论

**客户的目标具备实现基础：在Teams里的M365 Copilot App发出指令，通过custom federated connector调用MCP，再完成钉钉消息及其他动作。无需预先改成Copilot Studio方案。** 微软当前custom配置页已明确列举创建、更新、删除工具；federated专页明确写动作经用户批准执行。[1][2]

**能否直接配置钉钉官方托管MCP：值得优先做小范围验证，但尚未证明端到端兼容。** 钉钉确有官方远程Streamable HTTP服务，用户登录、选择企业后取得带key的服务URL，不必先自建服务器。[4][15]

微软custom Connector同时支持Entra SSO、OAuth 2.0和No Auth。因此，带凭据URL的服务可将“不额外添加OAuth的连接方式”作为试验候选；这是结合两侧合同提出的验证路径，不是已经验证该URL被微软接受，更不意味着钉钉端没有认证。[1][4]

**“可以发消息”不等于“可以冒充员工发聊天消息”。** 已核企业机器人单聊、群聊及工作通知接口分别以机器人或应用身份发送，需明确客户想要的接收场景和发送主体。[6][7][8]

## 2. 两条钉钉官方MCP，不能混为一种

### 官方托管服务：优先验证直连

- 官方市场提供多个独立服务，需核具体条目的发布者、工具及权限。官方教程展示先登录、选择企业，再复制对应服务URL；URL可重置。[4]
- 远程接入采用Streamable HTTP；真实endpoint在授权后的租户/账号页面获得，本文不填写虚构可用地址。[4][15]
- 尚未核到面向M365的标准OAuth客户端登记、PKCE及用户隔离兼容合同。URL可连其他Agent不能直接证明可连Copilot。
- 不能把本地版的全部工具清单推定为某一个远程服务也全部提供。例如日历、通讯录、群聊可能是不同服务，发消息工具和实际发送身份应读目标服务的tools/list并实测。

### 官方npm服务：不是直接填URL的产品

- 官方仓库介绍通讯录、机器人、待办、日程、工作通知等业务模块，不只是开发文档搜索。[3][5]
- 本轮只读检查npm `dingtalk-mcp@1.1.21`发布包：CLI调用`StdioServerTransport`，使用应用凭据或配置的access token；该发布入口不是公网HTTP服务，不能把`npx dingtalk-mcp`直接填进Connector URL。[13]
- 若选择复用此包，需要独立远程接入/认证层、工具白名单及版本管理；仅“stdio转HTTP”并没有解决用户隔离、审计和写操作确认。

## 3. 推荐的选型顺序

### A. Copilot Connector直接接官方托管MCP——首轮PoC优先

链路：Teams中的Copilot App → 管理员发布的custom federated connector → 钉钉官方远程MCP → 钉钉。

优点：无需维护业务API封装，验证成本最低。

准入条件：微软接受该endpoint及其凭据方式；目标工具确实存在；能确认实际钉钉身份与权限；支持客户需要的消息类型；凭据轮换和审计符合客户要求。

主要风险：将带个人/企业key的URL配置到组织共享Connector，可能令多个Copilot用户共用同一钉钉授权。**在证明按用户隔离之前，只限指定测试用户，不向全员发布。** 不将URL放聊天、公开报告、普通日志或Git。

### B. 自建身份与权限适配层，后接官方托管MCP——工具够用但接入不匹配时

链路：Copilot Connector → Entra认证的适配层 → 经明确绑定的钉钉远程MCP。

优点：保留官方工具，补微软认证、调用人映射、工具限制和审计。

代价：必须安全管理下游授权；不能把共享超级key包装一下就声称完成了用户委托。还需核官方服务允许的使用方式、凭据轮换与稳定性。

### C. 自建MCP直接封装钉钉REST——客户级治理或工具缺失时

链路：Copilot Connector → 自建MCP（Entra鉴权、授权、确认、幂等、审计）→ 钉钉应用/用户API。

优点：消息主体、目标范围、回执、重试与操作日志可明确控制；可复用此前MCP项目的接入设计，但需独立客户配置与凭据。

代价：自行维护钉钉API版本、token生命周期、各类权限及分页/限流。

**建议不是立即开发C，而是先验A；仅在鉴权/隔离/功能不达标时，按缺口选B或C。** Copilot Studio或declarative agent是客户愿意改交互入口时的备选，不替换当前“普通Copilot App Connector”需求。

## 4. 发消息及其他动作的边界

### 企业机器人单聊

- 用途：向员工发送机器人提醒；不是员工本人向同事代发。
- API：`POST /v1.0/robot/oToMessages/batchSend`，应用token，`robotCode`与企业`userId`。
- 字段合同为每批最多20人；响应含`processQueryKey`、无效人员与受限人员。API受理不等于所有人均收到。[6]

### 企业机器人群聊

- 用途：向已安装相应机器人的企业群/场景群发通知。
- API：`POST /v1.0/robot/groupMessages/send`，需要匹配的`robotCode`和`openConversationId`，不能仅凭群显示名发送。
- 群安装范围、机器人归属和应用权限须一起核验，不假设可向任意群广播。[7]

### 应用工作通知

- 用途：以应用名义送员工工作通知，不是普通聊天消息，也不是待办本身。
- API：`POST https://oapi.dingtalk.com/topapi/message/corpconversation/asyncsend_v2`，使用应用token、`agent_id`及接收用户/部门。
- 返回`task_id`后需查询实际发送结果。特定创建时间后的第三方企业应用要求使用模板发送接口，不能把内部应用例子原样用于ISV。[8]

### 自定义Webhook

仅固定群推送可考虑；不能覆盖单聊、待办、日程等全部要求。不作为本客户首选扩展底座；也不沿用旧网络转述断言当前已全面停建。企业机器人与Webhook的token、限流、回执合同分别核验。

### 其他动作

- **待办**：官方业务MCP功能表有创建/更新待办。当前个人待办API `POST /v1.0/todo/users/me/personalTasks`明确要求用户token；不可因应用机器人能发消息就推定能替用户创建个人待办。[5][9]
- **日程**：`POST /v1.0/calendar/users/{userId}/calendars/{calendarId}/events`，其中路径`userId`实际要求组织者`unionId`，不是消息接口的企业`userId`；权限及token随应用类型变化。[10]
- **OA审批**：`POST /v1.0/workflow/processInstances`可发起支持范围内的审批实例，需合法发起人、模板及表单；发起不等于审批通过，也不覆盖所有假勤、人事等专用套件。[11]

完整接口矩阵、限流与原文冲突保存在内部调研证据中；正式开发按最终选定工具收敛，不一次开放全量钉钉API。

## 5. Teams与微软侧配置边界

官方确认Teams中的Copilot App承载Copilot Chat；federated Connector支持Copilot Chat。但本轮未发现所有Teams客户端的custom写动作矩阵，因此需要在客户使用的Teams桌面/Web端分别验收，不能拿独立Copilot网页成功代替Teams通过。[14][2]

管理流程为：管理员在M365管理中心登记custom Connector及相应认证，限定staged rollout；目标用户在Copilot Sources中连接和使用，不是任意普通用户都能自行发布全租户连接。[1]

资格核验：M365 Copilot许可、组织允许自建Agent/插件、User access、Connector启用状态和staging均需放行；Teams应用策略另核。Global/世纪互联/政府云及区域可用性按客户租户实查。[1][2]

当前写工具随Connector提供，不单独打开一个“写入总开关”；用户确认行为需真实验证。Researcher仍只读。写工具保持真实`readOnlyHint=false`，不复用历史错标只读的实验方式。[2]

这里的Teams入口指**Copilot App对话**，不是Teams会议Copilot、频道侧栏，也不是自动把全部Teams消息转发到钉钉。若客户要双向同步/主动触发，需另加事件订阅与消息桥接设计，不属于MCP调用本身。

## 6. 身份、安全和发送结果设计

以下是实施建议，尚未开发或部署：

- 区分微软调用人、钉钉授权人、消息发送主体和接收目标。自建时使用Entra `tid:oid`绑定钉钉企业及用户，不能让模型随意指定另一租户或发起人。
- 机器人动作可用企业应用身份，但必须在MCP层限制谁能向哪些用户/群发送；不能宣称自动继承调用人的全部钉钉ACL。
- 用户动作单独授权和存储用户token。钉钉OAuth的`authCode`及JSON token交换字段与微软通用OAuth预期需逐项核，不应只填写两个OAuth URL就宣称适配完成。[12]
- 工具以业务能力命名，例如查接收人、发机器人单聊、发群通知、查发送状态；不提供任意URL/任意API的万能调用工具。
- 写入前确认具体接收人/群、发送主体和完整正文；对同名用户先消歧。拒绝或取消必须零发送。
- 记录`accepted`、`delivered`、`read`、`failed`、`unknown`等状态。超时不盲重发；使用持久化请求ID/去重账本，能查消息状态时先对账。
- 只开放试点所需权限；DING、批量广播、删除/审批类高影响动作不作为首轮默认工具。日志屏蔽URL key、token和不必要正文。
- 数据不被Connector索引，不等于消息正文和工具结果不进入Copilot处理。跨平台、跨区域的数据流向及保留要求要纳入客户审批。

## 7. 最小PoC与验收清单

本轮未执行以下外部动作，需客户测试环境与授权。

1. 确认客户M365租户/许可、目标Teams客户端、钉钉企业及一位测试用户，限定一个测试群。
2. 从钉钉官方市场选择目标服务，核发布者、发送工具、schema、授权归属及重置方式；只在安全配置界面处理真实凭据。
3. 在M365管理中心创建仅限该用户的Connector，先验证初始化、工具发现和当前钉钉身份；若尝试No Auth，它仅表示微软不另附OAuth，不代表带key的URL是公开资源。
4. 从Teams的Copilot App发起一条明确标注测试的消息；核确认卡、钉钉实际显示的发送主体、目标会话和正文。
5. 核消息ID/任务ID和结果查询；验证取消不发、重复请求不重复、无权限用户/群被拒绝、key撤销后不再可用。
6. 再以第二个测试账号核隔离。只有双方权限边界清楚，才讨论扩大staging；若出现共用管理员身份，先停止推广并转适配方案。

**通过标准：真实Teams调用＋钉钉真实到达＋正确发送身份＋权限隔离＋取消/重试可控。** 仅连接变绿、模型自述“已发送”或操作员直接调用API均不算端到端通过。

## 8. 客户需确认的范围

- 接收目标主要是钉钉群、个人机器人会话，还是应用工作通知？是否要求员工本人名义？
- 单一企业内部使用，还是未来多个客户共用SaaS？
- 第一阶段除消息外，是待办、日程还是OA审批？是否涉及外部群/外部人员？
- 能否提供M365管理员配合、钉钉应用/授权管理人和隔离测试账号？

相关：[[40-调研报告/企业IT与数字化/README]] · [[40-调研报告/企业IT与数字化/2026-09-22-飞书文档MCP与Copilot-Connector实现选型]]。

## Sources

[1] https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/set-up-custom-federated-connectors — Set up custom federated connectors
[2] https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/federated-connectors-overview — Federated connectors overview
[3] https://github.com/open-dingtalk/dingtalk-mcp — 钉钉官方 MCP 仓库
[4] https://open.dingtalk.com/document/development/openclaw-invokes-dingtalk-mcp — openclaw-invokes-dingtalk-mcp
[5] https://open.dingtalk.com/document/ai-dev/dingtalk-mcp-feature-list — dingtalk-mcp-feature-list
[6] https://open.dingtalk.com/document/development/chatbots-send-one-on-one-chat-messages-in-batches — robot-single
[7] https://open.dingtalk.com/document/development/the-robot-sends-a-group-message — the-robot-sends-a-group-message
[8] https://open.dingtalk.com/document/development/asynchronous-sending-of-enterprise-session-messages — asynchronous-sending-of-enterprise-session-messages
[9] https://open.dingtalk.com/document/development/api-createpersonaltodotask — api-createpersonaltodotask
[10] https://open.dingtalk.com/document/development/create-schedule — create-schedule
[11] https://open.dingtalk.com/document/development/create-an-approval-instance — create-an-approval-instance
[12] https://open.dingtalk.com/document/orgapp-server/obtain-identity-credentials — obtain-identity-credentials
[13] https://registry.npmjs.org/dingtalk-mcp/-/dingtalk-mcp-1.1.21.tgz — 官方发布包 1.1.21 传输代码
[14] https://learn.microsoft.com/en-us/copilot/manage/manage-copilot-chat — Copilot Chat in Teams
[15] https://open.dingtalk.com/document/development/alibaba-cloud-uses-dingtalk-mcp-services — 钉钉远程MCP接入教程
