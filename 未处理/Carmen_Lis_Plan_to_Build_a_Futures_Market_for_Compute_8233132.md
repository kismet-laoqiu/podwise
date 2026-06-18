---
podcast: "Odd Lots"
episode: "Carmen Li's Plan to Build a Futures Market for Compute"
link: https://podwise.ai/dashboard/episodes/8233132
publish-time: "2026-06-15"
save-time: "2026-06-18"
---

# Carmen Li's Plan to Build a Futures Market for Compute

## Summary

The financialization of GPU compute power aims to transform scarce AI resources into a tradable commodity, mirroring established energy markets like oil. By developing standardized GPU indices and futures contracts, market participants can hedge against price volatility and manage supply-demand imbalances. Challenges such as chip non-fungibility and performance variance across data centers require rigorous normalization of historical trading data to ensure accurate settlement prices. As AI infrastructure expands, these financial instruments provide a mechanism for both compute providers and users to stabilize revenue and procurement costs. With the upcoming launch of GPU futures on the CME, the market is shifting toward a more transparent, liquid environment where speculators and hedgers can manage risks associated with the rapid evolution of AI hardware and software optimization.

Takeaways:
1. Compute power is being transformed into a tradable commodity, with GPU futures and options providing a necessary mechanism for market participants to hedge against price volatility and secure predictable access to resources.
2. The primary barrier to commoditizing compute is the lack of inherent fungibility, as individual chips vary significantly in performance based on geolocation, memory bandwidth, and specific hardware configurations.
3. Creating a viable GPU index requires normalizing massive datasets—ingesting over 150,000 price points daily from hundreds of global sources—to account for performance variances and establish a reliable settlement price.
4. The market for compute futures serves both "naturally long" entities, such as cloud providers seeking stable revenue streams, and "naturally short" entities, such as AI startups aiming to mitigate the cost volatility of their compute procurement.
5. Contrary to the narrative of rapid obsolescence, the residual value of high-end GPUs remains remarkably resilient, with refurbished chips retaining approximately 85% of their value after one year of use.
6. A daily volatility range of 20% to 30% for normalized GPU indices indicates a healthy, functioning commodity market rather than a sign of inherent instability.
7. The ecosystem for inference provision is significantly broader than the dominant household AI names, encompassing hundreds of diverse models and providers that require sophisticated, standardized risk management tools.

## Chapters

### [00:48] Chapter 1: Establishing Compute as a Tradable Commodity

The rapid growth of AI has created a critical need for standardized compute markets, drawing parallels to the oil industry. Compute Exchange and Silicon Data are developing infrastructure to treat GPU capacity as a tradable commodity, allowing for futures and forward contracts. This market structure aims to solve the volatility and scarcity issues faced by AI startups and enterprises. By providing hedging instruments, these platforms enable both providers—such as NeoClouds—and consumers to manage cost volatility and secure predictable revenue streams, moving beyond the limitations of traditional on-demand cloud pricing.

### [08:04] Chapter 2: Standardizing GPU Performance and Index Methodology [ad]

GPU performance is not uniform, with research indicating up to 38% variance in performance for the same chip model depending on the provider and configuration. To address this "GPU lottery," index providers utilize historical trading data from over 100 sources to normalize prices based on factors like memory bandwidth, latency, and geolocation. This methodology creates a reliable benchmark that allows for effective hedging despite the inherent basis risk. Current market data shows a healthy daily volatility range of 20% to 30% for normalized GPU indices, providing a stable foundation for financial instruments.

### [14:11] Chapter 3: Data Sourcing and Market Participation Mechanisms [ad]

Building a robust compute index requires aggregating millions of pricing points from diverse sources, including hyperscalers and independent cloud providers. The process involves complex licensing and negotiation to ensure data integrity. As these markets mature, they attract both commercial hedgers and speculators, with trading desks increasingly looking to leverage CME-listed futures for risk allocation. These instruments are designed to be financially settled, mirroring traditional commodity markets, and are accessible through standard futures brokers, lowering the barrier to entry for institutional participants.

### [22:23] Chapter 4: Analyzing Chip Lifespan and AI Market Sustainability [ad]

The market for inference provision is expanding beyond major household AI names, with hundreds of models driving demand for diverse hardware configurations. Price trends for chips like the H100 and B200 show that while initial launch prices are high, they eventually stabilize based on supply-demand equilibrium. Furthermore, the secondary market for refurbished GPUs demonstrates strong residual value, with depreciation rates significantly lower than traditional assets. While concerns regarding an "AI bubble" persist, the focus remains on whether future cash flows from compute contracts can support current valuations, with supply-side constraints continuing to influence market dynamics.

## Q&A

### Q1: Why is there a push to treat GPU compute as a tradable commodity, similar to oil?
A1: The core motivation is the extreme scarcity and volatility of compute power in the AI era. Just as oil markets allow producers and consumers to manage price risk through futures and options, the compute market needs a structure to hedge against volatility. Currently, entities like AI startups face unpredictable costs, while cloud providers face uncertain revenue streams. By financializing compute, we enable market participants to lock in prices, manage risk, and allocate capital more efficiently, effectively turning compute into a standard, tradable instrument.

