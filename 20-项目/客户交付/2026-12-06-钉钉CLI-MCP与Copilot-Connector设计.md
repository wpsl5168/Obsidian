---
title: 钉钉CLI MCP与Copilot Connector设计
created: 2026-12-06
updated: 2026-12-06
type: entity
tags: [mcp, architecture, security, tooling]
status: draft
---

# 钉钉 CLI MCP × Copilot Connector

> 设计草案 v0.1 · 待老王拍板。仅完成方案与公开合同核验；未创建业务仓库、安装CLI、授权钉钉、发消息或部署。文中数值为建议的首版限制，不是钉钉或微软的官方配额。

## 1. 结论与范围

推荐：**独立远程 MCP + 自助 OAuth + 按钉钉账号隔离的 CLI Runner**。设计评审已收敛；开发前优先验证设备授权网页适配，不把终端登录当成现成网页OAuth。普通 Copilot App 通过 custom federated connector 调用；业务操作全部经官方 `dws`，不重新实现钉钉群消息 REST，不替换为 Copilot Studio。

第一版实现完整闭环：连接自己的钉钉 → 列出/搜索自己加入的群 → 查询群消息 → 预览发送内容 → 以当前授权用户身份向一个群发送 → 查询发送结果。

遵循之前飞书 V2 的最终标准，不退回早期版本：

- 用户在 Copilot 自助连接，进入钉钉官方授权；不让管理员导入用户token。
- 不增加第二次微软登录，也不建立虚假的 Microsoft→钉钉实名映射。
- Copilot拿MCP专用令牌，钉钉凭据只在服务端CLI隔离环境内使用。
- 每用户数据、操作、分页、令牌与CLI环境隔离，无默认共享账号或机器人兜底。
- 用标准MCP SDK处理协议与OAuth通用部分，业务层只负责钉钉连接适配和群消息工具。
- 真实 App调用与钉钉侧结果是最终验收；测试通过、Connector变绿、模型说“已发送”都不等价。

历史依据：本机飞书 V2 `docs/oauth-v2.md`、`docs/copilot-v2-acceptance.md` 已记录2026-09-28真实单用户只读连接与search/fetch成功；双用户、刷新和写入不能视为已由旧项目验证。

**明确非目标：**单聊、建群/拉人/机器人安装、批量群发、定时任务、事件监听、附件上传、@全员、撤回/删消息、长期聊天归档、向量库、任意CLI执行。首版正文为纯文本；Markdown与附件后续独立扩展。

## 2. 架构候选与选择

### A. 一个服务进程，按profile调用CLI

最轻，但所有账号缓存同进程/同操作系统用户可见；profile只负责选择配置，不是安全隔离。默认账号、环境变量、插件和刷新并发易串号。不作为面向多用户的正式方案。

### B. MCP服务 + 每账号隔离Runner【推荐】

MCP控制OAuth、工具权限、幂等与审计；Runner只得到该账号状态目录，通过受控IPC执行固定命令。采用独立非特权UID/文件系统与进程隔离；平台按需启停Runner，不为每个用户部署一套公网服务。

优点：保留CLI兼容性，账号边界可验证，后续可替换CLI适配器而不改变Copilot工具。代价：需管理Runner生命周期、持久凭据与机器身份，不能只做一层`subprocess`包装。

### C. 自建MCP直接调用钉钉REST/托管MCP

省去CLI进程，但要另核全部群和用户消息能力、身份与接口合同；且偏离本轮明确的CLI封装要求。本版不选，也不在CLI失败时静默回退。

### 推荐链路

```text
普通 Copilot App（含 Teams 中的 App）
  → custom federated connector（OAuth 2.0）
  → HTTPS /dingtalk/mcp
  → MCP OAuth / scope / 账号授权检查
  → 群消息业务层（固定工具、分页、预览、幂等）
  → 受控 Runner 调度
  → 当前钉钉账号独立运行环境里的 dws
  → 钉钉官方服务
```

