# AI 重新分配企业软件价值：Nikesh Arora 关于 Mythos、SaaS 与组织运营的判断

1. **AI（Artificial Intelligence，人工智能；本期主要指 LLM 和 agent 被嵌入企业流程后的应用）最先改变企业的地方，不是让少数顶尖员工更强，而是降低组织输出的方差。** Nikesh Arora（Palo Alto Networks CEO，本期嘉宾）的“AI democratizes intelligence”不是泛泛地说人人都变聪明，而是说一个大组织可以把 250 个市场人员、5,000 个客户接口人员的判断、表达和执行拉到更一致的水平。对企业来说，智能的稀缺不只是天才稀缺，而是稳定、可复制、可审计、可规模化的判断稀缺。

2. **Claude Mythos Preview（Anthropic 在 Project Glasswing 中向少数防御方开放的未公开前沿模型；播客里被简称 Mythos，转录里 Metsos/MITSOS 是误转写）不是一款“安全扫描工具”，而是一个通用 frontier model（前沿模型；本期指能力处于最前沿、能长时间自主推理和执行复杂任务的大模型）。** 这点必须说准。Nikesh 的震撼发现不是“Palo Alto 买到一个更好的漏洞扫描器”，而是：通用前沿模型的代码推理能力已经跨过门槛，能把漏洞发现、验证和串联攻击路径这类专家密集型工作，变成可大规模运行的模型能力。[^glasswing]

3. **Mythos 最重要的信号，是漏洞发现的瓶颈正在从“找不到”迁移到“验证不过来、修不过来、排序不过来”。** Palo Alto Networks（帕洛阿尔托网络，网络安全公司，本期用自身代码库和客户场景讨论 AI 防御）据 Nikesh 所说，用 Mythos 测自己的代码，六周发现了过去可能需要五到七年才能发现的问题。Anthropic 后续也公开说，Mythos Preview 在开源项目中发现了大量高危或严重漏洞候选，真正拖慢流程的是人工 triage（分诊 / 核验；本期指判断模型发现是否真实、严重度如何、如何披露和修补）和 patch（补丁；修复软件缺陷的代码或发布包）能力。[^glasswing-update]

4. **AI 安全不是单边利好，而是一场速度竞赛：防守方更快，攻击方也更快。** 同一种能力可以帮助 defender（防守方；本期指企业安全团队、开源维护者和关键基础设施提供者）提前发现漏洞，也可以让 attacker（攻击者；本期指犯罪团伙、国家行为体或滥用模型的人）更快构造 exploit（漏洞利用方法；把软件弱点转化为可执行攻击的路径）。安全行业真正稀缺的能力会从“发现”转向“验证、优先级、修复、部署、审计”。

5. **false positive rate（误报率；把不存在的问题判断成存在的比例）是 AI 从 demo 进入生产系统的分水岭。** Nikesh 说 Mythos 在 Palo Alto 测试中的误报率约 30%。这个数字不能简单推广到 Mythos 的通用性能，因为 Anthropic 在另一个公开开源扫描流程中公布过不同口径的 true-positive（真阳性）数据；但他的核心判断成立：对攻击者来说，误报只是搜索成本；对 CISO（Chief Information Security Officer，首席信息安全官；负责企业安全风险与防御体系）来说，误报会吞掉团队、破坏优先级，甚至引入新的系统风险。

6. **“Analytical SaaS is dead”不是说所有 SaaS（Software as a Service，软件即服务；本期讨论企业软件按订阅交付和按 seat 收费的商业模式）都会死，而是说“靠替客户分析客户自己的数据”这类中间层会失去定价权。** LLM（Large Language Model，大语言模型；本期主要指可直接对企业数据、代码和流程进行语言推理的模型）可以直接跑在企业自己的数据上，用户不一定还需要为一堆分析插件、报表模块、marketplace app 付高价。

7. **AI 压缩的是浅层分析外壳，强化的是数据和基础设施层。** Nikesh 认为 infrastructure software（基础设施软件；本期指数据库、存储、数据管理、运行时和底层企业数据系统）反而被低估，因为 agent 要工作，企业需要更完整的 memory（记忆层；本期指组织能被模型调用的历史记录和状态）、context（上下文；模型判断当前任务所需的业务、权限、数据、流程背景）和 telemetry（遥测数据；系统持续产生的行为、事件和状态数据）。他甚至判断三年内企业需要存储的数据可能是今天的十倍。

8. **企业软件真正要被重写的不是一个“AI 功能”，而是 UI（User Interface，用户界面；本期指人通过表单、按钮和屏幕操作企业系统的入口）这个默认前提。** 过去的软件假设人要打开系统、输入字段、提交表单；agentic AI（能自主执行多步骤任务的 AI；本期指能读取邮件、会议记录、代码、数据库并替人完成操作的 agent）会让软件从“人操作 UI”转向“人授权任务，agent 操作系统”。

9. **system of work（工作系统；承载企业日常流程和动作的软件层）和 system of record（记录系统；保存企业权威事实数据的软件层，例如 CRM）不会简单消失，而会被 agent 重构。** 销售打完电话，不应该再手动填 CRM（Customer Relationship Management，客户关系管理系统；本期以 Salesforce / Oracle 等销售系统为代表），而应由 agent 从 Zoom transcript（会议转录；本期指销售电话或线上会议的文字记录）、邮件、deck 和客户回复中提炼事实，更新记录，触发流程。反直觉的是：如果 provenance（来源链；数据从何而来、如何被处理的证据）保留得好，audit trail（审计轨迹；记录谁在何时为何改动数据的证据链）可能比人工录入更好。

