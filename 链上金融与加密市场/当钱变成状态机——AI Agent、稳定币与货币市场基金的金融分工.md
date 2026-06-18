# 当钱变成状态机——AI Agent、稳定币与货币市场基金的金融分工

1. **Hyperliquid 与 USDC 的整合，真正重要的不是“换了一个稳定币”，而是链上交易所开始系统性争夺 NIM。** Hyperliquid（链上永续合约交易平台，这期里代表链上衍生品交易主场）把 USDC（USD Coin，Circle 发行的美元稳定币，这期里同时是报价资产、抵押品和结算资产）推到核心位置后，平台争夺的已不只是交易手续费，而是用户资金沉淀后产生的 NIM（Net Interest Income，净利息收入，即平台用用户现金或抵押资金形成的 float 获取利息、扣除返还成本后的收入）。以后凡是能沉淀 TVL（Total Value Locked，协议或平台中锁定的资金规模）的地方，都会问同一个问题：为什么这笔 float 的收益要流给第三方，而不是留在自己体系里？

2. **稳定币的核心价值正在从“像美元”转向“让美元进入可编程市场结构”。** 这期最有价值的稳定币理解，不是“USDC 是支付工具”，而是 USDC 同时承担 medium of exchange（交换媒介，在这里指支付与转账）、collateral asset（抵押资产，在这里指永续合约和借贷里保证履约的资产）、quote asset（报价资产，在这里指交易对里用来计价的资产）、settlement asset（结算资产，在这里指交易最终交割的价值单位）和 capital mobility（资本迁移能力，在这里指资金跨链、跨平台、跨金融场景移动的能力）。稳定币不是单一产品，而是一种让美元跨系统流动的金融接口。

3. **AI agent 不会像人一样有品牌忠诚，它只会优化路径。** AI agent（Artificial Intelligence agent，人工智能代理，在这期里指能自动发起交易、支付、调用服务的软件主体）进入商业世界后，金融系统会被迫接受一个更残酷的用户：它不在意“链上”还是“链下”，不在意银行、卡组织、稳定币发行人或货币市场基金品牌，只会按成本、成功率、速度、合规限制和收款方能力选择最优路径。agentic commerce（代理式商业，即 AI agent 自动发现服务、调用工具并完成付款的商业形态）的赢家，未必是纯链上系统，而是能让资金在稳定币、money market fund、银行卡、银行存款之间无感切换的“转换器”。

4. **money market fund 与 stablecoin 不是简单替代关系，而是同一笔钱的两种状态。** money market fund（货币市场基金，投资短期高流动性资产并把收益分配给持有人的现金管理工具）适合“钱静止时赚收益”；stablecoin（稳定币，在这里指锚定美元、适合链上转移和结算的数字资产）适合“钱运动时完成支付、抵押和清算”。未来更重要的不是“谁打败谁”，而是谁能控制这两种状态之间的切换。

5. **CLARITY Act 里的 stablecoin yield 争论，表面是收益分配，实质是旧金融与新金融中介方式之争。** CLARITY Act（Digital Asset Market Clarity Act，美国数字资产市场结构法案，试图明确 SEC/CFTC 分工、数字资产分类和稳定币奖励边界）中“禁止被动收益、允许基于活动的奖励”的妥协，把传统 balance-sheet-heavy intermediation（资产负债表驱动的中介，即银行通过吸收存款、放贷、持有资产赚利差）和 activity-based intermediation（活动驱动的中介，即通过交易、支付、路由、智能合约执行等活动赚取收入）分开了。这个区别很聪明，也很容易在边界处变成诉讼。

6. **post-Chevron deference 时代会让加密立法更难写，而不是更简单。** post-Chevron deference（后 Chevron 尊重原则时代，指美国最高法院在 Loper Bright 案后不再要求法院广泛尊重监管机构对模糊法律的解释）意味着国会不能再把大量模糊问题丢给监管机构补洞。金融立法必须更细、更硬、更可诉。结果可能不是监管更清楚，而是边界更僵、争议更多、法院角色更重。

7. **AI 的长期价值捕获可能是“杠铃”：一端是能源与算力，另一端是分发与终端入口，中间的 foundation model layer 反而最拥挤。** foundation model（基础模型，训练 LLM 的底层模型公司或模型层）当然重要，但它资本开支巨大、迭代快、竞争强、差异化可能被开源和平台压缩。真正长期留住利润的，可能是 compute/energy（算力与能源，训练和推理所需的 GPU、电力、数据中心等资源）和 distribution（分发，即谁掌握用户入口、身份层、设备、企业工作流和支付接口）。

8. **长端美债收益率上行不能直接等同于“市场觉得 Fed 要加息”。** 利率要拆成 expected short rate（预期短端利率，即市场对未来政策利率路径的预期）和 term premium（期限溢价，即投资者持有长期债券而非不断滚动短债所要求的额外补偿）。Gordon Liao 的宏观拆解是：30 年期收益率上行更像是 term premium 上升，反映财政供给、通胀可信度、外国需求和长久期买家结构变化，而不是单纯的 Fed 政策利率预期。