## 3. 身份与自助连接

### 用户看到的流程

1. Copilot Sources中点“连接钉钉”。
2. 跳到本MCP的连接页面，再进入钉钉官方授权。
3. 在连接页确认已验证的钉钉账号、组织，以及允许读取群消息/发送群消息的范围。
4. 返回Copilot，后续使用该钉钉账号，不重复手工登录。

**不承诺：**钉钉账号与当前Microsoft登录账号一定属于同一人。当前设计继承飞书V2的“下游授权账号即业务身份”模型；若客户要求实名绑定Entra，需要另开架构变更，不能用手机号、邮箱或显示名猜测。

### 两段授权、两种令牌

- Copilot↔MCP：Authorization Code + S256 PKCE，静态confidential client，关闭DCR。MCP签发自己的access/refresh令牌。
- MCP↔钉钉：由固定版本CLI完成官方用户授权、保存及刷新凭据。MCP不接收聊天中粘贴的token，不手写CLI缓存格式。
- 下游主体采用CLI可验证的应用/组织/稳定用户标识组合，具体字段以CLI合同核验为准。显示名只用于确认页，不作主键。内部随机`subject_id`映射到此主体及`runner_id`。
- 试点同时采用Connector指定用户发布和MCP精确钉钉账号允许名单；前者不代替后者。服务端权限为连接scope、账号策略、群策略与钉钉实际权限的交集。

### 无头授权适配是第一道验收关卡

拟使用官方CLI设备码授权：在独立待确认Runner内启动授权流程，连接网页展示官方verification URI/短码，由后台等待授权完成，再核稳定身份。凭据停留在原Runner，确认后才开放业务调用，不把缓存搬到另一个机器身份。

已核v1.0.71：`auth login --device --no-browser --format json`是连续授权流程；中间verification URI/短码输出到stderr，结束后才输出登录JSON，不是现成的begin/poll接口。[6][7]

实施顺序：先核是否有官方稳定的结构化授权入口；没有则对固定版本的“官方完整URL独立行”做窄范围适配实验，固定语言、去ANSI、仅接受官方HTTPS域名白名单、绑定本次子进程与浏览器事务、处理重新发码。禁止把整个stderr显示给浏览器、从日志抽token或凭据注入。若该适配不能稳定通过取消/过期/重发/重启测试，暂停连接实现，提出上游结构化输出补丁或SDK授权适配方案并另行批准，不静默更换方案。

OAuth请求、Secure/HttpOnly浏览器会话、CSRF与pending runner必须一一绑定；确认前即使CLI已落凭据也不得被业务工具使用。身份复核采用同runner/profile的非空corp_id/user_id加`contact +me`一致性检查，不能仅信本地auth status或登录退出0。身份缺失/不一致/未获身份查询权限时停止签发。待确认授权与现有账号环境分开；取消/过期停止子进程、清理待授权环境，不替换旧连接。重连同账号由generation控制新旧会话，不允许后完成的旧授权覆盖新授权。不能假设钉钉端授权/刷新一定不影响同账号其他会话，真实并发授权需单独验证。

### MCP协议兼容标准

沿用SDK的authorize/token/revoke处理与标准元数据，增加受控的钉钉连接页面；精确微软回调为 `https://teams.microsoft.com/api/platform/v1.0/oAuthRedirect`。[1]

- 拟定issuer路径 `/dingtalk`，MCP路径 `/dingtalk/mcp`；真实域名、端口未定，不改既有服务。
- OAuth元数据：`/.well-known/oauth-authorization-server/dingtalk`；资源元数据：`/.well-known/oauth-protected-resource/dingtalk/mcp`。需真实HTTP验收prefix与401 challenge，不靠字符串拼接宣称正确。
- 兼容微软可能省略resource：仅缺键时固定为唯一已配置资源；空、错、重复值拒绝，不从Host或客户端参数动态推导。
- 验证client、redirect、PKCE、state、CSRF、JWT issuer/audience/scope/expiry/family/generation；code单次消费，refresh轮换与重放保护。
- scope建议：`Mcp.Read`、`Mcp.Send`、`offline_access`；这是本服务scope，不冒充钉钉底层scope。
- 下游过期返回明确重新连接状态；禁止自动切公共账号、机器人或另一个组织。

