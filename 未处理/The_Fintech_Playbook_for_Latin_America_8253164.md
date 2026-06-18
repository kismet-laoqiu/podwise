---
podcast: "The a16z Show"
episode: "The Fintech Playbook for Latin America"
link: https://podwise.ai/dashboard/episodes/8253164
publish-time: "2026-06-17"
save-time: "2026-06-18"
---

# The Fintech Playbook for Latin America

## Summary

Adi, a Colombian fintech platform, serves over 3 million consumers and 50,000 merchants by providing integrated credit, payment, and banking services. Founder and CEO Santiago Suarez emphasizes the necessity of building a robust technology foundation, specifically through a monorepo architecture and event-sourcing, which enabled the company to scale AI-driven operations efficiently. By prioritizing internal organization and maintaining a high bar for talent, Adi successfully automated 100% of customer service queries and merchant onboarding, achieving significant cost-to-serve efficiencies. Suarez highlights the importance of being contrarian in market strategy—choosing to focus deeply on Colombia rather than spreading across multiple regions—and advocates for explicit, written communication to maintain organizational alignment. These strategic choices allowed the company to navigate complex financial infrastructure challenges while fostering a culture of rapid, AI-first innovation that continues to drive economic inclusion.

Takeaways:
1. Adopting a monorepo architecture provides a critical advantage for AI integration by consolidating the entire codebase into a single repository, which significantly enhances an agent's ability to ingest context and reuse components.
2. Operating a company in English within a non-English speaking market serves as a powerful cultural filter that attracts elite talent and signals a commitment to global professional standards.
3. Prioritizing AI deployment in high-stakes, legally complex areas like compliance creates robust data pipelines that provide a scalable foundation for automating simpler tasks like customer service.
4. Replacing complex, multi-layered OKR systems with a single "North Star" metric forces organizational alignment and prevents the dilution of focus on the most vital business objectives.
5. Building an entire proprietary technology stack in a market with fragmented financial infrastructure creates a durable competitive moat that is nearly impossible for incumbents to replicate.
6. Evaluating product managers exclusively on Net Promoter Score (NPS) rather than P&L metrics shifts the internal culture toward a relentless focus on customer experience and service quality.
7. Integrating AI agents into core operations enables companies to achieve exponential growth while maintaining a lean headcount, often running significantly below traditional budget and staffing projections.
8. Ignoring conventional wisdom—such as the expectation to expand across multiple countries simultaneously—allows for deeper penetration and higher alpha in a single, massive market.

## Chapters

### [01:33] Chapter 1: Career Foundations and Lessons from Early Startup Failures

Early career experiences, including a stint at a probabilistic computing startup and a six-year tenure at JP Morgan, provided critical lessons in organizational structure and leadership. Navigating the failure of a first startup highlighted the necessity of internal alignment and clear goal-setting. Observing high-level operations at JP Morgan served as a university for understanding financial services and company management, ultimately shaping the approach to building a scalable, well-organized fintech platform.

### [07:03] Chapter 2: Market Entry Strategy and the Colombian Fintech Opportunity

Entering the Colombian market required ignoring conventional wisdom that favored larger markets like Brazil or Mexico. High smartphone penetration and a strong tradition of installment payments created a unique opportunity to improve customer experience in a fragmented financial landscape. Adopting the "Caspi" model from Kazakhstan—focusing on a single country, prioritizing Net Promoter Score (NPS) over traditional P&L metrics for product managers, and maintaining extreme focus—proved essential for building a sustainable, high-growth marketplace and payments platform.

### [16:47] Chapter 3: Building an AI-First Infrastructure and Operational Stack

A foundational decision to use a monorepo architecture and event-sourcing with Kafka enabled the seamless integration of AI at scale. Rather than starting with generic use cases, AI implementation began with legal and customer service, where the need for rapid, accurate responses to regulatory actions like "tutelas" provided a high-stakes environment for training models. These pipelines now handle 100% of customer service queries with an 80% resolution rate, demonstrating the power of building a proprietary, data-rich technical foundation.

### [25:51] Chapter 4: Talent Acquisition and Remote-First Organizational Culture

Attracting world-class talent in a remote-first environment is achieved by running the company in English, which acts as a premium signal and raises the bar for performance. This approach ensures that all internal context is explicit, which is a critical prerequisite for effective AI agent deployment. By combining high standards with a commitment to training young talent, the organization maintains a lean, high-velocity team capable of pushing the envelope in financial services from a base in Bogotá.

### [34:08] Chapter 5: Operational Discipline: North Star Metrics and Written Documentation

Moving away from heavy, multi-layered OKRs in favor of a single North Star metric—such as profitability—streamlines decision-making and ensures company-wide alignment. This focus is supported by a culture of writing everything down, which forces clarity of thought and provides the necessary documentation for AI agents to function effectively. Treating profitability as a baseline expectation rather than a periodic goal allows the team to maintain focus on long-term innovation and complex problem-solving.

### [42:51] Chapter 6: Future Vision: Scaling Financial Inclusion and Agentic Operations

The next five years will focus on scaling financial inclusion across multiple countries while transitioning to an "AI-native" operating model. The goal is to redefine human resources as "human and agentic resources," where productivity is driven by the synergy between people and autonomous agents. Maintaining a sense of joy and wonder while pushing the envelope of what is possible in financial technology remains the core driver for the company's continued growth and impact.

## Q&A

### Q1 [Angela Strange]: Why did you decide to build Addi in Colombia, and what did outside observers get wrong about that market?
A1 [Santiago Suarez]: I was in Colombia at the time and realized that being too familiar with U.S. financial regulations actually hindered my creativity; I was constantly seeing reasons why a startup would fail based on U.S. law. In Colombia, I saw two massive opportunities. First, smartphone penetration was skyrocketing, providing a distribution device at zero marginal cost. Second, there was a strong cultural tradition of paying over time, but the existing user experience was abysmal—it involved fingerprinting, taking photos, and calling two personal references just to buy a t-shirt. I realized the bar for customer experience was incredibly low, and by applying better technology, we could solve real pain points that incumbents were ignoring.

### Q2 [Angela Strange]: Why did you choose a monorepo architecture over microservices, and how has that influenced your ability to adopt AI?
A2 [Santiago Suarez]: When we started, microservices were the industry standard, but I hired a world-class CTO who pushed for a monorepo. The primary advantage is that all our code exists in a single repository, which makes it significantly easier for AI agents to read, understand, and interact with the entire codebase. It also provides extreme economic advantages by eliminating duplication and allowing us to reuse components automatically. With only 60 product engineers, we are able to support a massive product surface area because our architecture is unified.