9. **稳定币正在成为美国短端国债需求的一部分，但它不能自动解决长端久期问题。** GENIUS Act（Guiding and Establishing National Innovation for U.S. Stablecoins Act，美国稳定币监管法案，在这期里相关之处是要求稳定币储备以高流动性安全资产为主）使稳定币发行人天然偏好 T-bills（Treasury bills，美国短期国库券）和 reverse repo（逆回购，短期抵押融资交易）。这会增强短端美债需求，但不会直接吸收 10 年、30 年的 long duration（长久期利率风险）。所以稳定币影响的是美元融资结构，不是财政问题的万能解法。

10. **整期最底层的思想是：当钱变成可编程对象，价值不只属于发行资产的人，而属于控制资金状态、分发入口和流动路径的人。** 交易平台争夺 float，稳定币发行人争夺分发，AI agent 争夺最优路径，监管争夺分类权，财政部争夺期限结构。所有这些看似分散的话题，其实都在围绕同一个问题：一笔钱在什么时候、以什么形式、通过哪条轨道、为谁产生收益？

---

## 一、Hyperliquid 事件的本质：链上交易所开始拿回 float 的经济权

这期从 Coinbase（美国合规加密交易与基础设施公司，在这里承担 Hyperliquid USDC treasury deployer 的角色）、Circle（USDC 发行方，在这里提供 USDC、技术部署和更广泛稳定币基础设施）与 Hyperliquid 的整合开始。公开信息与播客内容基本一致：Coinbase 官方确认自己将成为 Hyperliquid 上 USDC 的 official treasury deployer，并且 Native Markets（此前围绕 Hyperliquid 原生稳定币 USDH 的团队/项目）同意给予 Coinbase 购买 USDH brand assets 的权利；USDH 用户可在迁移期内无手续费兑换为 USDC 或法币。[Coinbase 官方博客][coinbase-hyperliquid]

播客里反复提到的数字是：约 50 亿美元 USDC、接近 4% 的收益率、每年接近 2 亿美元 reserve revenue（储备收益，即稳定币储备投资短期安全资产产生的利息收入），其中 90% 回流 Hyperliquid，用于生态增长、HYPE 回购或 assistance fund（援助基金/生态支持基金）。这组经济条款主要来自播客和市场报道，Coinbase 官方博客确认的是结构性安排，不逐项披露完整商业条款。因此这里要区分：**结构已可外部核验，具体 90% 收益分成以播客和报道为依据。**

Chris Perkins 的洞察是这部分的核心。他没有把这件事看成“USDC 打败 USDH”，而是把它看成交易所商业模式回到传统金融常识：任何交易所，真正大的收入池不只有 ticket fees（交易手续费），还有 NIM。传统金融里，客户把现金或现金等价物交给经纪商、交易所、清算所作为保证金，资金会被投资到短期安全资产里，产生利息。清算体系、平台、经纪商、客户再按规则分配这部分收益。成熟交易所从来不只是撮合交易，它还在管理和货币化客户资金沉淀。

crypto 很长时间里忽视了这一点。许多链上应用拼命拉交易量、发代币激励、压手续费，却把用户资金沉淀后产生的收益留给稳定币发行人、外部资产管理方或其他中间层。Chris 的判断很直接：以后所有能“trap TVL”的地方——DEX（Decentralized Exchange，去中心化交易所，在这里指链上交易平台）、perp venue（perpetual futures venue，永续合约交易场所）、prediction market（预测市场）、借贷协议、钱包、支付应用——都会开始货币化 float。因为 float 不是副产品，而是金融平台天然的利润池。

这点非常值得记住。判断一个链上交易平台，不应只看交易量和手续费率，还要看四件事：它能不能控制用户抵押资产；它能不能影响 quote asset；它能不能拿到 reserve revenue；它能不能把这部分收益反哺代币、生态或平台股权。如果答案是肯定的，它就从“应用”变成了更接近“金融市场基础设施”的东西。

对 Hyperliquid 来说，USDC 的进入解决了两个问题。第一是收入问题：float 收益回流协议，而不是完全留在稳定币发行人那里。第二是市场结构问题：USDC 是机构更容易接受的 institutional-grade collateral（机构级抵押品，即流动性、透明度和合规属性更适合机构使用的抵押资产）。Gordon Liao 从 Circle 的角度强调，Hyperliquid 已经是链上主导 perp 平台之一，平台规模越大，就越需要能被中心化交易所、链上 DEX、做市商、套利者和机构共同接受的抵押资产。

他用 liquidity supernova（流动性超新星，在这期里指一个核心抵押资产进入主导交易场所后向周围生态辐射流动性）来形容这件事。这个说法不是夸张修辞，而是市场结构判断：如果一个 dominant onchain perp（主导链上永续合约市场）采用某种抵押资产，那么围绕该市场做市、套利、保证金管理、跨平台转移的所有参与者都会提高该资产的使用频率。USDC 不只是被 Hyperliquid 使用，它会通过 Hyperliquid 扩散到周围的链上和中心化交易网络。

这也是 Circle 和 Coinbase 的战略胜利。Ram Ahluwalia 的说法是，Coinbase 和 Circle 用这一步“neutralize an emerging competitor”（中和一个新兴竞争者），并把自己安装在 Hyperliquid 新金融基础设施的关键点上。这里的竞争者不只是 USDH 这个稳定币，而是 Hyperliquid 作为去中心化交易主场未来可能自建的资金、抵押品和结算体系。Coinbase 提前进入 treasury deployment，Circle 增强 USDC ubiquity（普遍可用性/分发程度），两者都在抢“资金流的默认路径”。

