# Classmate: writing worksheet

This is an outline and set of interview questions for Sam, not case study copy. Answer in fragments, bullets, or rough paragraphs, whichever is fastest. Skip anything you don't remember, and mark anything you're unsure of so we can come back to it. The page will be built from your wording and your stories.

## What I already have

So you don't need to repeat these:

- **Site and llms.txt:** Classmate gives inline comments anchored to passages, plus an overall summary. There are writing types (Academic Essay, College Application, Creative Writing, Email, Other), focuses (Balanced, Grammar & Spelling, Word Reduction, Advanced/custom), Quick vs Detailed modes, four comment types (Star, General Feedback, Word Reduction, Grammar/Spelling), follow-up questions on a comment, and an optional one-click rewrite of one passage. Free tier gets about 10 Quick or 5 Detailed reviews a month; Pro is $12/mo or $96/yr. The positioning is "Replacing? Helping."
- **Slides (the talk track as I read it):** You were building things and pushing back on the status quo → two years ago you were doing college apps: 20+ schools, dozens of essays → some people had counselors, but they cost $$,$$$ → so people turned to ChatGPT, but it's not good: it rewrites, it doesn't say *where* to make a change, and its fixes are "quick" → "I knew there had to be a better way. So I made it." → v1 → Harvard and Stanford admits messaging you → "It worked!" 1,100+ users, 6,000+ essays → interview affinity map → "It had flaws, but people loved it" → v1's single-form page ("Instant writing feedback") → "A big step up, but still room for improvement" → flows, then lo-fi and hi-fi wireframes → Your Documents, a 3-step Get Feedback flow, a loading screen with quotes and a progress %, and the results view with Overall Feedback in a sidebar → "LOTS of user testing" → "Building good UI… doing it by hand?" → AI stack: Claude, PostHog, GrokBot → "What does Classmate look like today?"
- **The existing page** (`src/lib/projects.js`): Founder, Just me, Brand/Design/Development, Aug 2024 – May 2026. Context and goal are already written.

## Suggested story structure

The Multiply page is organized around projects. The slides suggest a different shape for Classmate: **a problem you had yourself → a scrappy v1 that worked → listening → a redesign → what you learned building it alone.**

| # | Section | Reader takeaway |
| --- | --- | --- |
| 00 | Context | (already written) |
| 01 | The problem | Why ChatGPT and counselors both failed students, from your own experience |
| 02 | Version one | You shipped something real, and people used it |
| 03 | Listening | What interviews and usage taught you about v1's flaws |
| 04 | The redesign | The decisions behind the current product: flow, results view, comments |
| 05 | Building it alone | How you designed and built as one person, with AI and analytics as your team |
| 06 | Reflections | What you'd carry forward |

This order is provisional. If one decision turns out to be the strongest story, such as anchored comments vs. chat, we can build the page around it.

## First writing session

If you only have 15–20 minutes, answer these five first:

1. Tell one specific moment from your own college apps when ChatGPT (or a counselor, or a friend) failed you as a source of feedback. What were you writing, what did you ask for, what came back, and what did you do next?
Answer: I didn't personally experience anything like this that I can directly remember, but I think a lot of what I was seeing was just that it was generally a painful and friction filled process. There wasn't really one singular moment or straw that broke the camel's back.
2. What was v1, really? How long did it take to build, how did the first users find it, and what was the moment you knew it was working?
Answer: I put together V1 while sitting in English class, waiting for my counselor to get back to me with feedback. I kind of just had this thought - what if we could generate that human style inline feedback with AI, and wanted to build it out. The first version just had one type of comment, and didn't have any sort of built in editing, resubmit, or ability to take in different types of writing. I showed some of my friends in that class, and my teacher, and they all thought it was really cool/interesting, and wanted to use it more or try it out, so it ended up evolving from there. After that short realization, I wanted to see if it could be a real product, so did a bunch of user interviews trying to understand how people use tools today etc., and those notes are the ones screenshotted on the slides.
3. What was the single biggest flaw people told you about in v1, and how did you find out?
Answer: I realized that the original problem of just getting feedback wasn't the main problem. The main problem was that people couldn't get feedback in the place where they were working. When people were working with ChatGPT or Claude, what they would do is they would paste in their essay and then it would give them all of this feedback. It would be in a bunch of paragraphs or small notes. It would be a lot of different places. And what they would have to do is keep flipping tabs back and forth to try to understand, where am I in here? Where is it telling me to edit this? Going back and forth and doing all of that. It might mention a single spelling mistake, but in a massive essay, how are you supposed to know where that word is? And so it would require a lot of Ctrl+F, things of that nature. And what made the biggest shift here was that because Classmate didn't originally have a built-in editor, people were still doing that same type of switching. And so even though they were getting good and valuable feedback, it wasn't super useful for them because they still had to keep flipping back and forth and they weren't able to complete those editing tasks right inside of Classmate itself 
4. In the redesign, pick one decision you struggled with. What were the alternatives, and what made you choose?
Answer: So the primary redesign that I showed on those slides was a redesign where the feedback flow got changed. And so it was originally this flow where there were all these boxes on one screen. And one of the things that I enjoyed doing the most when I was building Classmate, and I think this really helped that, I've always been in an environment surrounded by other students, is I would just stick my computer in front of some of my friends and ask them what they thought and try to get their opinion on how it could be better. But even more than that, I would just sit there and observe and watch and see what they were doing. And after observing and watching, one of the things that I noticed was that feedback page was where the most people got stuck. And it's because they wouldn't know what to put. They didn't know what's the difference between the context and the rubric and the prompt and the writing and all of the different options that I can choose? And so in the redesign, after creating some wireframes, showing it to some of my friends, going through that again, I learned that splitting it up was much more effective and allowed people to go through it much faster since they didn't have to focus on so many different things at once. There were also a lot of small little details that were added in, like the ability to upload a file or paste directly from your clipboard 
5. Where do 1,100+ users and 6,000+ essays come from, and what are the numbers today?
Answer: So Classmate so far has been completely growth by word of mouth. So I haven't done any sort of marketing or advertising as of around November 2026, and all of this user growth came from word of mouth and from sharing and from that type of natural growth, which I think was really valuable. I really enjoyed being able to make a product people love so much that they share with others and that they share online. And so I found that actually, you know, there are some days where 30 students sign up from the same school on the same day, and that's really valuable. But the other thing is that people who come across the website are incredibly high-intent and find Classmate incredibly useful. So the conversion rate on the landing page itself is about 25%, which is extremely high. And when ChatGPT recommends Classmate, which it does if you were to ask it for a writing feedback tool, you know, that has an inline editor or whatever, it will convert about 50% of the time, which is very impressive and a statistic that I'm very proud of 

## 01 — The problem

Reader takeaway: this is a real problem, and you understood it from the inside.