### Q3 [Angela Strange]: How did you approach integrating AI into your operations, and why did you start with the Legal department?
A3 [Santiago Suarez]: We decided to start with Legal because the stakes are incredibly high in Colombia—we face "tutelas," which are emergency constitutional actions that require a response within 48 hours, or the CEO risks jail time. We built robust RAG (Retrieval-Augmented Generation) pipelines that ingest data from our financial core, transaction logs, and customer interactions to draft responses. It was a six-month investment to build those pipelines, but it taught us how to handle complex, high-stakes data. Once we mastered that, building our V1 customer service agent—which now handles 100% of queries and resolves 80% without human intervention—was much faster.

### Q4 [Gabriel Vasquez]: How do you attract and retain world-class talent in Colombia, and how does your "English-first" policy play into that?
A4 [Santiago Suarez]: We run the company in English, which is counterintuitive for a local business, but it serves two purposes. First, it allows us to attract non-Spanish-speaking global talent. Second, it acts as a premium signal to local talent—it raises the bar and signals that we are doing serious, world-class work. We also operate as a remote-first company, which is a competitive advantage for AI adoption because it forces all context to be explicit, making it much easier for our internal agents to access and process information.

### Q5 [Gabriel Vasquez]: What lessons did you take from your meeting with the CEO of Kaspi in Kazakhstan regarding focus and metrics?
A5 [Santiago Suarez]: The most important lesson was that for a company with under a thousand employees, NPS is a terrible metric; you should instead listen to actual customer service calls. We now pull two random transcripts every week for our business reviews to stay grounded in the customer experience. He also taught us that you don't need to do everything at once. He advised us to ignore equity investors for 5 to 10 years while we focus on building a high-conviction, contrarian business. That clarity of purpose is what allows us to announce a bank account, next-day shipping, and POS integrations all in one event.

### Q6 [Angela Strange]: Why did you move away from a long list of quarterly OKRs to a "North Star" metric?
A6 [Santiago Suarez]: I found traditional OKRs to be incredibly heavy—if you cascade them, you end up with 150 things to track, and no one knows what the priorities are. During the summer of 2022, when equity capital markets tightened, we needed to become profitable. We used a single North Star metric—starting with risk-adjusted margin, then gross margin, then EBITDA—to focus the entire company. It worked so well that it became a permanent expectation, like showing up to work in appropriate clothing. Now that we have multiple business lines, we track at most three L1 metrics; if everyone in the company can't name them, you have too many.

### Q7 [Angela Strange]: You are very systematic about writing everything down. What drove that, and how does it benefit you now?
A7 [Santiago Suarez]: The original insight came from studying Amazon’s culture of memos and wanting to avoid the "PowerPoint culture" of consulting where slides are used to mask a lack of clear thinking. I have a personal requirement: everyone must be able to articulate the "why" behind their decisions. When we became a bank, I had to write a memo explaining why it was a good idea because my management team didn't understand it. Now, in the age of AI, this is a massive advantage because all our SOPs are already written down, which makes them perfectly formatted for our agents to ingest and execute.

### Q8 [Gabriel Vasquez]: If you could go back to the start, what advice would you give yourself about building a company?
A8 [Santiago Suarez]: First, remember you are a technology company, not just a service provider; that is where your equity value compounds. Second, go a bit slower at the beginning. We had some near-death experiences with fraud because we were moving too fast during the "go-go" years. Third, be contrarian. If you are a consensus play, there is no alpha. Many people told us to expand to Brazil and Mexico or build a thin layer across many markets, but we chose to go deep in one market. Don't let your ambition fall prey to conventional wisdom.

### Q9 [Gabriel Vasquez]: How do you manage to maintain high velocity and efficiency with a lean team?
A9 [Santiago Suarez]: We are currently running 150 heads below our budget while exceeding our growth targets. We treat technology as the primary driver of efficiency. For example, we used to spend weeks agonizing over how long it took for code to compile; by treating that as a major problem, we saved thousands of engineering hours. We also prioritize building our own stack—I personally provisioned my own cloud instances and built my own DevOps tools to ensure I understood the end-to-end architecture. This allowed us to build our own transformers and agents rather than just relying on third-party wrappers.

### Q10 [Angela Strange]: Looking five years ahead, what is the vision for Addi?
A10 [Santiago Suarez]: We need to be a force for financial inclusion at a scale two or three orders of magnitude larger, across many more countries. We will be an AI-native company; I’ve even discussed renaming the head of HR to the "Head of Human and Agentic Resources" because we are managing the productivity of both people and agents. Most importantly, I want to maintain the sense of joy and wonder we have today. If the day comes that I can't push the envelope, I’ll look for a different job, but as long as we are building crazy things and empowering people in places like the Amazon forest to grow their businesses, I’ll be giddy to go to work every day.

## Highlights

1. [08:04] I had been so into the matrix that all I could see were the ways in which a startup would fail.
2. [14:17] NPS for a company with less than a thousand employees is a terrible metric. You should just listen to customer service calls.
3. [15:34] This is a very unusual play. Equity investors will not understand this. Just ignore them for five to 10 years.
4. [37:02] Don't let your ambition fall prey to commercial wisdom. If you're a consensus play, there's just no alpha.

## Keywords

1. **Monorepo**: A software development strategy where all the code for a project or company is stored in a single repository. This approach simplifies code sharing and reuse across different parts of an organization. In the podcast, it is highlighted as a key architectural decision that helped the company scale its technology efficiently.
2. **Buy Now Pay Later (BNPL)**: A type of short-term financing that allows consumers to make purchases and pay for them over time in installments. It is a central service provided by Adi, particularly useful in markets with limited access to traditional credit.
3. **LLM (Large Language Model)**: A type of artificial intelligence trained on vast amounts of text data to understand and generate human-like language. The speaker discusses using these models to automate complex tasks, such as legal document review and customer service interactions.
4. **Event Sourcing**: An architectural design pattern where every change to an application's state is captured as a sequence of events and stored in a log. This allows the system to reconstruct its state at any point in time. Adi uses this to track every interaction, from shopping cart additions to financial transactions.
5. **Kafka**: An open-source distributed event streaming platform used for high-performance data pipelines and streaming analytics. It serves as the backbone for Adi's event-driven architecture, enabling the company to ingest and process millions of events daily in real-time.
6. **Tutelas**: A specific type of emergency constitutional legal action in Colombia that allows citizens to protect their fundamental rights. Companies are required to respond to these actions within a 48-hour window. The podcast notes that Adi uses AI to automate responses to these time-sensitive legal demands.
7. **RLHF (Reinforcement Learning from Human Feedback)**: A method for training AI models where the system is fine-tuned based on feedback provided by humans. This process helps ensure that the AI's outputs are accurate, safe, and aligned with specific company standards. Adi applies this technique to improve the performance of its internal customer service agents.
8. **Caspi**: A highly successful fintech company based in Kazakhstan that operates a broad platform spanning payments, e-commerce, and banking. The founders of Adi studied Caspi's business model and strategy to inform their own approach to building a "super-app" in Latin America.
9. **Alpha**: A financial term used to describe the ability of an investment strategy to beat the market or generate excess returns. The speaker suggests that by avoiding "consensus plays" and pursuing unique, contrarian ideas, a company can create significant value.
10. **NPS (Net Promoter Score)**: A widely used metric that measures customer loyalty and satisfaction by asking how likely customers are to recommend a service to others. While often used in business, the speaker mentions that for smaller companies, listening directly to customer service calls can be a more effective way to gauge true sentiment than relying solely on this score.