但这也带来一个 crypto native 用户不会轻易接受的 trade-off（权衡）：USDC 的合规性、可冻结性和中心化控制，正是机构喜欢它的原因，也正是部分链上用户担心它的原因。ZachXBT 提到的 ruggability（这里不是传统 rug pull，而是指中心化发行人或合规接口可能冻结、限制或改变资产可用性的风险）不会因为 USDC 取得更大分发而消失。恰恰相反，USDC 越进入核心抵押品层，这个矛盾越重要。

所以 Hyperliquid 事件的最终含义不是“USDC 好还是 USDH 好”，而是：**链上交易场所开始理解自己不是流量应用，而是能控制抵押品、结算资产和 float 的金融平台。**

---

## 二、稳定币不是支付工具，而是美元的可编程状态

Austin Campbell 提出一个很重要的观察：在美国金融体系里，钱是被分割的。你用来买咖啡的钱，通常不是你用来结算衍生品的钱；银行卡、银行存款、经纪账户现金、清算保证金、货币市场基金份额，在法律、技术和操作上都属于不同系统。

USDC 的特别之处，是它开始把这些被分割的美元功能重新组合到同一类可编程资产里。Gordon 的说法是，稳定币可以同时是支付媒介、价值储存、计价单位，也可以是资本流动和抵押品流动的工具。换句话说，稳定币不是“数字版银行存款”这么简单，它更像一种能在不同市场功能之间切换的美元对象。

Circle 的 Q1 2026 业绩披露能帮助理解这个规模感：Circle 官方报告显示，USDC 在 Q1 2026 期末流通量为 770 亿美元，同比增长 28%；Q1 2026 USDC onchain transaction volume（链上交易量）达到 21.5 万亿美元，同比增长 263%；总收入和储备收入为 6.94 亿美元。[Circle Q1 2026 Results][circle-q1] 这些数字不等同于真实经济支付量，因为链上交易量可能包含大量交易、清算、搬砖、跨合约流转和重复周转；但它说明 USDC 已经不只是“用户之间转钱”的工具，而是链上金融系统的高频结算和流动性组件。

这对理解稳定币估值很重要。稳定币的价值不只来自发行规模，也来自它在哪些场景成为默认状态：

- 如果它是 quote asset，它控制交易价格表达方式；
- 如果它是 collateral asset，它控制杠杆和风险管理基础；
- 如果它是 settlement asset，它控制最终交割；
- 如果它能跨链，它控制资金迁移；
- 如果它能进入 AI agent 支付，它控制机器经济的微型结算路径。

因此，稳定币竞争不是单纯比“谁的储备更安全”或“谁的市值更大”。更深层的问题是：谁能成为最多金融动作的默认中间态？USDT（Tether 发行的美元稳定币，全球流动性和离岸交易场景中占比很大）有强大的全球分发和交易场景；USDC 有合规、机构接口和 Coinbase/Circle 生态。Hyperliquid 这类事件的意义，在于它会把稳定币竞争从“持有规模”推向“市场结构嵌入程度”。

---

## 三、AI agent 会把金融系统变成路径优化问题

这期真正把 AI 和金融连起来的，不是 OpenAI 诉讼，而是 agentic commerce。

Circle 官方在 2026 年 5 月发布 Circle Agent Stack（一组面向 AI agent 的开发和金融基础设施工具，包括 Agent Wallets、Agent Marketplace 和 Nanopayments 等），称其目标是让 agent 成为 autonomous economic actors（自主经济主体），能持有资产、发现服务并用 USDC 在支持的区块链和支付协议上程序化交易。[Circle Agent Stack][circle-agent-stack] Arc（Circle 推出的 stablecoin-native Layer-1 blockchain，在这期语境里被称为 economic OS，即经济操作系统）官网也把自己定位为支持企业级、稳定币原生价值转移、确定性结算、合规隐私和全球流动性的 Layer-1，并特别列出 agentic economic activity（代理式经济活动）作为用例。[Arc 官网][arc-official]

Nanopayments（纳米支付，在这里指 AI agent 为 API、算力、数据、存储等服务发起的超小额、高频支付）是这个方向里最具体的产品形态。Circle 的技术说明里提到，Nanopayments 试图支持低至 0.000001 美元的近乎 gas-free USDC payment，并通过 offchain verification 与 batch settlement（链下验证、批量链上结算）让高频小额支付在经济上可行。[Circle Nanopayments][circle-nano]

Gordon 的观点是，未来大量交易会从 human-mediated transactions（人类中介交易，即人发起、确认和授权付款）转向 machine-to-machine 或 machine-initiated payments（机器对机器/机器发起付款）。这需要新的金融基础设施：agent 要能发现其他 agent，要能调用服务，要能支付一小段数据、一段推理、一次 API 调用、一笔存储、一条路由。传统支付系统为人设计，不是为每秒数千次极小额机器交易设计。

但 Austin 的反驳更关键：这不意味着 agentic payment 一定全部走 blockchain rails（区块链支付轨道，即链上稳定币和智能合约结算路径）。agent 没有意识形态。它不会因为“去中心化更纯粹”就选择链上，也不会因为“银行更传统”就选择银行。它只会问：

