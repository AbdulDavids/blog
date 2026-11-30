---
title: "Wiki-driven development"
date: 2026-11-30T09:00:00+02:00
draft: false
searchHidden: false
tags: ["opinion"]
description: "Your agents make decisions all day, then the transcripts vanish. Wiki-driven development gives them a linked wiki to write, and you a way to steer."
seoTitle: "Wiki-Driven Development: Steering AI Agents With a Wiki"
keywords: ["wiki-driven development", "AI coding agents", "agent memory", "LLM wiki", "context engineering", "knowledge base for AI agents"]
aliases: ["/draft/wiki-driven-development/"]
---

Your agents make decisions all day. Then the session ends, and the decisions go
with it. The next session starts from scratch, and unless you read the
transcript, so do you.

**Wiki-driven development** fixes that. Agents keep a short, linked wiki in the
repo, and they write it **for you**: what they decided, what they rejected and
what's still open. You read it and edit it to set direction. The next session
starts from your edit.

{{< diagram src="wiki-cycle.svg" >}}

One set of pages does three jobs:

- **You can see what the agent is doing**, without reading a transcript.
- **The next session starts where the last one stopped**, instead of working
  everything out again.
- **Your team gets the same context.** A teammate, or their agents, can pick up
  an area by reading its page instead of asking you.

It's not a replacement for `AGENTS.md`. That file answers _how should the agent
work?_ The wiki answers _where are we, and where are we going?_

I've adapted the idea from Karpathy's LLM Wiki,[^wiki] where an LLM maintains
a knowledge base for you. His version tries to capture everything. This one
keeps only what you need to steer, so it stays short enough to read.

## Writing the right amount

Agents love to write. Ask one to keep notes and you'll get a page for every
file it touched and a summary of every summary. That's slop, and it's worse
than no wiki: it costs tokens to load, it buries what matters, and nobody reads
it.

So how much should the wiki hold? Here's a formula for it. A page is worth
writing when:

$$
n \, (F - R) \;>\; W + N c
$$

Call it the **Context Rediscovery Formula**, or CRF.[^crf] Let's break it down.

Suppose an agent spends a while working out why a test is flaky. Call the cost
of that work \(F\), for **find**. Say it's 40,000 tokens. Without a page,
every session that hits the same test pays \(F\) again.

Now suppose the agent writes it down. Reading the page costs \(R\), for
**read**. Say that's 500 tokens. Each time someone needs the answer, they pay
\(R\) instead of \(F\), so each use saves:

$$
F - R
$$

That's the other way to read CRF: **Context Read-Find**.

If the page gets used \(n\) times, the total saving is:

$$
n \, (F - R)
$$

But the page isn't free. Writing it, and keeping it current, costs \(W\). So the
page is worth it when:

$$
n \, (F - R) \;>\; W
$$

We can expand this by adding the index. Every session reads the index before
anything else, so every page also costs a little in every session, whether that
session needs it or not. Call the cost of one index line \(c\), and the total
number of future sessions \(N\). That gives the full formula:

$$
\underbrace{n \, (F - R)}_{\text{what the page saves}}
\;>\;
\underbrace{W + N c}_{\text{what the page costs}}
$$

Plug in the flaky test. Say it's needed 10 times over the next 200 sessions,
writing costs 2,000 tokens, and the index line costs 30:

$$
10 \times (40{,}000 - 500) = 395{,}000
\;>\;
2{,}000 + 200 \times 30 = 8{,}000
$$