## Transcript

[00:00] **Speaker 1**
you Don't let your ambition fall prey of commercial wisdom. If you're a consensus play, there's just no alpha. We serve over 3 million consumers, over 50,000 merchant partners. We have incredible cost to serve economics, over 200 agents in production. We built a company on a monorepo as opposed to microservices. Monorepos today are all the rage. Anthropic's built on a monorepo. Google obviously famously is a monorepo company. When we started the company, microservices was where it was at.

[00:23] **Angela Strange**
So why did you make the decision? What gave you the forethought to make it?

[00:27] **Speaker 1**
I hired the best CTO in the business.

[00:30] **Angela Strange**
organization culturally moving as quickly as you have.

[00:33] **Speaker 1**
It's basically a combination of two things. We have a very clear view of where we are and where we want to be. We have been extremely explicit with folks about standards and expectations. It's not gonna be easy. It hasn't been easy. But.

[00:47] **Unknown Speaker**
Building a technology company in Latin America often means solving problems that don't exist elsewhere. Fragmented financial infrastructure, limited access to credit, and underdeveloped software systems create challenges, but also opportunities to rethink how commerce and financial services work. Over the last several years, Adi has grown from a buy now pay later product into a broader platform spinning payments, commerce, logistics, and banking. Angela Strange and Gabriel Vasquez speak with Adi founder and CEO Santiago Suarez about financial inclusion, technology infrastructure, AI, and building one of Latin America's most ambitious fintech companies.

[01:33] **Angela Strange**
We're here today with Santiago Suarez, the founder and CEO of ADI. ADI is a buy now pay later marketplace and payments platform in Colombia and now just recently a bank. And Adi has served over 25% of the population. Welcome to the show.

[01:50] **Speaker 1**
Thrilled to be here.

[01:51] **Angela Strange**
Amazing. All right. So for those in our audience who may be less familiar with Adi, can you give us a sense of what does the company do now and what scale are you at?

[02:01] **Speaker 1**
Absolutely. So we provide consumers and merchants with financial solutions such as credit at the point of sale, instantaneous payments, logistics, We just got our banking license. So you should think of it as the kind of elemental fabric of commerce and financial services in one of the fastest growing Latin American economies. Size-wise, we serve over 3 million consumers, over 50,000 merchant partners. That's a little bit about the scale of ADI and what we do today.

[02:27] **Angela Strange**
Okay, so we're going to talk a lot about ADI. I think it's interesting to talk about your career pre-ADI. So you're from Colombia. You came to the U.S. to go to college. You joined the startup as a first employee and you're pretty public about being fired from said startup and then left very surgically created a list of the 10 best operators in your mind and you wanted to go work for one of those and you chose Jamie Dimon. So maybe walk us through the lessons from those experiences that relate to what you're doing now.

[02:56] **Speaker 1**
Yeah. It really starts with coming here for college. I think I've been increasingly open about this most recent years, but for a while I was like, no one needs to know this. But the first time I ever left Columbia was to come to college. And I came to the U.S. for college on a full ride because my parents couldn't afford college in the U.S. certainly and most places in Columbia. So that to me was... Probably the first time that I could really see doing something that no one thought was possible. I mean, to the degree that I wrote my college essays on a borrowed computer because we didn't have a computer because in that particular case, those years were pretty tough. We didn't have one. So I had to borrow someone's computer to write the college essays and be able to go from doing that to just getting a scholarship to this incredible place and it remains incredible more so at the time. For an undergraduate education, it just really changes your definition of what's possible. I think that also led me to work at Navia, the first startup.

[03:50] **Speaker 1**
Navia was doing probabilistic computing back in 2010. And we used to say this, by the way, 16 years ago, we used to say our programs were so special because every time you run them, you get a different output. It was back in 2010. And we were pre-transformers, pre-ImageNet, pre all these things. And we're out there talking to investors being like, oh, our programs run and give you a different answer every time because they're probabilistic. This is how AI is going to happen. That was about the one thing we had going for ourselves there. But I was so excited about the potential of that technology. We were just a couple decades early. And then to your point, we had four co-founders. And in the 12 months I was there, we had four or five CEOs. And I was the CEO for 35 days at the end of that stint. And then I decided that what we needed was to fire a co-founder because he wasn't doing a good job in my 23-year-old head. So I talked to the right people supposedly to gather support.

[04:49] **Speaker 1**
And I fired him and within 24 hours, the four co-founders were like, yeah, that's cute, but you're out of here. And I think the lessons there, one was, I mean, there's a non-obvious one, which is obvious, which is, well, the power of AI. The second was the power of getting organized internally to pursue a goal. And I think one of the things that we've been able to do at Addy well, in spite of some challenges through the years, is being very good at organizing ourselves. I was just having breakfast with one of our board members and we brought our new CFO. And the new CFO has an 11 year career at Melly and this board member asked him, hey, what is the thing that surprised you the most? And he's like, how well organized the company is. So I think that was one of the core insights was like, there's got to be a better way. And that speaks to them, okay, how do I want to do this? And there were two things I knew about starting a company. One, I wanted to do it. Two, I never wanted to do it on a visa.

[05:49] **Speaker 1**
Because one of the challenges in Navia was like, for a while, the government denied my H1B, then I had to re-get it. So I was like, I need a green card if I'm ever going to do that in the US. That automatically means bigger company, lower upside, but lower downside, you can stay there. And then the third thing, to your point, I was like, Well, I'm going to go see how great CEOs operate because clearly I have no idea what I was doing in my 35 days as a CEO of a five person company, but someone else had done it. So I wrote a list and we had Costco in it. I had Amazon in it. I had Wynn Casinos in it. It wasn't even financial services really. It was just who are these incredible people and how do they operate and I basically leveraging McKinsey, Yale, everyone I knew, I just try to get in a position to get a job. We're somewhere close to these people. And the first one I came up with this kind of legendary strategy group back at the time, which was 10 people at JP Morgan because Jamie hated consultants.