- 哪条路径成功率最高？
- 哪条路径最终成本最低？
- 哪条路径到账最快？
- 收款方能收什么？
- 这笔金额是否太小，传统卡费是否吞噬价值？
- 是否需要退款、争议处理、身份验证或合规记录？
- 资金现在处于什么法律包装里？

这会让 agent 成为金融系统中最无情的套利者。人类会因为习惯、品牌、界面、懒惰或信任留在一个金融产品里；agent 不会。它会不断比较 stablecoin、credit card（信用卡支付轨道）、ACH（Automated Clearing House，美国银行间电子转账系统）、bank deposit（银行存款）、tokenized money market fund（代币化货币市场基金）之间的综合成本。

所以，agentic commerce 的赢家不是“链上阵营”或“链下阵营”，而是 Austin 所说的 transformers（转换器，即能把同一笔钱在不同法律包装、支付轨道和收益状态之间切换的基础设施）。这类玩家的价值在于把复杂性藏在底层，让 agent 看到的只是“支付成功、成本最低、收益最大、合规可控”。

这点对产品判断很实用：不要只问某个支付 rails 是否先进，要问它能不能跨 rails 路由；不要只问某个资产收益率是否高，要问它能不能在需要支付时瞬间变成对方能收的东西。

---

## 四、money market fund 不会简单赢过 stablecoin；赢的是状态转换层

Chris 提出的问题很朴素，也最接近商业本质：如果 agent 真的会超优化，为什么它要持有不付息的 stablecoin，而不是持有付息的 money market fund？如果底层风险看起来接近，一个给我收益，一个把收益给发行人，我为什么选后者？

这个问题打到了稳定币商业模式的核心。稳定币发行人的收入，很大部分来自储备资产收益。只要利率仍然可观，用户就会问：为什么我的钱产生的利息不是我的？如果 agent 替我管理资金，它大概率也会问同一个问题，而且问得更频繁、更机械、更不讲情面。

Austin 的回答是：美国法律结构把 payment product（支付产品，用于付款、转账、结算）和 investment product（投资产品，用于收益、证券权益或资产管理）分开了。货币市场基金份额通常是证券；用证券直接支付现实商品和服务，会遇到收款资格、KYC/AML、证券转让、结算周期、税务记录等复杂问题。稳定币则更接近支付和结算工具。这种分割让“钱静止时”和“钱运动时”自然对应不同包装。

Gordon 进一步给出 Circle 的产品答案：Circle 不只有 USDC，也有 USYC（Circle 相关的 tokenized money market fund，在官网表述中是面向符合条件投资者、提供链上收益型抵押品和近实时 USDC 赎回能力的代币化货币市场基金；官网同时标注不面向美国用户）。Circle 官网对 USYC 的描述很直接：它提供短期美国国债相关收益敞口，支持 24/7 access（全天候访问）、near-instant redemptions into USDC（近实时赎回为 USDC）、yield-bearing collateral（收益型抵押品）和 USYC/USDC 的 API 连接。[USYC 官方页面][circle-usyc]

这说明 Circle 并不想在“stablecoin vs money market fund”里只押一边。它想控制两者之间的切换：钱静止时以 USYC 形式获取收益，钱需要支付、交易或结算时转成 USDC。这个产品组合正好印证这期的核心判断：未来的钱不是一个静态余额，而是一台状态机。

Gordon 用一个现实类比提醒，不要过度推演到“所有钱都会自动追逐最高收益”。世界上仍有大量 physical cash（实体现金）和 non-interest-bearing deposit accounts（无息存款账户）。原因不是人们不懂收益，而是支付便利性、法律属性、即时可用性、接收方资格和操作摩擦本身有价值。储蓄账户和活期账户可以在同一家银行并存；USDC 和 USYC 也可能在同一个链上金融体系里并存。

因此，money market fund 不会简单“赢过” stablecoin。更准确的判断是：

**money market fund 是收益状态，stablecoin 是支付/结算/抵押状态。真正值钱的是状态转换。**

这也是为什么 Fidelity、JPMorgan、Coinbase、Circle 这类拥有多种金融接口的机构值得关注。它们的竞争不是单点收益率竞争，而是能否把银行存款、货币市场基金、稳定币、银行卡、经纪账户、链上钱包和机构结算接成一个无感资金栈。

---

## 五、CLARITY Act 的 yield 妥协：旧资产负债表金融与新活动金融的分界

CLARITY Act 的监管讨论看似枯燥，其实是整期里最能决定产品形态的部分。Reuters 对参议院版 CLARITY Act 的解释是：该法案最有争议的部分之一，是 crypto exchanges 和其他 crypto players 能否对美元稳定币支付 rewards。文本禁止对 idle balances（闲置稳定币余额）支付类似银行存款的奖励，但允许与 transaction-based activity（基于交易活动）相关的奖励；SEC（Securities and Exchange Commission，美国证券交易委员会）、CFTC（Commodity Futures Trading Commission，美国商品期货交易委员会）和 Treasury（美国财政部）将共同制定执行规则。[Reuters CLARITY explainer][reuters-clarity]

播客转录里把妥协者识别为 Tillis 和 Brooks；结合公开报道，更准确应是 Senator Thom Tillis 和 Senator Angela Alsobrooks。这个细节重要，因为它说明这是一个两党谈判结果，而不只是单方行业口径。