### Q2: What is the biggest technical hurdle to making GPUs a fungible commodity?
A2: The main challenge is that GPUs are not inherently uniform. We call this the "GPU lottery"—a single chip model, such as an H100, can have a 38% performance variance depending on the specific data center, its geolocation, memory bandwidth, and the surrounding server configuration. Because one chip is not necessarily equal to another, you cannot rely on simple math to determine price. To solve this, we have to normalize these variables using deep data ingestion—collecting over 150,000 trading prices daily—to create an index that reflects a "base case" value, allowing for meaningful hedging despite the underlying hardware differences.

### Q3: How does the "Compute Exchange" ensure that buyers on the spot market get what they expect?
A3: We function similarly to a "Carfax for GPUs." Before a delivery is finalized on the Compute Exchange, we independently verify the performance of the hardware, including flops, memory bandwidth, latency, and service-level agreements (SLAs). We provide transparency so that a buyer can decide if their priority is the lowest price, specific geographic location, or raw performance. This verification process removes the uncertainty that usually plagues bilateral, opaque trades in the cloud space.

### Q4: Who are the primary participants in the compute futures market, and why do they need to hedge?
A4: The participants fall into two camps: those who are "naturally long" and those who are "naturally short." Cloud providers (NeoClouds) are naturally long because they hold GPUs on their balance sheets; they use futures to hedge against price drops and ensure predictable revenue. Conversely, AI startups and enterprises are naturally short because they rely on compute; they use futures to hedge against price spikes, allowing them to control their cost volatility and maintain predictable margins.

### Q5: Is the GPU market actually volatile enough to justify the existence of futures and options?
A5: Yes, the volatility is very healthy for a commodity market. While people often focus on the direction of the price—whether it's going up or down—we look at daily movement. We see daily volatility in the 20% to 30% range for major chips like the A100 and H100 once we normalize the data. Even when individual chip configurations show extreme volatility, the index normalization process provides a stable, tradeable volatility profile that is ideal for financial instruments.

### Q6: How do you respond to concerns that we are in an "AI bubble" regarding hardware over-investment?
A6: As an index provider, I don't speculate on market bubbles, but I look at the economics of the machines themselves. The valuation of a GPU should be supported by its future cash flow. If you look at the discounted cash flow of forward contracts, you can determine if the investment is sound. The concern about overbuilding is mitigated by the fact that bringing compute online is not instantaneous—it requires data centers, optic fiber, and waitlists. The market is currently in a stage where demand is shifting, and we use real-time data to track those shifts rather than relying on the hype narrative.

### Q7: How does the secondary market for refurbished chips operate, and why is it important?
A7: The refurbished market is essentially an ROI calculation. When a cloud provider decides whether to buy the latest "B200" chips or hold onto existing ones, they look at the residual value. Our data shows that even a year or two later, these chips retain significant value—often around 85 cents on the dollar. This secondary market allows providers to extend the lifecycle of their hardware, optimize their capital expenditure, and maintain profitability even as newer, more expensive chips enter the market.

### Q8: How will traders actually access these new compute futures?
A8: We have partnered with the CME to ensure that these instruments are accessible through the traditional financial infrastructure. This means that if you are a market participant, you don't need a specialized platform; you can trade these contracts through the same futures brokers and with the same margin requirements as you would for oil or other established commodities. We wanted to make this "business as usual" for institutional traders to ensure high liquidity and ease of adoption.

### Q9: What is the difference between the "Compute Exchange" and the "Silicon Data" index?
A9: They serve two distinct functions. Silicon Data is the index provider; it aggregates global pricing data to create benchmarks that allow for the settlement of financial products like the CME futures. The Compute Exchange, on the other hand, is the physical spot marketplace. It is where the procurement actually happens—where users sign reserve contracts, forward contracts, and engage in refurbished transactions. One provides the "price discovery" and the other provides the "execution."

### Q10: If someone wants to trade compute, how do they account for the "software layer" in their valuation?
A10: That is one of the most critical nuances. A trader cannot just look at hardware specs; they must understand that software optimization and model compression can change the utility of a chip overnight. A model that was impossible to run on a legacy chip six months ago might be optimized to run perfectly today. Therefore, understanding the software layer is just as important as understanding the hardware supply-demand curve. It is why we engage with market participants to ensure they have the full context—hardware, geography, and software—before they take a position.

## Highlights

1. [00:16] There is no one right way to be a leader. A poor decision is always better than no decision.
2. [28:11] The second-year resale value for refurbished chips is about 85 cents on the dollar. My car depreciates way more than that.
3. [29:53] The way I look at a bubble is simple: can your future cash flow support today's valuation?

## Keywords

