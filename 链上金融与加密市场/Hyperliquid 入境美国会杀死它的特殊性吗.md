# Hyperliquid 入境美国会杀死它的特殊性吗

1. **Hyperliquid 对传统交易所的威胁，不只是它抢了 crypto derivatives 的交易量，而是它把“市场时间”改写了。** CME Group（Chicago Mercantile Exchange Group，美国主要传统衍生品交易所集团，在这期里代表 incumbent exchanges）和 ICE（Intercontinental Exchange，洲际交易所集团，在这期里同样代表传统交易与清算基础设施）担心 Hyperliquid（一个以 Hyperliquid L1 为底层、以 fully onchain perpetual futures / spot order books 为核心的链上交易系统，在这期里代表 24/7、透明、低摩擦的新型交易场所），表面上是担心监管套利，深层是担心价格发现从传统交易时段迁移到 24/7 链上市场。Chris Perkins 最有价值的判断是：市场风险本来就是连续发生的，传统市场闭市不是金融规律，而是旧支付、清算和人力交易制度留下的历史形态。

2. **“come onshore” 不是简单地从海外搬到美国，而是要回答：Hyperliquid 到底是一个交易所、一个清算系统、一个前端、一段软件，还是一个公共金融协议。** 传统美国 derivatives（衍生品，在这期里主要指 futures、options、swaps、perps 等用于风险转移或投机表达的合约）监管需要可识别的注册实体；DeFi（decentralized finance，去中心化金融，在这期里主要指用智能合约和链上系统执行交易、保证金和清算逻辑的金融系统）则把金融功能拆成代码、用户、验证者、前端、治理和流动性网络。真正难的不是“要不要监管”，而是“监管义务挂在哪里”。

3. **CFTC 的 principles-based regulation 可能是 DeFi 最好的入口，但 Chris 把它最脆弱的一点说穿了：原则可以不变，问题是 “who is thou”。** CFTC（Commodity Futures Trading Commission，美国商品期货交易委员会，负责美国 futures、options、swaps 等市场监管，在这期里是 crypto derivatives 能否合法进入美国的关键监管者）传统上可以对 DCM（Designated Contract Market，指定合约市场，CFTC 监管下可上市 futures / options 的交易所）、DCO（Derivatives Clearing Organization，衍生品清算组织，承担集中清算、净额结算和信用风险转移的机构）、FCM（Futures Commission Merchant，期货佣金商，接受客户期货 / 掉期订单并处理客户资金、保证金或信用的中介）说：你不得操纵市场，你不得偷客户资产，你要维护市场完整性。可如果交易者直接调用协议，“你”是谁？这就是 DeFi 合规的核心断点。

4. **2008 年之后的 central clearing 是成功的历史答案，但不一定是永恒答案。** Lehman Brothers（雷曼兄弟，2008 年危机中的关键失败机构，在这期里作为 OTC derivatives 风险失控的历史参照）之后，G20 Pittsburgh 2009（2009 年二十国集团匹兹堡峰会，在这期里代表危机后 derivatives 改革的起点）要求更多 OTC derivatives（over-the-counter derivatives，场外衍生品，危机前大量合约在双边、不透明结构里交易）报告、集中清算、电子化执行。Walt Lukken 的立场是：这套结构确实 worked。Chris 的补充更关键：当时之所以只能 hyper-centralize，是因为当时没有 blockchain（区块链，在这期里主要指可公开验证交易和状态的分布式账本）这种实时透明技术。旧架构证明了监管目标是对的，但不证明旧工具必须永远保留。

5. **DeFi 是否能机构化，不取决于它有没有更快撮合，而取决于它能不能重建 risk waterfall。** risk waterfall（风险瀑布，衍生品清算和保证金体系中按顺序吸收违约损失的防线安排）是 Chris 全期最值得保留的概念。真正使用 derivatives 的机构，常常不是为了赌博，而是为了 hedge（对冲，用衍生品抵消或转移某个价格风险）。如果一笔 hedge 在最需要发挥保护作用时，因为对手方倒闭、保险基金不足、ADL 或系统强平而消失，这个市场就没有达到机构级。crypto venue 过去常用 ADL（Auto-Deleveraging，自动去杠杆，当系统无法常规吸收亏损时自动削减另一侧盈利或对手头寸的机制），在 Chris 看来是把传统风险瀑布“最后一层”提前拿出来用。

6. **24/7 execution 只是表层，真正要 24/7 的是 collateral、settlement、clearing 和 payment rails。** execution（交易执行，在这期里指下单、撮合、成交）可以全天候，并不意味着 market structure（市场结构，在这期里指交易、清算、结算、保证金、支付、抵押品和风控共同组成的系统）已经全天候。Walt 的提醒是，传统市场不能只把前台交易时间延长，而让后台银行、保证金、抵押品和清算系统仍然停在旧作息里。否则周日夜里能成交，未必能安全补保证金、转抵押品或完成结算。

7. **中介的未来不是“消失”或“永远强制存在”，而是从监管强制入口变成按风险需要选择的服务层。** Walt 已经承认 fully collateralized / pre-funded products（完全抵押 / 预先资金到位产品，在这期里指交易前资金或抵押品已足额准备、主要风险更接近结算风险的产品）不一定需要传统 FCM；但对于 highly leveraged / margined products（高杠杆 / 保证金产品，在这期里指需要持续保证金、信用支持和违约管理的产品），他仍认为 FCM 重要。Chris 更进一步：即便有杠杆，只要参与者是 sophisticated investors（成熟投资者，在这期里指能理解并承担复杂金融风险的用户或机构），中介也应是可购买的服务，而不是被法律强塞的关口。