Gordon 对这个妥协的解释最有信息量。他说，从经济学角度看，货币有多重功能：settlement instrument（结算工具）、store of value（价值储藏）、unit of account（计价单位）。禁止 strictly passive yield（严格被动收益，即仅因为持有稳定币而获得类似利息的收益），等于把稳定币的“价值储藏收益”功能与“支付/结算”功能切开；允许 activity-based rewards（基于活动的奖励，即与交易、使用、支付、流动性提供等具体行为挂钩的奖励），则承认金融中介正在从资产负债表驱动转向活动驱动。

传统银行监管为什么围绕资产负债表？因为银行吸收存款、发放贷款、承担期限错配和信用风险，所以监管关注 capital requirements（资本要求）、stress testing（压力测试）、liquidity coverage（流动性覆盖）、资产质量和负债稳定性。银行越大，监管越重，因为风险集中在资产负债表上。

DeFi（Decentralized Finance，去中心化金融，在这期里指链上借贷、交易、清算、抵押品管理等金融活动）和 agentic finance（代理式金融，即由 AI agent 或智能合约触发、路由、执行的金融活动）则不一定以“扩大资产负债表”为核心。很多价值来自交易撮合、抵押品转移、智能合约执行、支付路由、清算、链上身份、风险检查、收益切换。这些都是 activities，而不是传统意义上的银行资产。

所以这个妥协本质上是在说：稳定币不能变成未经银行监管的存款替代品，但围绕稳定币使用行为产生的激励可以存在。问题是，这条线会很难画。Ram 的“duck test”很准确：如果一个 reward 看起来像利息、叫起来像利息、用户也把它当利息，法院或监管机构可能最后仍然认为它就是 interest（利息）。

Chris 提到 post-Chevron deference，这让问题更复杂。美国最高法院在 Loper Bright 案中推翻 Chevron deference 后，法院不再因为法律模糊就自动尊重监管机构的合理解释；Wilson Sonsini 的法律分析也指出，Loper Bright 要求法院独立解释法律，而不是机械地把解释权交给机构。[Loper Bright / post-Chevron][loper-bright]

这会直接影响 crypto 立法。过去国会可以写一个原则：“监管机构自行定义何为 activity-based rewards。”现在这种模糊授权更容易被挑战。于是国会必须写得更具体，监管机构制定细则也更容易被起诉。结果可能是法律更长、更硬、更僵，创新项目更容易钻边界，法院更频繁成为最终产品经理。

Austin 还指出银行业在 stablecoin yield 上的战斗可能从一开始就有局限。因为只要 tokenized money market fund 合法存在，用户总能通过证券包装拿到收益。要彻底堵住收益型现金管理产品，就不是改 stablecoin 条款，而是要重写 Investment Company Act of 1940（1940 年投资公司法，美国规范共同基金、货币市场基金等投资公司的基础法律）。现实上，国会很难也未必愿意这么做。

所以监管上的真实结论不是“稳定币收益被允许”或“被禁止”这么简单，而是：

**美国会继续按产品包装监管金融功能，但 AI agent 和 tokenization 会不断把这些包装拆开、重组、跨越。赢家是能在旧法律分类中设计新状态转换的人。**

---

## 六、OpenAI 诉讼的旁线价值：foundation/lab 结构会被重新审视

OpenAI 与 Elon Musk 的诉讼在这期里看似是科技圈新闻，但它与 crypto 的联系在组织结构上。

公开报道与播客内容一致：2026 年 5 月，陪审团基于 statute of limitations（诉讼时效）支持 OpenAI、Sam Altman 和 Greg Brockman，认为 Musk 的相关诉求超过时效；CBS 报道称陪审团是 advisory role（咨询性角色），法官接受该结论并驳回诉求；Musk 表示会继续上诉。[CBS News][cbs-openai] Reuters 也报道，OpenAI 律师称 Musk 的诉讼超过三年诉讼时效，分析师认为该裁决移除了 OpenAI 潜在 IPO 的一个重要阻碍。[Reuters OpenAI][reuters-openai]

关键在于：这不是对实体问题的裁决。陪审团并没有真正回答 OpenAI 是否违背 charitable trust（慈善信托，在这里指非营利组织原始使命及资产使用约束）、是否 unjust enrichment（不当得利）、是否背离“benefit humanity”（造福人类）的原始承诺。这些问题没有被完全审判，只是被时效问题挡住。

Chris 把它连接到 crypto，非常有洞察。过去几年，许多 crypto protocol（加密协议）为了应对监管和治理压力，采用 foundation + lab 结构：foundation（基金会，通常承担生态拨款、公共物品支持、治理协调等非营利或准非营利职能）在一边，lab（开发公司，负责产品开发、商业合作、工程执行和部分价值捕获）在另一边。这样设计有合理性：它能表达公共物品使命，也能隔离部分监管风险。

但问题是，等协议变大、代币有价值、治理权和商业收益集中后，外部会越来越难判断：谁真正控制协议？谁对社区负责？基金会的钱和 lab 的商业利益如何区分？公共使命是否只是早期合法性叙事？

OpenAI 案即便短期是 nothing burger（无实质裁决事件），长期也可能让市场和法院重新审视这类结构。一个以非营利使命建立公共合法性的组织，在成为极高估值商业平台后，能否继续享有原来的制度叙事？这个问题对 OpenAI 成立，对 crypto foundation 也成立。

