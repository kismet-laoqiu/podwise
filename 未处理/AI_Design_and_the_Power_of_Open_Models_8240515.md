---
podcast: "The a16z Show"
episode: "AI, Design, and the Power of Open Models"
link: https://podwise.ai/dashboard/episodes/8240515
publish-time: "2026-06-15"
save-time: "2026-06-18"
---

# AI, Design, and the Power of Open Models

## Summary

Ideogram founder and CEO Mohammad Norouzi details the release of their first open-weight image generation model, emphasizing its focus on graphic design, typography, and precise layout control. Unlike general-purpose models, this 9.3-billion parameter model utilizes JSON-based prompting to provide users with granular control over image elements, enabling professional-grade consistency and editability. By shifting toward open-weight releases, the company aims to foster collaboration with inference providers and enterprises, allowing for on-premise customization and device-specific optimization. Norouzi highlights that the future of creative AI lies in agentic workflows where language models act as intermediaries to structure complex visual tasks. This approach prioritizes stylistic versatility and "taste" over mere scaling, empowering artists to integrate AI into their professional workflows while maintaining brand DNA and creative intent.

Takeaways:
1. Competing on raw scale is less effective than focusing on domain-specific innovation, as evidenced by the success of a 9.3-billion parameter model that outperforms much larger counterparts in design-centric tasks.
2. Utilizing JSON as an intermediate representation for image generation enables granular control over layout, typography, and element positioning, effectively bridging the gap between natural language prompts and professional design requirements.
3. A highly effective training recipe involves a cyclical data process where visual language models generate detailed, bounding-box-aware descriptions of existing internet images, which are then used to train the generative model to reconstruct those images from text.
4. Prioritizing "taste" over leaderboard performance requires resisting the urge to conform to average, crowd-sourced opinions, allowing for more distinct and stylistically diverse outputs that avoid the repetitive aesthetic of generic models.
5. The transition from generating flat images to creating editable design assets is the next frontier for professional creative AI, necessitating architectures that support precise, iterative modifications rather than one-shot generation.
6. Smaller, open-weight models facilitate on-device deployment, addressing critical enterprise requirements for data privacy and sovereignty that are often incompatible with massive, cloud-hosted foundation models.
7. Future creative workflows will rely on agentic loops where AI agents perform large-scale exploration of creative possibilities via API, while human designers provide the high-level context and final curation through specialized interfaces.

## Chapters

### [00:05] Chapter 1: Strategic Shift to Open-Weight Models for Design and Marketing

Ideogram’s transition to an open-weight model strategy aims to foster collaboration with inference providers, chip makers, and large enterprises. By focusing on model development rather than owning the entire application stack, the company prioritizes professional creative workflows, specifically targeting editable design and precise layout control. The model’s ability to render accurate, long-form text—a significant differentiator from earlier generative AI—addresses critical needs in graphic design, logo creation, and storytelling. This release serves as a foundation for future features, including advanced editing capabilities and improved prompt adherence, while leveraging detailed bounding box information to unlock new levels of creative control.

### [06:45] Chapter 2: Innovations in Training Data and JSON-Based Prompting

The model’s performance stems from rigorous evaluation and a unique training recipe that utilizes visual language models to convert images into detailed text descriptions, including bounding box and element-level data. JSON-based prompting acts as an intermediate representation, allowing for precise control over image composition, font placement, and layout. While JSON is not intended as the final user interface, it provides a structured way to translate vague ideas into highly detailed, consistent visual outputs. This approach enables professional users to maintain brand consistency and perform granular edits, moving beyond the limitations of standard, flat-image generation.

### [15:23] Chapter 3: Scaling Efficiency and Enterprise Customization

Prioritizing innovation over raw compute scaling, the 9.3-billion parameter model achieves high-quality, photorealistic results that run efficiently on consumer hardware. This compact size facilitates on-device generation and privacy-focused enterprise deployments. Customization is a core focus, as generic models often fail to meet specific brand guidelines or stylistic requirements. By allowing users to fine-tune models on their own datasets—ranging from individual artist styles to corporate brand DNA—the platform enables a higher degree of creative adherence. This customization capability is essential for professional use cases where consistency and unique visual identity are paramount.

### [26:26] Chapter 4: Agentic Workflows and the Future of Creative Tools

The future of creative AI lies in agentic loops where models handle iterative tasks, such as generating and refining designs based on high-level directions. While text-based interaction remains central, the integration of JSON and potentially HTML-like structures allows for more complex, composable workflows. As the industry moves toward automated exploration of creative possibilities, the combination of natural language, structured data, and intuitive UI/UX will define the next generation of design tools. The focus remains on enabling users to scale creativity, with ongoing efforts to refine model taste and integrate agentic capabilities into professional production pipelines.

## Q&A

### Q1: Why did Ideogram decide to release an open-weight model after previously operating as a closed-source company?
A1: The shift to an open-weight model is a strategic move to focus on model development while fostering a broader ecosystem. By releasing the weights, we can collaborate more effectively with inference providers, chip makers, and large enterprises that require on-premise hosting or specific optimizations. While we still want to own the user interaction to gather vital feedback, we believe that providing the foundation model allows developers and enterprises to customize it for their specific needs, which is where the real potential for industry-wide innovation lies.