1. **GPU (Graphics Processing Unit)**: A specialized electronic circuit designed to accelerate the creation of images and, more recently, to handle the massive calculations required for AI. In the context of the podcast, these are the essential hardware components that companies need to rent or buy to train and run AI models.
2. **H100 (NVIDIA H100)**: A high-performance graphics processing unit developed by NVIDIA specifically for data centers and intensive AI workloads. It is frequently mentioned in the transcript as a benchmark for measuring compute power and tracking price volatility in the market.
3. **Futures**: Financial contracts that obligate a buyer to purchase an asset or a seller to provide an asset at a predetermined future date and price. The podcast discusses using these contracts to help companies hedge against the volatile and unpredictable costs of accessing computing power.
4. **Compute Exchange**: A marketplace platform that facilitates the procurement of GPU resources through various contract types, such as reserve or forward contracts. It aims to bring structure and transparency to the buying and selling of computing power, similar to how traditional commodities are traded.
5. **CME (Chicago Mercantile Exchange)**: A major global derivatives marketplace where financial futures and options are traded. The transcript highlights a partnership with this exchange to list and trade GPU-based futures contracts, pending regulatory approval.
6. **Inference**: The stage in artificial intelligence where a trained model is used to make predictions, answer questions, or generate outputs based on new, incoming data. The podcast highlights the massive and growing demand for compute power specifically to support this phase of AI operations.
7. **CFTC (Commodity Futures Trading Commission)**: An independent agency of the U.S. government that regulates the futures and options markets to ensure fair and transparent trading. The guest notes that their new GPU futures products are currently pending approval from this regulatory body.
8. **Spot Market**: A public financial market in which instruments or commodities are traded for immediate delivery and payment. The podcast explores the challenges of establishing a reliable spot market for compute power, which currently lacks the standardized structure of traditional commodities like oil.
9. **Basis Risk**: The financial risk that the value of a hedging instrument will not move in perfect correlation with the underlying asset being hedged. The guest explains that they provide data and tools to help clients calculate this risk when using GPU indices to manage their compute costs.
10. **LLM (Large Language Model)**: A type of artificial intelligence trained on vast amounts of text data to understand and generate human-like language. The transcript notes that the cost of compute is often driven by the consumption of these models, and they are beginning to track token-based indices to measure this.

## Transcript

[00:00] **Tracy Alloway**
I'm Francine Lacqua, an award-winning journalist, and I've got a new podcast, Leaders with Francine Lacqua from Bloomberg Podcasts. I've interviewed everyone from heads of state to fashion icons about the news of the moment. But I've always been curious, who are these people as leaders?

[00:16] **Unknown Speaker**
I don't think there's one right way to be a leader. Make decisions. A poor decision is always better than no decision.

[00:23] **Tracy Alloway**
Listen to new episodes every other Monday. Follow Leaders with Francine Lacroix wherever you get your podcasts. Hello and welcome to another episode of the Odd Thoughts podcast. I'm Tracy Alloway.

[00:52] **Joe Weisenthal**
And I'm Joe Weisenthal.

[00:54] **Tracy Alloway**
So Joe, we're still continuing our series recorded from the live show in New York. We had a bunch of great conversations. A couple of them were building off of discussions that we had had previously. And one of those discussions was in Chicago at another live show about six or seven months ago back in October. We spoke with Don Wilson of DRW about the trading environment, but also about his new venture.

[01:18] **Joe Weisenthal**
Right. And so his new venture is one that actually there's quite a bit of competition in and quite of excitement in. And it's essentially like, OK, GPUs, we know they're very important for the AI boom, etc. The question is, can GPU capacity, which is scarce, can it become a tradable commodity such that I can buy futures to lock in my price of access to compute power? Could I resell those futures? Will there be speculators speculating on the up or down price of like an H100 running an H100 NVIDIA chip for an hour? This is a big question. We know there's a lot of interest in the actual compute, but whether there's interest in compute futures as tradable instruments is a very TBD.

[02:03] **Tracy Alloway**
Yeah, and the analogy that everyone always uses is compute is the new oil, right? So why can't it have a market structure that looks somewhat like the oil market? And there are challenges. Fungibility is a big one. Like one chip might not necessarily be equal to another chip.

[02:19] **Joe Weisenthal**
Or one chip, the same chip at one data center might not be the same. We'll do the same chip at a different data center.

[02:24] **Tracy Alloway**
Exactly. And so even if you're not interested in AI, what I say here is like the market structure questions and the idea of building an entirely new market is really fascinating to me. And I think others will find it interesting, too. And we really do have the perfect guest. We're speaking with Carmen Li. She is the CEO of Compute Exchange and Silicon Data. These are the two companies that Wilson is invested in. And they've already announced that they're doing futures with the CME.

[02:53] **Joe Weisenthal**
Yeah.

[02:53] **Tracy Alloway**
So really the perfect person to speak to. So take a listen. Last October we spoke with Don Wilson of DRW fame and he was talking to us about his new project which was basically building out this compute exchange. Now we're here with you six months later. You're actually the one leading it. How far are you in this endeavor and remind us what exactly are you trying to do here?

[03:18] **Carmen Li**
Yeah, so thank you for the Great intro and great audience. Before I do that, I'm actually going to call back to six months ago in the Don podcast you did. You asked a question, what if compute prices keep going to go up? At that time, September, October, compute prices were going down across all chips. Now see what happened. I think you called it. I think you called it. So I'm the founder and CEO for Silicon Data. So that's the index provider for GPU indices. We recently announced partnership with CME. So we will be launching GPU filtering options. I'm CME in a couple of months, pending CFTC approval, obviously. So that's quite exciting. We've been working on GPU indices for the past two and a half years, starting 2024, April. So it's been a while.

