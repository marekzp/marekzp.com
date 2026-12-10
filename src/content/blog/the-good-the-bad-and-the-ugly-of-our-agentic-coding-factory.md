---
title: "The good, the bad, and the ugly of our agentic coding factory"
description: "After more than 3,000 agent-written pull requests, what got faster, what broke, and what still takes an engineer’s judgement at Photoroom."
pubDate: 2026-12-10
original:
  venue: Inside Photoroom
  url: https://www.photoroom.com/inside-photoroom/the-good-the-bad-and-the-ugly-of-our-agentic-coding-factory
---

It has been almost a year since we built our backend agentic coding factory. Over 3,000 agent-written pull requests later, 64% of them merged without a submitted human review, are we drowning in slop and spending our time firefighting the consequences? Or did we reach the fabled promised land where coding is a solved problem and non-engineers are equally able to ship code?

No, I will not bore you with “it depends” or “it’s somewhere in between”. I shall instead share the good, the bad, and the ugly of our journey this year.

## The Good

### We shipped much more, much more

Obviously we ship more code. In November, we merged 6.9 times as many pull requests per weekday across our two main backend repositories as last year's average. The increase also holds up when we account for complexity. These are not one-line changes to the README. We use DX for tracking various metrics and even by their TrueThroughput complexity-adjusted metric, output per weekday across those same repositories was 10.7 times last year's average, and who am I to argue with their metric?

This productivity did not come all at once, of course. We had to work really hard, I’ll have you know, through various bottlenecks along the way.