Ram 在这部分有很多强烈的个人判断，其中部分属于主观评价而非本期最有价值的洞察。我认为应当剥离掉情绪，只保留可迁移的判断：**当一个系统的合法性来自公共使命，而经济价值最终由少数商业主体捕获时，组织结构会成为未来争议中心。**

这对于判断 crypto 项目很实用。不要只读它的 whitepaper（白皮书）或 foundation mission statement（基金会使命陈述），还要问：

- token value capture（代币价值捕获）发生在哪里？
- revenue share（收入分配）给谁？
- foundation 是否真正独立？
- lab 是否实际控制 roadmap（路线图）？
- governance vote（治理投票）是否能改变核心商业安排？
- 生态公共物品与私人股东收益是否边界清楚？

Hyperliquid、USDC、OpenAI、crypto foundations，其实都在提示同一件事：**控制权结构比表面叙事更重要。**

---

## 七、AI 价值捕获的杠铃：不要把“模型最强”自动等同于“利润最大”

OpenAI 诉讼之后，主持人把问题推进到更大的 AI 投资判断：如果 foundation model layer 很值钱，OpenAI 案当然很关键；但如果长期价值主要流向 distribution，那么这场诉讼可能只是围绕一个被高估利润池的争斗。

Ram 的判断非常锋利：LLM layer（Large Language Model layer，大语言模型层，即 OpenAI、Anthropic、Meta 等训练和提供通用模型的底层模型层）可能价值捕获有限。原因不是模型不重要，而是这个层级资本开支极高、竞争极强、迭代极快。模型公司投入几十亿美元训练模型，又把越来越强的能力低价甚至免费提供给用户，社会收益很大，但商业利润未必最终留在模型公司。

这类似一种 public good（公共品，在这里指用户广泛受益但提供方未必能充分收费的技术基础设施）。如果 open source models（开源模型）不断追近闭源模型，如果企业客户可以在多个模型之间切换，如果云厂商和终端平台掌握分发，那么模型层的议价能力会被压缩。

Chris 补出“barbell”（杠铃结构，即两端价值高、中间被挤压）的另一端：能源与算力。AI 不只是算法竞争，也是能源、电力、GPU、数据中心、散热、供应链和资本成本竞争。谁能拿到更便宜、更稳定、更大规模的 compute/energy，谁就在底层有不对称优势。这也是为什么他会提 Elon Musk 的潜在优势：不一定是模型一定最好，而是他在硬件、工程、能源和空间基础设施上的能力可能构成底层杠杆。

另一端是 distribution。Apple（苹果，在这里作为终端、身份、隐私和 App Store 式分发能力的代表）、Microsoft（微软，在这里作为云、企业软件和 OpenAI 商业协议的代表）、hyperscalers（超大规模云厂商，如 AWS、Azure、Google Cloud）以及 Accenture 这类 AI enablement service providers（AI 实施和咨询服务商）都可能在分发层拿到更多经济权。

这与 Hyperliquid/USDC 的讨论其实是同一逻辑。谁拥有用户、工作流、抵押品、结算入口、资金路由，谁就能抽 toll（过路费）。技术本身重要，但价值捕获经常发生在“技术进入现实经济的接口处”。

对投资和创业判断来说，这个框架比“谁模型 benchmark 最高”更稳。应该问：

- 谁控制用户入口？
- 谁控制身份与权限？
- 谁控制企业工作流？
- 谁控制支付和结算？
- 谁控制算力与能源供给？
- 谁能在模型之间切换而不丢失用户关系？

如果答案不是模型公司，而是终端平台、云厂商、企业软件或金融基础设施，那么 foundation model layer 的估值就必须经受更严格检验。

---

## 八、债券市场部分：不要把长端利率当成单一数字

宏观部分最值得保留的是 Gordon 的利率拆解。转录里讨论 Kevin Warsh（前 Fed 官员，现任 Fed Chair；播客中讨论其确认后债券市场反应）确认后，30 年美债收益率突破 5%，市场从“降息叙事”转向“可能加息”。播客后最新公开报道显示，Warsh 主持的首次 FOMC（Federal Open Market Committee，美国联邦公开市场委员会，负责制定美国货币政策）会议在 2026 年 6 月 17 日维持利率在 3.5%–3.75%，但释放年内可能加息的信号；Guardian 报道称这次会议也是 Warsh 上任后的第一次会议，声明强调通胀仍高于 2% 目标。[Guardian Fed / Warsh][guardian-warsh]

但 Gordon 的重点不是“Warsh 鹰派还是鸽派”，而是不要把利率看成一个数字。长期利率大致可以拆成两部分：

第一，expected short rate，即市场预期未来短端政策利率平均会是多少。这个部分更直接反映 Fed 政策路径。

第二，term premium，即投资者愿意持有长期债券而非持续滚动短债所要求的额外补偿。这个部分反映期限风险、财政供给、通胀不确定性、债券买家结构、央行资产负债表、外国需求等因素。

旧叙事容易把 30 年期收益率上行解读成“市场认为 Fed 要加息”。Gordon 的拆解更精确：长端收益率上行很大程度来自 term premium，而 term premium 本质上是供需和风险补偿。也就是说，市场可能不是在说“短端利率必须更高”，而是在说“我持有长期美国债，需要更多补偿”。