8. **链上透明度是监管工具，不是反监管理由。** onchain record（链上记录，在这期里指交易、撤单、成交、清算等状态公开可验证的记录）确实能强化 surveillance、detection、investigation（监控、发现、调查）。但 Walt 的限制也成立：透明记录不能自动回答谁能进入市场、谁理解风险、如何做 KYC / AML（Know Your Customer / Anti-Money Laundering，了解客户与反洗钱，在这期里指身份识别、资金来源和非法金融风险控制）、如何处理 OFAC（Office of Foreign Assets Control，美国财政部外国资产控制办公室，执行美国制裁项目）相关制裁问题。链上让监管“看得见”，但制度仍要决定“怎么管”。

9. **Polymarket 与 Hyperliquid 是同构问题：市场创新有效，但 market integrity 不能靠技术叙事豁免。** Polymarket（预测市场平台，在这期里代表链上化、大规模、跨境的 event contracts / prediction markets）和 Kalshi（美国受监管预测市场平台，转录中写作 Calshi，通常拼作 Kalshi）说明 wisdom of crowds（群体智慧，在这期里指大量参与者通过交易事件结果来聚合信息、形成概率价格的机制）确实有效。但 insider trading（内幕交易，在这期里指掌握不当非公开信息的人利用事件合约获利）和 market manipulation（市场操纵，在这期里指通过虚假、欺骗或人为行为扭曲价格）不会因为合约跑在新技术上就变合法。Chris 的原则很简单：操纵 derivatives 一直是非法的，技术换了，原则不变。

10. **这期真正的问题不是“Hyperliquid 会不会被美国监管杀死”，而是美国能不能把监管目标与旧机构形态分开。** 如果美国要求所有新协议都复制 DCM + DCO + FCM 的传统结构，Hyperliquid 的 24/7、直接接入、链上透明、低摩擦可能被削弱；如果美国能把监管目标抽象为可验证结果——不得操纵、不得偷盗、客户资产可保护、对手方风险可隔离、市场异常可治理——那 Hyperliquid 入境美国未必会杀死它的特殊性，反而可能把它从 crypto-native venue 推向更正式的全球金融基础设施。

这期节目表面上在问：Hyperliquid 能不能进入美国监管体系而不失去自己的特殊性。真正的问题更深：当金融市场的一部分从“机构组织出来的市场”转向“协议组织出来的市场”，监管应该保留什么，放弃什么，重写什么。

传统金融的监管结构有一个隐含前提：市场背后一定有一个可以被问责的机构。这个机构能注册，能提交报告，能设合规部门，能被检查，能被罚款，能在客户资产出问题时承担责任。DeFi 打破的不是某一条规则，而是这个问责结构。它把撮合、清算、保证金、资产托管、风控和数据披露这些金融功能拆进代码与链上状态里。监管者面对的就不再是一个清晰的“交易所柜台”，而是一组软件、节点、前端、用户和治理关系。

这就是为什么 Walt Lukken 和 Chris Perkins 的对话有价值。Walt 不是一个不了解金融风险的监管保守派。他是 FIA（Futures Industry Association，期货业协会，代表全球上市和清算衍生品行业的贸易协会）的 President and CEO，也曾在 Lehman crisis 期间担任 CFTC acting chairman。他相信监管不是装饰，而是市场长大之后获得 credibility（可信度，在这期里指机构、商业套保者和用户愿意相信市场规则会被执行）的条件。Chris 也不是只会喊“permissionless”的 crypto 叙事者。他来自 Lehman、Citigroup、FCM 和 derivatives 交易背景，现在又在 digital assets 里工作。他理解传统 risk management 为什么存在，也知道 crypto market 为什么能在旧系统之外快速长出流动性。

所以这期不是“监管 vs 创新”的低质量争论，而是两个都懂 derivatives 的人，在争论同一个问题：2008 年后构建起来的市场安全机制，能否被新技术重新实现，而不是被照搬成旧机构模板。

Chris 开场说 derivatives make the world go round。这句话不能按“衍生品很重要”这种泛泛常识理解。衍生品的真正功能是 risk transfer（风险转移，在这期里指把价格、利率、信用或波动风险从不想承担的人转给愿意承担的人）。一个企业用 oil futures 锁能源成本，一个基金用 options 控制尾部风险，一个做市商用 perps 调整 delta，一个资产管理人用 swaps 管理利率敞口，本质都不是为了“多一个赌场”，而是为了把不想裸露的风险拆出去。

从这个角度看，美国 crypto 市场过去最大的问题之一，不是少了一个更刺激的交易产品，而是少了完整的 crypto derivatives 层。如果没有可用、合规、流动性足够的 derivatives，机构就很难对 crypto exposure 做严肃风险管理。spot market（现货市场，在这期里指直接买卖资产本身的市场）可以让你持有资产，但 derivatives market 才能让你细分风险、转移风险、表达期限结构、做 basis trade、做波动率交易、做组合对冲。没有 derivatives，一个资产类别很难真正进入机构资产负债表。

