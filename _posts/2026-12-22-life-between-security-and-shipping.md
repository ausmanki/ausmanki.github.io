---
title: "Life Between Security and Shipping"
date: 2026-12-22
categories: [appsec]
tags: [vulnerability-management, triage, exploitability]
excerpt: "I was on a call with the team when someone asked me to help prioritize a vulnerability."
---

I was on a call with the team when someone asked me to help prioritize a vulnerability.

When I started in security, my side of that conversation was more like, “Here you go. Fix these.” I thought giving them the list was the job. But this team already had the finding. They were asking me where to put it.

Say the scanner gives you 50,000 findings. Okay. Which one are you asking the developer to pick up first?

This is where I’d push back a little. In security we’re taught to look for what the developer got wrong. Go ask the developer and they’ll tell you security is blocking the release. And if I show up with a red label and can’t explain why it matters to the code they’re shipping, what am I expecting them to do with it?

First I want to know if the scanner got it right. Then I want to know what actually causes the issue. Is it something that can happen in normal use, or do three things have to line up first?

Say I’ve checked two of those three things. I don’t want to tell the developer it’s a false positive just because I haven’t checked the third. I also don’t want to put it ahead of something we already know can happen. Sometimes that’s my whole answer: “I don’t know yet. There’s one more thing I need to check.”

And when I do know, I can say, “I’d fix this one first. Here’s why.”

I can suggest. I can’t enforce. Those are two different things. I don’t decide whether the release goes out. But if I’m asking a developer to fix something before it does, I should be able to tell them why without sending them back to the scanner.