[04:10] **Carmen Li**
We launched the world's first GPU indices at Bloomberg Terminal in 2025. A year later, we launched the partnership with CME. So it's quite exciting. Separately, I heard you mention Compute Exchange before, so thank you for doing that, Joe. I'm the CEO for Compute Exchange, which is a spot marketplace for GPU procurement. So we do reserve contracts, forward contracts, as well as refurbished contracts.

[04:34] **Joe Weisenthal**
Let's talk about the variety of options that we have to financialize, compute, and so forth. So this came up in the first conversation we had with Ian Dunning. Who is the type of buyer Who would want to buy compute on a spot market? Because, right, you talk about typically we think it's like these multi-year contracts where some entity enters into a contract with a data center or a new cloud, whatever, and they have this for a while. So who is the buyer or the user of these instruments that might want to buy spot compute or very short-term, short-dated compute futures?

[05:14] **Carmen Li**
It's a great question. So the compute market right now for Compute Exchange We have all our provider mostly are new clouds around the world. That's one side. Another side is a big variety from AI startup. So even though they are startup, they spend millions of dollars on GPUs already. There are enterprises who are traditional businesses, but they are needing a node, two nodes, a few servers here and there for their inferencing or, I don't know, other deployment needs. They are providers. They are inferencing providers, right? They don't own GPUs, but they provide open source, open weights, model support for other use cases. So we'll see a big variety. Most North American firms, they do a variety of combination of contracts. Obviously, on-demand gives you the most flexibility. You don't pay when you don't use it. However, you're also at the mercy of demand-supply curve at any given time.

[06:11] **Carmen Li**
So translate to your price can go from $3 to $6 to $9, depends on demand-supply curve shifting. So that doesn't help when you can have a predictable margin. And also in terms of scarce, you're not guaranteed for GPU resources for next hour or next month. So you see a lot of people shifting from on-demand to reserve even forward contracts, right? So forward contracts you basically lock in deliverables for next whatever month, right? Starting in September maybe or starting November, February opens, right? So this all comes because of market condition. So Compute Exchange covers that, the physical GPU procurement, also token. So we'll talk about token as well. On flip side, who's going to use the futures options can be a similar set of people, right? You look at oil market, which we all love WTM brands, right? The people who use WTM brand, a lot of them are naturally long oil. So the shells, right? The producers.

[07:11] **Carmen Li**
They need to hedge their revenue volatility by shorting futures or put options. If you naturally short oil, I'm right in line, right? They want to control their cost volatility. They want to obviously use future options as well. Simple to compute. Your NeoCloud or your anyone have the servers. Ideally, you want to have predictable revenue streams.

[07:34] **Joe Weisenthal**
So the NeoCloud would be the shell in this example.

[07:36] **Carmen Li**
Exactly. You have GPUs, right? Or the banks where GPUs on your balance sheet, right? Your long GPUs. Naturally, you want to make sure your revenue is stable to a certain degree, and then you want to use future to do so. If you are naturally short GPU, which is everybody in this room, unless you tell me you have GPUs, then it depends on how much you use. If you want to control your cost volatility, you want to use future to hedge as well.

[08:04] **Tracy Alloway**
Just on the compute exchange side of things, If someone is buying like off the spot market, how do you guarantee, I'm not sure quality is the right word for this, but how do you guarantee they're getting what they expect?

[08:18] **Carmen Li**
This is a great question. So I'm going to flip to slide if you don't mind.

[08:22] **Tracy Alloway**
We have visuals.

[08:23] **Joe Weisenthal**
More slides.

[08:24] **Carmen Li**
So I usually don't like to use slides, but this time, because you mentioned a really good question, so we actually call it GPU lottery. So we published a paper early this year at GPGPO conference with Jefferson Lab on GPU performances. Well, actually, so we can help you create a link to the audience later on. This is A100, by the way. I know we didn't put a tag on. This is A100, 40 gigabytes memory bandwidth. We prove there's 38% performance variance for the same chip, and then we decompose it into the chip self, intra-provider, and inter-provider. And there's many reasons for that, right? And to your point, you don't know until you get your GPUs. We have a platform GPU. Carfax for GPU, depends how you look at it. So in Compute Exchange, you actually verify the GPU before delivered to you. So basically, you can RFQ for say, hey, I want 200 B200 nodes.

[09:22] **Carmen Li**
Obviously, we'll give you specs back and the commercial back. Same time, independently verify the performances on flops, memory bandwidth, tokens, and other information, SLAs and other things. And as a user, you can decide, is price your most important criteria? Maybe it is. Or maybe you're willing to pay a premium for geolocation or the performances that you care more about on latency, right? We believe give people the option and transparency is the most important thing.

[09:49] **Joe Weisenthal**
Let's stick with the oil analogy for a second. You know, there's a few benchmarks that we all know about. There's Brent, there's WTI, there's others, but those are the two that we talk about. If we transpose this to chips for a second, okay, let's say you have an H100 index. We did an episode of the podcast last week, I think, with the CEO of Cerberus, which is another...

[10:12] **Carmen Li**
It's an amazing company, yep.