Hyperliquid 之所以让 CME 和 ICE 紧张，不只是因为它交易量大，而是因为它把一个事实摆到台面上：价格发现越来越可能在传统监管时段之外发生。Hyperliquid 官方资料把自己描述为一个 performant blockchain，HyperCore 包括 fully onchain perpetual futures and spot order books，并且每个 order、cancel、trade、liquidation 都透明发生在链上。也就是说，它不是传统意义上“交易所数据库 + 用户账户 + 内部撮合”的黑箱，而是把交易状态直接放到链上金融系统里。[^hyperliquid-docs]

对传统交易所来说，这种结构的竞争压力有两层。第一层是产品与时间。crypto 是 24/7 asset class（全天候资产类别，在这期里指没有传统周末闭市的资产市场），用户自然希望 derivatives 也 24/7。CME 已经在 2026 年 5 月 29 日上线 24/7 cryptocurrency futures and options，官方公告也说这是为了“bridging the gap between traditional regulated venues and the 24/7 nature of crypto assets”。[^cme-247] 这实际上证明了 Chris 的判断：Hyperliquid 不是凭空制造需求，而是提前满足了市场已经存在的连续风险管理需求。

第二层是监管叙事。传统交易所可以合理地说：offshore venue（离岸交易场所，在这期里指不在美国注册、通常限制美国用户但全球可访问的交易平台）可能存在美国用户 backdoor access（后门进入，在这期里指美国用户绕过限制使用离岸平台）、可能发生 sanctions evasion（制裁规避，在这期里指受制裁个人、实体或地区绕开金融限制）、可能让全球 commodity benchmarks（大宗商品基准价格，在这期里指油、农产品等被商业套保和现货定价引用的重要价格）受到不受监管市场影响。Walt 对这些担忧并没有一概否定。他的判断是，如果价格发现影响 commercial hedgers（商业套保者，在这期里指能源、农业、贸易等实体经济参与者），监管者就不能只事后执法，而应有 pre-event regulatory structure（事前监管结构，在这期里指市场运行前就设定准入、风控、反操纵、客户保护等规则）。

但 Chris 的反问很尖锐：如果你担心 offshore price discovery，你不能只说别人不合规，也要承认自己没有提供 24/7 风险管理。地缘政治事件不会等交易所开门。周五晚上爆发战争，周六发生黑天鹅，周日政策突变，受托人不能跟客户说“我本来想对冲，但市场不开”。fiduciary（受托人，在这期里指有义务为客户利益管理资产与风险的人或机构）的义务不是在交易所方便的时候管理风险，而是在风险发生的时候管理风险。

这就是这期最有价值的第一层洞察：24/7 不是 crypto 用户体验，而是现代风险管理的基础需求。传统市场的开闭市制度，是人、银行、清算系统、支付系统共同形成的历史制度；市场本身没有生物钟。Chris 说 markets do not get tired。过去 liquidity ebb and flow（流动性潮汐式变化）很大程度上是因为人会睡觉、银行会关门、支付系统会停。现在 bots（交易机器人，在这期里指自动化执行交易策略的软件）、agents（智能代理，在这期里指可自动执行更复杂交易或风险管理任务的软件系统）、stablecoins（稳定币，在这期里指链上可转移、通常锚定美元的结算资产）和 tokenized collateral（代币化抵押品，在这期里指把合格抵押品用数字 token 表示并在现代化系统中转移）正在改变这个约束。

Walt 的补充避免了把 24/7 浪漫化。他同意世界在走向 24/7，但他强调：execution 先跑起来，不等于 clearing、settlement、collateral 和 payment rails 已经准备好。FIA 在 tokenisation 报告里也明确把 collateral mobility（抵押品流动性，在这期里指抵押品能否快速、低摩擦地在市场参与者与清算体系中移动）视为 cleared derivatives（集中清算衍生品）行业的重要应用场景，并指出 tokenisation 可以把非现金抵押品转移时间从天缩短到分钟，也可能通过把结算系统与传统银行支付时间解耦来支持 extended trading hours / 24/7 trading。[^fia-tokenisation]

这对实际交易判断很重要：不要把“平台 24/7 能成交”误认为“系统 24/7 能安全履约”。一个严肃的 24/7 market 至少需要四件事同时成立：第一，交易可以连续执行；第二，保证金可以连续补充；第三，抵押品可以连续转移并被清算系统认可；第四，出现违约时，损失吸收机制能连续运行。否则，24/7 只是前端开放，后台风险仍然按银行营业时间运行。这时周末交易越活跃，反而可能越危险。

这也是为什么 Project Agorá（BIS Innovation Hub 与多国央行、IIF 和金融机构合作的批发跨境支付 tokenisation 项目，在这期里作为传统金融支付基础设施现代化的代表）会出现在 Walt 的讨论里。Project Agorá 的官方说明不是 crypto 交易所叙事，而是把 tokenised commercial bank deposits（代币化商业银行存款）与 tokenised central bank reserves（代币化央行准备金）放在共享可编程平台上，探索 atomic settlement（原子结算，在这期里指多方交割要么全部完成、要么全部不发生）和可能的 around-the-clock wholesale cross-border settlement。[^bis-agora] 这说明传统金融并不是不知道 24/7 的方向，而是更在意如何在不破坏法律确定性、结算最终性、AML / CFT 和隐私要求的情况下推进。