### Q2: What is the significance of the 9.3 billion parameter size for this new model?
A2: While the industry often equates "state-of-the-art" with massive models (80 billion parameters or more), we chose to focus on a 9.3 billion parameter architecture to prioritize innovation and efficiency over raw compute scaling. This size allows the model to run on consumer-grade GPUs and even potentially on-device, which is a game-changer for privacy and professional workflows. We believe that by focusing on architectural innovation and high-quality data, we can achieve results that compete with much larger models, while making the technology significantly more accessible and practical for real-world creative applications.

### Q3: Can you explain the concept of "JSON prompting" and why it is a key innovation for your model?
A3: JSON prompting is our way of providing the model with a structured, precise layout and element-level control. Instead of relying on a single, vague text prompt, we use a structured format that allows the model to understand exactly where elements—like typography, bounding boxes, or specific objects—should be placed. It serves as an intermediate representation that bridges the gap between a user’s high-level creative idea and the pixel-generation process. We don't expect users to write JSON manually, but it acts as a powerful backend mechanism that ensures consistency and control, which is essential for professional design and marketing use cases.

### Q4: How does Ideogram approach the challenge of "taste" in generative AI?
A4: Taste is one of the most important yet difficult-to-quantify aspects of our model. We believe that producing "tasteful" output means going beyond just conforming to the average opinion or chasing leaderboard metrics. We work closely with designers to perform side-by-side evaluations of different model versions to ensure we aren't just generating generic, repetitive imagery. We want our models to be versatile enough to handle minimalist designs or complex artistic styles, and we avoid forcing a "one-size-fits-all" aesthetic on the user, allowing for a more nuanced and distinct creative output.

### Q5: How does the model achieve such high accuracy with typography and text rendering?
A5: Text rendering was a core differentiator for us from the very beginning. We realized early on that accurate text is essential for the graphic design and storytelling industries, which were previously plagued by "garbled text" in early image models. We achieved our current performance through research breakthroughs in how we process data during training. Specifically, we train our models to understand detailed bounding box information and element-level descriptions, effectively teaching the model to "read" and structure text within an image as precisely as a graphic designer would.

### Q6: What is the role of agentic workflows in the future of creative design?
A6: I see agentic workflows as the next frontier for creative productivity. Instead of a human manually iterating on every single design element, an agent can connect to an API, generate hundreds of variations based on high-level direction, and help the user explore creative possibilities at scale. We are already using agents internally to speed up our own development. The future involves a loop where the agent handles the heavy lifting of generation and layout, while the human provides the "taste" and final curation. We are actively building toward this by integrating our models with APIs and systems like MCP (Model Context Protocol).

### Q7: How can enterprises effectively customize the Ideogram model for their specific brand DNA?
A7: Customization is the primary reason we moved to an open-weight release. Enterprises often find that generic models fail to meet their specific design bars or brand guidelines. With our open-weight model, companies can fine-tune the model on their own proprietary data—such as their specific mascots, color palettes, or typography styles. For those with larger budgets, we also provide a professional service where our annotation team helps curate and clean data to ensure the model perfectly captures the company's "brand DNA," allowing them to automate high-quality marketing assets and creative ideation.

### Q8: How do you differentiate between "image editing" and "model fine-tuning" in a professional workflow?
A8: They are not mutually exclusive, but they serve different purposes. Image editing is about speed and iteration—it's perfect for taking an existing image and making quick adjustments without needing to train a new model. Fine-tuning, or customization, is about freedom and consistency. It allows you to ideate within a specific style or character set without having to prompt for those details every single time. For professional creatives, the ideal workflow combines both: using customization to establish a consistent brand or style foundation, and then using editing tools to iterate on specific details within that framework.

### Q9: What is the long-term vision for the "intermediate representation" used in your image generation process?
A9: We are exploring how to make the process as straightforward as possible for the diffusion model. Currently, we use JSON as an intermediate representation, but we are looking at whether standards like HTML might be more effective. Large language models are already extensively trained on HTML, making it a natural language for them to generate. If we can get a language model to produce a structured, HTML-like representation of a scene, the diffusion model can then turn that into a high-fidelity image with perfect layout control. This is the path toward fully editable, professional-grade design tools.

### Q10: What is the best way for developers or enterprises to get started with Ideogram?
A10: For individual developers and artists, the best way to start is by visiting the model tab in our application, where you can upload your own images and begin training custom models. For enterprises with specific needs, we recommend reaching out to us directly via our partnership email or through direct contact on platforms like X or LinkedIn. We are looking to work with companies that want to push the boundaries of design and automation, and because our model is open-weight, we can offer a flexible, win-win partnership that prioritizes data privacy and control.

## Highlights

1. [00:05] It's not about how good a model is in the general sense; it's about how good this model is for my use case.
2. [14:12] Creativity results in the best ideas. I am excited about a future where every kid has these models at their fingertips, allowing us to experience a much more beautiful world.
3. [29:03] There is significantly more diversity in the visual world than in written communication, which makes the visual space incredibly exciting for customization.
4. [35:02] I have seen the same style a hundred times, and it no longer catches my eye. Now, when I prompt Ideogram, I get something that makes me stop and realize this is different from anything I have seen before.

## Keywords