- You applied to 20+ schools and wrote dozens of essays. What was the hardest part of getting feedback? Who did you ask, and how did that go?
- "Some people had counselors." Did you? Did your friends? What did you notice about who had access to good feedback and who didn't?
- On the ChatGPT slides, you annotate a response with "still rewriting," "where should I make this change?", and "'quick' fixes." In your own words, what's wrong with each? Which bothered you most?
Answer: I think there are 3 core issues with ChatGPT. So one is that by default it just rewrites it for you. So if you were to say, hey, can you give me some feedback on my essay? Can you help me make my essay better? And paste it in, it'll just do the rewriting for you. And so even if you kind of like prompt it in such a way that's trying to get it to not do that, you have to be very explicit about that or it's still going to do the rewriting for you. Second is the problem about, you know, like, where should I make this change, right? Like, it'll suggest something and, you know, like, hey, I think you should add some more detail to the section where you talk about this, that, and something else. And if you're very familiar with your writing, you know, that might make sense. But on longer pieces, I think that's very hard to deal with. Third is those quick fixes. So it'll give you a lot of really small things. So it'll say like, oh, you know, you forgot to add a comma here, you have to add a period, or, you know, you spelled this wrong. And a lot of times what it'll do, like you can see on the screenshot there in those slides, is that it will show you the, you know, it'll be like performed and then it'll put like a little arrow and then performed, like spelled correctly, you know. And so I think it's very hard to, to deal with that because it requires a lot of flipping back and forth, and it's very hard to find those individual words and things that it intended as quick fixes 
- Is it a problem that AI writes the essay for you, or that it makes it hard to *learn*, or both? Which framing do you believe?
Answer: I think that in the space, one of the things that I realized is people are generally pretty resistant to AI. People don't want the AI to do the writing for them because it's hard to learn. And this is proven by research. There's research that shows that, when students use AI tools, they lose brain function. They become less smart. And maybe that's something we can cite in this case study. But I think it's very important to be able to write yourself. And I think one of the things that I found is especially important and one of the reasons that I wanted to focus so much on college application essays is because this is an area in which your own writing, your voice, is the most important. And it's the most important that that shines through in college applications as opposed to the voice of ChatGPT shining through, which is just going to make you look like everyone else 
- Before building, did you try existing tools (Grammarly, CollegeVine, etc.)? What was missing?
Answer: I used CollegeVine for their, like, kind of chancing feature, and all that did was just, like, tell you what your chances of getting into any specific school. They didn't really have any sort of real essay feedback. They had, like, a peer feedback type of thing where you could get feedback from a peer, but I found that it wasn't super useful. And this is back then when I was building it. I don't know if they've changed since then. I also used to use Grammarly, and the problem with Grammarly that makes Classmate different is that Grammarly is based on an algorithm, right? So it's just going to give you feedback that's very algorithmic, right? You spelled this wrong, you put a period in the wrong place, you know, all of that different type of thing. But it's not going to actually look at your writing as a whole and see, you know, up in this very first paragraph, you repeat a concept that you mentioned in the very last paragraph. Or have the context on, you know, here's the prompt that you're following, here's the rubric that your teacher gave, you know, and here's how you're dealing with this. You know, in the teacher's instructions they put specifically, you know, you have to put 3 concrete examples and you only have 2. That's something that Classmate would catch, but tools like Grammarly wouldn't 
- What does "good feedback" look like to you? Think of the best feedback you ever got on a piece of writing. What made it good?
Answer: I think the best feedback is feedback that doesn't tell you what to write, and so that's the type of feedback that Classmate gives. It's only asking questions, things like, you know, how might you make this better? Can you expand on this topic? You know, things like that where it's really asking you questions to make the writing better yourself 

Possible visual: the annotated ChatGPT response from the slides.

Your notes:

## 02 — Version one

Reader takeaway: you shipped fast and it resonated.

- When did v1 launch, and how long did it take from idea to something people could use?
- What did v1 look like and do? (The laptop slide shows highlights in the essay and a column of comment cards. Was that the very first version, or was the yellow "Instant writing feedback" form first?)
- What did you deliberately leave out of v1?
- How did the first users find it? (Friends, school, Reddit, TikTok, a counselor?) Who were they?
- The Harvard email and the Stanford text: who were these people, and how had they used Classmate? Are you comfortable quoting them on the page with names removed? Are there other messages you'd like to include?
Answer: You can definitely quote these 2 people. If you go to classmate.app/pro, there are their quotes, and then there's also profile pictures and names, which are like fake names, but it's fine. You can use that or say it was like anonymous 
- "It worked!" What made you feel that? Was it a number, a message, or something you watched happen?
- 1,100+ users and 6,000+ essays: over what time period, and as of when? What do the numbers look like now? Any retention or repeat-use numbers (e.g., essays per user, people coming back for multiple drafts)?
- The site mentions scholarships (LinkedIn, Coke Scholars) and school partnerships. Can you back these up, and do you want them in the case study?

Possible visuals: v1 on the laptop; the testimonial screenshots; a simple stat row.

Your notes:

## 03 — Listening: "it had flaws, but people loved it"

Reader takeaway: you treated v1 as a starting point and learned from the people using it.

- The affinity map shows about five interview columns plus a big synthesis area. How many people did you talk to, who were they (students, parents, teachers?), and how did you run the sessions?
Answer: I talked to many people, not just those 5, throughout the process. Lots of my peers and friends, and then also did many user interviews. I have hours and hours, dozens of hours of recordings.
- What were the main clusters in the synthesis? Which insight surprised you?
- List v1's flaws in your own words. For each, how did you know (interview, PostHog replays, support messages, your own use)?
- What did people *love* that you were careful not to break in the redesign?
- Was there anything users asked for that you decided *not* to build? Why?
- Did usage data tell you anything different from what people said in interviews?

Possible visuals: the affinity map; one or two quotes from interviews.

Your notes:

## 04 — The redesign

Reader takeaway: specific, deliberate decisions behind the product as it is today.

### Process

