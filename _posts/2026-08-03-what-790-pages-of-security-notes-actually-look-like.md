---
title: "What 790 Pages of Security Notes Actually Look Like"
date: 2026-08-03
categories: [learning]
tags: [wiki, knowledge, bug-bounty, ai, application-security, learning-in-public]
excerpt: "The wiki is not just a knowledge base. It is how I am building the 20% AI cannot give me."
---

In my last post I said the gap — the 20% AI fails at — comes down to judgment. Does this finding have real impact? Has it been reported before? Can I actually prove it? Those are not questions AI can answer well. They need context, intuition, and experience built over time.

I did not say where I am building that.

The answer is the wiki.

---

I wrote about the wiki before. 790 pages, Karpathy's compiling idea, everything connected. But I described it from the outside — the scale, the method, the philosophy. I did not show what is actually in there.

Here is what a CVE page looks like.

Take CVE-2026-0300 — a buffer overflow in Palo Alto PAN-OS that allowed remote code execution with root access. Active exploitation started April 9. CISA added it to KEV on May 6 — same day as public disclosure. Time to exploit: zero days.

The page tracks all of that. But it also links to the technique that was used, the threat actor suspected, the news sources that reported it, and every other CVE in the wiki that shares the same exploitation pattern. Network appliance bypass. Active exploitation before disclosure. KEV addition the same day the patch drops.

That pattern is not unique to this CVE. It is Fortinet CVE-2022-40684. It is Ivanti Connect Secure. It is Palo Alto repeating on a new platform. The wiki makes that visible because the pages are linked. You see the same attack narrative across different products, different years, different actors — and you start to recognize what it looks like before you read the details.

That is judgment. Pattern recognition built from repeated exposure to connected information.

---

Threat actor pages work the same way.

APT28 has been active since at least 2004. The page covers the DNC breach in 2016, Olympic Destroyer in 2018, OAuth hijacking campaigns through 2024. Every technique is linked — credential dumping, spear phishing, NTLM relay, living-off-the-land. Every CVE they exploited is linked back. Every incident goes forward to the technique and backward to the actor.

When you study a new finding and ask whether it looks like something state-sponsored, you are not just guessing. You are comparing it against a map of how nation-state actors actually behave across documented history. That map is in the wiki.

---

What I find most valuable is not the pages I know. It is the 62 questions I still do not.

The wiki has an open questions log. Things like: why did this ransomware group target this sector specifically? How did this attacker move laterally when the network segmentation looked solid? What is the actual business logic behind this OAuth abuse pattern?

Some of those questions are months old. Some got answered by something I read last week and now have a page. Some are still sitting there because I have not found a credible source or I have not thought hard enough yet.

AI could generate answers to every single one of those questions. Instantly. That is not the point. The point is that the question exists because I noticed something I do not understand. The answer, when I find it, gets integrated into the relevant pages. The connection becomes permanent.

That is not something AI can do for me. The noticing is mine. The integration is mine. The 62 questions are where the next 62 pages of real understanding are going to come from.

---

I am not saying the wiki solves the 20% problem. I am saying it is the only serious attempt I have made to solve it.

Every day I am in there, the patterns get clearer. Not because the information is new — most of it is not. Because the connections accumulate. Because when I see a new CVE now, I am not seeing it in isolation. I am seeing it against 790 pages of context that tell me how this kind of thing usually goes.

That is what AI gave me 80% toward. This is how I am building the rest.

— Manikandan