[06:47] **Speaker 1**
So he had banned all consultants, but he had a strategy group of 10 people. And I was like, okay, well, then that feels like a good place to go learn. And I was there for six years and it was incredible. It was like a whole university in how to run companies and how to think about financial services.

[07:02] **Angela Strange**
Amazing. All right, so I want to fast forward to starting Adi. And I think you've done a few things that are usual, but most founders when they look at Latin America, most investors when they look at Latin America, they expect founders to start in Brazil, which is the largest market, then Mexico. Obviously, you're from Colombia, but decided you were going to do Colombia. And I think the view at the time was Columbia is just too hard. Like payments are mostly cash, 65, 70%. Less than 20% of people even have a credit card. And then a small number of banks own everything. And so what did you see that gave you the confidence to enter this market? And what do you think the outside observers get wrong?

[07:44] **Speaker 1**
So the answer is on why Columbia. Hindsight is wonderful and there's so many reasons. Part of it was I was in Colombia and I had landed in Colombia because I had followed my girlfriend and wife and I refused to be employed in Colombia. And I actually think being in Colombia was instrumental for being an entrepreneur because I knew too much about U.S. financial services. And every time someone would give me an idea in the US, I'd be like, the Bank Holding Company Act of 1960 actually makes this unworkable, or Durbin will make sure this doesn't work, or here's how you don't understand SWIFT. And I had just been so into the matrix here that all I could see was the 10 ways in which your startup is going to fail. Had I been that into the matrix in Colombia, I would have been like, yeah, your company is never going to work out, knowing what I know now. But I didn't. So I think a little bit of ignorance is always bliss. A little bit of being the right place, right time and refusing to be an employee. But there were two things that I saw that were very, very important.

[08:42] **Speaker 1**
The first one is It's extreme amounts of technological adoption. And, you know, you're on our board, so, you know, see, we have these metrics and we say, hey, there's more smartphone per capita than Brazil and Mexico, which is incredibly powerful, right? 75% of Colombians have a smartphone. But more than that, I remember in a three-year period from 2014 to 2016, smartphones went from being the thing that my banking friends had locally and always three years behind the models we had in the US to being something everyone had. And when you think about banking in particular, distribution has always been the issue with banking. That's why branch networks are so valuable. And that's why neobanking in the U.S. has been so challenging because you have these very embedded distribution networks, particularly in consumer, I should say. But I was like, wow, we now have a distribution device in everyone's hands at zero marginal cost of distribution. So I was like, inside one, I was like, this is incredible.

[09:36] **Speaker 1**
And then the second thing to your point was, this is a country that has this very strong pay over time tradition, but no real work around it. The only thing was Visa and MasterCard had actually changed their switches and rails to enable installments, a handful of countries, right? Brazil, Korea, Turkey, us, where that is the default. So it was like those two things. I was just like, you know what, there is a great opportunity here. And the last and most important one, the UX. At the end day, UX really matters. And when I say UX, I mean UX not in the It's a black turtleneck, beautifully designed thing, but UX in customer pain. And I always give two examples. One is I went to buy a t-shirt on installments and it took me 22 minutes because they had to fingerprint me. They had to take two photos of me. They had to call two of my friends. And then they would only do this during working hours.

[10:30] **Angela Strange**
Wait, pause on that for a second. I think that's very unintuitive. Why are they calling your friends?

[10:35] **Speaker 1**
That's basically a way of like, what's your personal reference, right? So bankers literally just making sure they exist.

[10:40] **Angela Strange**
So you're trying to buy a retail purchase and the KYC is literally phone a friend.

[10:44] **Speaker 1**
Two friends.

[10:44] **Angela Strange**
Yeah.

[10:45] **Speaker 1**
Not one, two. And then fingerprinting you and taking photos of you and all these things. And you're just sitting there like, okay, there's got to be a, bar is very low. And then the other thing that I found asinine was that banks would charge you to use their online banking. And not to use them to like wire money, to access it. So my original bank account in Colombia, I was able to enter my online bank portal twice in a month. But after the third time, they would charge me like 20 cents. And I was like, this makes, first of all, why? Secondly, now it means I have to go to the branch where I am more expensive to serve than if I'm self-serving myself or call you. Like any other channel service is more expensive. Why are you charging me to use the channel that for you is the most expensive? But that just gives you a little bit of that dynamics of the market. Now, I think that's what we saw originally. And I thought, wow, this is a great test bed. I will confess what I didn't see was how big the opportunity was.

[11:44] **Speaker 1**
Even nowadays, I'm like, it's huge. But even at the time, I was like, okay, we'll be able to build a good base, but then we got to go abroad, which we did eventually. But nowadays, I'm like, no, this is a massive market.

[11:57] **Speaker 2**
And Santi, there's an example of a global company that I want to talk to you about how you reached success by just focusing on one company and in one country, that's Caspi. And, you know, the story goes that you messaged the CEO four times on LinkedIn before he replied. And then you flew to Kazakhstan to meet him, to spend time with him. We'll be curious to if you can share a little bit more of those lessons on having spoke to him and find somebody that found success only focusing in one country.

[12:27] **Speaker 1**
Yeah, so I give a lot of credit to one of our investors who introduced me to Caspi well before. They are now a little bit known in fintech circles. At the time they were not. And when we exited Brazil. I think everyone was very supportive, but I think even those folks who were supportive were worried. Like, you know, what's going to happen? These guys were so excited. They were like, this is great. We're very excited. By the way, we've been telling you to do this. The right comp is this company in Kazakhstan. I'm like, okay, great. But they were public in London, so we had a lot of info. So we started reading about them. And then what Daniel, my co-founder, and I try to do every year is we try to take a trip. To see things. So we've done one to the Middle East. Obviously, the first one we did was to Brazil. And this time around, we said, well, let's go to Central Asia. We were in Central Asia. Everyone knows about Kazakhstan, but also Uzbekistan. It's incredible. In Uzbekistan, there were like three Fintech unicorns.

[13:21] **Speaker 1**
Oliver Hughes, who was the long-term ThinkOF CEO, now runs, what's the name, TVC Uzbekistan. So we're like, let's go. The big prize is Caspi. So I started trying to get in front of this guy in many ways. I pinged one of the investors. I got sent to their IR team. But the way it worked was after three or four cold LinkedIn emails, he was like, okay, fine. I'm like, come. And then we go meet him and he was so generous. But she said there, he's like, what questions do you have? I was like, okay, great. Well, I shall ask you some questions. And then Danny and I just spent nine minutes with him and he was extremely, it was like, he just, you know, obviously public company CEO, but it's just like, just the way he thinks. And the, there were two, two important lessons for us. Number one, NPS. And when I say NPS, I don't mean it. He's actually been public about this where he's like, I think NPS for a company with less than a thousand employees is a terrible metric.