10. **模型层会越来越像 utility layer（公用设施层；像云计算或电力一样按需调用的基础能力），profit pools（利润池；产业链里最能沉淀利润的环节）会更多落在应用层。** Nikesh 不认为企业会直接拿 OpenAI 或 Anthropic 的裸模型重写所有 HR、销售、财务、安全系统。大多数公司需要的是应用层公司，把模型、harness（执行框架；把模型、工具、权限、上下文、验证和报告流程组织在一起的工程结构）、memory、context 和 workflow（工作流）组合成可靠产品。

11. **最大的网络安全风险未必是电影式的国家级基础设施被打穿，而是大量弱小经济节点被勒索软件打断后造成系统性停摆。** Change Healthcare（美国医疗支付与索赔处理技术公司；本期作为“一个中间清算节点被 ransomware 攻击后影响大量医生办公室”的例子）说明，经济系统的脆弱处常常不在最硬的大目标，而在旧软件、小办公室、供应链中间层和身份认证薄弱点。这里 Nikesh 的方向比他口头数字更重要：转录中 89% / 80% 的说法不宜当成当前全行业精确统计；最新 Verizon DBIR 2026 摘要反而显示软件漏洞已经超过 stolen passwords（被盗密码）成为 breach（安全事件 / 数据泄露）的最大起点之一。[^dbir]

12. **硬件没有在 AI 时代过时，反而因为低延迟、高吞吐、数据中心、GPU、存储和内存需求变得更关键。** Nikesh 的硬件判断和他的 SaaS 判断是一体的：AI 会削弱一部分应用软件的价格外壳，但会加重数据、算力、存储、网络和物理生产系统的负担。金融服务公司不愿把核心系统迁到云上，不是落后，而是 latency（延迟；本期指系统响应或数据传输的时间差）直接影响利润。

13. **AI 对公司运营的早期影响未必是“人变少”，而是“需要更多技术人把所有系统重构一遍”。** Nikesh 反对一个常见想象：AI 到来后企业立刻减少技术人员。他认为 Palo Alto 技术侧反而需要更多人，因为 AI 让所有系统都要求 transformation（转型 / 重构；本期指把旧流程、旧权限、旧数据流和旧软件重新设计成 agent 可操作的系统）。真正稀缺的公司能力，是用 AI 把 operating margin（经营利润率；扣除运营成本后的盈利能力）做得显著高于同行，然后通过 M&A（Mergers and Acquisitions，并购；本期指用收购扩大产品和利润池）整合低效率资产。

---

先把最容易误解的术语说准。播客发布于 2026 年 6 月 8 日，Anthropic 次日发布 Claude Fable 5 和 Claude Mythos 5。根据官方资料，播客中 Chamath 和 Nikesh 说的 Mythos，更准确地应理解为 **Claude Mythos Preview**：Anthropic 在 Project Glasswing（Anthropic 2026 年 4 月发起的防御性安全合作计划，目标是让少数可信防御方用 Mythos 级能力发现和修复关键软件漏洞）中向包括 Palo Alto Networks 在内的合作伙伴开放的未公开通用前沿模型。[^glasswing] 2026 年 6 月 9 日发布的 **Claude Mythos 5** 是 Mythos Preview 的后继版本，官方说它通过 Project Glasswing 面向少数经过审核的网络防御和基础设施合作伙伴开放；同时发布的 **Claude Fable 5** 则是同一底层模型的更广泛版本，但在部分高风险领域保留更强 safeguards（安全防护；本期指限制模型输出高风险网络安全或生物能力的机制）。[^mythos5][^model-overview]

这一区分会改变整篇文章的理解。如果把 Mythos 当成“Palo Alto 使用的一款安全工具”，就会把 Nikesh 的洞察缩小成产品效果评测；如果把它理解成一个通用前沿模型在防御性安全场景里的受限使用，就能看见真正的大变化：**软件漏洞研究开始被通用智能能力吞进去。**

这也是为什么本文会保留“Claude Mythos Preview / Mythos”这个写法。播客语境里说的是 Mythos；术语上，它对应的是 Anthropic 的 Claude Mythos Preview 以及紧随其后的 Mythos 5 模型线，而不是一个独立安全 SaaS。转录里 `Metsos`、`MITSOS`、`Cloud Code`、`codecs`、`genetic AI` 等都应按语境校正为 **Mythos**、**Claude Code**、**Codex**、**agentic AI**。其中 Claude Code（Anthropic 的 agentic coding tool；能读取代码库、编辑文件、运行命令并接入开发工具的编码 agent）和 Codex（OpenAI 的云端软件工程 agent；能在沙箱里并行执行写功能、修 bug、回答代码库问题、提出 PR 等任务）是本期谈“利润池进入应用层”时的重要例子。[^claude-code][^codex]

---

Nikesh 对 AI 的起点判断不是“生成式 AI 会替代白领”，而是“AI democratizes intelligence”。这句话听起来容易变成标语，但他给的企业例子很具体。

他在 Palo Alto 有 250 个市场人员。没有 AI 时，这 250 个人会产出不同风格、不同质量、不同判断标准的内容。AI 介入后，他希望 90% 的输出可以保持一致。他还有 5,000 个面对客户的人。一个 CEO 最大的失败模式之一，是客户说：“我要找 Joe，因为 Joe 能解决问题；不要找 Jim，因为 Jim 不懂。”这不是单个员工的问题，而是组织能力没有被系统化。

所以，“智能民主化”不是把每个人都变成天才，而是把组织输出从依赖少数强人，转成依赖系统化能力。它真正降低的是方差。