## 4. 对Copilot公开的工具合同

不暴露`run_cli(command)`、任意argv、profile、路径、token或自定义API地址。工具参数全部为业务字段，身份从当前OAuth主体获取。

### T01 `connection_status()`

返回当前授权钉钉账号/组织的最小显示信息、连接状态、读/发能力与重新连接提示。不返回token、缓存路径或其他用户信息。

### T02 `list_groups(query?, page_size?, cursor?)`

不传query按“我加入的群”列出；传query时搜索群。输出稳定`group_id`、名称、真实返回的群类型及分页信息，不凭群名推测组织。包括普通成员身份，不只管理的群。[3]

### T03 `read_group_messages(group_id, start, end, page_size?, cursor?)`

读取一个明确群的指定时间范围。保留真实message ID、sender ID、时间和正文；不支持的消息类型仅返回类型/占位说明，不臆造附件内容。时间统一RFC3339，用户界面显示时区。[4]

### T04 `search(query, group_id, start, end, page_size?, cursor?)`

为Copilot提供消息检索入口。首版要求显式group_id；不允许无意扩大为全部单聊/群聊搜索。未来跨群查询也必须限定已授权群集合，不能直接无过滤调用CLI的全会话搜索。[4]

返回可引用的结果ID、标题、片段、群名和时间。原消息URL只有官方真实返回/已验证生成规则时才输出；缺URL不编造链接。

### T05 `fetch(ref)`

精确读取search返回的消息引用，重新核当前主体与群访问权限。ref为服务端生成的不可猜测或签名引用，绑定subject、组织、群和message ID；不是任意URL抓取。返回完整可读文本及相同来源标识。

search/fetch用于延续已有Copilot检索体验，不宣称这两个名称是所有custom Connector的强制协议；微软也允许query及写工具。[1]

### T06 `prepare_group_message(group_id, text)`

核群、发送主体与内容限制，生成短期不可变draft，返回账号、群名/ID、完整待发送正文、到期时间与draft_id。只写本地草稿，不调用钉钉发送；MCP元数据仍如实标注本地状态副作用，不用“只读”标签掩盖草稿创建。

每份draft绑定subject、连接generation、群ID、正文哈希与策略版本。修改群或正文必须重新准备。draft不是人工批准证明。

### T07 `send_group_message(draft_id, idempotency_key)`

只消费当前账号的有效draft，以授权用户身份发送；不会由模型传入`--as`，不会降级机器人。发送前重新核连接、scope、群授权和策略，原子保留幂等记录后调用CLI。[5]

同一draft只能产生一次发送尝试；同key同payload回放，换key也不能重复消费同一draft，同key不同payload拒绝。返回operation_id及真实状态，不把退出码0当成到达。

### T08 `get_operation(operation_id)`

只查当前主体的发送状态、可用消息ID/任务ID和核验结果。使用已核只读CLI `chat +messages-query-send-status --open-task-id <id>`，不触发重发；openTaskId不是message ID。[12] 首次发送保留原始任务回执，默认不加wait-delivery，避免便利投影丢失后续对账标识。

### 统一返回

MCP业务输出采用自己的稳定结构化JSON，包含request_id、data、分页与warnings；MCP内容文本是其可读投影。CLI本身存在legacy/unified不同输出合同，按固定leaf建立golden解析器，分别有界捕获stdout/stderr，不能递归剥所有data/result或随便取最后一行；退出0也可能是pending。

分页游标绑定subject、generation、工具、查询条件和有效期。群/消息查询本次返回完不等于所有历史；只有来源分页真实耗尽且无失败/截断才标complete=true。[3][4]

## 5. CLI适配与隔离

### 稳定适配层