- You show user flows, then lo-fi, then hi-fi wireframes. Roughly how long did the redesign take? Did you design everything in Figma first, or design while building?
Answer: So there were many different versions of Classmate. It's not like there were really one clear v1, v2, v3, you know, etc. It's more so just specific features that I built along the way. And one of the things that changed a lot is back when I was very first building, I was coding everything by hand, you know, from scratch. And so that meant, you know, starting usually on paper and then moving into a Figma wireframe and then a final polished design and then coding it out. The nice thing for me is that I was the same person who was both designing it and coding it. So I didn't have to do complete 100% high fidelity wireframes in Figma because as I went into code, I could make all of those little changes. But that process has changed now that AI exists. So now with AI, the process is very different because, you know, as AI first came along, I had to make 100% high-fidelity wireframes because it couldn't make those changes and infer them. But now AI has gotten much better to the point where I don't have to do 100% high-fidelity wireframes. I can just start designing directly in code. And so a lot of the features that Classmate has now that I've added recently were designed in that way, in a combination of both, you know, starting directly in code and then bringing into Figma for refinement or changes 
- "A big step up, but still room for improvement": which version is each half of that slide referring to?

### From one form to a guided flow

- v1 had everything on one page: writing type, focus, title, content, instructions. The redesign splits it into three steps: feedback type → writing and prompt → focus. Why? What went wrong with the single form?
- Did splitting it into steps add friction for returning users? How did you think about that?
- Why does the writing type come first? How does it change the feedback?
- Quick vs Detailed, and the focus options (Balanced is "Recommended"): how did you decide on these options and their defaults?
- "Your Documents" became the home screen, with Past Reviews at the bottom of the old form. What changed about how people use Classmate that called for this?
Answer: I think that this change was part of the whole thing of shifting Classmate from purely just a tool where people got feedback into a tool where people could write with. So the main flow is the Your Documents page, and then there's a way to just start a blank document. So you don't have to come in with feedback, you can just start directly being like, I'm gonna start writing in Classmate, and then go through the entire process having written in there 

### Waiting

- The loading screen has a progress % and a writing quote on a sticky note. What was the problem with waiting before, and why did you choose this solution? How long is the wait?
Answer: The wait is about 10 seconds for quick or less, and then about 30 to a minute for detailed, but it really depends on the length of the writing. The loading screen is one of those things that I think has stuck around throughout the entire process, and it's something that I wanted to add because I think it gives a really good touch of humanity. And a really kind of like fun little element and something to think about while it's loading. It's not something that I put a lot of thought into when I was creating it, but it's something that ended up working out really well 

### The results view: feedback inside the writing