所以，Chris 与 Walt 的分歧不是“要不要 24/7”，而是速度与完整性的优先级。Chris 看见的是新技术已经能做，传统机构应被竞争逼着补课；Walt 看见的是商业套保者不能因为市场抢跑而在周日夜里被 illiquid market（非流动市场，在这期里指报价薄、深度浅、冲击成本大的市场）打爆。两边合起来，构成一个更准确的判断：24/7 是方向，但真正的 24/7 是 post-trade infrastructure（交易后基础设施，在这期里指成交之后的清算、结算、保证金、抵押品和支付系统）现代化，而不是只延长交易界面时间。

接下来才是 come onshore 的问题。

节目里实际出现了三条路径。第一，Hyperliquid 继续 offshore，严格排除 U.S. persons（美国人士，在这期里指受美国法律管辖的用户或实体）。这保留现有速度、全球流动性和产品形态，但会一直承受监管者对 backdoor access、价格发现外溢、制裁和操纵的质疑。第二，Hyperliquid 或某个美国版本进入美国，注册相应实体，获得传统牌照。Chris 说，美国路径大体需要 DCM、DCO / CCP（Central Counterparty，中央对手方，在交易双方之间承担买方的卖方、卖方的买方角色以集中管理违约风险）和 FCM。CFTC 官方定义中，DCM 是可上市 futures 或 options 的交易所，DCO 则通过 novation、settlement / netting 或其他 clearing services 来替代或转移参与者之间的信用风险。[^cftc-dcm][^cftc-dco] 第三，Hyperliquid 进一步去中心化，把自己定位成 tech layer（技术层，在这期里指用户可直接接入的软件或协议基础设施，而非传统交易所实体），让用户通过互联网访问协议并表达风险观点。

第三条路最有想象力，也最难。Chris 的观点是 technology is technology。你可以监管建立技术的实体，但如果技术真的去中心化，只监管“技术本身”会很困难；真正该监管的是使用技术的人和具体行为。如果某个用户操纵市场、欺诈、盗取客户资产、洗钱，就处罚这个人或这类行为。这个观点如果脱离 derivatives 语境，容易听起来像 crypto 圈常见口号；但放在这期里，它不是“不要监管”，而是“把监管对象从机构身份转向市场行为”。

Walt 并没有完全拒绝。他反复强调 CFTC 的优势是 principles-based / outcomes-based regulation（基于原则 / 结果的监管，在这期里指监管者重点规定必须实现的结果，而不一定规定唯一机构形态）。CFTC 可以说：不得操纵市场，不得偷客户资产，必须维护 financial integrity（金融完整性，在这期里指交易、清算、客户资产、保证金、违约处理和市场规则共同维持可信运转）。这比只承认固定金融机构形态更适合技术创新。Michael S. Selig（CFTC 主席；CFTC 官方资料显示他于 2025 年 12 月 22 日宣誓就任第 16 任主席）也有 crypto 与 derivatives 监管背景，官方履历提到他曾任 SEC Crypto Task Force Chief Counsel，并参与 SEC / CFTC 监管协调和新兴技术规则现代化。[^cftc-selig]

但 Chris 把这个框架最难的一点说出来了：who is thou？监管原则可以写得很优雅：“你不得操纵，你不得偷盗，你要维护市场完整性。”在传统市场里，“你”很好识别：执行交易的是 DCM，清算的是 DCO，接客户的是 FCM。可在 DeFi 里，真正交易的是调用软件的个人或机构；保证金由智能合约执行；订单簿和清算状态在链上；前端可能只是访问入口；协议治理可能分散在 token holders 中；验证者可能只维护网络共识。监管者要问责，不能只问“原则是什么”，还必须问“义务落在哪个控制点上”。

这就是 DeFi 合规的核心矛盾：金融功能还在，但法律人格不一定在原来的位置。监管者熟悉的是 entity-based accountability（基于实体的问责，在这期里指把义务加在注册交易所、清算所、中介等机构上）；DeFi 推出来的是 function / behavior / control-based accountability（基于功能、行为或控制权的问责，在这期里指谁控制风险点、谁做出市场行为、谁能改变规则，就对相应部分负责）。未来真正成熟的规则，很可能不是简单地说“DeFi 不用管”，也不是说“所有协议都必须变交易所”，而是把不同控制点拆开：谁控制前端，谁控制参数，谁保管客户资产，谁能暂停合约，谁收取费用，谁负责 market surveillance，谁是操纵者本人。

CLARITY Act（Digital Asset Market Clarity Act，美国数字资产市场结构法案提案，在这期里被视为为 SEC / CFTC 分工和 DeFi 监管对话提供法律入口的立法进程）正处于这样的背景中。截至写作时的立法状态是：2026 年 5 月 14 日，美国 Senate Banking Committee 推进了该法案；Reuters 报道称，该法案旨在澄清 crypto tokens 何时属于 securities、commodities 或其他类别，但法案命运仍取决于参议院进一步谈判和两党支持。[^clarity-reuters] 这说明节目里说的“监管追赶市场”不是抽象讨论，而是正在发生的政策过程。