这比通常说的“提高生产率”更准确。生产率强调同样的人做更多事；降低方差强调同一个组织在更大规模下仍然输出稳定结果。大企业最怕的不是没有聪明人，而是聪明人分布不均、知识散落在个人脑子里、客户体验取决于碰到哪个员工、关键判断无法复制。AI 的第一层价值，是把组织里隐性的经验、话术、处理方式、问题解决路径，压缩成可调用、可审计、可更新的系统。

这也是 Nikesh 后面所有判断的底层。无论是 Mythos 找漏洞、LLM 分析企业数据、agent 填 CRM，还是用 AI 提高 operating margin，本质都是同一件事：把原来依赖人的判断和动作，迁移到可规模化的软件系统里。

但是这不等于“人不重要”。恰恰相反，人会从重复录入、重复检索、重复判断里抽出来，转向定义任务、校验异常、重构流程、设计系统。AI 先吞掉的不是高阶责任，而是低质量、低一致性、低可追溯的组织动作。

---

Mythos 这一段，是整期最需要认真消化的地方。

Nikesh 说，人类已经写了 50 年坏代码。这个说法听起来夸张，但作为软件工程师很容易理解：大量生产系统不是由一个干净的架构一次性写成的，而是在多年需求变更、人员流动、依赖升级、补丁修补、历史包袱和兼容压力下堆出来的。漏洞不只是某一行代码写错，而是多个模块、权限、依赖、输入边界、异常路径之间的组合。

传统漏洞研究很贵。它需要专家读代码、构造 threat model（威胁模型；本期指先判断系统里哪些资产、入口、权限路径最值得攻击或保护）、写 proof of concept（概念验证；本期指证明漏洞真实可利用的最小示例）、复现问题、评估严重度，再把报告交给维护者。很多漏洞不是理论上找不到，而是没有足够多的顶尖专家、足够多的时间、足够完整的上下文去系统性寻找。

Mythos 改变的是这个经济模型。Anthropic 对 Claude Mythos Preview 的官方描述是“general-purpose, unreleased frontier model”，并明确说它显示出 AI 模型已经达到一个代码能力水平：在发现和利用软件漏洞上，能超过除最顶尖人类专家之外的大多数人。[^glasswing] Nikesh 的 Palo Alto 案例只是这个能力在企业自有代码库上的一次冲击性表现：六周找到过去五到七年才可能找到的问题。

更关键的是，他提到所谓 ultra mode / persistent thinking。这里要谨慎：这不是本文确认过的 Anthropic 官方功能名。Anthropic 在 Mythos 5 模型文档中使用的是 adaptive thinking（自适应思考；模型按任务需要自动分配推理努力）等表述。[^model-overview] 但 Nikesh 口语里要表达的意思很清楚：当模型不是短问短答，而是长时间持续探索、尝试、失败、重试、跨文件和跨模块推理时，它就不只是找单个 bug，而是能 daisy-chain vulnerabilities（串联漏洞；把多个单点弱点连接成一条可利用路径），形成新的 attack path（攻击路径；攻击者从入口一步步扩大影响或权限的路线）。

这点比“模型能找 bug”更重要。真正严重的安全事件，常常不是一个明显漏洞，而是几个看起来不致命的条件叠加：一个旧依赖、一个权限边界过宽、一个输入校验不严、一个日志泄露、一个默认配置、一个内部服务误暴露。人类团队按模块分工，很容易只看到局部。模型如果能把整个代码库、配置、依赖、运行假设和调用链放进长程推理里，就可能发现人类难以穷举的组合路径。

这就是“漏洞发现从专家密集型工作变成模型搜索能力”的含义。

但这个变化并不自动让世界更安全。因为同样的能力一旦扩散，攻击者也能使用。Anthropic 自己在 Project Glasswing 发布中也说，AI 进步速度意味着这类能力可能很快扩散到不以安全部署为目标的行为体手里，后果可能影响经济、公共安全和国家安全。[^glasswing] Nikesh 在播客里判断，这种能力进入野外可能只剩几个月，甚至已经接近发生。

所以安全的核心问题从“有没有模型能找漏洞”变成“谁先找到、谁先验证、谁先修补、谁先部署”。这是一场节奏竞赛，而不是一次技术发布。

Anthropic 后续 Project Glasswing update 给了一个更清晰的产业图景：Mythos Preview 在超过 1,000 个开源项目中扫描出大量漏洞候选；其中一部分经过独立安全研究团队核验后，有相当比例被确认真实，但每个高危或严重漏洞平均仍需要约两周修补，许多维护者甚至要求 Anthropic 放慢披露速度，因为他们没有足够能力处理 AI 生成的漏洞报告洪水。[^glasswing-update]

这就是 Nikesh 观点里真正反直觉的地方：**AI 让发现漏洞变容易之后，安全系统不会变轻，反而变重。** 过去瓶颈在发现，现在瓶颈在 triage、disclosure（漏洞披露；向维护者或公众报告漏洞的流程）、patch design、regression testing（回归测试；验证修复没有破坏原有功能）、deployment（部署）和 prioritization（优先级排序）。模型把隐藏问题挖出来，但组织要有能力承接这些问题。

IBM 和 Red Hat 随后宣布 Project Lightwell（IBM 与 Red Hat 的开源安全项目；承诺 50 亿美元和 2 万多名工程师，用 AI 与工程团队帮助企业验证和修补开源软件供应链漏洞），正好从外部印证了这个方向：AI 发现漏洞之后，市场需要的是“可信清算所”式的验证、补丁、披露和供应链治理能力。[^ibm] 这不是播客里的核心论证，但它说明 Nikesh 讲的不是孤立现象，而是整个软件供应链正在被 AI 重新定价。

---