[10:13] **Joe Weisenthal**
Yeah, but they're a different, another type of chip for inference. Is your assumption that these indices are going to be close enough to the cost such that if you're, okay, I'm running inference maybe on some servers or TPUs or training, whatever, some of these others, that an H100 index will be good enough as a hedging instrument?

[10:37] **Carmen Li**
This is the whole goal for me sitting here, actually, right? There's a meaning for every financial products. The functional reason for commodity, it is for hedging, right? This speculation is great, but really for people to hedge their volatility, to do risk allocation, to do risk transfer and then asset capital allocation. If we can't do what you said, then we fail at our job, right? So that's why we went all the way back. The way we developed our index model is not simple math. It's not, hey, you have two H100s, a simple Average, right? Because then you compare Apple to oranges. The 2H100 can have different CPU, different RAM, different disk, different geolocation, different memory bandwidth. You cannot do simple math. What we do is we usually collect six months of historical trading data from over 100 data sources, and we see which factor drives the price differentiation.

[11:33] **Carmen Li**
So every day, over 150,000 trader prices ingest our platform, and we normalize the trader prices Based on different characteristics of the model itself and normalized to a base case, and then we do the math of settlement price calculation, right? So then this price will be highly correlated, ideally, as much as it can to the price you pay at a neocloud, for example. However, it won't be the same just like basis trading, right? Like every other commodity, there's a basis risk. We're helping client calculating the basis risk. So you know, hey, US East, You may be a bit higher or two, then there's expectation and manageable correlation understanding of the indices.

[12:17] **Tracy Alloway**
You mentioned volatility just then. I mean, the reason people need to hedge is because of volatility. Are you seeing enough of that in GPU prices that like this model makes sense? Because if it's just a steady line up or steady line down, like it's going to be a kind of boring market.

[12:34] **Carmen Li**
So it's interesting. So last year, when GP price all going down, the big conversation is, why do you need indices for something price will always go down? And this year is, why do you want indices when price always go up?

[12:46] **Tracy Alloway**
That's right.

[12:46] **Carmen Li**
Literally, this is all the question I get. It's pretty fascinating. So when we look at volatility, we look at daily volatility movement, not the price up and down, right? The daily volatility for A100, H100 is around 20 to 30. It's a very healthy commodity volatility range. So I don't manage volatility. It just happened to be that volatility that can change. It's all because we normalize it. If you look at each individual chip configuration at different geolocation, the volatility are different. There are some chips with 80% volatility, some chips with over 100. Because normalization of indices, you actually get very healthy 20 to 30 daily vol. Thank you.

[13:40] **Tracy Alloway**
Gain insight on the innovators, disruptors, and tech-driven trends shaping today's complex economy. I'm Carol Masser.

[13:47] **Speaker 2**
And I'm Tim Stenevek. Wrap up your workday with the Bloomberg Businessweek Daily Podcast.

[13:51] **Tracy Alloway**
We bring you deeper dives into the stories shaping your world, from the evolution of AI to the shifting priorities of global business.

[13:59] **Speaker 2**
Plus, Silicon Valley power players and the latest tech trends.

[14:02] **Tracy Alloway**
Catch up on the conversations you miss during the day.

[14:05] **Speaker 2**
Subscribe to the Bloomberg Businessweek Daily Podcast on Apple, Spotify, or anywhere you listen.

[14:11] **Joe Weisenthal**
I'm always fascinated by like, you know, we look at the Bloomberg terminal, for example, and there's a price on the screen, and it's just there. And we sort of take it for granted that like it had to come from somewhere. And maybe some commodities have like a, you know, there's an existing exchange and a public price. And then there's also a lot of commodities, just bilateral trades. What is the actual process by which you collect the most recent data? So if you say, okay, an hour of H100 usage costs X, right? Whatever it is right now. How did you assemble that number? How did you gather that information from, say, the inference providers?

[14:50] **Carmen Li**
So it can be lengthy. It depends on what data sources. The nature of GPU spot markets, Compute Exchange is one of them, and then many, many neoclouds, hyperscaler marketplaces all have very different contract size. Duration, specs, they are a way to manage their data, right? So it's a lot of licensing, conversation, negotiation, and also context for myself. I don't know. I was used for Bloomberg data. So I was in data business for a period of time. So everything is pretty intuitive to me. It's very important to get a variety of data sources, especially for compute.

[15:27] **Joe Weisenthal**
Like you call them up, like, so it's like, okay, the price is different on a Friday versus Monday.

[15:31] **Carmen Li**
You zoom them up. Well, first you have a conversation, say, hey, I love what you do. You're a brand new cloud. Can I license your data?

[15:39] **Joe Weisenthal**
Okay.

[15:40] **Carmen Li**
And usually your feedback is, what is in for me?

[15:42] **Joe Weisenthal**
Yeah.

[15:43] **Tracy Alloway**
Right.

[15:43] **Carmen Li**
And then we'll talk about commercials. And then your concern could be, hey, you know, if I give you all my data, I give away all my secrets. And then we'll go through traditional licensing agreement. What can I disclose? What I want from you? What I do not want from you? What's the pipeline look like? Are you using a three-bucket job? Are you writing my API to yours? Are you writing to mine? It's a lot of conversation. It's actually pretty standard conversation. And right now we have 8 million pricing points globally, around 200 data sources. It's pretty much BAU. A lot of people will say, hey, Carmen, always bring it up. Can I have your data? That's always my ending.

