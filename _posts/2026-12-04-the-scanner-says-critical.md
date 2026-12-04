---
title: "The Scanner Says Critical. Does It Affect What We Ship?"
date: 2026-12-04
categories: [appsec]
tags: [vulnerability-management, secure-code-review, software-supply-chain]
excerpt: "A package showed up in a scan. Before closing the ticket, find out where it actually runs."
---

A scanner flags a package. The CVE is critical. Someone asks, “Are we affected?”

Then comes the answer that sounds reassuring: “We downloaded it, but we don’t use it.”

That is where I’d start asking questions.

## Downloaded where?

Say the scanner looked at a developer checkout. It found the package on disk, but nobody can point to an import. That tells me where the scanner looked. It doesn’t tell me what was included in the release, what ran in CI, or what the application can load in production.

I’d start with the exact build we ship. Check the artifact or its software inventory for the affected component and version. If it isn’t there, check whether it still runs in a build job or developer workflow. Those are separate places where it can matter. If it is there, check whether the affected functionality can run in the configurations we support.

“We don’t use it” sounds like one answer. It can mean three different things: the component isn’t shipped, the affected code isn’t present, or the affected code is present but cannot run. [CISA’s VEX guidance](https://www.cisa.gov/sites/default/files/2023-04/minimum-requirements-for-vex-508c.pdf) distinguishes those cases for a reason. Each needs different evidence.

## Check what actually runs

[AWS’s December 1 security bulletin](https://aws.amazon.com/security/security-bulletins/2026-206-aws/) gives a concrete example. The version of the Amazon Q Developer IDE plugin does not tell you which language-server runtime the IDE loaded. AWS recommends updating and restarting the IDE. It also calls out offline and pinned installations and those using a fallback runtime, because they may not update automatically.

So what would I ask for before closing the ticket? The version of the runtime that actually loaded after restart. A screenshot of the updated plugin tells me one step happened. It doesn’t answer the whole question.

## Write the closure note first

Here’s what I’d put in the ticket:

1. **Scope:** The exact release, artifact, and component version I checked.
2. **Evidence:** Where the component was found, whether the affected functionality can run, and how I verified it.
3. **Decision:** Affected, not affected with a reason, or still under investigation with one next check.

If all I have is a screenshot of the scan and “we don’t use it,” I’d leave it under investigation. I wouldn’t downgrade a critical CVE just to clear the queue. I also wouldn’t ask a product team to prove a negative across every release when the question is about the one we’re about to ship.

The useful part of a closure note is that someone else can read it a week later and see exactly why the ticket was closed. If I can’t write that note yet, I know what I need to check next.