false positive 是 Nikesh 对企业 AI 最实际、也最容易被忽略的判断。

他问：4.8、5.5 这些模型的 false positive rate 是多少？没人讨论。然后他说 Mythos 在他们测试里的 false positive rate 是 30%。这句话不能机械理解为“Claude Mythos 的官方误报率是 30%”。因为误报率高度依赖代码库、任务定义、严重度阈值、harness、人工复核口径和披露流程。Anthropic 公开的开源扫描数据中，一部分高危或严重候选漏洞经核验后的 true-positive rate 更高。[^glasswing-update] 两者不一定矛盾，它们测的是不同流程。

但 Nikesh 用这个数字讲的生产系统问题非常重要。

对攻击者来说，误报并不致命。模型给出 100 个候选漏洞，30 个是假的，攻击者只是多花点时间；只要里面有一个可利用的真漏洞，就可能足够。攻击收益结构天然非对称：一个真阳性可能带来巨大收益，几十个误报只是搜索成本。

防守完全不同。CISO 收到模型报告后，要派工程师复现、评估、修补、测试、发版、通知客户、协调供应商。如果 30% 是假的，安全团队会被噪音淹没。更糟的是，修补不存在的问题也有成本：你可能改坏系统，引入新漏洞，打断业务窗口，或者让团队对模型报告失去信任。

这就是为什么 Nikesh 说它“great for attack, horrible for defense”。不是模型能力不强，而是业务代价函数不同。

这个判断可以推广到所有企业 AI。用模型做保险理赔，如果 10% 或 20% 是误判，企业可能直接亏钱。用模型做自动驾驶，10% 的误报或误判没有人愿意接受。用模型做安全运营，误报会造成 alert fatigue（告警疲劳；团队长期被大量无效告警淹没后不再敏感）。用模型做交易风控，假信号和漏信号对应的是完全不同的损失函数。

所以企业 AI 的核心不是“谁接了最新模型”，而是：如何把模型的错误率压到业务可承受范围，同时不显著提高 false negative rate（漏报率；真实问题存在但模型没有发现的比例）。在安全场景里，只降低误报但漏掉真漏洞也不行；在理赔场景里，只减少错赔但大量错拒客户也不行；在交易系统里，只减少假阳性但错过真正风险，也会出事。

这也是 harness 的价值。Anthropic 在 Project Glasswing update 中把 harness 描述为能帮助 Claude map the codebase（映射代码库）、spin up scanning subagents（启动扫描子代理）、triage findings（分诊发现结果）并写报告的系统。[^harness] 换句话说，模型不是产品，模型加上工具、上下文、权限、任务拆分、验证循环、报告格式、人工复核和安全边界，才是企业可用系统。

如果只看模型 benchmark（基准测试；衡量模型在特定任务上表现的评测），容易高估 AI 的可用性；如果只看一次 demo，又容易低估后端工程。Nikesh 的 false positive 观点，本质是在提醒：**企业 AI 的价值不是能力上限，而是错误分布。**

---

“Analytical SaaS is dead”这一段，最重要的是分类。

Nikesh 没有说所有 SaaS 都死。他说 SaaS 是不同部分。如果你是 analytical SaaS（分析型 SaaS；本期指核心价值在“帮客户收集数据、组织数据、分析数据、生成洞察”的企业软件），那就 over。原因是：我不需要你帮我分析数据，我可以让 LLM 直接跑在我的数据上。

过去十几年，很多 SaaS 的增长来自“增量模块”。客户已经把销售数据放在 Salesforce（CRM 和企业云软件公司；本期作为销售数据和 marketplace 生态代表），库存数据放在 SAP（企业资源计划和企业管理软件；本期作为库存系统代表），生产力数据放在另一套工具里。于是每个 SaaS marketplace 都出现一堆 app：我帮你分析销售效率，我帮你预测客户，我帮你做 dashboard，我帮你连接报表。

这些软件之所以能收费，是因为企业过去很难直接问自己的数据。数据分散在多个系统里，字段结构复杂，权限不统一，查询需要 SQL、BI、导出、清洗和人工解释。所以每一个分析需求，都被包装成一个产品、一个 UI、一个 seat（席位；SaaS 按用户账号收费的计费单位）、一个年度合同。

LLM 改变的是访问方式。Jason 在播客里说，他们有一个 SaaS 产品买了 20 个 seat，但没人登录使用，只是数据在那里。后来他们保留 3 个账号，把它接入 Slack 和 Claude，让所有人用自然语言访问，账单减少 90%。这个例子表明：客户真正需要的不是 20 个人登录一个 UI，而是组织能问数据、拿答案、触发动作。seat 原来是供应商的收费单位，不一定是客户的真实价值单位。

Nikesh 接着把场景往前推：你下一步会把不同产品的数据放在一起。销售代表数据、生产力数据、SAP 库存数据，如果都进入统一数据环境，就可以直接问：谁卖得多？哪里的库存少？哪个地区销售效率高但库存不足？要回答这种问题，过去要跨三个 SaaS 产品；未来可以把数据集中，让模型分析。

所以 analytical SaaS 失去的是“数据解释权”。当企业自己掌握数据、模型能直接理解自然语言、agent 能跨系统调用工具，第三方分析外壳就变得可替代。它不是没有用，而是定价权下降。客户会问：我为什么要为一个只帮我解释自己数据的中间层付这么多钱？

但这不是“软件支出消失”。Nikesh 马上说 infrastructure software undervalued。Databricks（数据湖仓和 AI 数据平台；本期作为统一企业数据与模型分析的基础设施代表）、Snowflake（云数据仓库 / 数据云；本期代表企业数据集中存储与分析层）、MongoDB（文档数据库；本期作为企业数据基础设施之一）、Oracle（企业数据库和应用软件公司；本期同时作为数据库和企业应用代表），这类基础设施反而变得更重要。