这点可以用官方数据思路验证。San Francisco Fed 的 Treasury Yield Premiums 页面把名义收益率拆成 future short-term interest rate expectations、term premium 和 residual；截至 2026 年 6 月 16 日，其 10 年期分解显示 observed Treasury yield 为 4.49%，average expected overnight rate 为 3.32%，term premium 为 1.18%。[SF Fed Treasury Yield Premiums][sf-fed-premium] 这与 Gordon 提到的 ACM model（Adrian-Crump-Moench 模型，纽约联储常用的期限溢价模型）数值不一定完全一致，因为不同模型、期限和日期会得出不同估计；重点不是精确数值，而是**必须拆分利率来源**。

term premium 上升背后，有几类力量：

第一是 fiscal expansion（财政扩张）。美国政府持续发债，供给增加，市场吸收长期久期需要更高补偿。

第二是 inflation credibility（通胀可信度）。如果投资者担心财政和货币政策无法长期控制通胀，长期债券需要更高风险溢价。

第三是 foreign demand（外国需求）。过去外国官方和私人买家是美债重要需求来源；地缘政治、储备多元化、汇率对冲成本和本国资金需求变化，都会改变其对长端美债的偏好。

第四是 Fed balance sheet（美联储资产负债表）。如果 Fed 缩表或减少长债持有，过去压低 term premium 的大买家力量减弱。

第五是 long-duration buyer structure（长久期买家结构）。30 年期美债的买家通常与短债买家不同，包括保险公司、养老金、外国官方机构和某些资产管理策略。如果保险公司和养老金需求变化，长端利率压力不一定能由短端买家抵消。

所以对交易和宏观判断来说，不能只盯“加息/降息”。同样是 30 年期收益率上升，可能意味着短端政策预期上移，也可能意味着财政风险上升，也可能意味着外国买家减少，也可能是长端久期供应没人愿意接。不同原因对应完全不同的资产影响。

---

## 九、稳定币与美国国债：它会增强短端需求，但不是长端救星

Gordon 把稳定币拉进美债期限结构讨论，是这期很有信息增量的一点。他说，stablecoin as marginal buyer of Treasury（稳定币作为美国国债边际买家）这个叙事比很多人想象中更有内容。原因不是稳定币会买所有期限的美债，而是稳定币储备天然偏短久期。

GENIUS Act 框架下，稳定币储备可包括 U.S. currency、银行活期存款、剩余期限 93 天以内的 Treasury bills/notes/bonds、隔夜 repo 和 reverse repo、政府货币市场基金等高流动性资产；Paul Hastings 的法规梳理明确列出了这些储备资产类别，并强调储备不得与发行人运营资金混同。[GENIUS Act reserves][genius-reserves]

这意味着稳定币发行人更像短端安全资产买家，而不是 30 年债买家。它们需要高度流动、低久期、低价格波动的资产，以便满足赎回。US Treasury（美国财政部）相关资料也指出，money markets 可能继续成为 T-bills 需求来源，stablecoins 是 emerging demand area（新兴需求领域）。[TBAC 2026 Treasury demand][tbac-stablecoins]

这会产生两个后果。

第一，稳定币扩张会为短端 T-bills 和 repo 市场提供结构性需求。美国财政部如果能在短端发行更多债，部分融资压力可以被稳定币和货币市场基金吸收。

第二，这不等于长端压力消失。短端买家不自然承担 10 年或 30 年 duration risk（久期风险，即债券价格对利率变化的敏感度）。如果真正的问题是 long-end supply（长端供给）和 long-duration demand（长久期需求）不匹配，那么稳定币只能在边际上改善财政部的期限选择，不能直接消化长债。

这也是 Austin 的补充：不能只问“谁买美债”，还要问“谁买哪一段期限”。stablecoin 买 T-bills；money market funds 买短端；保险公司和养老金可能买长端；外国官方买家可能减少或转向短端；Fed 资产负债表变化又会改变整个曲线供需。宏观交易需要看期限结构，而不是把 Treasury demand 当成一个总量。

这对 crypto 判断也有反向意义：稳定币越大，越不只是 crypto 市场内部产品。它会成为美元短端融资体系、T-bills 需求、repo 市场和财政部发行策略的一部分。稳定币的监管、储备规则和增长速度，会影响美元流动性结构。

---

## 十、把整期压缩成一个长期判断：金融价值会流向“状态控制者”

这期表面上谈了很多题：Hyperliquid、USDC、OpenAI、AI agent、money market fund、CLARITY Act、post-Chevron、Warsh、term premium、稳定币买美债。它们其实不是散点，而是一条主线的不同侧面：

**未来金融系统的核心竞争，不是单个资产，而是资产状态、分发入口和资金流动路径的控制权。**

Hyperliquid 要拿回用户保证金和稳定币余额产生的 NIM。Circle 要让 USDC 成为支付、抵押、结算、跨链和 agentic commerce 的默认美元状态。Coinbase 要嵌入去中心化交易场所的 treasury deployment 层。USYC 说明 money market fund 和 stablecoin 可以成为同一笔钱的收益状态与支付状态。CLARITY Act 试图区分被动收益与活动奖励，本质是在旧法律包装里定义新金融动作。AI agent 会不断把资金从低效状态切换到高效状态。美债市场则告诉我们，稳定币增长会改变短端需求和美元融资结构。

这给我几个可长期复用的判断框架。