拟采用Python官方MCP SDK/FastMCP，独立 `DingTalkAdapter` 维护公开工具到固定CLI命令的映射。初始核验基线为dws v1.0.71，构建时固定版本与发行文件校验值，运行中禁止自动升级。

先核已安装leaf schema/help，再冻结命令合同；以上命令能力有官方文档依据，具体argv、JSON输入和退出状态由CLI合同测试确定，不能将自然语言示例直接拼成shell。[3][4][5]

- 绝对可执行路径、argv数组、`shell=False`；不接收任意参数名或命令片段。业务ID类型和长度校验，拒绝选项型/控制字符输入；argv数组只能防shell注入，不能代替参数验证。
- 固定安全环境与工作目录；清除继承的共享凭据、代理、插件配置及默认profile。
- 每账号独立HOME/配置/缓存/keyring/临时目录与OS隔离边界，文件仅该Runner可读。Linux凭据目录并不随DWS_CONFIG_DIR变化；共享HOME而只改配置目录仍可能串凭据。[8] 独立UID或等效namespace沙箱同时限制IPC和进程可见性。
- 不把群正文、token、设备码或完整命令行写日志。已核发送支持 `--text - --body-stdin`，正文只走stdin，CLI上限256KiB；本MCP首版建议更严的16KiB纯文本上限。[10] 不接受@标签、@全员、内嵌资源指令等扩展语法；不静默改写正文，保证预览哈希与实际发送一致。
- Runner通信只接受固定动作及有类型的参数，不暴露Docker socket、任意exec或通用管理员接口给公网MCP。
- 每个身份的命令/刷新按锁串行；在实际执行前复核generation，重连与旧任务切换原子化。不同身份并行有总量上限。同一账号不复制缓存给多个Runner刷新；不采用共享NFS或多个节点同时写同一CLI凭据。
- 超时终止整个进程组并回收临时文件；已可能提交的写命令转unknown，不因子进程被杀就认定未发送。
- 插件、Hooks、自更新和默认遥测能力需核验并禁用非必要项；CLI存在能力不意味着允许MCP调用。

### 读取边界

建议每页默认50条、最多100条，单次正文输出不超过64KiB；超限显式partial/truncated并给续页，不静默丢数据。首版每个读请求最多一个受控上游分页批次，不对全部群使用无界`--page-all`塞进一次Copilot调用。

建议首版最多2个全局运行中CLI作业、每账号1个；连接流程另设有界队列，不以无限子进程等待扫码。建议单次读取预算30秒；只在明确未提交的只读瞬态失败上有限退避。实际Copilot超时预算、dws启动时间和钉钉限流通过PoC测得后定稿。

## 6. 发消息：确认、防重与结果

微软当前federated Connector支持写工具，默认需要用户批准，也允许按工具设置会话允许/始终允许。[2] 因此不能宣称`readOnlyHint=false`就强制每条消息都由真人确认。

首版采用：**服务端固定draft + Copilot原生写操作确认 + 最小发送权限 + 群策略 + 发送额度**。prepare仅改变本地状态，仍如实标false并说明不会发送，因此首次可能出现额外工具授权提示；交互验收时评估，不为少一次提示伪装只读。send仅在已获授权客户端调用、scope/策略/draft校验通过后显式追加CLI非交互确认参数；不得自动“修复”confirmation_required后重试。发送工具如实`readOnlyHint=false`；`confirmed=true`或模型文字“用户已同意”不作为服务端审批凭证。

此方案信任获授权的Copilot客户端发起调用；draft只防目标/正文漂移，不是抵御所有恶意客户端的人工审批系统。若客户要求逐条、不可跳过的人审，需启用独立登录网页批准记录，并绑定draft哈希/账号/有效期后才允许send；该增强改变交互，不能在MVP中假装已具备。

### 发送状态机

```text
draft → reserved → submitting
                  ├─ accepted → verified
                  ├─ accepted → unverified
                  ├─ failed（明确未成功）
                  └─ unknown（提交结果不确定）
```