$$
\therefore \; 395{,}000 \;>\; \color{#22a35a}{8{,}000}
$$

Write it down. It pays for itself the first time it's used.

You won't know the real numbers, and you don't need them. Slop is any page
where the right side is bigger than the left, and each variable tells you how
to avoid it:

- **Large \(F\): write it down.** Anything that took real work to find is worth
  a page. For people, \(F\) is even bigger, because the alternative is reading
  old transcripts. Most won't, so they guess.
- **\(n = 0\): don't.** A fact that won't be needed again belongs in the pull
  request.
- **\(F \approx R\): don't.** If the code already says it, a page adds nothing.
  Write down what the code can't say: decisions, rejected options, open
  questions and where things stand.
- **Large \(R\): shorten it.** Keep pages to one screen.
- **Large \(N c\): prune.** Every page costs every session a little. That adds
  up, which is why the wiki needs a hierarchy.

## Keeping things readable

The formula decides what goes in the wiki. It doesn't decide how it's written,
and left alone, an agent writes like this:

> It is important to note that the refund service leverages a robust retry
> mechanism, ensuring seamless handling of transient failures across the
> payment landscape.

That sentence costs tokens and says almost nothing. You've seen the tells:
"delve", "robust", "seamless", "it's worth noting", "not only X but also Y",
and a summary at the end of every section.

Wordy pages hurt the formula twice. They raise \(R\), because every read
costs more. They also lower \(n\) for people, because people stop reading
pages that sound generated.

The fix is to give the agent a writing style, the same way you give it coding
conventions. I use a skill based on ASD-STE100 Simplified Technical
English.[^ste] STE is a controlled language from the aerospace industry, designed so that
maintenance manuals can't be misread by someone working on an aircraft,
whether or not English is their first language. It keeps sentences short,
gives each word one meaning, and prefers active voice and common verbs.

Strict STE reads like a manual. The skill uses a loose version:

- **Short sentences**, about 10 to 25 words, with one main idea each.
- **Common words.** Use, not utilize. Help, not facilitate. Keep real technical
  terms, and explain them if needed.
- **The same word for the same thing**, every time.
- **Explain why, not only what.** Add a plain-English sentence after anything
  hard.
- **No filler and no AI tells.** No "in order to", no "robust", no em dashes,
  no summary paragraphs.
- **Keep every fact.** Simplifying must never drop a number or a name.

Here's the refund sentence again, after the skill:

> The refund service retries failed payment requests up to three times. This
> handles short outages without failing the refund.

And a decision page, before:

> After careful consideration of several potential approaches, the team
> ultimately decided to move forward with utilizing `ApiError`, which provides
> a powerful and flexible foundation for error handling across the codebase.

After:

> All API errors use `ApiError`, because the frontend maps its error codes to
> customer messages. Rejected: plain `Error`, which would force the frontend
> to parse message strings.

You can use the skill as is: [technical-rewrite.txt](/skills/technical-rewrite.txt).
Save it as `.claude/skills/technical-rewrite/SKILL.md`, or paste it into any
agent's instructions, and add one line to `AGENTS.md`:

```markdown
Write wiki pages using the technical-rewrite skill.
```

## Click through it

A folder of markdown files isn't a wiki. Ward Cunningham's first wiki, in 1995,
was a set of editable pages that linked to each other.[^c2]

{{< diagram src="wiki-flat-vs-tree.svg" >}}

Most repos end up on the left: notes with names that made sense to whoever
wrote them, opened until you get lucky. On the right, you start at the
architecture, click down to Refunds, and land on one short page with that
feature's status, decisions and open questions.

**For people,** a hierarchy is the difference between reading the wiki and
not. A flat
folder gets opened once and ignored. Make the top page a visual map of the
architecture where every box is a link, and have every page below it link up
and across.

**For agents,** it's a cheap index. Walking a shallow, wide tree costs a few
thousand tokens, where loading everything costs hundreds of thousands.[^ce] It
also shrinks \(N c\): a session working on refunds reads only the index lines
on the path to refunds.

Links also make the wiki checkable. Link each decision to the session or pull
request it came from, so you can confirm the agent's summary matches what was
actually said. And mark each decision as decided, proposed or replaced, so an
agent doesn't treat a half-finished idea as a rule.

## Catching wrong pages

The formula assumes every page is right. A wrong page flips the sign.
Instead of saving \(F\) each time it's read, it does damage, and it keeps doing
damage until someone notices:

$$
D = h \, k
$$

| Variable | What it is |
| --- | --- |
| \(D\) | The total damage a wrong page does |
| \(h\) | The harm each time a session acts on it, such as a wrong refactor someone has to undo |
| \(k\) | How many sessions read the wrong page before someone fixes it |

Agents trust the wiki, so they won't lower \(k\) on their own. People have to.

This is where being able to see the wiki pays off. Every person clicking
through it is another chance to catch a wrong page early, fix it in a pull
request, and have the next session read the fix.

Serve it as a site, so it's one click away:

- **From `main`:** what's true now. This is the version for the team and new
  hires.
- **From staging:** what the agents believe right now, including unmerged work.
  This is the version for checking their reasoning in progress.

## What goes wrong

The biggest risk is a page that sounds right and isn't. Agents write the wiki
by summarising their own sessions, and now and then they'll summarise a
decision nobody made. Source links are the cheapest defence, because they put
every claim one click away from where it came from. That keeps \(k\) small.

The other risk is growth. Agents like writing, and a codebase is never
finished, so a wiki left alone only gets longer until \(N c\) swamps
everything else. Review wiki changes in the same pull request as the code,
delete pages once they stop earning their place, and every so often have an
agent check the wiki against the code for claims that are no longer true.

Not every task needs a write-back. Let the agent skip it for small fixes.

## How it compares

The closest neighbour is spec-driven development, in tools like GitHub's Spec
Kit and Amazon's Kiro.[^sdd] You write a spec before any code, the tool turns it
into a plan and tasks, and the agent implements them.

{{< diagram src="wiki-vs-spec.svg" >}}

That works for a feature with clear edges. But the spec is written for the
agent to execute, not for you to read, and it's fixed at the moment you wrote
it. Once the code starts moving, nobody goes back to it.

Wiki-driven development is simpler. There's no up-front document and no
required format. The agent writes the wiki after the work, from what actually
happened, and writes it for you. When direction changes, you edit a page.

The two can work together. Write a spec for a large feature if you want one.
The decisions you make while building it go in the wiki.

[^wiki]: Andrej Karpathy, [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), April 2026.
[^ste]: ASD, [ASD-STE100 Simplified Technical English](https://www.asd-ste100.org/).
[^c2]: [WikiWikiWeb](https://en.wikipedia.org/wiki/WikiWikiWeb), Wikipedia.
[^ce]: [Context engineering is memory management](/posts/context-engineering/#fan-out-your-knowledge-base-is-a-b-tree).
[^sdd]: GitHub, [Spec Kit](https://github.com/github/spec-kit), and Amazon, [Kiro](https://kiro.dev).
[^crf]: Not to be confused with a conditional random field, the ML model that's been called a CRF since 2001. If you came here looking for that one, you've just paid \(F\) for nothing.
