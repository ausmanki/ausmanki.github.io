---
title: "A Finding Is Not Proof"
date: 2026-12-24
categories: [appsec]
tags: [ai, vulnerability-management, verification]
excerpt: "Say an AI goes through your code and gives you ten findings. What do you know at the end of it?"
---

Say an AI goes through your code and gives you ten findings. What do you know at the end of it?

You have ten findings to look at. Do you have ten vulnerabilities? I don't know yet.

In my last post I talked about the developer who already has the scanner finding and wants to know what to do with it. Now replace the scanner with AI. I'm still going to be asked the same question. And if all I have is a longer explanation of the finding, am I any better placed to answer it?

Let's take an example. Say we have an application where customers can view their invoices. The AI looks at the code and tells me that one customer might be able to view another customer's invoice. It doesn't see an ownership check in the function it's looking at.

Okay. That's worth looking into.

There are three ways this could go.

**Confirmed.** I have two test customers in a test environment, each with their own set of invoices. One customer is able to view an invoice belonging to the other when they shouldn't be able to. I can show what happened and trace it back to the missing authorization check. Now when I take this to the developer, I'm not asking them to fix something because the AI said so.

**Ruled out.** Say there is an ownership check, but it happens before the code the AI was looking at. I've checked that it applies to the paths in question, and I've verified that the other customer's invoice isn't accessible through those paths. I can explain why I'm ruling out this particular finding. I'm not saying the entire application has no authorization issues.

**Insufficient evidence.** Say I can see that the function doesn't have an ownership check, but I don't have the code or configuration that tells me what happens before a request gets there. I also can't reproduce the relevant conditions in my test environment. Do I call it a vulnerability? Do I close it as a false positive? Neither. I know what I need to check next, and that's what I'm going to tell the developer.

Now, do I need a working proof of concept for every finding? Not necessarily. Sometimes the code and the surrounding controls give me enough evidence to make that call. But I should be able to explain how I got there, whether I ran a test or reviewed the code.

Even with the confirmed finding, I still have work to do. What information is actually exposed? Who can access it? Does the same issue affect the version we're shipping? Confirming the issue and deciding how urgently to fix it are two different things.

I want AI to help me find things I might have missed. I also want it to help me check the things it found. But when someone asks me why they should spend time fixing one of them, I don't want my answer to be, “Because the AI is confident.”

I'd rather say, “Here's what I checked. Here's what I know. And here's what I still don't know.”