但是，即使 CLARITY Act 或类似立法通过，也不会自动回答 Hyperliquid 的全部问题。它能提供 legal certainty（法律确定性，在这期里指企业知道自己受谁监管、怎么注册、哪些行为合规），但不能替代协议自身的风险设计。真正把 Hyperliquid 从 crypto-native market 推向机构级市场的，不会是游说本身，而是它能否证明：直接接入、链上透明、24/7 和去中心化并不削弱 derivatives 的核心风险功能。

这里就回到全期最关键的概念：risk waterfall。

Chris 说得很具体：当你做一笔 derivative trade，尤其是 hedge，你想要的是这笔 hedge stay with you。假设市场朝你的对冲方向走，你最不能接受的是：你的方向判断对了，但对手方破产，或平台风控机制触发，导致你的 hedge 被清算、削减、自动去杠杆。传统 derivatives 市场多年设计 risk waterfall，就是为了把 counterparty risk（对手方风险，在这期里指交易另一方无法履约导致你的合约价值不能兑现的风险）隔离出去。不同市场设计细节不同，但基本思想是：先用违约方保证金，再用违约方其他资源，再用清算会员和 default fund（违约基金，在这期里指清算体系中为吸收成员违约损失而预先准备的共同资源），最后才触及更极端的损失分摊机制。

crypto early venues 走了另一条路：ADL。ADL 的优点是直接、高效、能让系统快速归零风险；缺点是它牺牲了盈利方或对冲方对合约连续性的信任。Chris 说 crypto 把 bottom of the waterfall first。这句话非常关键。传统市场把 ADL 这类“把损失强行分摊给另一边”的机制视为最后手段，crypto 某些 venue 却把它作为较早、较常规的系统保护工具。这对短线投机者可能能接受，对真正依赖 hedge 的商业或机构参与者却是根本缺陷。

所以，判断一个 perp DEX（perpetual decentralized exchange，永续合约去中心化交易所，在这期里指提供无到期日 crypto derivatives 的链上或半链上交易场所）是否有机构级潜力，不该只看几点：不是只看 TPS，不是只看撮合延迟，不是只看 front-end 好不好用，不是只看 token 激励和 TVL，也不是只看有没有 50x 杠杆。真正要看的是：极端行情下，盈利头寸会不会被系统性削掉？保险基金是否足够？保证金模型是否动态但不反身性过强？流动性枯竭时的清算路径是什么？是否存在可验证的 loss allocation（损失分配，在这期里指违约损失由哪些资金池或参与者按什么顺序承担）？对冲者能否相信：最需要 hedge 的时候，它不会被系统拿走？

Chris 对 DeFi 最乐观的地方恰恰在这里。他不是说 DeFi 可以不要 risk waterfall，而是说 decentralized technologies can reconstitute that risk waterfall。也就是说，DeFi 的使命不是跳过传统风控，而是用新的技术形态重做这些风控。链上抵押品、实时保证金、可验证清算队列、透明保险基金、可审计的 liquidation engine（清算引擎，在这期里指对保证金不足账户执行减仓或平仓的规则系统）、更细的风险参数治理，这些都可能让 counterparty risk 以更公开、更自动、更少中介依赖的方式被管理。

这也是我认为这期最值得长期保留的一点：DeFi 的成熟不是“摆脱传统金融经验”，而是“把传统金融最有价值的风险工程重新编码”。2008 年后的 central clearing 不是错的；它解决了真实问题。错的是把当时的解决工具误认为唯一合法答案。DeFi 如果只反对中介，却不继承对手方风险隔离、违约处理、客户资产保护和市场完整性这些原则，那它只是更快的赌场。如果它能用代码、抵押品和透明状态重构这些原则，它才有资格成为新金融基础设施。

中介问题也是这样。

Walt 和 Chris 在 FCM 上的分歧比表面看起来更接近。Walt 不再坚持所有产品都必须有中介。他承认，对于 fully pre-funded / fully collateralized products，主要风险是 settlement risk（结算风险，在这期里指资产和资金交割过程出错或延迟的风险），不一定需要 FCM 夹在中间。CFTC 关于 FCM 的客户资金隔离要求显示，传统 FCM 的一个核心作用是把客户资金与 FCM 自有资金分开，并在 FCM 破产时给予客户资金一定保护。[^cftc-fcm-seg] 这对高杠杆、持续保证金、客户资产集中存放的市场很有意义。

但如果某个链上产品是完全抵押、用户自托管、合约规则公开、没有 FCM 资产负债表支持，也没有客户资金被 FCM 混在中间，那强制 FCM 的必要性就没有那么显然。Walt 的底线是：一旦进入 highly leveraged / margined risk management products，尤其涉及商业套保者和更复杂的保证金风险，中介提供的资产负债表、风控、客户保护、运营和合规支持仍然重要。

Chris 同意中介会继续存在，但不同意“强制”。这是一句很值得记住的话：intermediaries should provide value-added services, not be forced on sophisticated investors。换成中文就是，中介应该靠价值存在，而不是靠监管垄断入口存在。未来更合理的市场结构，可能不是“有中介 = 合规，无中介 = 非法”，而是按产品风险、用户成熟度和资产托管方式分层：零杠杆或完全抵押产品可以直接接入；高杠杆、复杂保证金产品要求更强披露、风控和资本缓冲；零售用户和成熟机构适用不同保护层级；中介成为融资、风控、合规、托管、报告和信用支持服务，而不是唯一进入市场的门。

