<script>
  import CaseStudyFigure from './CaseStudyFigure.svelte';

  const assets = '/work/classmate/case-study';
</script>

<article aria-label="Classmate case study">
  <div class="intro copy">
    <p class="lead">Feedback that lives inside your writing, and never writes it for you.</p>
    <p>I started Classmate during my senior year of high school, while working through my own college applications. It grew from an idea I had in English class into a product that more than 1,100 students have used on over 6,000 pieces of writing, almost entirely through word of mouth.</p>
    <h3>Designer, developer, and everything in between</h3>
    <p>I built Classmate by myself: the brand, the product design, the custom editor, and the prompts behind the feedback. I talked with users, watched them work, and kept changing the product based on what I saw.</p>
  </div>

  <section id="problem" aria-labelledby="problem-title">
    <div class="copy">
      <h2 id="problem-title"><span class="section-number" aria-hidden="true">01<span class="rule"></span></span>Good feedback<br />was out of reach</h2>
      <p>I applied to over 20 schools and wrote dozens of essays. Getting feedback on them was a painful process with a lot of friction. Some students had private counselors, but those can cost thousands of dollars. Everyone else turned to ChatGPT.</p>
      <h3>Why ChatGPT wasn’t the answer</h3>
      <p>Ask ChatGPT to help improve an essay and you run into three problems:</p>
      <ul>
        <li><strong>It rewrites by default.</strong> Unless you explicitly tell it not to, it hands back its own version of your essay.</li>
        <li><strong>It doesn’t say where.</strong> “Add more detail to the section about your slump” makes sense in a short piece. In a long essay, you have to search for the passage it means.</li>
        <li><strong>Quick fixes get lost.</strong> It lists changes like “perserverance → perseverance,” and you’re left using Ctrl+F to find each word in your draft.</li>
      </ul>
    </div>
    <div class="visual pair">
      <CaseStudyFigure src={`${assets}/chatgpt-annotated.webp`} width={1401} height={798} alt="A ChatGPT response to an essay, annotated with the notes “still rewriting” and “where should I make this change?”" label="Still rewriting" caption="Even when it gives feedback, ChatGPT drifts back toward writing the essay for you." />
      <CaseStudyFigure src={`${assets}/chatgpt-quickfix.webp`} width={1094} height={798} alt="The end of a ChatGPT response, with a list of spelling fixes annotated “quick fixes.”" label="“Quick” fixes" caption="Small corrections arrive as a list, separated from the sentences they belong to." />
    </div>
    <div class="copy">
      <h3>Your voice is the point</h3>
      <p>Writing it yourself matters, and in college applications it matters most. Admissions officers are reading for your voice. An essay that sounds like ChatGPT makes you sound like everyone else. Research has started to back up the cost of letting AI write for you: an <a href="https://arxiv.org/abs/2506.08872" target="_blank" rel="noopener noreferrer">MIT Media Lab study</a> found that people who wrote essays with ChatGPT showed the least brain engagement and had trouble recalling what they had written.</p>
      <p>Existing tools didn’t fill the gap either. CollegeVine focused on admissions chances, and its peer feedback wasn’t very useful when I tried it. Grammarly is largely rule-based: it catches spelling and punctuation, but it won’t notice that your first paragraph repeats your last, or that your teacher asked for three concrete examples and you only have two.</p>
      <p>The best feedback I’ve received never told me what to write. It asked questions. How could this be stronger? Can you expand on this? That was the kind of feedback I wanted Classmate to give.</p>
    </div>
  </section>

  <section id="version-one" aria-labelledby="version-one-title">
    <div class="copy">
      <h2 id="version-one-title"><span class="section-number" aria-hidden="true">02<span class="rule"></span></span>Built during<br />English class</h2>
      <p>I built the first version of Classmate in English class while waiting for my counselor to get back to me with feedback. I wondered whether AI could give the inline, human-style comments a tutor writes in the margins.</p>
      <p>The first version was intentionally small. It had one type of comment and no editor, resubmission, or support for different kinds of writing. I showed it to friends in the class and to my teacher. They all wanted to try it on their own writing, so I kept going.</p>
    </div>
    <div class="visual narrow-visual">
      <CaseStudyFigure src={`${assets}/v1-laptop.webp`} width={1425} height={798} alt="An early version of Classmate on a laptop, showing a softball essay with highlighted passages and a column of comments." label="Early Classmate" caption="Highlighted passages, each paired with a comment in the margin." />
    </div>
    <div class="copy">
      <p>Once I saw that reaction, I wanted to know whether Classmate could become a real product. I started interviewing students about how they got feedback and which tools they used. That turned into dozens of hours of recorded conversations, plus a lot of informal ones with friends and classmates.</p>
    </div>
    <div class="visual narrow-visual">
      <CaseStudyFigure src={`${assets}/affinity.webp`} width={1424} height={798} alt="An affinity map with sticky notes from five interviews sorted into columns, with synthesized clusters below." label="Interview synthesis" caption="Notes from early interviews, grouped to find patterns in how students get feedback today." />
    </div>
  </section>

  <section id="listening" aria-labelledby="listening-title">
    <div class="copy">
      <h2 id="listening-title"><span class="section-number" aria-hidden="true">03<span class="rule"></span></span>The real problem<br />was the tabs</h2>
      <p>The interviews changed how I understood the problem. Getting feedback wasn’t the hardest part. The hardest part was that feedback never appeared where people were writing.</p>
      <p>With ChatGPT or Claude, students pasted in an essay and got back paragraphs of notes. Then they switched between tabs, trying to match each note to a sentence. A single spelling mistake in a long essay meant another round of Ctrl+F.</p>
      <p>Early Classmate had the same problem. Comments were anchored to the text, but there was no editor, so people still copied their changes back into Google Docs. The feedback was useful, but acting on it was still a chore. That’s why I made the editor the center of the product: you read a comment, fix the sentence beside it, resolve the comment, and resubmit, all in one place.</p>
    </div>
    <div class="visual">
      <CaseStudyFigure src={`${assets}/v1-results.webp`} width={1424} height={797} alt="An earlier Classmate results view: an essay with color-coded highlights, comment cards beside it, and an overall feedback sidebar with save, resubmit, and share tools." label="Feedback beside the writing" caption="Comments next to the passages they refer to, with the tools to revise and resubmit." />
    </div>
  </section>

  <section id="redesign" aria-labelledby="redesign-title">
    <div class="copy">
      <h2 id="redesign-title"><span class="section-number" aria-hidden="true">04<span class="rule"></span></span>From one form<br />to a guided flow</h2>
      <p>Classmate never had a clean v1, v2, and v3. It changed one feature at a time. The biggest change was the redesign of how you request feedback.</p>
      <h3>Watching where people got stuck</h3>
      <p>Because I was always surrounded by other students, my favorite way to test was to put my laptop in front of a friend and ask what they thought. Mostly, though, I watched. The feedback form was where people got stuck most often.</p>
      <p>The original page put every field on one screen: writing type, feedback focus, title, writing, and instructions. People didn’t know what to enter. What’s the difference between context, a rubric, and a prompt? Which of the options should they choose?</p>
    </div>
    <div class="visual narrow-visual">
      <CaseStudyFigure src={`${assets}/v1-form.webp`} width={1425} height={798} alt="The earlier Get Feedback page, with writing type, feedback focus, title, writing content, and instructions fields all on one screen." label="Before · everything at once" caption="Every decision on a single screen, before you had written anything." />
    </div>
    <div class="copy">
      <p>I sketched wireframes, tested them with friends, and kept iterating. Splitting the form into three steps helped people get through it faster because they only had to think about one thing at a time: what kind of writing it is, then the writing and its prompt, then what kind of feedback they want. Smaller details came along with it, like pasting directly from the clipboard and uploading a file.</p>
    </div>
    <div class="visual narrow-visual">
      <CaseStudyFigure src={`${assets}/wireframes.webp`} width={1425} height={797} alt="Figma boards progressing from user flows to low-fidelity wireframes to high-fidelity screens for the new feedback flow." label="Flows → lo-fi → hi-fi" caption="Working from flows to wireframes before building the new flow." />
    </div>
    <div class="visual trio">
      <CaseStudyFigure src={`${assets}/flow-type.webp`} width={1440} height={817} alt="Step one of Get Feedback: choosing Academic Essay, College Application, Creative Writing, Email, or Other." label="1 · Type" caption="Start with what you’re writing." />
      <CaseStudyFigure src={`${assets}/flow-writing.webp`} width={1424} height={797} alt="Step two of Get Feedback: fields for the writing and the essay prompt, with paste and upload options." label="2 · Writing & prompt" caption="The prompt sits right beside the writing." />
      <CaseStudyFigure src={`${assets}/flow-focus.webp`} width={1425} height={797} alt="Step three of Get Feedback: Quick or Detailed mode, and Balanced, Grammar & Spelling, Word Reduction, or Advanced focus." label="3 · Focus" caption="Balanced is recommended, and the other options are a click away." />
    </div>

    <div class="copy">
      <h3>From a feedback tool to a place to write</h3>
      <p>The redesign also changed what Classmate is for. Your past reviews used to sit at the bottom of the form. Now <strong>Your Documents</strong> is the home screen, and you can start a blank document instead of arriving with a finished draft. You can write in Classmate from the start and ask for feedback whenever you’re ready.</p>
    </div>
    <div class="visual narrow-visual">
      <CaseStudyFigure src={`${assets}/documents.webp`} width={1440} height={817} alt="The Your Documents page, with a Get Feedback card and previous documents labeled Academic Essay, Email, and College Application." label="Your Documents" caption="Documents, not one-off reviews, are the center of the product." />
    </div>

    <div class="copy">
      <h3>Showing features without getting in the way</h3>
      <p>A question I kept returning to was how to tell people about features. Users sometimes asked for things Classmate already had. Walking everyone through every feature frustrates returning users, but a clean, minimal interface hides things.</p>
      <p>I noticed that many new users submitted short snippets or sample essays just to see what Classmate would do. So I added a demo document that’s already there when you sign up. It has comments filled in, and tooltips point out what you can do, like collapsing the sidebar. New users can explore first or go straight to getting feedback.</p>
    </div>
    <div class="visual pair">
      <CaseStudyFigure src={`${assets}/onboarding.webp`} width={1468} height={807} alt="Your Documents on first sign-up, with a Demo Document card and two tooltips: “Click here to get feedback” and “Or, click here to view a previous doc.”" label="First visit · two ways in" caption="New users can get feedback right away or explore the demo document first." />
      <CaseStudyFigure src={`${assets}/results-overview.webp`} width={1440} height={817} alt="A document with the Feedback Overview sidebar open, listing takeaways and what the writer did well, with a tooltip suggesting the sidebar can be collapsed." label="Inside the demo" caption="A tip points out that the sidebar collapses to make room for comments." />
    </div>

    <div class="copy">
      <h3>A moment of humanity while you wait</h3>
      <p>Quick feedback takes about ten seconds. Detailed feedback can take thirty seconds to a minute, depending on length. While you wait, the loading screen shows a quote about writing on a sticky note. I didn’t overthink it when I made it, but it has survived every version. It adds a small human touch while the AI does its work.</p>
    </div>
    <div class="visual narrow-visual">
      <CaseStudyFigure src={`${assets}/loading.webp`} width={1424} height={798} alt="The loading screen: a sticky note with a Sylvia Plath quote about writing, over scrolling “Loading” text and a 75% progress indicator." label="Loading" caption="A quote to think about while the feedback comes together." />
    </div>

    <div class="copy">
      <h3>Feedback in the margins</h3>
      <p>The results view puts each comment beside the passage it refers to. When you select a comment, its passage lights up in the text, so you never have to search for it. Comments are color-coded by type: General Feedback, Word Reduction, Grammar & Spelling, and Star.</p>
    </div>
    <div class="visual">
      <CaseStudyFigure src={`${assets}/results-comment.webp`} width={1440} height={817} alt="A college essay with highlighted passages. An open General Feedback comment asks the writer to hint at one specific way softball shaped their life, with a follow-up field and Suggest changes and Tell me more buttons." label="One comment, one passage" caption="Opening a comment highlights its sentence. You can ask a follow-up from the same card." />
    </div>
    <div class="copy">
      <h3>Telling people what’s working</h3>
      <p>Ask ChatGPT or Claude for feedback and it will always find something to change. It almost never says a section is already good. That creates a loop: it tells you a paragraph is too long, you cut it, and the next time it says the paragraph needs more detail.</p>
      <p>Star comments exist to break that loop. They point out what you’re doing well so you know what to keep and when a section is done.</p>
      <h3>Never rewriting by default</h3>
      <p>Classmate originally had no way to rewrite anything. As more people used it, I kept hearing that they wanted help with small edits. So I added follow-up questions on each comment and a “Suggest changes” option that rewrites only the selected passage.</p>
      <p>The core idea didn’t change. Every top-level comment asks questions or points to a direction, and none of them tells you what to write. Classmate only rewrites when you specifically ask it to. Tiny, targeted edits inside Classmate are still a long way from pasting the whole essay into ChatGPT.</p>
    </div>
    <div class="visual narrow-visual">
      <CaseStudyFigure src={`${assets}/results.webp`} width={1440} height={817} alt="The collapsed-sidebar results view with an essay on the left and a column of Star and General Feedback comment cards on the right." label="Sidebar collapsed" caption="With the sidebar collapsed, the essay and its comments get the full width." />
    </div>
  </section>

  <section id="building" aria-labelledby="building-title">
    <div class="copy">
      <h2 id="building-title"><span class="section-number" aria-hidden="true">05<span class="rule"></span></span>Designing it,<br />then building it</h2>
      <p>Since I was both designer and developer, I didn’t need perfect high-fidelity mockups for every screen. I’d start on paper, move to a Figma wireframe and a polished design, then make the small decisions directly in code. Classmate is built with Svelte, which I picked because it’s clean and pleasant to write.</p>
      <p>The editor is completely custom-built. I didn’t use an editor library. Building it myself gave me control over highlights, anchoring, and comments that an off-the-shelf editor would have made difficult.</p>
      <h3>How AI changed the process</h3>
      <p>For a long time I believed good UI had to be written by hand. With my technical background, writing the code myself was faster than prompting an AI to do it exactly the way I wanted. When AI coding tools first arrived, I had to make complete high-fidelity designs before they could build anything well.</p>
      <p>Over the past year and a half that’s changed. Many of Classmate’s recent features started directly in code, then went to Figma for refinement and back again.</p>
      <h3>Not training on “perfect” essays</h3>
      <p>People often ask whether Classmate is trained on successful college essays. Early on, I tried it: I collected strong essays and gave them to the model as examples. The feedback got worse. The model pushed every essay toward those examples instead of strengthening the writer’s own voice. That experiment confirmed what Classmate should do: help each writer sound more like themselves, not like someone else’s best essay.</p>
      <h3>Brand and pricing</h3>
      <p>I designed the brand myself. The first logo was a simple pencil. The current mark and the yellow came from my first real attempt at a logo, and after trying many variations, they stuck.</p>
      <p>I wanted Classmate to make good feedback available to more people, so the free plan is generous and there’s no paywall the moment you arrive. I set Pro at $12 a month after asking people in interviews what they would pay, and at what price it would seem too cheap to trust. I never expected many people to upgrade, since many free users never hit the limits. Seeing people choose Pro anyway was one of the biggest surprises.</p>
    </div>
    <div class="visual narrow-visual">
      <CaseStudyFigure src={`${assets}/brand.webp`} width={2400} height={1200} alt="Two yellow app icons side by side: the original Classmate logo, a pencil drawing inside circular rings, and the current CM mark." label="Pencil → CM" caption="The original pencil logo, and the mark that replaced it." />
    </div>
  </section>

  <section id="reflections" aria-labelledby="reflections-title">
    <div class="copy">
      <h2 id="reflections-title"><span class="section-number" aria-hidden="true">06<span class="rule"></span></span>A product people<br />wanted to share</h2>
      <div class="outcome">
        <p class="metric">1,100+</p>
        <h3>Students, almost entirely from word of mouth</h3>
        <p>Through November 2026, I hadn’t spent anything on marketing or advertising. Classmate grew because people shared it. On some days, 30 students from the same school signed up.</p>
        <div class="stats">
          <div class="stat"><span>6,000+</span><p>Pieces of writing reviewed.</p></div>
          <div class="stat"><span>~25%</span><p>Landing page sign-up rate.</p></div>
          <div class="stat"><span>~50%</span><p>Sign up when referred by ChatGPT.</p></div>
        </div>
      </div>
      <p>The messages meant the most to me. Students wrote to say they’d been admitted to schools like Harvard and Stanford, and that Classmate had helped along the way.</p>
    </div>
    <div class="visual narrow-visual">
      <CaseStudyFigure src={`${assets}/harvard.webp`} width={1425} height={797} alt="An email from a student: “Hey dude just wanted to let you know I got into Harvard and your app was crucial in my essay crafting process, would not have been able to do it without your help!!”" label="Harvard" caption="An email from a student after admissions decisions." />
    </div>
    <div class="copy">
      <blockquote>
        <p>“Classmate is unlike any other AI tool I’ve come across for college essays — it gave me cogent feedback that helped me take actionable steps toward improving my essays.”</p>
        <footer>Student <span>Admitted to Stanford, Class of 2030</span></footer>
      </blockquote>

      <h3>Watching beats asking</h3>
      <p>The most useful research was rarely the questions I asked. It was watching someone use the product. That’s how I found where people got stuck on the feedback form, and how I noticed that new users were submitting test snippets just to see what Classmate did.</p>
      <h3>The problem behind the problem</h3>
      <p>I started out trying to make feedback easier to get. The more important problem was making feedback easy to act on. That shift made the editor the center of Classmate and is the reason everything happens on one page.</p>
      <!-- PLACEHOLDER: a reflection on what you'd do differently, or how Classmate changed how you design (e.g., at Multiply). -->
      <p class="closing">What I’m most proud of is making something people love to use, share, and come back to. It helps them improve their writing without replacing their work.</p>
    </div>
  </section>
