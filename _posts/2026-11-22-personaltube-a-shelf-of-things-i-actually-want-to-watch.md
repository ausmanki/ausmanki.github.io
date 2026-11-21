---
title: "PersonalTube: A shelf of things I actually want to watch"
date: 2026-11-22
categories: [learning]
tags: [personaltube, andrej-karpathy, ai, chatgpt, ollama, building-in-public]
excerpt: "I used my ChatGPT memory summary to build a finite shelf of things worth watching, listening to, or playing. Here's how PersonalTube came together."
---

I wanted something to open when I felt like watching something useful, without first spending half an hour figuring out what to watch.

YouTube already knows plenty about what I click. But I wanted recommendations connected to what I’m working on and curious about right now. Something more specific than another video vaguely related to the last one I watched.

Andrej Karpathy’s HackerTube gave me the starting point. I liked the idea of beginning with videos people had found worth recommending. I wanted to take that a little further: could I build a version around my own interests?

I already had a useful description of those interests sitting in ChatGPT memory.

That became the starting point for PersonalTube.

## Starting with what ChatGPT remembered

I copied my ChatGPT memory summary into the build conversation and used it to create a small topic profile.

There’s no live connection to ChatGPT memory. PersonalTube doesn’t read my conversations or automatically learn about new interests. The memory summary was a starting point that helped me describe what I wanted.

It was surprisingly useful for this.

My work on CVE prioritization became topics around EPSS and CISA KEV. My experiments with retrieval and embeddings became an interest in practical tutorials for building local RAG applications with Ollama. My secure code review work pointed toward threat modeling and DevSecOps talks.

Those are much more useful starting points than broad categories like “technology” or “AI.”

For me, a recommendation becomes interesting when I can see why I might open it today. A tutorial that helps with something I’m trying to build has a good chance of making the cut.

## What it feels like to use

PersonalTube gives me a finite shelf.

The MemoryTube tab holds English YouTube videos selected around my interests. The other tabs cover tech news, films, audiobooks, podcasts, and PS5 games.

I open it, browse the titles, and pick something. Each title takes me to the corresponding app, or I can save it for later.

That’s the experience I wanted. A manageable set of things worth considering, with a clear stopping point.

The catalog also stays available when my Mac is off. The Mac does the gathering and screening, but browsing the last published shelf doesn’t depend on it being awake.

## How I built it

I used Codex to build a static site hosted on my Synology NAS. A Python job on my Mac handles the catalog updates, with Ollama doing the screening.

The model I use is **Qwen 2.5 7B (`qwen2.5:7b`)**, running locally on my Mac through Ollama. The AI screening makes no cloud AI API calls: my topic profile and the candidate information are evaluated locally. The job still uses the YouTube Data API to gather candidates; that’s separate from the local AI screening.

The basic flow is:

```text
Topic profile
      ↓
Python gathers candidates
      ↓
Ollama screens for relevance
      ↓
Catalog is generated
      ↓
Published to the NAS and a private HTTPS mirror
```

The candidate sources include HackerTube and the YouTube Data API. That gives the system material to evaluate before it decides what belongs on my shelf.

The static site keeps the browsing side simple. It displays the published catalog and opens titles in the relevant services. The collection and model work happens separately on the Mac.

That separation has been useful in everyday use: a failed or delayed update doesn’t stop me from browsing what’s already there.

## The model could explain almost anything

The biggest surprise was how easily the model could justify a loose match.

At one point, it suggested a video about hardware tariffs. It had interpreted “supply chain” broadly enough to connect the video to my interests.

I could follow the explanation. I still didn’t want the video.

That was a useful lesson. Asking a model whether something is relevant leaves plenty of room for creative connections. A convincing explanation doesn’t necessarily make a useful recommendation.

I tightened the topic profile and required more specific topics and evidence from the source. The screening needed to establish that a video actually covered something I cared about.

If you’re building your own version, this is where I’d spend time. Write down concrete interests, then inspect what gets accepted. The questionable matches will tell you where your profile is too broad.

“Security” leaves a lot of room. “Practical approaches to CVE prioritization using EPSS and CISA KEV” gives the system a much clearer target.

## The moment it clicked

The result I keep coming back to was a simple request: find me a video about building a local Ollama RAG app.

The assistant picked a practical tutorial from my own shelf and gave me a direct link.

That felt useful immediately. I had something I wanted to do, and the catalog already contained something that could help.

It’s a small moment, but it captures why I built this. I wanted the work of finding and screening things to happen before I sat down to choose something.

## Making a rotating shelf usable

Once the basic recommendations worked, the smaller details started to matter.

A catalog that changes needs a sensible way to handle things I’ve saved. Saved titles now keep their details in the current browser after they rotate off the shelf. Older saves can also be recovered automatically when the title is still in the catalog or appears again.

There’s also a **NEW** marker for first-time publications. It expires after at most seven days, so it remains useful as a quick indication of what has arrived recently.

I’ve added more visibility into syncs too. The results show how many candidates were screened and accepted, how many titles were first-time or returning, and how many rotated out. Those detailed counts will populate after the next successful sync.

These changes are deployed to the NAS and private site. They make the shelf easier to live with, and give me a better way to understand what each update is doing.

## Building your own version

The core of PersonalTube is fairly small: a topic profile, a candidate collector, a screening step, and a page that displays the results.

I’d start with a few interests you can describe precisely. A ChatGPT memory summary can help, but your own notes about current projects and questions would work too. Turn those into concrete topics and review them before using them to screen anything.

Then gather a modest set of candidates from sources you already find useful. Give the model enough source information to judge each candidate, and ask it to support its decision with specific evidence.

Review the accepted titles yourself during the first few runs. That’s how I caught the hardware tariffs recommendation, and it helped me improve the profile more than simply adjusting the prompt in the abstract.

Finally, publish the results somewhere easy to open. A static catalog is enough to get started. You can add saving, rotation, and sync details once you’ve established that the recommendations are worth opening.

PersonalTube is still a personal project, and that’s part of what I enjoy about it. The profile reflects my work and interests. I can change it when those change, inspect the choices, and make the shelf more useful over time.

When I open it now, I’m looking at a finite set of things selected with some context about me. I pick something, open it, and get on with watching, listening, or playing.
