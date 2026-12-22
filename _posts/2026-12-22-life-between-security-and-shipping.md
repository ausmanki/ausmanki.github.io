---
title: "Life Between Security and Shipping"
date: 2026-12-22
categories: [appsec]
tags: [vulnerability-management, triage, exploitability]
excerpt: "I was on a call with the team when someone asked me to help prioritize a vulnerability."
---

I was on a call with the team when someone asked me to help prioritize a vulnerability.

I liked the question. Earlier in my career, I probably would’ve sent them the finding and said, “Here you go. Go fix this.” I’d done my part, or at least I thought I had. Now someone was asking me to do the bit I used to leave to the developer: tell me where this belongs next to everything else I’m trying to ship.

Say the scanner gives you 50,000 findings. Congratulations. You now have 50,000 things to read and exactly the same question you had before: what do I fix first?

When I started in security, I heard a lot about the mistakes developers make. Ask a developer and you’ll hear a different version: security shows up late and blocks the release. I can see why they’d say that. If I turn up with a red label and no explanation of how it applies to their code, I’m asking them to stop what they’re doing and finish my analysis for me.

So when the team asks me to prioritize something now, I start with whether the finding is real in the build they’re shipping. Is it a false positive, or is the issue there and just harder to trigger than the report suggests? Those are different answers. Then I want to understand the root cause. If the developer fixes what I’ve pointed at, will that actually fix the problem?

Exploitability is where I spend more time than I used to. Some issues can happen under ordinary conditions. Others need three things to be true at once. If I can only account for two, I don’t want to call it impossible. I also don’t want to give it the same priority as the one we know can happen. Sometimes my most useful answer is, “Before I ask you to change anything, there’s one thing I need to check.”

And sometimes the evidence is clear enough to say, “Fix this one first. Here’s why.” The release isn’t mine to hold. But that recommendation is mine, and I should be able to explain it without pointing at the scanner’s score.

The tug-of-war between security and shipping hasn’t gone away for me. I just don’t think pulling harder on my end helps much. I’d rather sit with the developer long enough that neither of us has to guess why this one goes first.
