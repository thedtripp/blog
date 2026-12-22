---
title: "Anthropic's new models are built to help less with AI research, and the exemption is the argument"
description: "Anthropic's Opus 5.6 and Sonnet 5.6 ship with new safeguards, including limits on advanced AI R&D help. The limits don't apply to Anthropic's own internal models, which is where the criticism lands."
pubDate: 'Dec 22 2026 09:00'
imageHeadline: 'Opus 5.6 limits help with AI R&D'
imageTag: 'AI safeguards'
imageExpression: 'thinking'
heroImage: '../../assets/post-images/anthropic-limits-ai-research-help.png'
imageTheme: 'green'
---

As of Dec 22, 2026: Anthropic released Claude Opus 5.6 and Claude Sonnet 5.6 on Monday, and [The Verge's report](https://www.theverge.com/ai-artificial-intelligence/1060317/claude-opus-sonnet-5-6-ai-restrictions) says the bigger news came days earlier. Anthropic is blocking its models from helping with more forms of AI research than before, starting with its next model release. Here is what that changes for people who use the models, and where the argument is.

## What Anthropic says it is doing

On Friday, Anthropic cofounder Sam McCandlish described the change as "expanding safeguards on the use of Claude for AI research." It starts with blocking research on pretraining, the earliest stage of developing large language models. His stated reason: "AI is becoming better at finding algorithms that make AI more powerful. When such algorithms are discovered, they're hard to keep under wraps."

The release notes list the safeguards as existing biology and cyber safeguards, plus "new measures to prevent cryptanalysis, and protections against advanced AI R&D (Opus 5.6 only) and misuse in visual outputs." So the AI R&D protection is on Opus 5.6, not on Sonnet 5.6.

Anthropic also says it is "starting out cautious," so "some harmless requests may be blocked." Security teams and life scientists can apply for some exemptions through its verification programs, and the company says it will narrow the safeguards over time, as it did with Claude Fable 5.

## How the limit works

McCandlish's post draws a line against an earlier episode. In June, Anthropic launched a safeguard that weakened Claude's responses without telling users when it affected their requests. This time, he wrote, the training changes "aren't triggered by certain requests." They are "part of the model itself and slow how quickly Claude improves in these areas by limiting what it knows." In his words, they "don't target how it acts."

For an engineer, the practical reading is that this is a capability limit baked into the weights, not a filter you can see firing on a prompt. The source doesn't say how you would tell the two apart from the outside.

## Where the criticism is

The Verge reports widespread criticism that the limits amount to hobbling competitors. Part of the reason is that Anthropic's own blog post says the external limits do not apply to its internal models. One Hacker News user put it as: "If an AI system is too dangerous to make available to the public, then it's also too dangerous to use privately to develop its successor."

IBM AI engineer Tejas Kumar, in a blog post the report cites, asked whether this is "AI censorship" and wrote that without Anthropic restricting itself, "what's left of the exemption is 'trust us'."

Anthropic's side: Emily Dalton Smith, head of product safeguards, told The Verge the decision "was guided entirely by safety," aimed at preventing others from building and releasing models with similar capabilities without corresponding safeguards. McCandlish wrote, "We expect this approach to be unpopular, and we know it's already frustrated some of our customers."

## Limits of this post

This summarizes one news report plus the quotes in it. I haven't read Anthropic's own blog post or release notes directly, and I haven't tested either model, so I can't say how often the safeguards block legitimate work. The report doesn't say which requests count as "advanced AI R&D" or how many customers are affected. The motives behind the policy are disputed in the source, and nothing here settles them.

What I'd take from it: if your work touches model training or research tooling, check how these models behave on your actual tasks before you depend on them, and note that the verification programs exist for some groups.

*This post summarizes the source above. The author has not run these models against the safeguards.*
