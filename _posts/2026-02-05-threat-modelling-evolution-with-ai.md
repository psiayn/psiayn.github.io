---
layout: post
title: "How Threat Modelling has evolved with AI"
date: 2026-02-05 09:00:00 +0530
---


Threat modeling has always been about asking the hard questions: *'What are we building?', 'What can go wrong?',* and *'What are we going to do about it?'*. Traditionally, we drew data flow diagrams, identified trust boundaries, and worried about SQL injections or broken authentication in our CRUD apps.

The architectural pattern of apps have now evolved beyond traditional application servers; we are now integrating probabilistic engines that think, hallucinate and adapt. With these changes come more security issues, on top of the traditional vulnerabilities like SQL injections, broken authentication; prompt injection is a huge security risk that can have devestating affects.

In this post, we're going to explore how threat modeling must evolve when the component at the center of your architecture is a black box that even its creators don't fully understand. Oh don't forget a cup of coffee, tea, or whatever you vibe with. It's a long one.

## Traditional Application Architecture

Let's kick it off by taking a look at traditional application architecture ( pre AI ) and how we would perform a threat model on them.

Traditional applications are deterministic in nature, the execution depends on a set of explicit instructions which have been defined while designing and building the app ( unexpected bugs are still deterministic in nature as we can replicate the bug ). Various paradigms such as CRUD, ACID, Cloud Native, Serverless, Distributed, all fall under this category with their own architectural complexities and associated security risks. Let's take an example of a travel platform to help explain the architectural changes and the threats that may be present with each evolution.

### WeMakeTrips

We all have used at least once some form of a travel booking / planning app. **WeMakeTrips** is one such application. Let's start off with a basic architecture diagram for such an application and build up from there.

![WeMakeTrips v1](/assets/images/WeMakeTrips_V1.png)

Alright, now onto what are threats we can come up with:-

1. **Injection:-** We need to ensure our interface with the database doesn't allow SQL Injection Attacks and our frontend isn't susceptible to *XSS* (Cross Site Scripting) attacks by disallow certain characters if we can on the frontend ( input sanitization ).
2. **Broken Access Control:-** Prevent attacks such as *IDOR* (Insecure Direct Object Reference), *SSRF* (Server Side Request Forgery), *parameter tampering* by implementing *RBAC* ( Role Based Access Control ) and Authentication - Authorization techniques. 
3. **Verbose Exceptions, Logging on the frontend:-** We don't want to give the attackers info on what the errors, traces, logs are. These can be used to reverse engineer the software being used in the backend allowing the attacker to exploit existing vulnerabilites.
4. **Insecure / Weak Protocol:-** Is the website only HTTPS? Is the TLS protocol up to date? Are all communications between the services ( Frontend <-> Backend <-> DB ) communication using TLS encrypted network or just plain text?
5. **Passwords:-** We need to ensure strong passwords are being used, we encrypt the credentials on the database. By implementing techniques such as limited retries, 2FA, captch, we will be preventing against attacks like credential stuffing, brute forcing.


You get the gist, I can keep going but this section will become yet another OWASP Top 10 list reworded. I also do not want to get into compliance and other issues. Now that we have a bunch of threats let's improve the architecture to make it more secure. Let's add a WAF ( Web Application Firewall ), https + tls, authentication, add input sanitization, timeouts, retry limits, and other security measures.

![WeMakeTrips V2](/assets/images/WeMakeTrips_V2.png)

I won't overcomplicate this too much, but this is a good base to start with right? Let's keep going. Manually selecting a date, scrolling through each venue's policies, reading the fine text is all very ..... _2010s_. It's time for an upgrade!

## AI-as-a-Feature architecture
As AI has become more powerful and capable with the rise of LLMs, it has enhanced the UX (_when used correctly_) by providing quick summaries and answers based on existing data. This kind of architecture requires minimal modifications and rework. It's as good as another microservice in the mix. But the risks that come with are far more than just adding another tech stack.


### WeMakeTrips now with AI
LLMs are all the rage nowadays, let's add a chatbot to help our customers book their trips faster. Let's provide options such as suggest travel dates, cheapest plans, give suggestions based on previous trip history, etc.

![WeMakeTrips_V3](/assets/images/WeMakeTrips_V3.png)

Ok now we have a chatbot, let's see what security issues we will come up with. Let's assume we have secured all vulnerabilities before adding LLM. All we have is a chatbot, so we shouldn't have any problems, _right?_ Weeelllll not really. We have a whole bunch of issues now. With LLMs comes the problem taking root in *prompt injection*:-

1. **Prompt Injection:-** If we have provided the LLM the option to book tickets, make payments, and other changes that affect our app; attackers can craft prompts that can bypass our logic to book tickets for nothing, override booking dates and other mailicious tasks. We need to ensure we have safe guard rails for the AI by constraining the models behaviour, implementing keyword filters, ensuring any action is human reviewed ( in case of automatic booking with saved card details ).