1. **Ideogram**: A Toronto-based generative AI company known for developing models that excel at rendering accurate text within images. The company focuses on creating design-oriented tools that offer users high levels of control over their creative output.
2. **Open-weight models**: AI models where the trained internal parameters are released to the public, allowing developers to host, customize, or fine-tune them. This approach encourages community collaboration and enables users to adapt the model to specific needs or hardware constraints.
3. **JSON prompting**: A technique where users provide instructions to an AI model using a structured data format called JSON. This allows for precise control over elements like layout, text, and positioning in an image, moving beyond the limitations of simple natural language prompts.
4. **Diffusion model**: A type of machine learning framework used to generate high-quality images by learning to reverse the process of adding noise to data. It is the core technology behind many modern image generation tools, allowing the model to "denoise" random patterns into coherent visuals.
5. **SOTA (State-of-the-Art)**: A term used to describe the highest level of performance currently achieved by a technology or model in a specific field. It serves as a benchmark for researchers and developers to measure progress and innovation relative to existing tools.
6. **Hugging Face**: A prominent online platform that hosts a vast repository of open-source machine learning models and datasets. It acts as a central hub for the AI community to share research, collaborate on projects, and deploy models.
7. **ComfyUI**: A node-based graphical user interface designed for managing and running diffusion models. It allows artists and developers to build complex, customizable image generation workflows by connecting different functional blocks.
8. **Foundation model**: A large, versatile AI model trained on massive amounts of data that serves as a base for various specialized applications. These models can be fine-tuned or customized to excel at specific tasks, such as professional graphic design or image editing.
9. **Agentic workflow**: An advanced way of using AI where the system acts as an autonomous agent to complete complex, multi-step tasks. Instead of just generating one image, the AI can iterate, edit, and refine its output based on a high-level goal provided by the user.
10. **DALL-E 2**: An influential text-to-image model developed by OpenAI that gained fame for its ability to generate creative images from natural language descriptions. It is often cited in the industry as a historical benchmark that initially struggled with rendering accurate text, which helped define the need for newer, more precise models.

## Transcript

[00:05] **Mohammad Norouzi**
It's not about how good a model is in the general sense. It's about how good is this model for my use case. For a lot of design and marketing use cases, we need editable design, not a single flat image.

[00:20] **Justine Moore**
It's super impressive, honestly, reaching the level of things like NanoBanana or GPT image with an open-source model. Why did you think that was important?

[00:27] **Mohammad Norouzi**
We really want our models to have taste. Every artist, they can really customize this model to the nuances of their style, the texture of their canvas, and really get 2K output, and hopefully make that part of their workflow.

[00:43] **Yoko Li**
One thing we were always wondering is that this release, the open-source model is so small. It's 9.3 billion parameters. Like previously, Sota is probably like 80 billion parameters. It's like 9x of a difference. How did you do it?

[00:56] **Mohammad Norouzi**
We focused on...

[00:58] **Erik Torenberg**
Image generation has improved dramatically over the last few years. The next challenge is not simply creating images, but giving users more control over what gets created and how. That includes everything from typography and layouts to editing, customization, and workflows that fit into professional creative processes. Yoko Li and Justine Moore speak with Ideogram founder and CEO Mohammad Norouzi about image generation, open-weight models, design tools, and the future of creative AI.

[01:33] **Justine Moore**
So today we're excited to have Mohammad, CEO and founder of Ideagram, a Toronto-based generative AI company that just released their first open-weight image model. Congrats on the huge release.

[01:44] **Yoko Li**
Congratulations.

[01:45] **Mohammad Norouzi**
Thanks for having me.

[01:46] **Justine Moore**
We're really excited to talk through something that everyone has been buzzing about, which is the fact that the model is open-weight. The previous Ideagram models have been closed-source, so we'd love to hear how you made the call to make it open this time.

[01:59] **Mohammad Norouzi**
What has happened is there has been a lot of progress in the industry, and we used to do everything. Basically, we had our own first-party app, as well as our own first-party API, and model development itself is a lot of work. And we decided to focus a little more on the model side. We think that's where a lot of potential exists. We still want to continue to own the interaction with the users. We think there's a lot of important Feedback we can get from the users directly, but then we want to focus more on building the model. And by releasing the weights, we're actually extending ourselves and working with inference providers, working more directly with large enterprise. They have every ability to customize the models or host it on-prem or optimize it for device.

[02:52] **Mohammad Norouzi**
And we would love to work with the best chip makers to really optimize the model, the best inference providers. So this is basically us saying, hey, we are very serious about building a foundation model, and we would like to work with you wherever you are, whether you're an app developer or a chip maker or an inference provider.

[03:14] **Yoko Li**
I think you already kind of touched on this. The new open-source model is very exciting in that it unlocks a lot of new use cases. It's very photorealistic. I think it can generate up to 2K with a smaller model too. Obviously, there's very precise layout control as well. Do you want to talk about some of the net new use cases that's unlocked by this model?

[03:34] **Mohammad Norouzi**
So this is actually a foundation based on which we're going to We're going to release some more exciting features next. This is just the first release. We're just testing the waters, figuring out how to work with Hugging Face and the open-source community, Confi UI, et cetera. What I'm personally most excited about is something we haven't released yet, which is editable text and layout control. And I really believe for a lot of design and marketing use cases, we need editable design, not a single flat image. And we haven't released that yet. We cannot show the teaser in our video, but I'm personally most excited about that. On the technical side, what we've done is we went really detailed on the prompting. And if you look at our prompts, it's like thousands of words.

[04:26] **Mohammad Norouzi**
Each element in the image, where it is in the image, we have layout control, bounding box, and a number of elements. And that's one of the key innovations here that unlocks a lot of, again, design use cases, because you clearly want font control, you want layout control. And this model is very versatile, allows you to really fix certain elements, fix positioning, and control the image generation in every detail possible.