Firstly, we hit the review bottleneck. Requiring another engineer to approve every change was turning us into miserable “[senior Claude reviewers](https://marekzp.com/blog/senior-claude-reviewer-is-not-a-good-use-of-engineering-talent/)”. So we decided code-owners no longer needed another engineer’s approval to merge. For many of us, that also meant reading ever fewer of our own PRs. The tests, automated reviews, and other checks still ran (they kept improving!), and we remained responsible for what shipped.

We then hit a cognitive load bottleneck. Running several agents in parallel, keeping track of their progress, catching the slackers, and taking endless decisions is exhausting – and I have four kids! So we took another AI pill. We started using various ready-made and custom-built orchestration tools. My current favourite is Orca. Orchestration helped reduce that cognitive load, focusing our attention on important decisions instead of making us supervise every step of every task. In practice this means a local agent acts as a tech lead overseeing the work of the multiple parallel remotely run coding agents.

![Monthly backend pull requests merged per weekday by coding pipeline](/media/the-good-the-bad-and-the-ugly-of-our-agentic-coding-factory/backend-team-pr-throughput-monthly.png)

*Backend pull requests merged per weekday, split by whether they came through Christie, our coding agent. Our two main backend repositories, all authors; complete months through November 2026. Pipeline attribution is unavailable before 4 May.*

By the orchestration period, my complexity-adjusted output per week was ten times last year's average. I am now joining that no longer so elite, and definitely still ironic, 10x engineer club. Send me my medal in the post.

What did that extra capacity let us build?

In the last six months, our three-person backend team enabled our non-engineering colleagues to now design and release their own AI features (more on [how we made AI feature development self-service](https://marekzp.com/blog/how-we-made-ai-feature-development-self-service-at-photoroom/)), built catalogues for reference content so staff can upload reference images themselves, and added an agent runtime. Those three major projects all shipped in the second half of that period. There were a great many smaller ones too. This would have taken years of mythical man hours before. It certainly would never have been achievable in six months.

### More people could contribute safely

Developers outside the backend team contributed about 22% of changes to our two main backend repositories this year, up from 11% last year. In absolute terms that means that in October alone, they merged 287 pull requests, compared with 19 in October last year: about fifteen times as many. In fact, they merged more in October 2026 alone than the 170 they merged in the whole of last year.

![Monthly pull requests and active contributors from outside the backend team](/media/the-good-the-bad-and-the-ugly-of-our-agentic-coding-factory/outside-backend-active-contributors-monthly.png)

*Monthly pull requests and active contributors from outside the backend team. Our two main backend repositories; automation excluded; complete months through November 2026.*

The factory gives those contributors access to the same engineering conventions and checks as the people who work in these repositories every day. They do not have to learn our entire development process before making a useful change, or rely on a backend engineer remembering to explain every local rule.

That is an important part of the productivity gain. More people can move their work forward safely, rather than the backend team having to implement every backend change.

### We did not drown in slop

And what about the promised slop? Did agents run by frontend devs trash our code? Faster delivery would be a poor bargain if we spent the time we saved firefighting. Well, fewer than 2% of merged pull requests were explicitly reverted within 30 days. Reverts do not catch every defect, but higher-volume weeks did not consistently have higher revert rates.

The production incident rate is also down. The graph below counts incidents involving our backend services relative to backend pull requests, including changes from engineers outside the backend team. The recent incident rate is lower despite more people making more changes. I will admit, though, that initially the terror of breaking stuff kept me awake at night. That terror also drove continuous additions to our guardrails.

![Weekly incident counts and eight-week incident rate per 1,000 backend pull requests](/media/the-good-the-bad-and-the-ugly-of-our-agentic-coding-factory/backend-weekly-incidents-and-rolling-rate.png)

*Weekly backend incidents and the eight-week incident rate relative to delivery volume. Incidents are Notion postmortem pages tagged for either backend service, counted once using their recorded incident date. Bars show actual incidents; the solid line shows incidents per 1,000 backend pull requests over eight complete weeks, and the dashed line shows the linear trend. Complete weeks through 29 November 2026.*

Service availability also remained high as delivery accelerated, three nines on one service where the cost of inference does not justify more nines and five 9s on another service where inference costs are not a blocker. In fact, a new metric we introduced that measures whether a user actually gets the image or video they ask for has improved considerably.

The low cost of coding meant we could also drive through refactoring and code tidy-up changes that normally rot in a backlog. For example, we brought our backend into line with our service-based, orthogonal architecture, reducing the number of production modules crossing protected import boundaries from 49 to zero. We now enforce those boundaries with Import Linter, keeping the code better structured while we ship more of it.

### And it was cheap as chips

What about fears that the cost of agents would be unbearable? Well, our factory uses OpenAI and Anthropic’s APIs, i.e. not the subsidised subscription. From 18 October to 17 November 2026, the median estimated model cost per ticket with recorded usage was about \$25. At the 95th percentile it was about \$110. Our total estimated model cost for the same period was about \$8,450.

These are model costs, not the full cost of engineering: people still shape the work and maintain the platform. The estimates combine recorded Claude costs with Codex token usage. The per-ticket figures cover usage recorded during those 30 days, rather than the full lifetime cost of each ticket. But the economics are still wholly defensible. The model bill for a typical ticket is small enough that it makes sense to spend some of that capacity on tests, independent review, and cleaning up the code.

## The Bad

### Tests, tests everywhere

I have never seen so many tests. I know only about half of them are useful. I just do not know which half. Nor are we close to solving this problem.

Tests are not free. We’ve had to move onto self-hosted runners with ever larger machines to ensure our CI does not take hours. The load on staging has increased, also meaning increased CPU costs. We have had to increasingly divide our tests between ever more threads (requiring larger runners) to prevent deployments taking too long and impatience with our merge queue has led at least one dev to start queue jumping (not naming names). Yes, we can ship confidently at incredible speed, but if you know of a way of identifying pointless tests at scale, message me, please!

### Yes, there was an AI-caused incident

In October, I shipped a new watermarking service. My specs said generation should carry on if watermarking failed, but that never made it into the code. The service we were calling could not handle the load we were sending and some API users experienced 24 minutes of downtime. If I had written the code by hand or reviewed it thoroughly, I doubt it would have happened. Thankfully we have a no-blame post-mortem culture so I’m still employed.

But again, incidents overall are down relative to the number of changes being made and many important metrics have improved. This does not seem to suggest a high price to pay for allowing a small team to dramatically increase its productivity.

And when you do run into trouble, adding guardrails immediately can help you ensure the same mistake is not repeated. It helps avoid it being repeated even as engineers rotate and memories fade.

### Orchestration or no, it’s tiring

The speed can be exhausting. Anyone who has worked in a fast-moving environment will understand this. It becomes hard for the team to keep up with changes in the code base. We have to remember too that certain things cannot be done more quickly, no matter how much intelligence you throw at it. But that is not a new problem.

What is more, it used to be you would have high intellectual activity designing a feature, followed by the more relaxing coding work. Now it’s non-stop design work and on multiple topics to prevent you being a blocker. The ever-awake, ever-available AI is waiting for you. Sometimes this context switching means I stare blankly at people explaining simple things in perfectly intelligible English. Thankfully, it is not too often, but yes, it’s tiring.

## The Ugly

### Guardrails do not catch everything

There is no doubt that some of our code is not pretty, or even intelligible to mere humans. The things you never think to guard against will sneak through. We have seen some pointless security theatre sneak into the codebase, for example, and at one point the number of private methods exploded.

### Red tape

Whether it is our guardrails or the models themselves, I do not know, but increasingly we have noticed the models are becoming extremely defensive, trying to add multiple levels of flags to prevent new features ever reaching the end user. Bureaucrats around the world would be proud.

### Reviews again a bottleneck

In this game of bottleneck whack-a-mole, some themes return like zombies. We solved PR reviews for code owners, but growing contributions from outside code owners have again created a very large number of code reviews. Code owner reviewers now have to develop new techniques to identify what to focus on; data schema changes and API contract changes are very high on that list. Some devs are now lobbying for code owner permissions. Hopefully we will work that one out soon.

## It was worth it

Honestly, this year has been so much fun. I have loved being involved in such a big transformation of our industry. I find it hard to believe next year will be as transformative for our profession, but who knows?

Did we reach the fabled promised land where coding is a solved problem and non-engineers are equally able to ship code? No. Code owner engineers still are needed as gatekeepers (bad word, I know), but I do not think we are that far off. So why has Photoroom not grown 10x this year? Who says it hasn’t? But even if not, then I think it misses the point. We have been able to innovate and ship in a way that if we had not used an agentic factory might have left us vulnerable.

Yes, you do have to build these systems with care as you start removing bottlenecks. We were fortunate to have long had a ship-fast culture and so we have had to continually invest in guardrails to prevent bugs and outages, even before agentic coding pipelines. I have written about [the guardrails](https://marekzp.com/blog/ai-coding-guardrails-are-mostly-the-old-guardrails/) in a previous blog if interested.

Yet we have shipped more without growing the team. People outside the team could also start contributing, and the code did not get worse to make that possible.