这对交易者和 builder 都有现实意义。未来如果一个 onchain derivatives venue 说自己“机构级”，我会优先看三件事。第一，它是否能让不同风险承受能力的用户以不同方式接入，而不是所有人共享同一套粗暴清算机制。第二，它是否能把中介服务模块化，而不是简单地“全去中介”或“全回传统中介”。第三，它是否能向监管者证明：直接接入并不等于无责任，而是责任被重新分配到了协议规则、前端、风险参数、用户披露和行为执法上。

链上透明度也是同样的逻辑。

Hyperliquid Policy Center（Hyperliquid Policy Center，HPC，2026 年在华盛顿特区成立的研究与倡导组织，目标是推动 DeFi、perpetual derivatives 和链上金融基础设施的清晰监管路径）在节目里引用的核心论点是：Hyperliquid 实时发布每笔交易的完整链上记录，使 insider trading 和 price manipulation 更难隐藏，并帮助监管者和执法机关做 surveillance、detection、investigation。官方发布资料显示，HPC 由 Jake Chervinsky 作为 Founder and CEO 领导；转录里听成 “Jake Trevinsky”，这里应按官方拼写更正为 Jake Chervinsky。[^hpc-launch]

这个论点有真实力量。传统金融的很多数据分散在交易所、经纪商、银行、清算所、支付系统里。监管者要还原一条资金链或交易链，常常要向多个机构调数据，再做拼接。链上系统天然留下统一账本，很多资金流和交易行为可以被快速追踪。Laura 和 Chris 都倾向认为，执法机构处理 crypto crime 往往比处理 trad-fi crime 更容易，因为证据链更完整。

但 Walt 的反驳也不能忽略：tech alone does not solve all those issues。链上透明能帮助发现问题，不等于自动防止问题。一个地址公开，不代表你知道背后是谁；一笔交易可见，不代表交易者理解产品风险；资金流可追踪，不代表制裁对象不能试图绕道；订单簿透明，不代表所有操纵都在发生前被阻止。链上透明是监管工具，不是监管替代品。

更准确的说法是：blockchain 把市场从“监管者事后向机构索取资料”推进到“监管者可以近实时读取公共状态”；但监管仍要决定准入、身份、披露、风险分类、异常市场治理和执法后果。透明度回答的是“能不能看见”，而不是“谁有权做什么”与“出事谁负责”。

Polymarket 的讨论，是 Hyperliquid 问题的另一面。

Prediction markets（预测市场，在这期里指通过交易事件结果合约来聚合信息、形成概率价格的市场）确实能提供很强的信息聚合能力。Walt 说它们 incredibly predictive，是在承认 wisdom of crowds 的价值。市场价格有时比专家民调或媒体叙事更快吸收分散信息，因为参与者必须用资金表达观点，而不是只发表意见。

但 prediction markets 的市场完整性问题也很尖锐。某些事件结果天然会被少数人提前知道；某些市场容量较小，容易被资金推价格；某些事件可能涉及政治、体育、监管、战争、公司行动，信息边界非常复杂。Walt 关心 insider trading：拥有 inappropriate information（不当信息，在这期里指不该被用于获利的非公开或特权信息）的人能否获利？他也关心 product self-certification（产品自我认证，在这期里指交易所按规则自行认证合约符合监管要求后上市）的速度是否过快，以至于 regulator 来不及判断是否 susceptible to manipulation（易受操纵）。

Chris 的回答更原则化：market manipulation for derivatives has always been illegal。仅仅因为你有新技术，不会让操纵市场变合法。这句话可以作为所有 crypto market 的底线判断。不要因为一个产品叫 prediction market、perp DEX、onchain order book、AI agent market，就忘记最基本的金融原则：价格必须尽可能反映真实供需和信息；客户资产不能被偷；市场不能被欺诈、操纵或滥用。

节目中提到 ICE 对 Polymarket 的投资时，说法需要更精确。ICE 官方 2026 年 3 月公告显示，ICE 在 2025 年 10 月对 Polymarket 做了 10 亿美元初始直接投资，2026 年 3 月又完成 6 亿美元 direct cash investment，并预计从部分现有持有人处购买最多 4000 万美元 Polymarket securities，从而完成其投资安排下的义务。[^ice-polymarket] 所以最终版里不宜简单写成“ICE 一次性投了 20 亿美元”；更准确的表述是：ICE 已通过一系列安排成为 Polymarket 的重要资本与市场基础设施背书方。这个细节不影响节目主旨，反而强化了主旨：传统交易所集团不是只在抵抗新市场，它们也在选择性拥抱预测市场、数据分发和链上金融的增长。

节目之后又出现了一个现实续集，值得写进最终版：CFTC 在 2026 年 6 月 12 日发布 no-action relief，允许 DCM 在满足客户保护和程序条件下，将 existing perpetual-style digital commodity futures contracts 去掉到期日，转换为 true digital commodity perpetual futures。[^cftc-noaction] 几天后，Reuters 报道 CME CEO Terry Duffy 表示 CME 将起诉 CFTC，挑战其对 perpetual futures 的批准；报道也提到 CME 对高杠杆、自动清算模型和零售投资者理解 funding rate 成本的风险表示担忧。[^reuters-cme-lawsuit]

这件事很重要，因为它让节目里的讨论从“Hyperliquid 会不会冲击美国监管”变成了“美国受监管市场自己也开始接纳 perps，但 incumbent exchanges 对监管节奏和产品风险强烈不满”。换句话说，冲突已经不只是 offshore vs onshore，而是 derivatives 市场内部对下一代产品形态、监管流程和客户保护标准的争夺。