[14:21] **Speaker 1**
You should just listen to customer service calls. So, you know, weekly business reviews, we always start with what happened to the customer last week. And we have two transcripts pulled at random in addition to a number of battery of KPIs just on customer experience. And he was like, the first thing you need to think about is NPS. And in fact, they measure all their product managers on NPS alone these days. They don't have a P&L. And then the second thing that he said, and it was very useful, particularly as we think about our own product roadmap, he was like, everyone thinks you got to do everything at once. But you literally got on a board and he's like, that's not quite the way it works. Here's what we thought about structuring our roadmap, potentially think about it. That informs a lot of our product roadmap decisions because it's very counterintuitive the work we do.

[15:09] **Speaker 1**
You know, we had an event last week and we announced in the same event, a bank account, next day shipping and an integration with a third of the country's entire POS device fleet. I was like, in the same event, to the same audience. That's just not very intuitive. And then the third piece which he gave us, which, you know, we always take to heart, he was like, look, this is a very unusual play. Equity investors will not understand this. Just ignore them for five years to 10 years. And then one day you'll come out and they'll be like, why didn't you call me? And you'll say, I tried many times. And it was just this clarity of purpose, fighter focus, high conviction, serving a market in a different way. And then on the marketplace in particular, Caspi has an incredible job at owning e-commerce without logistics.

[16:02] **Speaker 1**
And it's not because we're tourists, it's because you wouldn't build A social network today, like you built Facebook in 2004, you wouldn't build a marketplace like you built. And we even certainly were a tiny company and smaller, but when we built Addy in the first iteration, we had to do all of our ID checks in-house. You remember this?

[16:24] **Angela Strange**
Yep.

[16:27] **Speaker 1**
We modularize some of it. We keep like the real valuable part, the algorithms, the software, but like for a commodity run-of-the-mill biometric check, there's great providers that'll do it. And zero equity value generated there. That's just a commodity. So thinking modularly is very important and that was another lesson there. Very productive trip.

[16:47] **Speaker 2**
Yeah, very productive. And that leads you to the next trip. You're here in New York. You're receiving an award from the fast company, most innovative fintech companies in the world. How do you achieve that from Colombia?

[17:02] **Speaker 1**
This is a big deal, and we were talking before the podcast that we travel very rarely these days, but this was worth the exception.

[17:15] **Angela Strange**
The investors and the world finally woke up past five years, to your earlier point.

[17:20] **Speaker 1**
Exactly. We've been named the third most innovative company in fintech by Fast Company globally. Look, I think there's obviously a little bit of our being a little more disciplined in telling our story, but the real story is in the last 24 months, a lot of our long-term investments have really paid off and have allowed us to ship extremely exciting product, right? So, you know, we built a monorepo based unified data architecture company that once LLMs became workable, I'm not going to say very easy, but made it feasible to drive them at scale. So today we have a company that, as I mentioned, has the fastest growing marketplace, has one of the most viable and at scale closed loop payment networks in the country. We are in over a thousand cities, in a country with 1,100 cities, with our own payment rails. We do our own clearing, our own settlement, all in our own tech.

[18:20] **Speaker 1**
And then I think obviously because we live in the year 2026, we've done extremely attractive and powerful things in AI. So we built our own in-house agents that currently handle 100% of all customer service queries. They handle 100% and they resolve close to 80%. So full resolution, no human in the loops. There's not a lot of dispatching. Oh, the full resolution. The same thing on merchant onboarding. We have a merchant onboarding agent that allows us to board over 2,000 to 3,000 merchants a month. Same stuff, 100% handle rate, over 20% improvement in conversion. We're launching our own transformer later this year. So a number of these things that I think when you see it, We've always benchmarked ourselves against the best, and there are a number of things we've done that I think are now putting us in that direction.

[19:14] **Speaker 1**
I mean, there's a reason we run the company in English, which is we always run as Stalin, even though we're now in Colombia. It's very counterintuitive that you run a company in Colombian English, but it is not once you think about where the world class mark is. We're very grateful and it's pretty humbling to be in such a company, but it's also just, I think, the recognition of four or five years of incredible investments panning out.

[19:39] **Angela Strange**
Maybe just to stick on AI, I think one of the things I learned when we first started working together is unlike in the U.S. where you can build financial services and then every piece of the stack, there's some other company doing it as a service. None of that existed in Columbia, right? To your point, KYC might be undefensible, but it's not like there was another service that you could just bolt in there. And so I think Addy has got a real history. You had to build your own loan management system of just having to build every layer of that stack. And so maybe talk about how did you approach, like I think you were very fast on we need to rethink Addy to be very AI forward. How did you decide where to start?

[20:25] **Speaker 1**
So I would say we actually started seven years ago when we made two foundational decisions that to this day help us. The first one was we built a company on a monorepo as opposed to microservices. Monorepos today are all the rage. Anthropic's built on a monorepo. Google obviously famously is a monorepo company. But when we started the company, microservices was where it was at.

[20:48] **Angela Strange**
So why did you make that decision and what gave you the forethought to make it?

[20:51] **Speaker 1**
I hired the best CTO in the business. We're like, now I can tell you exactly why, but he was like, you're all idiots. We're going to build a monorepo. And the monorepo gives you, obviously, for folks who don't know what the monorepo is, is basically all your code is in a single repository. So for agents to read it. It's a lot easier than if you have multiple code bases in many parts of the org. They also have some extreme economic advantages because there's very little duplication. You reuse components almost automatically. We have 60 product engineers supporting a gigantic product surface. So Monorepo is kind of canonical decision one that allowed us to drive AI. And the second one is We built a company using an event sourcing architecture, which means that every single event that happens at this company gets logged.

[21:45] **Speaker 1**
And events are anything from, we texted you, to you add something to our shopping cart, to your bureau score, to your financial, everything. We generate over 10, what is it? Over 10 million events per day. So those two things were there. And critically, these event architectures, we use Kafka for ours, are brutal to query. So that's why most people end up moving away from this. And again, four years ago, no, five years ago now, we partnered with Databricks. So what that means is you, in real time, are able to ingest these events. We showcased them in vector form for LLMs, SQL form for classical machine learning models, obviously tabular forms for still the humans we've got, because we do have some humans. So the whole engine and foundation was there. And you're able to build on a very solid foundation.