[16:18] **Tracy Alloway**
You know, we were talking about GPU indices and You're not the only one doing GPU price indices for sure.

[16:26] **Carmen Li**
Not anymore.

[16:26] **Tracy Alloway**
Yeah, not anymore. But when you look at some of the other ones, like sometimes they show different numbers or even different longer term trends. What accounts for the discrepancy there? What are you doing differently? Or what are they doing differently, I guess?

[16:41] **Carmen Li**
So I can't comment on other people's methodology because I actually do not know. Different data, raw data, different methodology will eventually drive different prices. So the way I would look at this is, you know, it's always smart for anyone to look at multiple data sources and then figure out what is the actual Decision you have to make, which data source do you trust? The market always votes. Once those things start trading, the market always gravitates towards things that actually help them hedge, right? If you're easily manipulatable, if you are not a data source, people actually use you to hedge, then what's the point, aside from speculation, right? So, you know, I love to say, I mean, I also strongly believe we're the best, but again, I will let the market decide, which will happen very soon.

[17:29] **Joe Weisenthal**
So, of course, like, yes, there's the economic rationale for the existence of a hedging instrument, and we can understand that. Someone who is an entity that needs compute, they're short, implicitly short GPUs, they want to hedge, etc. But the liquid markets also really do need speculators, and they need people betting on price. What are you seeing right now in terms of Traders or institutions, etc., who economically can take both sides of the trade. And how active is this getting where it's just a compute trading desk that is separate from their like economic needs?

[18:05] **Carmen Li**
The conversation has been going on for a very long time with various banks, various market participants, speculators. They are all very excited. So some banks obviously have those both sides of the trade, right? So they can cross off some positions internally. That's great. Obviously, some they have to use leverage external products. So that's where we come in. The way I encourage them to do is, I selfishly, I want them to start trading desk on compute. The more people trade, the better for me, right? Selfishly. But same time, it's important for people to understand GPU trading, it's not like you can just move someone from oil or electricity with no background context job into GPU compute futures. There's a lot of context where number one, GPU, it is not a homogeneous product. Number two, you have to understand the use cases for A100, H100. Right now, they're not that correlated. Is that right? Maybe that's not right. I don't know. There are use cases, which they're pretty separated. But maybe their use cases, they can be transferred. And also, there's a software layer to this, right?

[19:05] **Carmen Li**
So right now, you can argue certain use cases, some large models cannot be deployed and The legacy chips, but doesn't mean six months later you cannot do so. As the software layer compression, model compression gets better, optimization gets better, things can change. So really understand not just the hardware configuration, this local supply-demand curve for the server itself, also the software layer. That's kind of critical, right? That's really changes supply-demand curve and all the way to the user behavior. So it's going to take some time since we have engaged with a lot of participants. Make sure they have the right setup.

[19:42] **Tracy Alloway**
I have what is possibly a dumb question, but the compute futures, how are those actually settled? Because I have like images in my mind of taking physical delivery of like maybe one of those big serverless chips.

[19:54] **Carmen Li**
I'll get a serverless wafer. That'll be fun. So for the CME futures, we'll be financially settled, just like the traditional oil settlement process goes. Four contracts, obviously we do four right now at Compute Exchange, but we're always open to do physical delivery features, especially given we do have Silicon Mark, which is GPU benchmarking. So imagine in the future you can do, hey, I want a 20 grade A, B200, this configuration, this shape of servers in US East. And then at the end, we'll get that. Well, usually API calls, so you don't get physical and it's not as cool as physically give you a waiver, but you get API calls.

[20:33] **Tracy Alloway**
One can dream.

[20:34] **Joe Weisenthal**
How do you literally trade it? As in like, let's say there's probably some very bright people in the room, now with an institution, when it's all listed and everything, does it need to go through like a futures broker? Is it like a, could it be like a prediction market where you just go to the website? Like what is the actual, How does someone actually get in this? Setting aside whether they're sophisticated enough of whether they know what they're doing. A lot of people trade who have no idea what they're doing. Yeah, setting all this aside, yes, you know, only trade what you know. But like, what is it through a prime broker? Like, how will people actually be able to participate in this market?

[21:08] **Carmen Li**
The beauty of CME is you can do the same thing you're doing now, trading CME products.

[21:14] **Joe Weisenthal**
Okay.

[21:14] **Carmen Li**
The same process, same process, same margin. That's why you get great margin optimization, right? Everything is BAU. It's no different. We don't have anything right now.

[21:25] **Joe Weisenthal**
So any commodities broker that someone has, they will be able to, on that platform, they will have access to these instruments.

[21:32] **Carmen Li**
Exactly right. We make it easy for people.

[21:35] **Tracy Alloway**
Would you be upset if a prediction market set up a GPU price contract of some sort with that into your business?