[04:57] **Justine Moore**
Amazing. And one of the other things I immediately noticed about the model was how you can render super long texts, like paragraphs of texts completely accurately, which you either give the model in the prompt or you ask the model to kind of come up with something and it does it really well. And it's super impressive, honestly, reaching the level of things like NanoBanana or GPT image with an open-source model. Was that something you guys really focused on and sort of why did you think that was important?

[05:23] **Mohammad Norouzi**
I don't know if you remember, but the very first model released three years ago and at the time Image generation was synonymous with garbled text and there were memes about Dolly 2 generating travel posters with incorrect city names, which is fun to look at. So I remember at the time, there were just a few people building these models. And the question was, how can we differentiate? What's unique about our model? And we said, okay, text generation, accurate text is something we have. And then we released it and we were really surprised. It's just so many people were so excited about text generation. And then we realized, oh, actually, that's the whole graphic design and storytelling industry. Text is a very important part of image generation. And that became a very important part of our brand. So if you search ideogram, people talk about the quality of typography, the quality of text.

[06:18] **Mohammad Norouzi**
We are known for Really stylized typography for logo, T-shirt design, graphic design in general. And so we continue to push forward. I think our previous model wasn't really beating the state-of-the-art in text generation, but we continue to focus on that. And we had a bunch of research breakthroughs. And with this model, despite the fact that it's very tiny, the text generation is very, very accurate.

[06:45] **Yoko Li**
One of the things that stood out to us, which is what the community has been chatting about, is how there's new ways of processing data as you're training the model, which is like you kind of let the model learn what is a bounding box and how to do the layering and color palettes. Do you want to talk more about some of the innovations you had during the training process on what made this model so good with these different features?

[07:11] **Mohammad Norouzi**
Yeah, it's kind of difficult to exactly describe what resulted in such an amazing model. I think a lot of it is focus and evaluation. Evaluating image models is actually a very difficult thing to do. There are lots of benchmarks out there, but people look at them and they're like, okay, this doesn't correlate with Pixel Fidelity that I care about, or realism. You don't really want novice users to judge the quality of these models because they may be looking at small monitors that aren't really adjusted for color accuracy. And we always care so much about quality, photorealism, and again, text accuracy. So throughout training, we always measure text accuracy and we ablate very detailed Today, we're going to talk about changes to the model and data and see how that results in performance.

[08:05] **Mohammad Norouzi**
So I would say a lot of it is really listing all the possible changes and very carefully tuning each element of the model and see what happens. Obviously, we try to gather as much data as possible. One of the standard recipes in the industry is that We take images and we turn them to text using visual language models. The very first models we were training three, four years ago would be based on the alt text that you can find on the internet. That is, each image on the internet We may have an alt text field associated with it, which describes what's in the image. But the problem is the alt text is often very short or inaccurate. And what we do now is we train models to go from image to text. And in this case, image to text with detailed bounding box information, detailed element information.

[09:02] **Mohammad Norouzi**
If we hear about text and we really want to make sure all the text in the image is correctly described, And then we go from text to image backwards. It's kind of interesting. We gather all the images from the internet. Some of them may have alt text, some of them may not have alt text. And then we use AI to go from image to text. And then we train another AI model to go from text to image. So that's one of the key recipes that results in very good models.

[09:27] **Yoko Li**
I saw a lot of JSON prompting in your technical blog, which is very unique. And as I was trying to model, it seems like it was translating the text, the prompt to a JSON representation with implicit structure. Do you think JSON is the representation for image models going forward? Or do you think there's another representation there?

[09:47] **Mohammad Norouzi**
It's a very good question. I don't know if you've seen the open source community is a little upset because of the safety image that shows up.

[09:55] **Justine Moore**
They always are.

[09:58] **Mohammad Norouzi**
Reddit was really lashing out at our engineers and one of our people said, oh, we might fix this. And they were like, we might? But the fact is the community needs to also read the documentation and bear with us. This model is only trained with JSON prompting. And you have to provide JSON with that particular structure. And we're here to help you for you to get good quality output. So I don't know if this is a feature or bug. We did have some safety built into the model, but that is also detecting incorrect prompts. So if you just give it a one word prompt, then you get this image is blocked by safety image back. But that's because your prompt is not a VELUS specified JSON. Now, we don't want people to write in JSON. We don't think that's a natural way of interacting with these models.

[10:53] **Mohammad Norouzi**
But I do strongly believe that we need to use all the AI innovation to build the best image generation and editing models. And there had been a lot of progress in language models in the text space. So the question is, if you want to go from some vague idea to an image, What's the exact process? How much of the thinking happens in the language space and how much of the thinking happens in the actual kind of pixel generation space? I know you're an artist, so you should probably tell us. When, for example, we always had this prompt, meaning of life, we test our models based on this prompt. So if you have meaning of life as your prompt, then do you want an image and diffusion model to decide what the meaning of life is?

[11:45] **Mohammad Norouzi**
Or do you want A language model to kind of think and go back and forth and come up with a description of a scene that's explaining the meaning of life. And that's kind of the context of JSON prompting. It's the intermediate representation that we think language models can describe images in that format and then image generation can happen. In general, we see a lot of editing happening in the field and that's The new frontier. So I don't think we should expect the interaction to be only through text or JSON, but it's a combination of JSON and image, if I were to make a guess.

[12:24] **Justine Moore**
Awesome. So it sounds like a lot of it is basically taking off in a relatively simple prompt that someone puts into the model and then translating it on the back end with the magic prompt and into JSON so that the model can make something probably more detailed and interesting than the person with the short prompt may have even imagined.