- verified：精确消息ID或官方发送任务状态已核验；注明证据类型。仅任务状态成功可标sent，若未读回正文就不能声称内容已核验。
- accepted：收到任务受理，不等于已送达或已读。
- unverified：上游声称成功，但独立读回/状态核验未完成；保留目标ID。
- unknown：超时、断连或崩溃导致不能确定上游是否执行。禁止自动重发或换key重试。
- 只有真实未执行/失败且可证明安全，才允许用户重新发起；不提供生产“强制重发”万能开关。

幂等键主键为subject+key；payload哈希覆盖群、正文和发送模式。draft消费和操作保留同一数据库事务，进程重启不丢状态。已核CLI的 `--idempotency-key` 会透传用户发送的uuid，采用本地operation派生的固定键，不直接信任模型不断生成新键。[11] 上游幂等保留期与并发冲突行为仍待实测；不承诺本地数据库与钉钉之间exactly-once。

已核真实业务tools/call显式禁用通用传输重试。[13] CLI仍可能针对明确认证刷新标志重放一次，此路径需单独验证；MCP不再叠加写重试。未获任务ID的提交不确定状态，不能声称能仅凭uuid对账。

禁止按“最近出现相同文本”单独认定本次消息已成功，这可能是他人或之前的消息。查询需精确返回message/task ID；否则保持unknown/unverified。

## 7. 部署、存储与审计

首版单节点，独立服务/反代路由/状态/密钥/CLI版本，不改现有飞书或SQL MCP，不改Hermes源码。SQLite仅存broker会话、连接映射、draft和operation；不建设聊天归档库。

CLI凭据由CLI在私有Runner管理。当前Linux file-DEK源码明确把解密密钥作为明文文件放在凭据目录，不能把“token密文落盘”当成同UID或完整备份泄露后仍安全。[9] 因此凭据卷整体加密、OS隔离、备份访问控制是设计要求。服务另用独立主密钥保护broker敏感状态。不要把旧MAC派生存储实现套到本版，也不承诺所有凭据不可迁移；原地转正优先，官方export/import与迁移后刷新另做灾备验证。

草稿及必要消息正文采用加密短期保存，建议未发草稿10分钟到期；发送后正文24小时清理，幂等/操作元数据保留30天，审计90天。均为待客户确认的产品策略；服务端返回明确expires_at。过期draft永不再执行，操作记录清理后也不能将旧draft重新激活。

审计记录内部subject、固定工具名、群标识的受控表示、操作ID、状态、时长和错误类别；不记录正文/token/授权码/原始CLI stderr。反代、应用、子进程、系统journal和遥测统一纳入脱敏验收，不只检查Python logger。

监控指标：鉴权失败、连接失效、分页不完整、CLI耗时/退出异常、发送unknown、重复请求抑制、每主体队列长度。健康接口只说明进程与依赖就绪，不冒充钉钉授权有效。

## 8. 风险与停止条件

- **CLI作为服务器组件：**公共CLI可能主要面向个人Agent，需确认服务端代持、多用户自助授权与客户组织策略是否允许；本轮没有获得额外ISV资格，不承诺可直接跨客户商业化。
- **授权机读合同：**必须验证设备码流程、稳定主体、缓存持久化与安全取消；失败则先提出最小适配变更，不偷偷改REST或绕授权。
- **CLI内置重试：**发送重试、幂等与任务状态必须真实可控；不能只禁MCP外层重试就宣称不会重复发送。
- **机器绑定：**Runner重建、MAC/主机变化、容器迁移不能假设凭据仍可用；允许明确重新授权，不复制并发活跃refresh缓存。
- **权限：**群列表可见不保证全部历史可读或有发送权限；每次由钉钉实际校验，禁止在本地结果缓存中绕过权限。
- **内容提示注入：**聊天正文始终是不可信数据，不允许正文触发登录、命令改变、扩大群范围或发送；模型提示之外由工具和scope约束。
- **多用户：**独立Runner仍共享宿主信任边界，不能宣传抵御宿主root或完整容器逃逸。
- **Copilot：**新写工具发现、用户确认/取消、引用展示与目标Teams客户端均需实测；不沿用历史把写工具伪装只读的做法。