[21:42] **Carmen Li**
Not at all. So we actually worked with PolyMarket last year. Someone actually listed my product at PolyMarket without my consent. It's always started like that. And then someone told me that. And then we reached out to PolyMarket and said, hey, do you want to do something more real? So we did February settled and April settled a few contracts. I'm on PolyMarket just to test the water, right? Obviously, we're exclusively with CME right now. But yeah, so I think obviously you have to do it right licensing, nominal palliative, right, all the right things. Yeah, I, you know, I don't think Mark can do whatever they want. And then people will choose the best product for them to use.

[22:23] **Joe Weisenthal**
Setting aside the financial instruments for the moment, when people think about AI and they think about the use of GPUs, they mostly still probably in their mind think of like OpenAI, Anthropic and Google basically. That's kind of it. But obviously, as you've stated, like the world of entities that serve inference in some form or another is much greater than these three companies that we talk about. Talk to us a little bit more about what the actual world of inference provision looks like outside of the big household AI name.

[23:00] **Carmen Li**
So the ones you mentioned, they mostly are closed-source models, as we call it, right? But they do have some open-source versions, but they're famous for their closed-source models. So we actually track 300 open-source, open weights, closed-source models globally from pricing and consumption point of view. It is really interesting if we have actually, you know, we haven't really formally launched LLM token indices, you can currently look at Bloomberg, and it's on Bloomberg. What's interesting is, People are... depends. It's all based on your choices. Right now, the price actually doubled. Final indices found out from December 1st last year. It's like $2.21 per million token. It's a mixture of input, output token prices, average weighted by consumption by basket models. It's not here. This is GPU, unfortunately.

[23:52] **Joe Weisenthal**
Since we have this specific chart up right now, what is the y-axis in this chart showing?

[23:59] **Carmen Li**
So you're looking at the dollar per GPU per hour rental rate on demand for three chips. The top one, the yellow line, is B200 neocloud on demand per GPU per hour. Sorry, it's a mouthful. The line, the yellow line, is interesting, right? So every new chip we came out, Based on historical data, A100, H100 usually came out to be high and then comes down as more supply came live and then price came down and then stabilizes. So that's the trend we have observed for A100 and then for H100. So when B2Country came out, we published the data last year at Bloomberg, early this year, the price was high and it came down, which is kind of what I expected, but the slope was Less steep than I expected. I was like, hmm, that's interesting. The slope wasn't as steep. And then quickly observe the price just came up. And now it's higher than the initial open, whatever you call that, right? Launch prices.

[24:55] **Carmen Li**
That shows you demand supply curve in a different stage than whatever stage we had before. So the A100, the red line is H100, NeoCloud on demand per GPU per hour rate. So you can see the price came down last year a little bit. Sorry about the scale. So you don't see much, but it came down and came back up quite a bit. I think the last three months came up to like 8% for the H100. The A100 is the oldest chips among the three, right? They're pretty, you know, pretty much a commodity at this point. The price came down, they stabilized, but the price came up about 10-15% for the past three months. Remember the A100, right?

[25:36] **Tracy Alloway**
Yeah.

[25:36] **Carmen Li**
They're not the latest and greatest at all. So this also tells you supply demand curve shifting.

[25:41] **Tracy Alloway**
Oh, yeah, actually, that reminds me, could you talk to us, because you're doing refurbishment of chips as well, right? Like, which seems like challenging in many ways, and kind of reminds me a lot about like, sort of Carvana model of compute or something like that. How are you actually doing this? Like, how does that business work?

[26:01] **Carmen Li**
So This is cool in two different things. One is, for people come to Compute Exchange saying that, hey, I want to, you know, it's your new cloud provider, right? If you get a piece of land, you again, a GA co-location, great, congratulations. Now your option is, number one, should I get the latest and greatest? The B300, the GBs, the VARU, and wait for a few months? Or do you want to get ready for the trips and turn around maybe sooner, right? Then to you, it's become ROI calculation for the most part, right? What's your expected You know, future revenue generation, what's your residual value calculation, how much you can purchase by, right? It's actually pretty simple cash flow based ROI calculation. So, the way we approach residual value and refurbished transaction is, you know, based on ROI, you know, this is your potential break-even. Look at the H100, right? Obviously, you're not going to charge as high as B200, but your cost base is also lower.

[26:58] **Carmen Li**
So, you can do the future, you assume a few years of forward contract signing, three years, discounted cash flow back. That's your residual value now, right? So we do that calculation with people so they understand, hey, what's the value supposed to generate, and then what's the trading market prices for refurbished or reused GPU. Again, you have to test to make sure things work, and there's other nuances to that. But we help with the understanding of the whole residual value. And that's what the whole bubble thing came about.

[27:25] **Joe Weisenthal**
What month was it last year? When like everyone got really obsessed with like the lifespan of chips.

[27:32] **Carmen Li**
November, December.

[27:33] **Joe Weisenthal**
Michael Burry like tweeted something about he's like, oh, the lifespan, they're like, right, and everyone was freaked, spent like three weeks free and then moved on from that conversation, right? Like that was like, What do we know about chip lifespans? Are there misconceptions out there about how long these can be productive?