[12:41] **Mohammad Norouzi**
Exactly. And then I think everybody else does it too. OpenAI does it. Google does it. But then they don't give you the actual input to the model.

[12:51] **Justine Moore**
Yeah.

[12:51] **Mohammad Norouzi**
But again, for professional use cases, you don't want to just Roll the dice and then get some other completely different image interpretation of your prompt. We show you the actual input to the model as well in the JSON format. And we think that that will foster more innovation and creativity.

[13:08] **Justine Moore**
And for people who want control or like consistency, I think that'd be key.

[13:11] **Yoko Li**
Yeah. And to Justine's point, like exactly, like what is the implication for the professional use cases? What was the JSON prompting? What can they do more easily now with this capability compared to before?

[13:26] **Mohammad Norouzi**
Maybe zooming out a bit, the world is changing, right? I'm sure your work has changed a lot. My work has changed a lot. We're writing PRs now, which is very exciting. We're in collaboration with AI. AI does the writing. And then for creative professionals as well, the world is changing. They are very excited too. A large number of them are very excited. I think more and more of creatives are excited about adopting AI and they see the potential. They think ideation is still the most important part of The creative process and humans are very good at putting context into these models and their understanding of situation. Creativity will result in the best ideas.

[14:16] **Mohammad Norouzi**
I'm very excited about a future where, you know, every kid will have these models at their fingertips and then they can be much more creative and we're going to experience a much more beautiful world. Now, as it comes to JSON prompting, again, because the JSON prompt describes Every detail in the scene, you can take it and change one element in the scene, and that results in very, very consistent output. So you could be describing like a tiny detail in the corner of the image and then leave everything else the same. And we think this also has a big implication on editing. We haven't released our editing models yet, but they will also utilize the same JSON prompting approach. And it's just more control. With layout as well, you can imagine for every brand, you have brand guidelines in terms of, okay, the size of text, the font of text.

[15:15] **Mohammad Norouzi**
And we think this kind of foundation allows us to really get into a lot of the enterprise uses.

[15:23] **Justine Moore**
Amazing. We've been talking about some of the things you've focused on with this model. Obviously, there's always trade-offs in model training in terms of what you want the model to be really amazing at and what you focus on. Would love to hear what you focused on for this release and also, do you consider more And we're going to talk a little bit about what is the model capability, like we want to be the top for this specific prompt adherence or something like that, or is it more thinking about the end user and holistically, what are the different vectors where they want the model to be performing?

[15:55] **Mohammad Norouzi**
Right. So we care about a couple of things. One is graphic design in general. Again, text rendering is part of that. Basically, graphic design is everywhere. You go in a city, you open your eyes, you see billboards, storefronts, they all have text. Actually, it's much more important than... I guess photography is part of graphic design. Graphic design is actually the frontier for a lot of business use cases for storytelling. So we definitely focused a lot on graphic design since the release of our first model, which was good at text rendering. And in addition, we think taste is extremely important. And we really want our models to have taste. And it's very hard to explain it, what exactly taste is.

[16:42] **Mohammad Norouzi**
One element of taste is kind of going outside of the normal a little bit and not We just care about conforming to the average opinion, which is a little against being on top of the leaderboard, which is kind of interesting. We just care about, ultimately, we worked with all the arenas. We hope all of the arenas will improve in detecting the nuances of images and image quality. We care about our own internal evaluation. And unfortunately, we see that AI is not very good at doing the actual taste evaluation yet. So we work with designers and we have side-by-side comparisons between different versions of the model as well as other models to really push on the taste. So we really care about taste. I think there's still so much more to do, obviously.

[17:39] **Justine Moore**
My follow-up was going to be, do you have like one vibe guy or vibe woman internally who's like the taste arbiter? Because it can be hard to measure taste, but it sounds like you have a group of designers, which is probably better.

[17:51] **Mohammad Norouzi**
I think, yeah, we need to find that taste nature.

[17:55] **Justine Moore**
Yeah.

[17:57] **Yoko Li**
And then I guess one thing we were always wondering is that this release, the open-source model is so small. It's 9.3 billion parameters. You know, like previously, a SOTA is probably like 80 billion parameters. It's like 9x of a difference. And that you can run it on a single GPU instead of having a lot of compute footprint, which really opened up opportunity for people to use it. So the question is, how did you do it?

[18:25] **Mohammad Norouzi**
We focused on the details of the model. And we know we can win on scaling. I used to work for Google. I don't think even if we raise 10x the amount we've raised so far, we can beat Google in terms of the number of chips that we can dedicate to each model training. So instead we focused on innovation. We think there's so much more to do to innovate. We are also focusing on differentiation. I don't think a lot of labs are focusing on design, graphic design in particular, editable text that I'm talking about. And then we also decided to go open-weight to really We partner with a lot of other platforms to be at least another option for people who care about design. And so, yeah, so we focus on the small model primarily because we think there's still so much to do.

[19:24] **Mohammad Norouzi**
We think now is actually a good time for us to scale. Given the quality of the model at 9.3 billion parameters, you should imagine what if this model is 100x bigger and a mixture of experts architectures that don't make the model necessarily slower, but they make the model a lot more powerful. So I think that's one new frontier for us to kind of scale this model 10x, 100x.