- This is probably the heart of the story. Why put comments next to the text instead of in a chat? Did you try any other layouts? What did they look like, and why did you move away from them?
- How did you land on the four comment types and their colors? Did the categories change over time?
- Why does "Star" (positive feedback) exist? Did users ask for it, or was it your idea?
Answer: I think that the biggest issue with a lot of these feedback tools and the biggest issue with getting feedback is if you go to ChatGPT or Claude and you ask it for feedback, what it's going to say is, sure, here are the things that you need to change. It's never going to tell you that it's perfect and that nothing needs changing. And so I think that's something that's very important to me to focus on with Classmate is that I want to make it so that people can, you know, see the things that they're doing well. It's never going to be an infinite loop because a lot of times what we'll see is that you send something to ChatGPT and it says, you know, this specific paragraph, it's way too long, you need to cut it down. And then you change it and you send it back and it's like, oh, it's too short, you need to add more detail. And so it's very easy to get in a loop like that 
- Overall Feedback in a collapsible sidebar: how did you balance the summary against the inline comments? What do people read first?
- Follow-up questions and one-click rewrite: the product's whole stance is "don't rewrite," yet there's a rewrite button. How did you decide where to draw that line?
Answer: I think that, you know, this, this kind of changed. There were originally, there was originally no way for it to rewrite for you, but I think that as Classmate became more widely used, I noticed that that's something that people really wanted. And if we could do rewrites in a way where it's only changing things a little bit, and it's just changing a single part and people are using Classmate to make these tiny little changes as opposed to making, you know, really big changes by just pasting directly into ChatGPT. I think that's really helpful. And I think that the product's core thesis is still there, right? So Classmate is never going to tell you what to write by default. So if you go to Classmate and you submit an essay All of the comments, the top-level comments, are not going to tell you what to write. They're just going to be those, you know, big picture questions or things to make you think about how to make the writing better yourself. The only way that it will rewrite for you is if you specifically click that button or ask it to do that. And so this is intentional that it's never rewriting by default. So that's, that's the kind of like important word, by default. It's never rewriting for you 
- Resolving comments, the built-in editor, and resubmitting: how does revision work today? Did people actually revise in Classmate, or copy back out to Google Docs?
Answer: So we will see people very frequently editing things inside of Classmate, resubmitting, going through that entire process and those new features. So resolving comments has been there for a really long time. The built-in editor, resubmitting, those were kind of like in the V2 after that first version. The biggest recent change I think was like the follow-up feature, lots of changes to the landing page, you know, different things like that 
- What was one tricky state or edge case (very long essays, highlights overlapping, many comments on one sentence, mobile)? How did you solve it?
Answer: One of the things that I started from the start is the editor is actually completely custom-built. So it's not a component that I brought in from a different library. And I think because of that, it gave a lot of control over different things and limited the amount of issues that we would run into with, you know, what a pre-built editor and the limitations that might be in that. I think one of the challenges that was difficult that I thought of throughout the entire process of creating Classmate was how do you tell users about features? So sometimes there will be features that users want, but that are in Classmate and they don't know exist. And so there's a little bit of difficulty in the process of thinking through, you know, here's what they want, what's the balance in between, you know, holding their hand, guiding them through everything? It's super frustrating, super slow, annoying for users that are coming back versus creating something that's very clean and minimal, but a lot of the features are hidden behind different walls. And so one of the things that I did to change this, this was part of the change when the feedback page switched. So switching from you know, that one single page to primarily your docs page and then all of the other like split feedback pages. What we ended up doing, I say we, but I really mean I, what I ended up doing was pre-filling with a demo doc and then showing tooltips when the user first goes to that page and saying basically, hey, you can click here to get new writing. You can click here to view a previous doc. And then when they go into that demo doc, it has a lot of those features. So it has some like, you know, comments prefilled and it has tooltips to show you that you can collapse the sidebar. And so basically doing this allowed users to select when they first got in, you know, what do you want to do? Do you want to explore or do you want to just directly get feedback? And that was really useful because In the original flow, I also noticed that a lot of people were just kind of submitting like really short snippets or random example essays just to get a sense of, you know, like what does the product actually look like? But now directly after signing up, they could see that 

### "LOTS of user testing"

- What did testing look like? How many sessions, with whom, testing what?
- Pick one thing testing changed. What was the design before and after?

Possible visuals: v1 form vs. the 3-step flow; wireframe progression; the loading screen; the results view with a few annotations; one before/after from testing.

Your notes:

## 05 — Building it alone

Reader takeaway: you can take something from idea to shipped product by yourself, and you have taste about how to do it.