这也让 Chris 的判断更有力：perps（perpetual futures / perpetual swaps，永续合约 / 永续掉期，在 crypto 中常见、无固定到期日、允许持仓无限期延续并通常通过 funding 等机制锚定价格的衍生品）不是小众 crypto 玩具，而是正在进入美国受监管交易所的话语中心。传统交易所担心 Hyperliquid，当然有保护客户和市场完整性的合理部分，但也有商业竞争和技术焦虑的部分。CME 一边上线 24/7 crypto futures/options，一边挑战 CFTC 对 perps 的批准，本质说明旧市场正在被迫回答两个问题：第一，是否承认 crypto-native 产品形态有真实需求；第二，是否能在不牺牲客户保护的前提下复制这些产品的速度、连续性和流动性。

从这期节目沉淀出的判断框架，应该是下面几层。

第一，看一个交易 venue 是否真正先进，不要只看交易量和 token price，要看它有没有改变价格发现的结构。Hyperliquid 的意义，是把 24/7 price discovery 和 onchain transparency 结合起来。它让市场看到：交易、撤单、成交、清算、资金费率和风险状态可以在一个持续运行、可验证的系统里发生。这对传统金融的刺激，不是“链上很酷”，而是“传统市场时间制度不再天然合理”。

第二，看一个 derivatives venue 是否机构级，不要只看杠杆倍数和速度，要看 hedge 是否可靠。真正的机构用户关心的不是能不能开 50x，而是极端行情里风险是否可预测，清算是否有序，盈利 hedge 是否会被 ADL 侵蚀，抵押品是否能及时转移，违约损失是否按明确规则吸收。risk waterfall 是判断 onchain derivatives 能否进入下一阶段的核心指标。

第三，看监管是否合理，不要只问“有没有牌照”，要问牌照背后的监管目标是什么。DCM、DCO、FCM 是历史上实现交易公平、清算安全、客户资产保护和监管可见性的工具。它们有价值，但它们不是金融监管的终极目的。好的监管应该坚持 outcome：不得操纵、不得偷盗、保护客户资产、保证市场完整性、隔离对手方风险；同时允许新技术用不同 architecture 实现这些 outcome。

第四，看 DeFi 的去中心化程度，不能只听项目方说“我们只是代码”。要看谁能改参数，谁控制前端，谁收费用，谁能暂停市场，谁写清算规则，谁管理保险基金，谁能影响 oracle（预言机，在这期语境下指把链下或外部价格数据输入链上合约的机制），谁能接触用户资产或用户数据。越能回答这些问题，就越能把 accountability structure 设计清楚。真正成熟的 DeFi 不是没有责任，而是责任被更精细地拆开。

第五，看链上透明，不要神化。链上记录确实让监管和执法更强；但身份识别、制裁合规、适当性管理、零售保护、异常市场处置和法律责任仍需要制度。链上透明是必要条件，不是充分条件。

第六，看美国的 onshore 路径，要区分“前门监管”和“旧模具监管”。如果美国能提供 proportional regulation（比例适当的监管，在这期里指监管强度与产品风险、用户类型、托管方式和杠杆程度相匹配），Hyperliquid 这类 venue 可能愿意进入，因为美国用户、机构流动性、法律确定性和市场信誉都非常有价值。如果美国只提供一种路径——把所有新技术塞回 DCM + DCO + FCM 的完整旧堆栈——那入境就可能杀死它的特殊性。

第七，看传统金融的反应，不要把它理解成单纯防守。CME 与 Google Cloud 合作 GCUL（Google Cloud Universal Ledger，Google Cloud 面向机构的可编程分布式账本，在 CME 合作里用于探索批发支付、tokenization、collateral、margin、settlement 和 fee payments）说明传统基础设施也在朝 tokenization 和 24/7 collateral mobility 演进。[^cme-gcul] ICE 投资 Polymarket，也说明传统交易所集团意识到 prediction markets 和数据分发有战略价值。真正的趋势不是 trad-fi 与 DeFi 永远二选一，而是两边都在争夺下一代金融基础设施的定义权。

所以，回到标题：Hyperliquid 入境美国会杀死它的特殊性吗？

答案不是必然会，也不是必然不会。关键取决于“入境”的含义。

如果入境意味着 Hyperliquid 必须变成一个普通的美国交易所，把用户接入、订单撮合、清算、保证金、客户资产、风险管理全部放回传统机构层级里，24/7 和链上透明变成表面装饰，那么它的特殊性会被削弱。它可能获得合规性，却失去最初让市场关注它的结构优势。

如果入境意味着 CFTC 和国会承认这样一种可能：监管目标不变，但实现方式可以变；中介不再是所有产品的强制入口；链上记录可以成为监管数据层；smart contracts（智能合约，在这期里指自动执行交易、保证金、清算和风险规则的链上程序）可以承担一部分传统清算与风控功能；成熟用户可以直接接入，但零售和高杠杆产品有更强保护；那么 Hyperliquid 的特殊性不但不会被杀死，反而可能被制度化。