[22:43] **Speaker 1**
And then of course, once we went in, And I'm lucky enough to work with a great team that is very anti-hype. The question was, okay, where do we start? And then we decided to start counter-intuitively with Legal. And Legal has two reasons. One, and now there's a wonderful Brazilian company that has figured this out, which is You get sued for everything in these countries, right? So there are these things called in Colombia tutelas, which are emergency constitutional actions, and you get 48 hours to respond. And if you don't respond, the legal representative of the company, usually the CEO, goes to jail. Like it is liable to go to jail. Like it is that high. And then like that, you have all these consumer protection losses, all these things. So with insane response times. And by choice, we never sell them. Because that's the precedent.

[23:38] **Speaker 1**
So, you know, there's a cottage industry in Colombia of people who will be like, oh, we'll sue the bank to get them to remove your credit report. And it costs the bank two cents to remove the credit report, and it may cost you a few thousand dollars to fight the lawsuit, maybe $10,000. We've taken a cup all the way up to like the little below the Supreme Court, because we will just not settle. Then people know.

[23:58] **Angela Strange**
Yep. Matter of principle.

[24:00] **Speaker 1**
So we started with legal. Because with legal, you actually need to take this incredible foundation that I was talking about, but you now need to make sure your LLMs work extremely well. So you need to build the right RAC pipelines, you need to build the right kind of feedbacks and effectively We call it RLHF in-house loops because 48-hour clock starts. You need all the data from every customer service interaction this customer had, all the data from your financial core, all the data from the transaction history log. They need to package this in a way that's sensible, legally allowed with the right precedence, and they need to get ready for a fairly junior lawyer to say, yeah, this looks good on print. And I remember when we were discussing this, I was like, but let's start with customer service like everyone else. And Carlos, my CEO, and then Mauro, they were like, no, this is the harder problem, but this is the one that scales.

[24:58] **Speaker 1**
Because all the pipelines we need to build for the, A, by the way, we are saving a few lawyers, if not more on this, because we're able to get incredible efficiencies, but B, Think about what it takes to resolve a lawsuit in 48 hours that otherwise the CEO is liable to go to jail where you have to pull all the right data, you have to pull all the right information, all the right pricing with great accuracy. So, it was a six month investment to build these pipelines. We built these pipelines. And then, you know, within 90 days, we had V1 of our customer service agent, which, as I mentioned, you know, off the gate, it was crazy. Off the gate, 100% resolution, 100% not resolution, 100% handling, and off the gate, it was 60% resolution. Wow. You could resolve most customer service interactions.

[25:51] **Speaker 2**
Cynthia, I wanted to touch a little bit on a point that you mentioned about talent and building a great company because, you know, we invested in a couple of companies in Latin America, and one differentiation that we've seen is people that I track global talent tend to have a larger success case. And I wanted, you know, from your experience, having worked in the U.S. and also building Latin America, you know, curious how you think about attracting the best talent and how you build an organization that can attract this talent from this area.

[26:23] **Speaker 1**
Yeah, it's been a. So I think I would say it's been a selfish focus of mine, because I think one of the reasons I And I think one of the things that didn't last as long as I did in some of my jobs is I just thought my teammates were not great. So I think when I decided to start my own company, I was like...

[26:41] **Angela Strange**
I have control of picking my teammates, like an only boy.

[26:43] **Unknown Speaker**
Yeah, exactly.

[26:44] **Speaker 1**
I get to choose who I work with. And as I, you know, we hosted them last week. We meet like six times a year in person. And we host them. I said, guys, I just have a great time working with all of you, which is true. It took me a while to get to that place. But how we thought about talent was multiple ways. One, I think I mentioned earlier, we run the company in English. And we run the company in English. The obvious reason is it allows us to attract non-Spanish speaking talent. The non-obvious reason, which we figured out later, was Spanish speaking talent wants to work for great companies and being in English actually, there is a certain raising of the bar.

[27:26] **Speaker 2**
A premium.

[27:28] **Speaker 1**
It's a premium.

[27:28] **Angela Strange**
Yeah.

[27:29] **Speaker 1**
And people want that. And I remember when we went back to Colombia, my co-founder and I were discussing, he's like, oh, should we now migrate to Spanish? Because there's a huge tax about running the company, an easy one, all our copies in English and they need to get translated because our customers want to see it in Spanish. And we were discussing this and then I was like, no, we had not quite an exec offsite, but more like a manager. Once a year we do this thing and we brought the full 200 of them. And most of them are local. But the fact that they get to, like, it changes your mind. It's like we are here to do serious work because we're right currently speaking in English. You know what I mean? So obviously, that was a PSD. So we run the company in English, which actually counterintuitively attracts local talent. The other thing we've done is we have a very high bar. And we push the bar very high. And we're very editorial. And we're very editorial on what we want to see from our colleagues and teammates.

[28:28] **Speaker 1**
And my view has always been, there may not be that many of them, but we only need a few hundred of them. And in whatever, three, 400 million pool of people, we should be able to get this. And that speaks to the other one, which is we hire regionally. I would also say we're also a remote first company. As we think about our AI adoption, we actually think being a remote company is a huge competitive advantage because it ensures all the context is explicit and it allows agents to work on that context. Like, if you want to get an extreme example, the three of us, we're building a company right now. We wouldn't be sending memos to each other. We would probably just be hashing things out on a board. And then if we want an agent to drop on It's just hard for the agent to have context. We have a lot of like formal APIs at the company that allow agents to grab them and run with them. And then the other piece is we give people great development opportunities.

[29:25] **Speaker 1**
So we have a model where we bring world-class leaders and we become very good at hiring them, even though each search takes like nine months, true story. And then we train young, up-and-coming talent. And .com was extremely powerful.

[29:43] **Angela Strange**
And then related to that, and we were talking about this before the podcast, it is impossible not to be AI-pilled if you're in the Valley. Like just stand in a coffee shop. It's the only conversations you're going to hear. You walk down the street, you bump into five people from labs. That is not the environment in Bogota.

[29:59] **Speaker 1**
No.

[29:59] **Angela Strange**
So you obviously had a CTO that was leaning into it. You were leaning into it. But how did you get your organization culturally moving as quickly as you have?

[30:09] **Speaker 1**
I think the same way we've done a few of these transformations, right? Like four years ago, we're like, we're going to make money, come hell or high water, summer of 2022. I was just like, one day, I remember. And I remember why. It's like, well, this world has changed. And I think it was, it's probably the similar thing. It just becomes the top priority for the company. Obviously for a company of our scale and our product surface, as I am reminded often by my team, there are many priorities. I was like, that's fair. But this is the one. I think it's basically a combination of two things. Giving you the tools and then do it is not optional. And we have a very clear view of where we are and where we want to be. We have been extremely explicit with folks about standards and expectations. It's not going to be easy. It hasn't been easy. It has been easier than I thought. But.

