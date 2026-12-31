---
layout: post
title: Thinking is a Necessary Bottleneck
author: Nathan Calvank
excerpt: Slow is smooth, smooth is fast.
---

# Thinking is a Necessary Bottleneck

**December 30th, 2026**

---

## Preamble

It's entirely possible that there are no good takes left about LLMs. Tomorrow is New Year's Eve, and after starting multiple versions of "my take on AI in Software Development" this year, I guess this is the one that I finally post.

Before we begin, I want to outline some of my assumptions:
- Software is not built once, especially web-based software
- The solution to a problem often reveals additional information about the problem
- If AI can do my job/skillset, I should find a different job/skillset

I've been thinking about software development bottlenecks lately, and how business folks are so obsessed with removing them. This makes sense, of course. Productivity is one of the major levers in business success.

The strange thing, though, is how this focus on bottlenecks has trickled down into the technical workforce (developers, IT, ops), resulting in a full-blown cultural shift in how software development is approached.

## Grunt Work

Now, I concede that typing can be a bottleneck. If you spent the past few years converting Figma designs into React components, I totally understand if you tell me that you simultaneously feel useless and are shipping 25X the amount of code that you were eight months ago.

This type of work, though, is the grunt work that most developers would either outgrow or outsource. If your company had no junior developers to offload this work to, you'd possibly offshore it. Well, until 2026 - at which point it was outsourced to AI.

The obvious problem reveals itself just in the description that I gave above: where are the junior developers?

> This argument has been beaten to death already, but hear me out.

Sure, they're basically useless. If a sub-$100/month subscription replaces a small handful of clueless code monkeys, surely that's the appropriate trade-off, right?

It's not just that a lack of junior developers in the pipeline creates a lack of intermediate and senior developers later. That's part of it, but it's actually a symptom of the entire argument I'm going to make in this blog post: the junior developers don't exist because their thinking and learning was too slow or too expensive. The problem, though, is that it was also necessary.

This logic holds for all developers, if you believe the AI hype. The difference is just that the ones still working haven't been fired yet, whereas the juniors weren't hired in the first place.

Well, what are these employed, non-junior developers doing? They're shipping lots and lots of code...

Why are intermediate developers shipping dozens of PRs per day now? It wasn't just that typing took longer than generating the code. It's that thinking took time. They had to understand the problem and the solution in order to type it out by hand.

Remember, though, that this thinking is too slow and too expensive for the new software development culture.

Alternatively, if these intermediate developers still understand the dozens of PRs that they're shipping, they're not working on suitably-difficult problems. They were already over-qualified and should have been replaced by those aforementioned junior developers, who would have learned something by doing that work.

---

I was journalling the other day and reflecting on my feelings of unease about the supposed death of my career. Here's an unedited snippet of the ~2k words that I vomited out:

>  I think I'm exhausted from feeling like the crazy person.
>  
>  My perspective continues to, stubbornly, be that coding is thinking, and thinking is the important part. Call me crazy, but I don't think at the speed of code generation.
>  
>  The typing time was rarely my bottleneck for the past number of years.

Later on, ruminating about documentation and understanding:

> The semi-technical person could get quite far with the help of AI, but then they create a massive gap between what they built and what they understand.
>
> If my big benefit proposition is bringing understanding, with the ability to explain, then bypassing the documentation-reading is not appropriate.
>
> I suppose I could read the docs, write the Markdown spec, and then tell the AI to generate the code for that spec, read the code, verify that it matches the spec, deploy it, test it, and then report back on my understanding... but isn't that going to take longer?
>
> Writing the code myself consolidates the writing the spec + reading the code + verifying the code into a single step. Often times, it can also pull in the part where I test the code.

At this point, I realized that it was time for me to put my assumptions to the test.

This was about a week ago, at my peak skepticism. Then I installed Antigravity.

## Antigravity

Yes, I know. It's not Claude.

The thing is, I'm already paying for this extra AI access in my Google 1 family plan, so I figured I may as well use it.

So, I opened up Antigravity, logged in, and got started on building a proof of concept for something that I had been thinking about off and on for a couple of years. It was something that I knew exactly how to build, but I hadn't put the time in to do it.

It seemed like the perfect way to experiment with AI software development.

Over the course of 2-4h, I had created a working prototype that surely would have taken me closer to 10-15h to type by hand. I was genuinely impressed, both with the output and how much I enjoyed it.

I immediately understood the appeal. After all, I went so much faster. I was able to run a piece of software that I probably never would have gotten around to building by hand. I also felt way less fatigued than if I had written code for 10h+ over the course of a few days.

The draw to hand over the hard parts (the thinking) to Antigravity bubbled up immediately. I realized how much fun it would be to get new software without having to work/think so hard. It would also be done a lot faster!

So, how does that stack up with my assumptions from before the test?

After reflecting on the experience, I think it bodes well.

While I understand the benefits in coding velocity, I'm actually still not sure that it's much faster for the full software lifecycle _UNLESS_ you stop thinking.