</article>

<style>
  article{padding:44px 0 112px;font-weight:400}
  .copy{width:560px;max-width:calc(100% - 64px);margin-inline:auto}
  p{font-size:16px;line-height:1.6;font-weight:400;text-wrap:pretty;color:var(--body-text)}
  .lead,.metric,blockquote p{color:#080808}
  .copy>p+p{margin-top:20px}
  .lead{font-size:30px;line-height:1.25;letter-spacing:-.025em;margin-bottom:24px}
  h3{font-size:18px;font-weight:500;line-height:1.4;margin:32px 0 12px}
  section{margin-top:112px;scroll-margin-top:40px}
  h2{position:relative;font-size:48px;font-weight:400;line-height:1.12;letter-spacing:-.03em;margin-bottom:32px}
  .section-number{position:absolute;right:calc(100% + 16px);top:0;display:flex;align-items:center;gap:16px;white-space:nowrap}
  .rule{width:64px;height:1px;background:currentColor}
  .visual{width:1000px;max-width:calc(100% - 64px);margin:44px auto}
  .narrow-visual{width:720px}
  /* Figures grow in proportion to their aspect ratio, so every image in a row is the same height. */
  .pair,.dashboard-pair{display:flex;gap:24px;align-items:flex-start}
  .dashboard-pair{gap:32px}
  .outcome{padding:32px;background:#fdf9d2;border-radius:8px;margin-top:44px;margin-bottom:28px}
  .metric{font-size:80px;line-height:1;letter-spacing:-.06em}
  .outcome h3{margin:14px 0}
  .stats{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;border-top:1px solid #ebe2a6;margin-top:24px;padding-top:24px}
  .chart-caption{font-size:13px;line-height:1.5;color:#6f6431;margin-top:12px}
  .stat>span{font-size:28px;line-height:1.2;letter-spacing:-.035em;white-space:nowrap}
  .stat p{font-size:14px;margin-top:8px}
  .measurement-note{font-size:13px;line-height:1.5;color:#6f6431;margin-top:24px}
  blockquote{margin:36px 0 0;padding:0 0 0 24px;border-left:2px solid #e6d64f}
  blockquote p{font-size:23px;line-height:1.45;letter-spacing:-.015em}
  blockquote footer{font-size:14px;font-weight:500;margin-top:20px}
  blockquote footer span{display:block;color:#62606a;font-weight:400;margin-top:4px}
  .closing{padding-top:28px;border-top:1px solid #dcd9e2;margin-top:32px!important}
  ul{margin-top:16px;padding-left:20px;display:grid;gap:10px}
  li{font-size:16px;line-height:1.6;color:var(--body-text)}
  strong{font-weight:500;color:#080808}
  .copy a{color:inherit;text-decoration:underline;text-decoration-color:#d9c94a;text-underline-offset:3px}
  .trio{display:flex;gap:20px;align-items:flex-start}
  .outcome{margin-bottom:36px}
  @media(max-width:900px){
    .section-number{position:static;font-size:15px;margin-bottom:16px;gap:12px}
    .rule{width:36px}
    .dashboard-pair{gap:24px}
  }
  @media(max-width:600px){
    article{padding-top:32px;padding-bottom:72px}
    section{margin-top:72px}
    h2{font-size:38px}
    .lead{font-size:27px}
    .visual{margin-block:32px;max-width:calc(100% - 32px)}
    .trio{display:grid;grid-template-columns:1fr;gap:28px}
    .pair,.dashboard-pair{display:grid;grid-template-columns:1fr;gap:28px}
    .dashboard-pair :global(figure:last-child){width:240px;max-width:100%;justify-self:center}
    .outcome{padding:24px}
    .stats{grid-template-columns:1fr}
    blockquote p{font-size:21px}
  }
</style>