[31:07] **Speaker 1**
We're asking our workforce the same way everyone is asking their workforce to undertake like three I've done high jumps in sequence in a span of months. But I send, like most people do these days, I send a note to the company every Monday and it suddenly became monthmatic. And the other thing I did was before I got conviction to push this. I built my own stack. So I got my own cloud provisioned. I started playing with, and I went the whole way. So I was doing my own DevOps. I was provisioning my instances. I was getting my own API keys. I could just really playing with the core tooling. It was so fun because my CTO and I would text at 10 p.m. I was like, hey, this thing on Amazon is breaking. He's like, what are you doing?

[32:00] **Speaker 1**
I was just literally asking for DevOps style support that had nothing to do with the actual AI, but I was like, I want to build the whole end-to-end stack. I don't want to just play, because there's a lot of now agent wrappers, right? So they'll be like, hook all these MCPs and you're off the races. I was like, no, I want to build my own. So I started from an empty EC2 instance. And from there, we built everything. And once I figured, okay, if this is helpful for me at this scale, and if I'm able to do this kind of in between meetings, basically, then the entire company should be able to do this. And then working with a partner saying, God, now we've got a very powerful kind of four pillars, right? Our customer service, ADRI, we call our agents and we've talked about them. You know, we're investing in transformers. So we're building our own transformers using own GPUs to train our own kind of like GPT of sorts. We call it ADDNA with incredible early results.

[33:00] **Speaker 1**
Obviously, we've got kind of like our whole refactoring of the engineering code base. We're moving away mostly from reactive Java to more declarative language, sort of code as hardness. And we've seen extremely powerful early results. We just shipped a version of our web marketplace. So, you know, our marketplace is in our app because we're very app centric. But having it on web, great customer acquisition tool. It also allows TikTok to index you, Google to index you. It's just a lot of benefits. But we've always been like, man, it takes six to nine months, five engineers, 60 product engineers. I'm not quite sure it hits the bar. Two engineers, two months. So then that's the piece. And then the last piece, which is the one that I'm spending most of the time, even though it has the least economic impact in the short term, is changing the operating model of the company to be kind of agent and AI first. And that's where we are making great inroads, but we're further behind against the other ones.

[33:59] **Speaker 2**
One thing that's very interesting about ADI is that, you know, it started pre-AI where obviously you described opportunity. In financial services in Latin America. Curious if you could share some thoughts. If you were to go back to Santi when you were starting the company back then, what would be some of those lessons that things to watch out, especially for entrepreneurs that listen to the podcast and starting companies, not only in Latin America, but globally. But yeah, it will be great to hear from you.

[34:29] **Speaker 1**
The first one is remember you're a technology company. If there's one thing we did extremely well but only became obvious five years down the line was our investments in technology. Like this stuff that we're talking about, about having, we have over 200 agents in production. We have incredible cost to serve economics. All these things are only possible because we're a technology company. Truly. And, you know, we would have some people in the management team because for about a year, three years ago, we would spend every week talking about how long it would take to compile when an engineer pushed a code into production. And it had gone from sub 10 minutes to 33 minutes. And we treated this as like as a major problem. And so we were like, why are we even wasting time on this? But it's like, guess what? Like, you know, 100 engineers times 20 minutes twice a day. That's a lot of minutes. But it just gives you a sense that you cannot just one day show up and be like, oh, I'm a technology company.

[35:26] **Speaker 1**
So I think it's something we did extremely well, in part because we made some really good founding decisions, but in part because we actually knew that. And I think particularly in Latin America. It is very easy to forget that. And people treat technology kind of as an afterthought or as an enabler. We're like, no, no, this is a real technology company. And that's actually where a lot of your equity value eventually compounds. The second lesson I would say is Go a bit slower at the beginning. That'd be great. If I think about some of our early near-death experiences, they could have all been avoided by going a little bit slower. We had some awful fraud experiences at the beginning, and it was because we were just going too fast. But again, remember, this was the go-go years. So in the go-go years, you have to go very fast. And then the last piece is...

[36:24] **Speaker 1**
Be very big in your ambition, but be very contrarian in how you get there. Even this morning I was in a meeting and I was like... I'm like, this just feels very conventionally, a very conventional path to getting to where you want to get. So it sounds obvious, but particularly in LATAM, the conventional wisdom in that case was go to Brazil and Mexico or a thin layer across many markets. And I'm not saying our playbook is the right one for everyone. You know, there might be cases where you should go thin layer many markets. But don't let your ambition fall prey of commercial wisdom. Because then there's no alpha, right? If you're a consensus play, there's just no alpha. Those would be the three. And then maybe bonus, have a great co-founder.

[37:12] **Angela Strange**
I think it'd be interesting to talk a little bit more about how you're running the company now. And you do a few unique things, but one of the ones that you've moved to recently is North Star Metric versus long list of quarterly OKRs.

[37:28] **Speaker 1**
Right. So the North Star metric was the foundational organizing principle of the company for a very long time. It remains so, but we're playing with it. But it started when we always hated OKRs because I found OKRs to be very heavy. Like, just so heavy. It was like, OK, five OKRs, five KRS Pro KRS, so now we're at 25 things I've got to look at just for the company. And then if you're being purist and you cascade them, so suddenly you have like 150 things in I recently read this incredible post on Twitter by this Sequoia investor, Sean Maguire, about why X was going to win or not. And, you know, I don't want to talk about that in particular, but it was an incredible treaty seat on how Elon Musk runs his companies. And we end up realizing he spends all his time on the most important thing and very little time on everything else.

[38:26] **Speaker 1**
So I think the North Star became that because we ended up realizing in summer of 2022, equity capital markets are done. At least for a while, we need to make money. It's a very useful organizing principle. We're making this amount of dollars. We're losing a lot more. What is the first thing we can move to not lose money? We started with risk adjusted margin. Then we went to gross margin. Then we went to gross margin minus sales and marketing. And finally, we're like, okay, EBITDA. And now these days we even optimize our taxes because we're trying to optimize that income. It just focuses the discussion.

[39:07] **Speaker 1**
By the way, it worked really well, but now that you have three very different business lines, we're starting to play with it a little bit more and saying, what are the, but so we call them the L1 metrics, one or two, maybe three KPIs that we want to track, but even then it's three. Not five, seven, because once you get to five and seven, no one knows him. So that becomes hard.

[39:34] **Angela Strange**
Yeah. If everybody at the company can't name them, then you've got too many.

[39:37] **Speaker 1**
Which was a great thing about profitability. And by the way, for what it's worth, I actually think one of the biggest challenges we had after we hit profitability, it's kind of like the dog that catch the bus. We're profitable. Now what? But now it turns out we knew it, but it was such a core thing of every weekly business review for For three years, then once we actually got there, we even had to do a lot of like company education because we stopped talking about it on a weekly basis. But we said the same way that no one says you should show up to work wearing appropriate clothing, that is profitability. It's just like an expectation. Like we've gotten, because we were like, well, if we don't talk about it, can we be unprofitable again? And we're like, no, you cannot be. It's just unnecessary part of what we do.

