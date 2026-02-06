---
layout: post
title: "How Threat Modelling has evolved with AI"
date: 2026-02-05 09:00:00 +0530
---


Threat modeling has always been about asking the hard questions: *'What are we building?', 'What can go wrong?',* and *'What are we going to do about it?'*. Traditionally, we drew data flow diagrams, identified trust boundaries, and worried about SQL injections or broken authentication in our CRUD apps.

But the game has changed. We aren't just building web servers anymore; we're integrating probabilistic engines that think, hallucinate, and adapt.

The architectural pattern of apps have now evolved beyond traditional application servers; we are now integrating probabilistic engines that think, hallucinate and adapt. With these changes come more security issues, on top of the  traditional vulnerabilities like SQL injections, broken authentication; prompt injection is a huge security risk that can have devestating affects.

In this post, we're going to explore how threat modeling must evolve when the component at the center of your architecture is a black box that even its creators don't fully understand.

## Traditional Application Architecture

Let's kick it off by taking a look at traditional application architecture ( pre AI ) and how we would perform a threat model on them.

Traditional applications are deterministic in nature, the execution depends on a set of explicit instructions which have been defined while designing and building the app ( unexpected bugs are still deterministic in nature as we can replicate the bug ). Various paradigms such as CRUD, ACID, Cloud Native, Serverless, Distributed, all fall under this category with their own architectural complexities and associated security risks. Let's take an example of a travel platform to help explain the architectural changes and the threats that may be present with each evolution.

### WeMakeTrips

We all have used at least once some form of a travel booking / planning app. **WeMakeTrips** is one such application. Let's start off with a basic architecture diagram for such an application and build up from there.

![WeMakeTrips v1](/assets/images/WeMakeTrips_V1.png)

Alright, now onto what are threats we can come up with:-

1. **Injection:-** We need to ensure our interface with the database doesn't allow SQL Injection Attacks and our frontend isn't susceptible to *XSS* (Cross Site Scripting) attacks by disallow certain characters if we can on the frontend ( input sanitization ).
2. **Broken Access Control:-** Prevent attacks such as *IDOR* (Insecure Direct Object Reference), *SSRF* (Server Side Request Forgery), *parameter tampering* by implementing strong *RBAC* ( Role Based Access Control ) and Strong Authentication - Authorization techniques. 
3. **Verbose Exceptions, Logging:-** We don't want to give the attackers info on what the errors, traces, logs are. These can be used to reverse engineer the software being used in the backend allowing the attacker to exploit existing vulnerabilites.
4. **Insecure / Weak Protocol:-** Is the website only HTTPS? Is the TLS protocol up to date? Are all communications between the services ( Frontend <-> Backend <-> DB ) communication using TLS encrypted network or just plain text?
5. **Passwords:-** We need to ensure strong passwords are being used, we encrypt the credentials on the database. We also should prevent credential stuffing, brute forcing by adding captcha, limited retries, 2FA, etc.


You get the gist, I can keep going but this section will become yet another OWASP Top 10 list reworded. I also do not want to get into compliance and other issues. Now that we have a bunch of threats let's improve the architecture to make it more secure. Let's add a WAF ( Web Application Firewall ), https + tls, authentication, add input sanitization, timeouts, retry limits, and other security measures.

![WeMakeTrips V2](/assets/images/WeMakeTrips_V2.png)

I won't overcomplicate this too much, but this is a good base to start with right? Let's keep going. Manually selecting a date, scrolling through each venue's policies, reading the fine text is all very ..... _2010s_. It's time for an upgrade!

## AI-as-a-Feature architecture
As AI has become more powerful and capable with the rise of LLMs, it has enhanced the UX (_when used correctly_) by providing quick summaries and answers based on existing data. This kind of architecture requires minimal modifications and rework. It's as good as another microservice in the mix. But the risks that come with are far more than just adding another tech stack.


### WeMakeTrips now with AI
LLMs are all the rage nowadays, let's add a chatbot to help our customers book their trips faster.