See, the context with my proof-of-concept was that I had already planned it all out ahead of time. I have a physical notebook with diagrams, notes, and other ideas. I used technologies that I'm familiar with, and I was only looking for an implementation that "worked."

After scaffolding out the project, which I admit was absolutely much faster than doing it by-hand, I gave the AI user stories and implementation/style guides in Markdown.

I didn't closely inspect the database schema to make sure it was actually doing what I have in mind, for example.

I skimmed through one block of code and realized that it had completely misinterpreted something that I had written in the docs.

In response, I returned to the implementation document, updated it with clarifying language, and pointed the AI to those changes that I had made. It then made the associated changes to the code. It was pretty satisfying, if I'm honest.

The appeal here is so clear to me: less mental strain by just handing off the technical decision-making to the AI. If the software works, it works, so that's good enough, right?

For software with a lot of implementation flexibility, I think this sort of thing can be totally fine. If you don't need to be compliant for security, data flow/tenancy, authentication strategies, networking policies, or infrastructure consistency then ignoring the implementation details can be a faster way to ship code.

The thing that I keep coming back to, though, is that I always find my incorrect assumptions while I'm building the software - not before. I might think that I have a perfect plan, with a clean architecture diagram and intuitive interfaces, but something almost always comes up that makes me recognize my sloppy thinking.

If I'm not explicitly reconciling those conflicting assumptions, the AI is doing it for me. This is how you get undefined or unexpected behaviour.

For fun side projects, experimental features, or simple web apps, this may be a totally acceptable trade-off. For real, production software, someone has to know how it works - otherwise the behaviour is implicit.

Selling implicitly-defined software in the real world of liabilities, regulations, and audits still doesn't make sense to me. Someone is going to be responsible for the HIPAA breach, and it's not going to be Claude.

## Conclusions

I've been struggling with my sanity in the AI-everything world of 2025-2026, so I needed a way of dealing with it. My decision for 2027 was to fire-up my natural competitiveness and to try to become the most capable AI-powered software developer at my company.

Even if I never use those tools at work, I would at least have grounds to stand on when there are differences of opinion.

But where does that leave me after my first week of experimentation?

I'm likely going to use AI to write all of my Playwright tests from now on. That's something that I hate doing, will never learn anything useful from, and do purely out of necessity. AI will do this far faster, saving me a lot of time and tedium.

I'll also likely use AI to scaffold new projects. I actually really enjoyed the iteration loop of writing documentation for how the local development environment works, with links to the libraries/tools that are used, and having Antigravity implement that functionality. I don't really need to create another docker compose network with a web app, web server, and a seeded postgres database by hand for a while.

I also genuinely appreciated that I could spend time writing good documentation and have that translated into the same local development environment that I would have written myself. The difference being that I felt more motivated to properly document the specifics, rather than just throwing `docker compose up` in a README and calling it a day.

I may even use AI to write some application code once I have my patterns established for how I'd like the software to work.

I've been using tab-complete in Neovim for years, and using the Copilot plugin for the past year or so has been an upgrade to the purely LSP-based auto-complete. This saves a lot of my time, in particular, when working with TypeScript types and SQL.

With all that said, I don't think I'll move all that much faster overall. What I think will happen, though, is that I'll be less mentally fatigued. This will allow me to think more deeply about the system as a whole, due to freeing up some mental bandwidth that keeps me sharp later into a coding session.

For my side project(s), my workflow is typically to spend a few hours over the course of a few days planning out my next feature. Obviously, this is largely dependent upon the scope and complexity of the feature, but sometimes I'll think about this for a couple of weeks.

During walks, in the evenings, in the shower... I'll plan and make notes or diagrams. This process often requires researching tools, protocols, and libraries. I'll spend time reading documentation, ruling out some options, and evaluating pros/cons.

Once I have a pretty good idea of what I want to do, I may describe the situation to Gemini, asking it to help me "brainstorm" ideas, not revealing my chosen implementation. If it lands on the same or similar concept, that's a bit of reassurance to proceed with my idea.

As I work on the implementation, those incorrect assumptions arise... the database access pattern wasn't as strict as I had thought... or there's a leaky abstraction that I hadn't accounted for, bleeding into multiple services... or the user experience feels "off."

This leads to another bout of thinking, planning, and iterating.

This is the part that I think is necessary for great, reliable software.

I'm probably a slower thinker than many - possibly most... but I am not convinced that shipping tens of thousands of lines of code per week is the result of sufficient understanding.

If a solution requires that much code, I'm not even sure that you understand the problem.

I used to feel that "clean" and idiomatic code often reflected the author's clarity of thinking about the problem and solution. That can no longer be assumed to be true.

Ultimately, I'll find myself moving into 2027 with a renewed desire to leverage AI for what it is good for, but I'll continue to give the slow, organic computer in my skull enough time to keep up.

Thinking is important.