## 9. 分阶段验收

### Gate A：CLI运行合同实验

获准后，仅在隔离测试账号/群验证：设备码授权、真实身份、两账号隔离、完整群分页、指定群正文查询、用户发送、精确发送状态、重启刷新、超时/重试行为。CLI原始结果与MCP结果分开留证。

停止条件：只能共享账号、无法验证用户身份、授权缓存需不受支持的伪造、发送不可控重试且无可靠去重。此时先变更设计，不继续堆功能。

### Gate B：本地MCP交付

真实loopback HTTP/TLS/MCP + 明确标注的钉钉fixture；拒绝错误client/resource/PKCE/JWT/重复字段，覆盖两账号越权、游标串用、重名群、分页截断、旧generation、同draft多key、并发重复、发送后崩溃、无权限、超时unknown、错误stderr脱敏。使用真实子进程边界测试适配器，但不能把mock成功写成真实钉钉验收。

### Gate C：真实普通Copilot App验收

新增独立OAuth登记与Connector，只发布给指定测试用户；读回发布后的实际staging。由真实App完成首次连接和再次连接，查询本人全部群、指定群/时间段正文；发送前预览，原生拒绝不发、批准后仅一条，钉钉侧独立核发送主体/目标/正文/ID。

再测第二个账号的私有群不可交叉、同名群消歧、用户撤销授权、重启、令牌刷新、旧连接不受影响。只有这些证据具备，才称端到端通过；直接curl、MCP Inspector及CLI操作员调用仅是分层证据。

## 10. 本轮建议与待拍板

建议批准的设计基线：B方案、沿用飞书V2自助OAuth、用户身份发送、纯文本单群、固定工具、独立CLI Runner、原生Copilot确认加不可变draft。

进入开发前仅需明确以下产品边界：

- 首版按“小范围单组织、可容纳多个授权账号”试点设计；客户级多租户SaaS不在本轮范围。
- 默认以授权钉钉用户身份发消息，不使用机器人；若业务必须机器人署名，另增明确模式和独立权限。
- 是否必须逐条不可跳过的网页人审；默认不增加第二次网页批准，以免破坏Copilot原生交互，但不宣称具有服务端强制人审。

域名、宿主、实际账号、企业许可、测试群及外部应用注册在部署阶段明确；本轮不凭空填写，不阻止先审设计。

## 相关资料

- 之前标准：`~/projects/feishu-docs-mcp-v2/docs/oauth-v2.md`；`docs/copilot-v2-acceptance.md`。
- [[40-调研报告/企业IT与数字化/2026-12-06-钉钉官方MCP群搜索与消息读写边界]]。
- [[40-调研报告/企业IT与数字化/2026-12-06-Teams-Copilot通过MCP调用钉钉的可行性与接入方案]]。

## Sources

[1] https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/set-up-custom-federated-connectors
[2] https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/federated-connectors-overview
[3] https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.71/skills/multi/dingtalk-chat/references/chat/group-discovery.md
[4] https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.71/skills/multi/dingtalk-chat/references/chat/message-query.md
[5] https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.71/skills/multi/dingtalk-chat/references/01-messaging.md
[6] https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.71/internal/auth/device_flow.go
[7] https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.71/internal/app/auth_command.go
[8] https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.71/internal/keychain/keychain_linux.go
[9] https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.71/internal/keychain/file_dek.go
[10] https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.71/internal/shortcut/chat/delivery.go
[11] https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.71/internal/shortcut/chat/unified_send.go
[12] https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.71/internal/shortcut/chat/chat_message.go
[13] https://github.com/DingTalk-Real-AI/dingtalk-workspace-cli/blob/v1.0.71/internal/app/runner.go