原因很简单：AI 不是少要数据，而是多要数据。agent 要判断，就需要上下文；模型要知道 good looks like 和 bad looks like，就要历史行为；安全要识别异常，就要更多 telemetry；组织要减少方差，就要把过去散落在个人、邮件、会议、工单、代码、客户系统里的信息变成可调用 memory。

这形成一个很清晰的价值迁移：

浅层分析 SaaS 被压缩；底层数据基础设施、企业 memory、权限治理、agent 工作流和可审计应用层被强化。

判断一家 AI SaaS 或企业软件公司的价值，不能只看它“有没有 AI”。要问：它控制的是数据底座，还是只是一个分析外壳？它拥有独特 workflow，还是只是自然语言报表？它掌握系统记录权，还是只是在别人的系统上做 dashboard？它能替代一个明确预算，还是只能让客户多买一个新工具？

Nikesh 的“Analytical SaaS is dead”并不是情绪化唱衰，而是在说：**AI 让企业重新区分“我需要的软件”和“过去我被迫购买的软件”。**

---

UI 这一段，是整期最深的企业软件判断之一。

Nikesh 说，enterprise software 和 consumer software 的 UI 是技术人员做过最糟糕的事情。这句话很重，但他的意思不是界面设计不好看，而是 UI 作为工作入口，本身强迫人类承担了大量不该由人承担的翻译工作。

过去的软件默认流程是：

人观察现实；人打开系统；人把现实翻译成字段；系统保存字段；管理者再根据字段做判断。

销售打完电话，要打开 CRM 填客户状态、写备注、选下一步。客服处理工单，要复制粘贴、归类、标记。项目经理要把会议纪要拆成任务。财务、人事、法务、采购也都在做类似事情。UI 的存在，意味着系统不能直接理解真实工作，只能等待人把真实工作整理成它能接受的格式。

这造成三个问题。

第一，录入延迟。销售可能晚上填，甚至几天后补填。管理者看到的是滞后数据。

第二，录入失真。人会漏填、选择性填、为了过流程而填、把复杂事实压成一个下拉框。

第三，责任混乱。系统里记录了一个字段，但很难知道它来自哪通电话、哪封邮件、哪个客户表述、哪个会议结论。

agentic AI 的改变，不是让填表更快，而是取消“人必须先把现实翻译成字段”这个环节。销售打完电话，agent 读 transcript，提炼关键事实，更新 CRM，生成 follow-up（后续动作；本期指邮件、任务、提醒、报价、审批等销售后续流程），并把来源材料关联到记录上。客服处理问题，agent 可以读邮件、聊天记录、日志和知识库，自动总结上下文，更新工单状态。法务审合同，agent 可以对照政策、标出风险、生成修订建议。

这就是 system of work 和 system of record 的重构。record 不再主要来自人工录入，而来自真实业务事件的自动结构化；work 不再主要通过 UI 点击完成，而通过 agent 接收任务、调用工具、写回系统完成。

Nikesh 还提出一个反直觉判断：audit trail 会变好，因为人不再直接触碰数据，数据始终由 agent 管理。乍听起来，AI 自动改系统更危险。但如果系统设计得好，agent 的每一次写入都可以附带来源：哪段 Zoom transcript、哪封邮件、哪个客户附件、哪个内部政策、哪个审批人、哪个模型版本、哪个工具调用。人工录入往往只留下结果，不留下依据；agent 写入可以留下 provenance。

当然，这不是自动成立。前提是 harness、权限、日志、引用、回滚、审批和异常处理都做好。否则 agent 也可能批量写错、污染记录系统。但 Nikesh 的方向是对的：**当 agent 成为系统操作者，企业软件的价值会从“界面可用”迁移到“任务可控、来源可查、错误可回滚”。**

这对软件产品设计是根本变化。过去产品经理设计的是页面、按钮、字段、表格、筛选器。未来产品经理更像设计 agent 可以安全执行的任务边界：它能读什么？能改什么？什么时候需要人批准？如何证明它为什么这样改？如果它错了怎么回滚？不同系统之间的权威数据冲突怎么解决？

所以，给旧 SaaS 加一个 chat sidebar（聊天侧边栏）不等于完成 AI 转型。真正的 AI-native enterprise software（AI 原生企业软件；本期指从数据、权限、流程、审计到交互方式都以 agent 执行为默认的软件）应当从一开始就假设：人不是主要录入者，人是目标定义者、授权者和异常裁决者。

---

Nikesh 关于模型层和应用层的判断，对投资、产品和创业都很有用。

他认为 models 会变成 utility layer。企业未来可能按任务购买不同等级的 intelligence：这个任务不需要 180 IQ，给我 120 IQ 就够；那个任务需要 250 IQ，我愿意付更多钱。这个 IQ 比喻不严谨，但它表达了一个重要方向：模型能力会被分层、路由、按成本和可靠性调用，而不是所有任务都用最贵、最新、最强的模型。

这意味着模型层未必长期独占利润。Nikesh 明确说，profit pools are in applications, not in models。企业真正买单的不是模型本身，而是可以解决具体业务问题的应用。

原因很现实。一个公司不想自己写每一段软件。它不想直接拿 OpenAI 或 Anthropic 的 API 重写 HR 系统、销售系统、法务系统、安全系统。它希望某个应用公司交付已经 agentic enabled（具备 agent 能力；本期指软件内置能执行任务的 AI agent）和 AI enabled（具备 AI 能力；本期指能理解语言、调用模型、自动化判断或流程）的业务系统。五万家公司可能需要相似的 HR、销售、财务和安全系统，为什么每家都自己造一遍？