[19:49] **Yoko Li**
I imagine because it's a smaller model, as you mentioned, like it's harder to win on scaling and counting number of trips, but it is possible to win on a specific domain or optimizing for a different, you know, thing in a different domain. So what was the trade-off for the research team when training this model to decide what to focus on?

[20:10] **Mohammad Norouzi**
Right. So one thing that you kind of alluded to is the fact that This can run on consumer GPU now. And we think there is a new frontier that, you know, you do a lot of editing on your phone, a lot of image generation on your phone. And it's not only about pushing quality at, you know, 100 billion parameter, 1 trillion parameter range. We think it's really important to have small models that can run on device. Obviously, a lot of companies care about privacy, and we are really excited to We partner with the industry to push the kind of small model size quality further. Now, in terms of the research team, it's an interesting question whether you can focus on a very small, narrow field in image generation.

[21:01] **Mohammad Norouzi**
I sort of believe that You need a general understanding of the world in order to even be good at logo generation or be good at illustration style. But once you have a general base, then you can customize the model for certain use cases. And it can be the best at that particular use case. So we're really excited about customization. We think that's a new frontier. And again, that's an important reason for releasing the model with open weights. That is, every artist who has At least like 50 pieces of art or hopefully like a little more. They can really customize this model to the nuances of their style, the texture of their canvas and really get 2K output and hopefully make that part of their workflow and be augmented with AI and be a lot more productive and creative.

[22:01] **Mohammad Norouzi**
And we actually have worked with some artists in residence who Said to us, okay, this at least made me 3x faster in making this comic book. So that's one frontier and another frontier is enterprise again, because it's not about how good a model is. In the general sense, it's about how good is this model for my use case, right? At the end of the day, I may not care about many of the general purpose use cases. I may not care about character consistency, for example, as an enterprise. But even though this model is small, they think it can be the best model for particular use cases, whether that's a certain artist or whether that's an enterprise.

[22:45] **Justine Moore**
Were you getting a lot of demand from enterprises when it was a closed model that wanted to fine-tune it on their own data? Were there use cases where you're like, we really need to open-source it now because there's so many cool things that people want to do?

[22:58] **Mohammad Norouzi**
Yeah, yeah. Some of the enterprises we work with are very sensitive. They don't want to talk about using AI in their visual side of things. But what we've seen over and over again is companies come to us and say, we tried these generic models. And they don't meet our design bar. They don't follow our style. They don't follow our brand guideline. And once we train custom models for them, they're like, wow, this understand my brand DNA now. We can use this for design ideation, or we can use this for marketing. And we thought with open-weight release, we can give a glimpse of customization to You know, developers within enterprise and kind of scale this side of our business further. And we're really excited about that.

[23:56] **Yoko Li**
For enterprises, as you alluded to, I mean, customization is really top of mind, whether that's a brand kit or it's something that is stylistically just done, but hard to encode that style into just a doc. So I imagine customization on top of an open-source model is just the best way to go. So the question becomes, like, what is the ramp up for the customers or the artists to start, you know, post-training or fine-tuning on top of the ideal brand model? What do they have to do?

[24:26] **Mohammad Norouzi**
So one thing I should say is we will work with the open source community to make it as customizable as possible. But because we are the model developer, We have some secret sauces that can make it even better. So what will happen is there will be different ways of customizing. One is in the open source based on the quantized model that's already released. The other is we already have a product that allows you to customize by just uploading such a number of images to our custom model training app. And we haven't released the 4.0 version of that yet, but we are hoping to release that as well. And then the kind of third category is when enterprises work with us and we really We describe these detailed prompts for every image. We work with the design team to understand what words they want to use because each team has different set of keywords.

[25:22] **Mohammad Norouzi**
Each company may have certain mascots who have certain names. And so our annotation team gets involved and spends a lot of time curating and cleaning data. And we think depending on your size and your budget, You should still be able to customize the model, maybe use the open source at a low budget, and then you can come and talk to us. So that we can build a model for you at the high budget, but that depends on really the ROI that you have in mind for your models.

[25:55] **Justine Moore**
One of the things I think people have been talking about a lot, both for enterprise and actually for consumer, is fine-tuning versus image editing. I actually think they don't necessarily have to be competitive. Like some people use image editing as a way of fine-tuning. Like they say, Take this image and put it into this style. Others think it's much more efficient and consistent to just fine-tune a model to generate in that style. I know you alluded to wanting to release an editing model further down the line, so would love to hear how you guys are thinking about that.

[26:26] **Mohammad Norouzi**
Yeah, I agree. I mean, I think editing is very powerful. We both agree. We all agree when editing launched last year, so many new possibilities opened up. And the nice thing about editing is it's quick. You don't have to train a model. You just take a style or an existing image and you make some changes. And it's part of your iterative workflow because with every creative that we've worked with, it's never one shot prompting. It's often, okay, you get something and then you're going to go and fix certain details after the first generation. And that's for editing. But then customization gives you really freedom to not prompt at all, right? Because sometimes it's very hard for you to say, oh, I want to get inspired by this single image and edit that one.

[27:17] **Mohammad Norouzi**
You may have some general style in mind and want to ideate in the context of that general style. Or you may have a character that has many detailed degrees of freedom or characteristics. The left side may be different from the right side and like certain outfit. And it's very hard to really put all of those images as the input to your editing model. It often fails. So we think customization can give you a lot more powerful adherence to your characters and allows for an easier iteration and ideation. So I agree with you. I don't think they are mutually exclusive, but they're both very powerful.

