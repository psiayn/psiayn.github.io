---
layout: post
title: "How Threat Modelling has evolved with AI"
date: 2026-02-05 09:00:00 +0530
---


Threat modeling has always been about asking the hard questions: *'What are we building?', 'What can go wrong?',* and *'What are we going to do about it?'*. Traditionally, we drew data flow diagrams, identified trust boundaries, and worried about SQL injections or broken authentication in our CRUD apps.

But the game has changed. We aren't just building web servers anymore; we're integrating probabilistic engines that think, hallucinate, and adapt.

The architectural pattern of apps have now evolved beyond traditional application servers; we are now integrating probabilistic engines that think, hallucinate and adapt. With these changes come more security issues, on top of the  traditional vulnerabilities like SQL injections, broken authentication; prompt injection is a huge security risk that can have devestating affects.

In this post, we're going to explore how threat modeling must evolve when the component at the center of your architecture is a black box that even its creators don't fully understand.

### Traditional Application Architecture

Let's kick it off by taking a look at traditional application architecture ( pre AI ) and how we would perform a threat model on them.

Traditional applications are deterministic in nature, 