所以应用层公司的机会，是在模型之间 arbitrage（套利 / 调度；本期指根据成本、速度、能力、可靠性把不同模型分配到不同任务），再把业务上下文、数据权限、记忆、审计、工作流和错误控制做成产品。真正的应用层价值不在“调用模型”，而在以下几件事：

它知道企业流程怎么跑；它能连接企业数据；它有权限模型；它能处理异常；它能验证输出；它能留下 audit trail；它能和现有系统共存；它能替代一笔明确预算；它能让客户的组织方差下降。

这也解释了为什么 OpenAI 和 Anthropic 会进入 coding（编码；本期主要指软件工程 agent 市场）。Codex 和 Claude Code 不是单纯模型能力展示，而是模型公司攻击 application profit pool 的代表。OpenAI 官方把 Codex 定义为云端软件工程 agent，能在独立云沙箱里写功能、回答代码库问题、修 bug、提出 PR。[^codex] Anthropic 官方把 Claude Code 定义为 agentic coding tool，能读代码库、编辑文件、运行命令、集成开发工具。[^claude-code] 它们不是“模型 API”，而是软件工程工作流应用。

Nikesh 的分歧点在于，他不认为模型公司会吃掉所有应用。他认为会出现新的应用公司，专门在模型之间调度并解决业务问题。这不是说 OpenAI 和 Anthropic 不会向应用层扩张，而是说应用层足够大、足够专业、足够嵌入行业流程，不可能只由几个模型公司覆盖。

这里可以形成一个判断 AI 应用公司的框架：

如果一个应用只是“前端套模型”，没有独特工作流，没有系统写入权，没有可验证数据链，没有明确替代预算，它会被模型公司、云厂商或客户内部团队挤压。

如果一个应用掌握高频业务入口，拥有深度上下文，能安全写回 system of record，能用 harness 降低错误率，能替代昂贵旧软件预算，它就可能成为新的利润池。

这也解释了 Nikesh 对 Google（Alphabet 旗下核心业务和云 / AI / 搜索资产的集合；本期被讨论为可能成为十万亿美元公司的候选）的乐观。他认为 Google 被低估，并主观判断它可能成为第一个 $10T company（十万亿美元公司；这是嘉宾判断，不是事实陈述）。原因不是单一模型能力，而是 Google 拥有模型、数据、云、分发、企业销售和生态资产。hyperscalers（超大规模云服务商；本期指 Google、Amazon、Microsoft 等拥有大规模云基础设施和企业销售能力的公司）不仅有算力，还有最强的企业销售队伍。模型公司即使能力强，也仍然要说服企业购买、集成、部署、续费。

所以 AI 商业格局不能只看模型排行榜。要看谁拥有分发，谁拥有数据，谁拥有 workflow，谁拥有客户预算，谁能承担可靠性，谁能把模型变成组织可用能力。

---

国家安全那段，Nikesh 的观点比一般 AI 安全讨论更现实。

主持人问，如果 Mythos 的 red-team version（红队版本；本期指把模型用于主动攻击、漏洞利用或模拟敌手的方向）被外国国家行为体使用，会不会在一个国家内部制造经济混乱。Nikesh 没有立刻讲最惊悚的电网、核设施、金融核心系统被攻破，而是说真实世界每年有几千次 breach，很多发生原因很基础：credential theft（凭证盗窃；用户名、密码、token、session 等身份凭据被盗或滥用）、弱身份认证、旧系统、没打补丁。

这里需要做一个准确性修正。转录里 Nikesh 先说 89%，后面又说 80%。这两个数字在口语中可能是泛指，不宜当作当前全行业严谨统计。最新 Verizon DBIR 2026 摘要显示，31% 的 breach 现在从 software vulnerabilities（软件漏洞；攻击者利用系统缺陷进入）开始，已经超过 stolen passwords 成为最高起点之一。[^dbir] 这反而强化了整期的核心：AI 让漏洞发现和利用更快后，软件漏洞本身会变成更大的入口；同时 identity 仍然是基础风险，因为凭证、权限和过度授权决定攻击能否横向移动。

Nikesh 真正担心的是小办公室、小诊所、小供应商、小节点。他举 Change Healthcare 的例子。Change Healthcare 是美国医疗支付、索赔和清算链条中的关键技术服务商。2024 年 2 月，它遭遇 ALPHV / BlackCat ransomware（勒索软件；攻击者加密或阻断系统后索要赎金）攻击，导致美国医疗系统支付、索赔、药房和授权流程大范围受影响。AP 后续报道，UnitedHealth CEO 在国会听证中说，攻击从一个缺少 MFA（Multi-Factor Authentication，多因素认证；除密码外还要求一次性验证码、硬件密钥等第二层验证）的服务器开始，黑客使用了可能包含被盗密码的 compromised credentials（被攻破 / 被盗用凭证）。[^change-ap] AHA（American Hospital Association，美国医院协会）也总结说，这次事件在全国范围扰乱医疗运营、威胁患者护理和提供者现金流。[^aha]

这说明系统性风险不一定来自最硬目标被打穿，而可能来自一个中间节点被打断。一个 clearing system（清算系统；本期指连接医疗服务、保险、付款和索赔处理的中间交易网络）失效，就能让大量医生办公室无法正常收款、开药、授权和运营。很多小机构没有足够现金储备，没有冗余供应商，没有强 IT 安全团队，也没有能力快速切换系统。