[28:03] **Yoko Li**
With the JSON prompting and editing and model fine tuning, the composability aspect of the model is just huge. There are so many ways you could customize it. One hot topic in the industry, in the research community is the agentic loop for creative tools, right? So it used to be the creativity tools, the consumption layer is always a UI. As a human, I look at it and then I make modification. Now, so much of that may become like an API request, like the agent makes. How do you see that? What would the API entail compared to how humans use it?

[28:42] **Mohammad Norouzi**
On your earlier point, I want to say something, which is we seem to compare image generation with language models a lot. And for example, in the language model space, even though customization exists, it's not that like every company customizes their language models. But I think that actually misses the point. When you look at When you look at the visual representation of a brand, you immediately recognize the differences between brands. But if you look at the written communication, can you say, oh, is this Andreessen Horowitz or is this Sequoia? I mean, you probably can tell.

[29:22] **Justine Moore**
I get the point.

[29:24] **Mohammad Norouzi**
But most people will not be able to immediately look at the text and then say. So there is a lot more diversity in the visual world, and that's very exciting for customization. And there are a lot of unique ways of interacting with the models that kind of goes back to your earlier question, a lot of 3D manipulation. So for that kind of use case, the input will be some If you have a 3D representation of the joints or position of the objects, then you may have a completely different You know, stylistic variation with the style being the input. So there are a lot of different types of interactions that you want to enable. And for that reason, it's much different from the language space where the input is always text and like you can kind of more or less convert everything to text. We're so excited about agents. We have our own MCP. We use them a lot internally.

[30:22] **Mohammad Norouzi**
What's really exciting is When you want to release a new feature, you can go into your agents and then I ask you to connect to the API and generate a bunch of images and then you can go and find the best ones. And like in a couple hours, you have your landing page up and running. So we are very, very excited about agenting workflows. We think this is just at the beginning. To your point, we need evaluation as part of the loop. We don't want to have to look at every image. And then editing will be part of the Agenting Interaction 2. How we exactly want to compose these different pieces to accomplish a goal is still to be discussed, but we have API and we have MCP and we really want to enable the agentic workflow. And we think every company is trying to figure it out as well. So we're really excited about that.

[31:17] **Yoko Li**
I guess for the API business, so much of a design is iteration. It's a long tail of a design. It's no longer just you prompt something, you get an image and call it a day, right? It's so much of a get an image, use the edit model to edit it, see if it works well. If it doesn't, get another image with the JSON blob, which is easier for control. What are the net new use cases you have seen after launching the model of how people do, like, compose different API calls on the IdealGram bot?

[31:48] **Mohammad Norouzi**
What's interesting is, yes, we have these agents. A lot of them live in a chat bot. And that's not enough for iteration, unfortunately. So I think what's unique about that is you can really scale creativity, like kind of give it some high-level direction and ask it to go and explore many different approaches and come back with hundreds of thousands of designs that can be easily looked at. And then you get a better sense of, okay, I want to explore more in this direction. So the language model interaction allows for kind of It's a very large-scale exploration of creative possibilities. But once you know what you want, you need a UI.

[32:34] **Mohammad Norouzi**
You need a UX to be able to go and edit, and whether it's regional editing or text-based editing, I think at the end of the day, you want your canvas, you want to be able to point to things, and then you want to also talk to it with natural language. It's actually very hard work because models are changing and now you're also designing the user interface at the same time. So kudos to the best designers who understand how these models work and are trying to figure this part out. There's still a lot of work to do. In terms of the things we've seen from the model, again, design is something that's coming up a lot. I saw a tweet before coming here that somebody said, I have no design training and I got this design in Two minutes. And it actually looked really, really nice. Uh, that's, that was one example.

[33:32] **Mohammad Norouzi**
And then, uh, people are really interested, excited about the art possibilities because this model was trained with very unique style description. As part of training, we actually stripped that as part, uh, from the JSON prompt because It became too much, but the model has a lot of artistic possibilities and like many different styles are embedded into the model. And if you've seen some of the frontier models actually that score very highly in the leaderboards, they don't have a lot of And I believe that's because we did a lot of reinforcement learning training. Actually, I've done very little reinforcement learning. So this is a very raw model. Now with that, the outcome is you need to be much more precise with your prompting, but you can get a lot of different styles from the model.

[34:31] **Mohammad Norouzi**
And people seem to be very excited about that aspect of the model, especially in the art community.

[34:37] **Justine Moore**
I think when you talk both about the design and the art, it really brings back the taste point you made earlier because for so many sorts of designs, you're trying to communicate some sort of idea, whether it's like an infographic or an ad or a logo or whatever. And it kind of needs to stand out and like be distinct to you or have a unique style. And I've totally noticed what you said, a lot of the frontier, the like historical frontier image models, like you're scrolling the feed and you just see like, I've now seen this style like 50 times. I've seen it a hundred times. It doesn't like catch my eye anymore. And it feels like, Now when I prompt ideogram four, I often get something that like makes me stop and be like, wow, this is different than anything I've seen before coming out of an image model. And like, this is doing an amazing job of both communicating what I want to communicate and also holding someone's attention.

[35:28] **Mohammad Norouzi**
Yeah, so we try to be We're enabling very different styles, and that was one of our goals. We still want to produce tasteful output, but that doesn't mean we have to force a complex output to you. If you want a minimalist design, you should be able to get that. Actually, our minimalist is too minimalist in my opinion. I was saying we should ban the word minimalist from the output. But you get what I mean. It's like the model can do many different things and that's by design.