这期节目最值得吸收的，不是对某个平台的短期判断，而是一套更长期的金融基础设施判断：金融创新真正有价值的部分，往往不是绕开规则，而是用新技术重新实现旧规则背后的真实目的。2008 年后的世界需要透明、集中清算和电子执行，因为当时市场看不见风险、隔离不了对手方风险、执行不够公平。2026 年的问题不是这些目标过时了，而是新技术可能让它们有不同实现路径。

未来几年真正重要的，不是哪一家交易所赢，也不是某个法案的单点结果，而是谁能把五件事放进同一个系统：24/7 liquidity（全天候流动性，在这期里指任何时间都有可用报价和成交能力）、onchain transparency（链上透明，在这期里指关键交易和风险状态可公开验证）、programmable risk waterfall（可编程风险瀑布，在这期里指用代码和抵押品机制定义违约损失吸收顺序）、legal certainty（法律确定性）和 market integrity（市场完整性）。

Hyperliquid 的特殊性，不在于它“离岸”或“不受监管”；那不是长期护城河。它的特殊性在于，它让市场提前体验了一个更连续、更透明、更软件化的 derivatives venue。美国监管的任务，不应是把这种可能性压回旧时间表里，而是迫使它回答严肃金融必须回答的问题：谁负责，谁承担损失，谁保护客户，谁防止操纵，谁在极端时刻让 hedge 继续有效。

如果这些问题回答得好，Hyperliquid onshore 不是终点，而是一个信号：链上金融从投机边缘，开始进入金融市场基础设施的主战场。

---

## 核验说明与资料来源

本文核心观点来自 Unchained 该期播客转录稿，并按主题重新组织；外部资料只用于核验术语、机构背景和节目发布前后的最新监管状态。转录中部分名称听写可能有误：例如 “Jake Trevinsky” 应按 Hyperliquid Policy Center 官方资料校正为 **Jake Chervinsky**；“Calshi” 应按行业常用写法理解为 **Kalshi**。节目中提到 ICE / OKEx 合作，我没有找到足够可靠的一手来源，因此未作为已确认事实写入正文。

[^hyperliquid-docs]: Hyperliquid Docs, “About Hyperliquid”, updated 2026-06. https://hyperliquid.gitbook.io/hyperliquid-docs
[^cme-247]: CME Group, “CME Group Announces Launch of 24/7 Cryptocurrency Futures and Options Trading”, 2026-06-01. https://www.cmegroup.com/media-room/press-releases/2026/6/01/cme_group_announceslaunchof247cryptocurrencyfuturesandoptionstra.html
[^fia-tokenisation]: FIA, “Adoption of tokenisation beneficial for cleared derivatives industry”, 2025-06-11. https://www.fia.org/fia/articles/adoption-tokenisation-beneficial-cleared-derivatives-industry
[^bis-agora]: BIS Innovation Hub, “Project Agorá: exploring tokenisation of wholesale cross-border payments”, updated 2026-05-27. https://www.bis.org/about/bisih/topics/fmis/agora.htm
[^cftc-dcm]: CFTC, “Trading Organizations — Designated Contract Markets”. https://www.cftc.gov/IndustryOversight/TradingOrganizations/index.htm
[^cftc-dco]: CFTC, “Clearing Organizations — Derivatives Clearing Organizations”. https://www.cftc.gov/IndustryOversight/ClearingOrganizations/index.htm
[^cftc-selig]: CFTC, “Chairman Michael S. Selig”. https://www.cftc.gov/About/Commissioners/MichaelSelig/index.htm
[^clarity-reuters]: Reuters, “US Senate committee advances crypto bill in milestone for digital assets”, 2026-05-14. https://www.reuters.com/legal/transactional/us-senate-committee-weigh-crypto-bill-milestone-digital-assets-2026-05-14/
[^cftc-fcm-seg]: CFTC, “Futures Commission Merchants (FCMs) — Segregation of Customer Funds”. https://www.cftc.gov/IndustryOversight/Intermediaries/FCMs/fcmsegregationfunds.html
[^hpc-launch]: Hyperliquid Policy Center, “Hyperliquid Policy Center Launches in the United States”, 2026-02-18. https://hyperliquidpolicy.org/blog/launch-press-release
[^ice-polymarket]: Intercontinental Exchange, “Intercontinental Exchange Announces New $600 Million Investment in Polymarket”, 2026-03-27. https://ir.theice.com/press/news-details/2026/Intercontinental-Exchange-Announces-New-600-Million-Investment-in-Polymarket/default.aspx
[^cftc-noaction]: CFTC, “CFTC Issues No-Action Letter for DCMs Converting Existing Perpetual-Style Digital Commodity Futures into True Digital Commodity Perpetual Futures”, 2026-06-12. https://www.cftc.gov/PressRoom/PressReleases/9252-26
[^reuters-cme-lawsuit]: Reuters, “CME to sue commodities regulator over perpetual futures, CEO Duffy tells CNBC”, 2026-06-17. https://www.reuters.com/legal/government/cme-sue-commodities-regulator-over-perpetual-futures-ceo-duffy-tells-cnbc-2026-06-17/
[^cme-gcul]: CME Group, “CME Group Will Introduce Tokenization Technology to Enhance Capital Market Efficiency Using Google Cloud's New Universal Ledger”, 2025-03-25. https://www.cmegroup.com/media-room/press-releases/2025/3/25/cme_group_will_introducetokenizationtechnologytoenhancecapitalma.html