第一，看一个 crypto protocol，不只看 fees、volume、MAU 或 TVL。要问：它控制的是交易流，还是资金状态？如果它能控制抵押品、报价资产、结算资产和 float 收益，它的商业模式就比普通应用深得多。

第二，看稳定币，不只看市值。要问它在哪些场景是默认状态：交易报价、保证金、跨链、支付、机构结算、agent 支付、tokenized fund 赎回。稳定币的护城河来自嵌入，而不只是发行。

第三，看 AI，不要把模型能力自动等同于利润池。要问谁拥有用户入口、终端设备、企业工作流、身份层、支付层、能源与算力。foundation model 很重要，但商业价值可能被两端抽走。

第四，看 agentic commerce，不要押“纯链上”或“纯链下”。agent 不关心阵营，只关心最优路径。真正的基础设施是跨系统 router 和 transformer。

第五，看监管，不要只读标题。稳定币、货币市场基金、银行存款、证券、支付工具的差别很多时候不是经济本质差别，而是法律包装差别。AI agent 和 tokenization 会持续攻击这些包装边界。

第六，看利率，不要用“加息/降息”解释一切。长端收益率要拆 expected short rate 和 term premium；term premium 又要拆财政供给、通胀可信度、外国需求、买家结构和 Fed 资产负债表。

最重要的一句话是：

**当钱变成可编程对象，最好的生意不是单纯发行某种钱，而是决定这笔钱在什么时候、以什么形态、通过哪条轨道、为谁产生收益。**

这也是为什么这期值得反复看。它不是在讲一条新闻，而是在讲一个金融系统变化的方向：钱不再只是余额，而是在支付状态、收益状态、抵押状态、结算状态、合规状态之间高速切换的对象。未来的价值，会更多属于那些控制切换的人。

---

## 资料与核验说明

本文以附件中的 Podwise 播客转录稿为第一素材，并对其中关键术语和可能误识别处做了公开核验。主要校正包括：转录中的 “USCC” 按上下文统一为 USDC；“ARK” 校正为 Arc；“reverse ratepulls” 校正为 reverse repos；“Brooks” 在 CLARITY Act yield 妥协语境下校正为 Angela Alsobrooks；“Statue of Limitations” 校正为 statute of limitations。

外部核验资料主要包括：

- [Coinbase and Hyperliquid: Aligning Markets on Hyperliquid to USDC][coinbase-hyperliquid]
- [Circle Reports First Quarter 2026 Results][circle-q1]
- [USYC | Tokenized Money Market Fund | Circle][circle-usyc]
- [Circle Launches AI Infrastructure to Power the Agentic Economy][circle-agent-stack]
- [Arc | The Economic OS | Stablecoin-native L1 blockchain][arc-official]
- [How to Build Agentic Systems for High-Frequency Sub-Cent Transactions | Circle][circle-nano]
- [Reuters: What is in the US Senate’s landmark crypto bill?][reuters-clarity]
- [Wilson Sonsini: “Chevron is overruled”: How Loper Bright Will Change the Regulatory Law Landscape][loper-bright]
- [Paul Hastings: The GENIUS Act — Stablecoin Regulation][genius-reserves]
- [SF Fed: Treasury Yield Premiums][sf-fed-premium]
- [U.S. Treasury / TBAC: Trends in demand for US Treasury securities, Q1 2026][tbac-stablecoins]
- [Reuters: OpenAI defeats Elon Musk’s lawsuit][reuters-openai]
- [CBS News: Jury unanimously dismisses Elon Musk’s lawsuit against OpenAI][cbs-openai]
- [Guardian: Federal Reserve holds rates steady but signals possible hike before year’s end][guardian-warsh]

[coinbase-hyperliquid]: https://www.coinbase.com/en-au/blog/coinbase-and-hyperliquid-aligning-markets-on-hyperliquid-to-usdc
[circle-q1]: https://www.circle.com/pressroom/circle-reports-first-quarter-2026-results
[circle-usyc]: https://www.circle.com/usyc
[circle-agent-stack]: https://www.businesswire.com/news/home/20260511078086/en/Circle-Launches-AI-Infrastructure-to-Power-the-Agentic-Economy
[arc-official]: https://www.arc.io/
[circle-nano]: https://www.circle.com/blog/build-agentic-systems-for-high-frequency-sub-cent-transactions
[reuters-clarity]: https://www.reuters.com/legal/transactional/what-is-us-senates-landmark-crypto-bill-2026-05-12/
[loper-bright]: https://www.wsgr.com/en/insights/chevron-is-overruled-how-loper-bright-will-change-the-regulatory-law-landscape.html
[genius-reserves]: https://www.paulhastings.com/insights/crypto-policy-tracker/the-genius-act-a-comprehensive-guide-to-us-stablecoin-regulation
[sf-fed-premium]: https://www.frbsf.org/research-and-insights/data-and-indicators/treasury-yield-premiums/
[tbac-stablecoins]: https://home.treasury.gov/system/files/221/TBACCharge2Q12026.pdf
[reuters-openai]: https://www.reuters.com/legal/government/elon-musk-loses-lawsuit-against-openai-2026-05-18/
[cbs-openai]: https://www.cbsnews.com/news/musk-openai-lawsuit-dismissed-jury-recommendation/
[guardian-warsh]: https://www.theguardian.com/business/2026/jun/17/federal-reserve-interest-rates