[36:03] **Yoko Li**
We know what's the first ideogram model we're going to post-train will be an a16z marketing brand style art deco, a16z art deco.

[36:12] **Mohammad Norouzi**
Yeah, let's do it.

[36:13] **Yoko Li**
For the new branding.

[36:14] **Mohammad Norouzi**
Yeah, let's do it. That's very exciting.

[36:16] **Yoko Li**
Yeah. So I guess the question also becomes like, I kind of asked you the representation question before, which is, here's a JSON representation. As an artist, obviously, if you abstract it out, you know, far enough, All the lines are pixels. So you could say that the composability is on a pixel level, which is actually different from the diffusion representation. It's like denoising and, you know, they operate in a different space. Where does this lead to if you travel down the JSON path granular enough? Does it lead to pixels? Does it lead to SVGs? Does it lead to like language or something else?

[36:53] **Mohammad Norouzi**
That's a very good question. So in general, the recipe for building One of the more powerful models, in my opinion, is making the task as straightforward as possible for the diffusion model. That is, specify the exact details of the image. And so now if you kind of make that extreme, then it becomes the pixels themselves. So the fusion model doesn't have to do anything. What we would like to do is to get the language model to produce that intermediate representation. And language models, as of now, they aren't very good with continuous output. They aren't very good with kind of pixel values or very high dimensional vector representations. So I guess the constraint here is that the representation has to be You know, tokens of like, I mean, depending on your language model power, maybe it can be a million tokens. Maybe it can be like, that's too extreme for us.

[37:52] **Mohammad Norouzi**
It's about 4,000 tokens. And that's where we still use natural language because these large language models are trained with natural language. So they are very good with natural language, but it may become more close to HTML, for example. That's okay because again, large language models are trained with HTML and they know the tokens.

[38:11] **Yoko Li**
Would you have to design your own version of HTML or would you align to HTML?

[38:17] **Mohammad Norouzi**
It's actually kind of alluding to the editable model that I'm talking about. And we've had a lot of back and forth. Are we going to have our own JSON for different text elements and buttons and stuff? Or are we going to use HTML? And it seems like HTML makes more sense just because these large language models have already been trained on HTML as opposed to us introducing a new JSON structure. But I would say to answer your question, that representation needs to be It's easy for the language model with the particular design that we have right now, which is a language model does some expansion of the ideas. And then the image model takes those expanded descriptions and turn them into images.

[39:04] **Justine Moore**
We'd love to hear if there's anyone who's interested in working at Ideagram or working with you guys as a customer to find you a model. What's the best way for them to get in touch with you and the team?

[39:15] **Mohammad Norouzi**
First of all, we would love to work with more engineers, like cracked engineers. We have a very tiny team. You see what we were able to produce. It's such a tiny team. And if you want high agency, you know, if you want your work to matter and part of, and you want to be part of the academic and open-source ecosystem, then this is the perfect time to join us. Now, in addition, enterprises see the potential and would like to work with the most creative brands out there to help them produce the best designs, produce most provocative ads and Also, we would like to partner with other startups or other companies at different levels of the stack. This is open-weight, so we can make it win-win.

[40:06] **Mohammad Norouzi**
And we would love to offer a different option to companies who want more control and data privacy and sovereignty. So we would love to work with other enterprises as well across the stack. And then the best way would be like, we have this email partnerships at ideogram. You can DM me on Twitter or LinkedIn, and I'm very active on both platform.

[40:34] **Yoko Li**
Today, if I want to fine tune my own style, where should I go on Ideogram?

[40:38] **Mohammad Norouzi**
Just come, come talk to me.

[40:40] **Yoko Li**
Is there a call to action we should tell people?

[40:43] **Mohammad Norouzi**
There is actually a model tab. If you log into Ideogram, there's a model tab, and then you can go and upload your images and train your model. It's a little more expensive. It's $60 for two model training per month. But I think for professionals, that's totally worth it.

[41:02] **Yoko Li**
Absolutely. And how many images do you need to get started?

[41:06] **Mohammad Norouzi**
I think you need at least 15.

[41:09] **Yoko Li**
So for Enterprise, if they want to fine-tune their own model on Ideogram, like what's your guidance on what they should upload on Ideogram to start fine-tuning the model?

[41:19] **Mohammad Norouzi**
I think for Enterprise, again, we have some sales forms they can fill and then come talk to us because we see that there are many differences in what different companies want. Some companies care more about editing. Some companies want more like On the marketing side, to automate some of their ads, and we should talk first and then figure out what's the best solution for them.

[41:44] **Yoko Li**
Okay, great.

[41:45] **Justine Moore**
Awesome. Thanks so much for joining us.

[41:46] **Yoko Li**
Thank you so much.

[41:50] **Erik Torenberg**
Thanks for listening to this episode of The a16z Podcast. If you liked this episode, be sure to like, comment, subscribe, leave us a rating or review, and share it with your friends and family. For more episodes, go to YouTube, Apple Podcasts, and Spotify. Follow us on X at a16z and subscribe to our Substack at a16z.substack.com. Thanks again for listening and I'll see you in the next episode. As a reminder, the content here is for informational purposes only, should not be taken as legal business, tax, or investment advice, or be used to evaluate any investment or security, and is not directed at any investors or potential investors in any a16z fund. Please note that a16z and its affiliates may also maintain investments in the companies discussed in this podcast. For more details, including a link to our investments, please see a16z.com forward slash disclosures.