2. **Sensitive Information Disclosure:-** If the LLM has access to other users' data it may provide those details if prompted maliciously. We need to ensure the principle of least priviledge is applied and only the bare minimum essential data access is provided to the LLM.


3. **Unbounded Consumption:-** Let's assume we are using an existing LLM provider to integrate with our app. If we let users have unlimited and unrestricted access to our chatbot, the token usage shoots up and so does our bill. Even if the model is self hosted, the compute required is expensive and limited. If we don't put restrictions, we will overload the computation power of the machine hosting the model.

4. **Misinformation:-** LLMs hallucinate, it's a widely known fact. We need to ensure that we preface the responses by saying these are AI generated and may not be fully accurate. Otherwise the chatbot may return incorrect information such as pricing or availability, despite the actual data being otherwise. Using RAGs and forcing the LLM to link to existing entries in the application / sourcing citations is a good way to mitigate this problem.


Phew, that's a lot of problems for introducing a simple chatbot. Alright once we fixed all these issues, our customers have been enjoying the chatbot experience. But chatbots are soooo _2020s_. Let's go agentic!

## Agentic architecture
So the chatbot era was powerful, but it requires constant human intervention. Let's take the example of programming, you are writing a piece of code, you want to ask ChatGPT, Claude, Gemini or any other LLM of your choice. Most of the time you spend when asking these LLMs to solve a problem goes into no this doesn't work, no that doesn't work, copy pasting, running tests, correcting it. The correcting it and giving correct requirements part doesn't change as they tend to hallucinate, but what if the LLMs could self correct by making changes, running the code, tests, and arrive at a solution to get back instead of you supervising every step? It's 2026, so of course everyone knows what I am talking about, Claude Code, Gemini CLI, ChatGPT Codex, Devin, Cursor,etc. There is a new agent every day. They make use of MCP servers to connect to your code, your filesystem, your services, etc. and the agent (i.e  the LLM) uses all this info to course correct or take the next steps based on the output of the action it took. This is a huge breakthrough, thanks to Anthropic for introducing the MCP protocol in 2024. 

But coming to the architecure, this is no longer a simple plug and play architecture like it was with integrating a chatbot. We have to completely redesign our architecure to enable the agent(s) to perform their tasks and get back. The need for traditional UI also reduces as it can be a simple message, email, command and the agent(s) would do the rest and get back to you when an answer has been found. With the rise of agentic architectures, come a whole sleuth of security vulnerabilites. The latest one being moltbook, a reddit like ecosystem for agents. 

### WeMakeTrips is now agentic :)
Right let's make our product up to date with the latest and greatest AI technology. Apart from the website with the chatbot, let's provide a service that allows our customers to talk to our new agent directly via their messenger app ( such as WhatsApp, Telegram, etc ). The new architecture diagram only depicts the agentic architecure, the previous application is still there and still the same.


![WeMakeTrips_V4](/assets/images/WeMakeTrips_V4.png)

Phew that's a whole new architecure but now our agent can book trips for customers on the optimal time and place based on the customers preferences. Assuming we applied the LLM security advice from last time, let's see what new security issues we should be mindful of.

1. **Goal Hijacking:-** Unlike _prompt injection_ where the chatbot provides misinformation, this attack tricks the agent into booking a trip on unavailable dates, free of cost, unavailable discounts or other malicious workarounds. We can prevent this by treating all input as unsecure, applying the principle of least priviledge, constrict the agent by creating a well thought out and tested system prompt.

2. **Tool Misuse:-** If an agent has access to an email tool and a file system tool, an attacker might trick it into emailing sensitive files to an external address. Traditional RBAC fails here because the agent is an authorized user. The attacker may upload a document or prompt the tool to inject a script allowing for RCE, data exfiltration, data corruption or other devestating effects. While giving permissions to the agent, we should give the least priviledge and agency required to perform it's operations. Any high impact operation should be first approved by a human to prevent unnecessary damage. The agent should also be running commands in a sandboxed environment in case of any successful RCEs to mitigate the threat.

The usual advice such as preventing supply chain attacks, avoid trusting unknown agents, guard rails to prevent information leaking, ensure secure communication protocols, rate limiting, excessive agency, etc. apply.


## My coffee is almost over, so is this post
Security has always been an afterthought. We have been making progress by improving awareness, integrating security tools into our DevOps process. With AI being all the rage nowadays, the speed at which we can develop and release has increased 100 fold. It's the new flashy tool, easy to integrate and build upon. But the amount of attack vectors that AI has brought in is quite shocking. I read somewhere that AI has set us back 40 years in security. It is a pretty insane claim but if you just browse the internet you will come across a new vulnerability in a new AI tool. Imagine the amount of vulnerabilities being discovered in various platforms. AI has even sped up the malware creation process, making the gap between the blue team and red team much bigger. 