- What's the tech stack? Which parts were hardest to build?
Answer: When I first started out coding, I started using, you know, pure HTML, CSS, JavaScript, and then ended up switching to React and Next.js. But what I ended up building Classmate on top of is a framework called Svelte. And what I really like about Svelte is it's very clean and easy to write with. And I think that that's something that was important to me as I was building it out 
- "Building good UI… doing it by hand?" What's the point of that slide? Is it that you used AI to build, or that you insisted on hand-crafting some parts? Which parts got the most hand-polish?
Answer: The point of this slide was me talking about how I originally thought that building good UI meant doing it by hand and not using any AI. And so it's kind of a recent thing in the past, you know, year and a half where I've started using AI tools a lot to do UI. Because for a long time, because of my technical background, it was a lot easier for me to just, you know, write the code myself than it was to prompt the agent to do it in a specific way 
- AI stack: how did you use Claude (in the product, in your workflow, or both)? What do you use PostHog for (replays, funnels, experiments)? What is GrokBot?
- How do you make sure the AI feedback is *good*? Any prompting, evaluation, or testing process? Did you ever catch it giving bad feedback, and what did you change?
Answer: I think one of the things that I always get questions about that's important to mention in terms of the AI feedback is that a lot of times people ask, you know, is it trained on specific essays? Is it trained on college applications? And the answer to that is that when I was first building Classmate, I tried to do that and I found a bunch of really good college essays and I put it in. But the problem was that then it would just rewrite everyone's essay trying to converge on the best example of a good essay. And so instead of really refining people's voice and making their writing better and more unique, it instead tried to push everyone towards what it was told were the best essays 
- Brand: where did the name, the yellow, and the logo come from? Any brand decision you'd like to explain?
Answer: This is actually a funny story, and it doesn't need to be in the case study, but I think I'm remembering this right, that I had the classmate.app domain and I snagged it up, and that was before I ever came up with the idea. And I knew that, you know, I had to put something on there, and so then I ended up making Classmate and putting it on there. And the yellow and the logo were just kind of like, I guess, my first attempt at making a logo, and it ended up sticking. And I tried a bunch of different logo variations. It was originally just a simple pencil icon, but that's what I ended up liking the best. And yeah, but all the brand stuff I made myself 
- Business: why free plus Pro at $12? How many paying users? What did you learn about pricing? (Include only what you're comfortable sharing.)
Answer: I ask people a lot about pricing. That's something that I thought about a lot early on. I think that I always cared about Classmate as something to kind of democratize getting this, you know, free feedback. And so I wanted to make sure that the free plan was really large and that a lot of people could use it for free and there wasn't a paywall instantly. I think $12 felt like a good number, but is also kind of what I heard from a lot of interviews. I would ask questions like, you know, what's the most you would be willing to pay? What's the amount that you would pay where it would be so low that you would start to question its value? You know, things like that. I'm not going to talk about how many paying users there are in this case study, but I think it's important to mention, you know, I primarily built this originally as a passion project and I never expected anyone to pay for Pro since I set the free tier limits so high that many users never even hit them. And so what I found is that, you know, people ended up converting to Pro naturally, and that really surprised me 
- Growth: what actually brought users in? The blog has many comparison posts. Was SEO a deliberate strategy?
Answer: This is also a recent thing that I'm trying out. I think, you know, maybe like 1,000 of the last users have come in maybe while this was true where it was like an SEO primarily optimized thing, but there still are not very many users that come in through SEO stuff 
- How did you balance this with school? Was there a period when you stepped away?

Possible visuals: brand sheet; a PostHog funnel or replay screenshot (anonymized); the logo badge.

Your notes:

## 06 — Reflections

Reader takeaway: what you learned, with specific examples.

- The project is dated Aug 2024 – May 2026. Is it still running? What's its status now, and what does "May 2026" mark?
Answer: I think the dating is kind of just for me, you know. I don't want to mark it as something that I'm still continuing with since it's not doing like amazing numbers and it's kind of turned into a side project for me. So I guess I would say those dates are the dates where I was primarily focused on it. We can extend the date to like November 2026 though 
- What are you most proud of, beyond the numbers?
Answer: I'm most proud of creating something that's had the ability to make an impact that people love to use, love to share, love to come back to, and that helps them make their writing better in a way that's not replacing their work 
- What would you do differently if you started over?
- What did being the user yourself help with, and where did it mislead you?
- How did building Classmate change how you design (e.g., at Multiply)?
- If you had another month, what would you build or measure next?
- Anything about AI and education you believe more strongly now than when you started?

Your notes:

## Visuals checklist

For each image you'd like on the page, add a filename or description, what the reader should notice, and whether it shows exploration or shipped work. The slides already have most of what we need: the ChatGPT annotations, v1, the testimonials, the affinity map, v1 form vs. the new flow, the wireframes, the loading screen, and the results view. Note which slides to export, and anything else (current product screenshots, mobile, brand).

Your notes:

## Fact checks

Please confirm or correct:

- Dates: slides say "two years ago" for college apps; the page says Aug 2024 – May 2026.
Answer: I graduated high school in May 2025, so I believe 2 years ago is about correct 
- Stats: 1,100+ users / 6,000+ essays. Is this current?
- The site lists three addresses (support@, hi@, sam@) and offers free access "no questions asked." Is that offer still current? (This only matters if we mention it.)
Answer: I think this is a little bit weird to me that like, I know that you're mentioning this. I, every time I ask like Claude specifically, or, you know, sometimes some other AI tools, but I think it's specifically Claude the most about Classmate. That's the thing that sticks out to it the most about the landing page. It's always like, oh, you can message the founder to get free pro, no questions asked. So I thought that was a little bit strange because I expected that offer to only be there for people who were like really looking at it or caring. Yes, this offer is current. No, we're not going to mention it 
- The site says Classmate partners with schools and teachers. Is this true, and how many?