[40:28] **Angela Strange**
And I think the other principle that you instituted very early on and have been very systematic about enforcing it is that everything is written down. Even obvious shit that feels like maybe it shouldn't be written down, you managed to get written down. And so let me talk through, that turns out to be very prescient in the world of agents. All of your SOPs are by definition written down. But what drove that before there was that kind of necessity?

[40:54] **Speaker 1**
So the original insight was certainly not agents are coming. The real insight was A, I had read enough about the early Amazon culture with the memos, but B, I had been a consultant and I had been enough places where PowerPoint was used to just model thinking that I was like, okay, we don't want to do that. And then C, which is I think where what you probably have seen is as we build a company, you know, as you build a company, you have some stated values that you're like, nah, we're actually not, that's actually not a value. Like we don't value that. But there are some even originally unstated values that become extremely powerful. And one of them was, can you articulate the whys? And can you articulate the why even if it's the most obvious why? That's when, for us, it became extremely important for everyone to write things down. We were always remote first for engineering and product, even pre-COVID.

[41:53] **Speaker 1**
And post-COVID, when everyone left, then it became very easy. But even when we were in person, we would just print memos and just have people read the thing and mark it up and ask questions. All these companies are very idiosyncratic and I'm very idiosyncratic and one of the things that drives me nuts is when people don't know why they're doing things. So then we basically said, well, you always got to be able to say why you're doing things. By the way, myself included, I will tell you once a week, someone on the management team will be like, well, can you just articulate why this is a good idea? And even when we became a bank, some of the folks in the match were like, I understand you think it's a great idea. I don't understand it. So would you mind just writing a note explaining why you think becoming a bank is a good idea? So it works. And by the way, in that process, we A, we committed to becoming a bank, but B, found a few things that we otherwise would not have found out.

[42:49] **Speaker 2**
So Santi, let's look ahead. Everything goes well the way that it's going. Five years from now, where is Adi? What's the great vision?

[42:58] **Speaker 1**
We've been doing this now for seven and a half years. So had I predicted we would be here in seven and a half years, I don't think I would have gotten most things wrong, but I think I would have gotten a few things right, which I think will remain the same. So the first one is we are a force for financial inclusion and economic development, not only in Colombia, but in many countries. We figured out a way of packaging kind of retail and commerce technology with financial services to just drive economic activity. And you see that that has massive impact. We have cases upon cases of people were able to send their kids to school. We just featured this 80-year-old man two weeks ago in our merchant event who was selling $1,000 a month Priati and now they sell $30,000 a month and we're 75% of those sales. And it's insane.

[43:58] **Speaker 1**
It's like, you know, 300k plus a year like this in the Amazon, by the way, down in the Amazon forest, like this is just like out in the Amazon. So in five years time, we need to be able to do that at even higher scale, two, three orders for Magnet, more and in more countries. That's the first thing that, it's a very unique combination. We're not just a Fintech or a retail commerce.

[44:20] **Speaker 2**
It's just that combo.

[44:22] **Speaker 1**
The other piece is, We're not only AI first, we're probably mostly AI, AI native. You know, I was talking to my head of human resource and I said, we should think about calling you the head of human and agentic resources. Like, is there a different way where you're now in charge of the productivity of the people who produce and the people who produce are people and agents? So one of the things that I get most excited about is I get to play at, even within Addy in this tiny Colombian company. We get to play on the forefront of some of these things. So in five years time, we should have agents running all around the place.

[45:02] **Speaker 1**
And then the third piece is, in five years time, we also need to be the place where people have a great time and do the best work of their lives because they're driving economic Empowerment, inclusion, growth, they're playing with great technology and great technology enabling them and they keep going, right? We were talking before the podcast that I'm a rare traveler that's just have a young family and these jobs and these companies are so demanding. You just need to make sure you're doing them for the right reason, but you're having fun. So in five years time, like I go to work, I'm so giddy. And every day there's, as Angela knows, like there's always something, but I am so giddy. So in five years time, we need to be giddy. Like there are a few hundred people, because it'll be a few hundred people, by the way. I don't see how it will be a thousand people.

[45:58] **Speaker 1**
Angela doesn't know this because we haven't yet had our summer board meeting, but we're running 150 heads below our budget while exceeding the growth. We have 150 heads.

[46:12] **Angela Strange**
Your cost to serve is already...

[46:14] **Speaker 1**
Our cost to serve is nuts. And we're running this because we're seeing... And it doesn't mean, by the way, that we are cutting heads. It just means that for the growth rate we had, right? We were growing this year again at that rate. Even with AI, we're like, oh, we got to make a few hires here or there to support the thing. And we're running behind. So we cut that thing and we're going to keep cutting it again. So the velocity and efficiencies we're seeing, they're real, but five years down the line, like imagine what we can do. And, you know, at that point we may be talking about, you know, taking this interplanetarily, right? Like, I always ask, and this is something I tell Daniel, I'm like, Part of the reason you build these companies is because you always want to be pushing the envelope a little bit. I think the day I can't push the envelope may be the day that I'm like, I may look for a different job.

[47:13] **Speaker 1**
And by the way, you don't have to be in San Francisco to push the envelope. We're in Bogotá and we're pushing the envelope in interesting ways. Different ways, obviously, than the foundation labs. But yeah, in five years, we should still be pushing the envelope. And if the last five years are an indication, I mean, We'll be doing crazy stuff with jetpacks or whatever it is that will be there. But maintaining that sense of joy and wonder, I think it's going to be critical and I'd love to see that again in five years.

[47:44] **Angela Strange**
Awesome. Santi, thank you so much for joining us.

[47:46] **Speaker 1**
Thank you, guys. It was a pleasure.

[47:51] **Unknown Speaker**
Thanks for listening to this episode of The a16z Podcast. If you liked this episode, be sure to like, comment, subscribe, leave us a rating or review, and share it with your friends and family. For more episodes, go to YouTube, Apple Podcasts, and Spotify. Follow us on X at a16z and subscribe to our Substack at a16z.substack.com. Thanks again for listening, and I'll see you in the next episode. As a reminder, the content here is for informational purposes only, should not be taken as legal business, tax, or investment advice, or be used to evaluate any investment or security, and is not directed at any investors or potential investors in any a16z fund. Please note that a16z and its affiliates may also maintain investments in the companies discussed in this podcast. For more details, including a link to our investments, please see a16z.com forward slash disclosures.