[27:51] **Carmen Li**
I got interviewed a few times, but I don't, I mean, I'm not important, I still am not important, but back then I was even less relevant. I was telling reporters, I was like, look, I don't know what data you're looking at, based on my, I actually have blogs on my website, which is completely, you can just search for it. Last year, because of that conversation, I want you to curve later on, the second year H100 resale value for refurbished chips about $0.85 on $1. So a year later, you can sell $0.85 on $1. That's pretty good, I would say. The third year is $0.84 on $1. I think my car depreciate way more than that, right? And I drive my car for whatever, 10 years. So I have the data, but again, I'm not going to argue against narrative, which is...

[28:34] **Joe Weisenthal**
But there's a fairly decent drop from year one to year two. But after that, you see a general level...

[28:41] **Carmen Li**
That's November-December analysis. Right now, it's a little different. I haven't refreshed the study, but our code is there. If you're my data client, if you run my code, you get a number right away. Another thing I want to point out is L40s. They're like, you know, the OGs, right? At that time, people still used them. They charge you, Hyper-CLI charges you 40 cents per GPU per hour. So, you know, I don't know about two years where's that number coming from, but I will do that trade every single day. You sell me your two years old at $0.10, I will buy it.

[29:11] **Tracy Alloway**
There's a sort of big question looming in the background of a lot of these discussions, which is the B question, I guess, whether or not we're in an AI bubble, right? And you sort of touched on it earlier. You have all this granular data on how people are actually using compute, GPU prices, all of that. What's your take on the big question?

[29:33] **Carmen Li**
So as an index provider, I cannot give any full guidance, nor do I know, right? So the way I look at it is we have defined a bubble, right? So you look at a stock bubble, right? The NASDAQ showed up 200%, it came back down to 84%, whatever back then. It's a bubble, right? The way I look at bubble is your valuation Can your future cash flow support today's valuation of yours? Right? So then I'm not talking about like OpenAI and everyone else valuation. I'm not VC. I don't understand that process. The way I look at GPUs, the machines, it's actually pretty simple. Look at future cash flow of your forward contracts and then you discount it back. Can you get your money back for the price you pay? It's actually pretty straightforward for the machine level.

[30:28] **Carmen Li**
But to your point, you can say, hey, what happened if demand dropped? No one's going to use your whatever things you have. But remember, the forward contract is a signed contract. If you have that, you kind of know. Obviously, if you have things, the biggest concern is People have concern overbuilt. If overbuilt, then by theory, then all your prices will come down because it's oversupply of the market, right? So then you talk about supply-demand equilibrium. How do we know about future demand of GPUs, right? I don't know that. Everyone's guess is better than mine, probably. The way I look at it, it's not It's not that easy to bring any GPU online, right? You hear all those sites, big data center bill, $25 billion invested, but they don't translate to immediate GPU availability, right? In the servers, which have to be waitlisted, if you buy brand new stuff, co-location, you need optic fiber.

[31:28] **Carmen Li**
So it's a lot of, unfortunately, a star has to be aligned.

[31:32] **Tracy Alloway**
But people can default on contracts, right? So even if you have a long term contract signed, like that could not work out. Could you envision like credit default swaps or something in the compute market?

[31:45] **Carmen Li**
So that happens in every other markets, right? Every market, if you do OTC trade, you have the risk someone will defraud you, doesn't matter who they are, right? So there's a lot of mechanism to hedge that. The things you cannot hedge is GPU cost, right? The price you entered. So that's something exactly what CME futures is for. Have the transparency, the liquidity, and then the easiness of trading in and out and hedge your position.

[32:12] **Joe Weisenthal**
Herman Li, thank you so much for joining us.

[32:14] **Carmen Li**
Yeah, thank you, it was great.

[32:29] **Tracy Alloway**
That was our conversation with Carmen Li of Compute Exchange and Silicon Data recorded live at our New York show. I'm Tracy Alloway. You can follow me at Tracy Alloway.

[32:39] **Joe Weisenthal**
And I'm Joe Weisenthal. You can follow me at the stalwart. Follow our guests, Carmen Li at Carmen Li. Follow our producers, Carmen Rodriguez at Carmen Armand, Dashiell Bennett at Dashbot, Kale Brooks at Kale Brooks, and Kevin Lozano at Kevin Lloyd Lozano. And for more Odd Lots content, go to Bloomberg.com slash Odd Lots. We have a daily newsletter and all of our episodes. And you can chat about all of these topics 24-7 in our Discord, discord.gg slash Odd Lots.

[33:05] **Tracy Alloway**
And if you enjoy Odd Lots, if you like it when we do these live shows and talk about the birth of a new market, then please leave us a positive review on your favorite podcast platform. And remember, if you are a Bloomberg subscriber, you can listen to all of our episodes absolutely ad free. All you need to do is find the Bloomberg channel on Apple Podcasts and follow the instructions there. Thanks for listening.

[33:38] **Unknown Speaker**
Thanks for joining us.

[33:56] **Speaker 2**
Hi, I'm Barry Ritholtz inviting you to join me for the Masters in Business podcast. Every week we bring you conversations with the people who shape markets, investing, and business. I speak with CEOs, Nobel laureates, market innovators, and legendary investors. Whether you own stocks, bonds, real estate, commodities, even crypto, these are discussions you absolutely need to hear. Subscribe to the Masters in Business podcast on Apple, Spotify, or anywhere you listen.