这比“黑客攻击电网”更日常，也更难完全防御。大目标通常有预算、有流程、有安全团队、有政府关注；小节点数量庞大、软件陈旧、供应商复杂、责任边界模糊。攻击者不需要攻破最强堡垒，只要找到足够多的薄弱连接点，就能制造经济摩擦和混乱。

Nikesh 因此不相信有 silver bullet（万能解法）。他认为这需要时间：每个系统升级、更新、修补，整个行业的 terminal value（终局价值；行业长期可持续市场规模和利润空间）会上升。网络安全不是一次性采购，而是持续升级的能力体系。

这也解释了 Palo Alto 对 identity security（身份安全；本期指保护人、机器、服务账号和 AI agent 权限边界的安全能力）的重视。Palo Alto 在 2026 年完成对 CyberArk（身份安全公司；以 privileged access management 等身份权限控制能力著称）的收购，官方表述明确提到要保护 human, machine, and agentic identity（人类身份、机器身份和 agent 身份）。[^cyberark] AI agent 越多，系统里“谁在代表谁做什么”的问题越重要。过去身份主要是员工登录；未来身份包括员工、机器、API、服务账号、自动化脚本、agent、子 agent 和临时工具调用。身份层会从登录问题变成企业安全的控制平面。

---

硬件部分表面像换话题，实际是 Nikesh 对 AI 价值迁移的另一面。

他被问未来会建更多还是更少硬件。他回答：硬件仍然是管理 low-latency, high-throughput bits（低延迟、高吞吐数据流；本期指大量数据在极短时间内被处理、传输和响应）的最便宜方式。你仍然需要 data center（数据中心；本期指承载计算、存储、网络、供电和冷却的物理基础设施）。

这与“软件吞噬世界”叙事不同。AI 越强，越依赖底层物理系统：GPU、内存、存储、网络交换、供电、冷却、机房、制造产能、供应链。模型可以抽象成 API，但 API 背后是物理世界。计算不在真空里发生，数据也不在云这个隐喻里漂浮。

他用金融服务举例。大型金融机构不愿把核心交易和业务迁到云端，不只是保守，而是延迟会直接影响利润。交易、撮合、风控、定价、清算等系统中，延迟增加意味着错过价格、扩大滑点、降低成交效率或增加风险。对这类业务，硬件位置、网络路径、专用设备和本地数据中心仍是竞争力。

Nikesh 还说，硬件开发周期中真正的 long pole in the tent（帐篷里最长的杆；本期指制约整体进度的最大瓶颈）不是设计，而是生产。AI 可以帮助 generative design（生成式设计；用 AI 辅助设计结构、芯片、硬件或工程方案），但当全世界都在建 GPU 数据中心、抢内存、抢组件、抢工厂产能时，生产才是瓶颈。这个判断和 IBM/Red Hat 的工程团队逻辑类似：AI 提升了发现、设计和自动化能力，但真实世界的验证、修补、生产、部署仍然消耗大量人和物理资源。

所以 Nikesh 的软件判断和硬件判断不是矛盾，而是一套价值迁移：

分析型 SaaS 外壳被压缩；数据、基础设施、硬件、存储、身份、安全和 agent 应用层变重。

这对判断 AI 投资和产品很关键。AI 不会让所有软件都更值钱，也不会让所有基础设施都自动值钱。它会把价值从“过去靠界面和分发收费的中间层”，迁移到“能承载更大数据量、更低延迟、更高可靠性、更复杂 agent 工作流的层”。某些 SaaS 会被自然语言和 agent 替代；某些数据库、存储、云、硬件、安全和 identity 层会因为 AI 而更重要。

---

最后的 CEO 和并购部分，不应该被当作闲聊跳过。它是 Nikesh 对 AI 进入企业运营的终局想象。

Palo Alto 过去的并购模型，是买产品公司，把它们放进自己的 go-to-market engine（市场销售引擎；本期指获客、销售、客户关系、续约和交叉销售体系），再重写后端，让它们更好地接入 Palo Alto 的销售机器。如果同一个客户原来买 1,000 万美元，下次能卖 2,000 万美元，销售成本就被更有效摊销。这是平台型安全公司的经典并购逻辑：买产品，接分发，扩钱包份额。

但 Nikesh 说，现在出现了不同机会。如果一家公司能最有效地 leverage AI（利用 AI；本期指把 AI 用于内部运营、产品重构、销售效率、安全流程和技术交付），把自己运营成世界上最高效的 enterprise business（企业级业务；面向企业客户销售复杂产品和服务的公司），它的 operating margin 就可以远高于行业。如果能破解这个运营模型，那么“买什么”就不再像过去那么受限。因为它可以买入低效率、subscale（规模不足；收入、产品或组织规模不足以摊销技术和销售成本）的公司，然后用自己的 AI 化运营系统重构它们，提高利润率。

这是一种新的 M&A thesis（并购逻辑）：AI 不只是产品功能，而是经营效率套利工具。

传统并购看产品协同、客户协同、市场协同；AI 时代还要看运营系统协同。谁能用 AI 把销售、客服、研发、安全、法务、财务、人力、集成、客户成功都做得更高效，谁就能以更高信心吸收低效率资产。资本市场会允许它买更远的资产，因为相信它能把对方从低 margin 改造成高 margin。

但 Nikesh 同时反对一个简单结论：AI 来了，公司技术人一定减少。他的观点相反。Palo Alto 技术侧可能比过去需要更多人，因为 AI 让每个系统都要求 transformation。这个判断很现实。AI 初期不是减少复杂性，而是暴露复杂性：旧系统要接模型，数据要治理，权限要重设，流程要自动化，日志要可审计，agent 要安全，误报要压低，客户系统要迁移，内部工具要重写。

所以 AI 的第一阶段，对强公司来说可能是增加技术杠杆，而不是减少技术投入。真正少掉的不是工程责任，而是低价值手工动作。真正多出来的是重构机会。

这点对个人判断也很重要。不要把 AI 看成“少雇工程师”的直接工具。更准确的理解是：AI 让一个组织有能力重写更多系统、承接更多复杂性、进入更多相邻市场。短期它可能增加技术工作总量；中长期它可能提高每个技术人员的组织产出。

---

把这期压缩成一个总判断：Nikesh 看到的 AI，不是一个更聪明的聊天工具，而是一种重新分配企业软件价值和组织控制权的力量。

它让智能变成可调用资源，所以组织输出方差下降；它让漏洞发现能力扩散，所以安全行业从“发现稀缺”进入“验证和修复稀缺”；它让企业可以直接问自己的数据，所以 analytical SaaS 失去一部分定价权；它让 agent 能操作系统，所以 UI 和人工录入会被重写；它让模型层趋向 utility，所以利润池迁移到带有 workflow、context、memory、harness、权限和审计能力的应用层；它让数据需求暴增，所以基础设施、硬件、身份和安全层变重；它让运营效率差距扩大，所以最会用 AI 运营公司的企业，会获得更强的并购和整合能力。

这期最值得反复使用的，不是某个预测会不会完全兑现，而是一组判断问题：

一个 AI 产品到底降低了组织方差，还是只生成了更多内容？

它控制了真实 workflow，还是只是一个分析外壳？

它能直接写回 system of record，还是只能生成建议？

它接入了足够的 context 和 memory 吗？

它的 false positive 和 false negative 分别会造成什么业务损失？

它有没有 harness、权限、审计、回滚和人工复核机制？

它替代的是一笔真实预算，还是只是给客户增加一个新订阅？

它的价值沉淀在模型层、应用层、数据层，还是基础设施层？

它让工作从“人操作 UI”变成“agent 完成任务”了吗？

如果没有这些问题，只说“AI 会颠覆 SaaS”太粗糙；如果能用这些问题拆解，Nikesh 这期的价值就不止是观点，而是一套判断企业软件和 AI 落地的框架。

对我来说，这期最该留下的一句话不是“Analytical SaaS is dead”，而是：

**AI 的真正威力，不是替人回答问题，而是把组织的判断、记忆、流程和控制权重新分配。**

谁掌握这种重新分配，谁就掌握下一轮企业软件价值。

---

## 资料边界与术语核对

本文主要基于 Podwise 转录稿《Nikesh Arora: Mythos is Real, Analytical SaaS is Dead, and Google can be a $10T company》（发布于 2026-06-08）。转录稿是口语材料，存在自动转写错误；本文对关键术语做了外部核对，但没有把播客外的新事件扩展成嘉宾观点。

关键外部来源：

[^glasswing]: Anthropic, “Project Glasswing: Securing critical software for the AI era,” 2026-04-07. https://www.anthropic.com/glasswing

[^glasswing-update]: Anthropic, “Project Glasswing: An initial update,” 2026-05-22. https://www.anthropic.com/research/glasswing-initial-update

[^mythos5]: Anthropic, “Claude Fable 5 and Claude Mythos 5,” 2026-06-09. https://www.anthropic.com/news/claude-fable-5-mythos-5

[^model-overview]: Anthropic Claude API Docs, “Models overview.” https://platform.claude.com/docs/en/about-claude/models/overview

[^harness]: Anthropic 在 Project Glasswing update 中描述其安全 harness：帮助 Claude 映射代码库、启动扫描 subagents、分诊发现并撰写报告。https://www.anthropic.com/research/glasswing-initial-update

[^claude-code]: Anthropic Claude Code Docs, “Overview.” https://code.claude.com/docs/en/overview

[^codex]: OpenAI, “Introducing Codex,” 2025-05-16. https://openai.com/index/introducing-codex/

[^dbir]: Verizon, “2026 Data Breach Investigations Report.” https://www.verizon.com/business/resources/reports/dbir/

[^change-ap]: AP News, “Change Healthcare cyberattack was due to a lack of multifactor authentication, UnitedHealth CEO says,” 2024-05-01. https://apnews.com/article/change-healthcare-cyberattack-unitedhealth-senate-9e2fff70ce4f93566043210bdd347a1f

[^aha]: American Hospital Association, “Change Healthcare Cyberattack Underscores Urgent Need to Strengthen Cyber Preparedness for Individual Health Care Organizations and as a Field.” https://www.aha.org/change-healthcare-cyberattack-underscores-urgent-need-strengthen-cyber-preparedness-individual-health-care-organizations-and

[^ibm]: IBM Newsroom, “IBM and Red Hat Commit $5 Billion to Redefine the Future of Open Source in the AI Era,” 2026-05-28. https://newsroom.ibm.com/2026-05-28-ibm-and-red-hat-commit-5-billion-to-redefine-the-future-of-open-source-in-the-ai-era

[^cyberark]: Palo Alto Networks, “Palo Alto Networks Completes Acquisition of CyberArk to Secure the AI Era,” 2026-02-11. https://www.paloaltonetworks.com/company/press/2026/palo-alto-networks-completes-acquisition-of-cyberark-to-secure-the-ai-era

补充说明：Anthropic 于 2026-06-12 发布声明称，美国政府要求暂停 Fable 5 和 Mythos 5 的访问；这发生在本期播客发布后，不改变本文对播客中 Mythos 语境的处理，只说明相关模型线在播客之后仍处于高度敏感和快速变化状态。https://www.anthropic.com/news/fable-mythos-access
