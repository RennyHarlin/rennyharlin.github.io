---
title: 'Agentic Wonderland - 1'
description: "Exploring agents from first principles."
date: 2026-12-05
topics: ["Artificial Intelligence"]
draft: false
---

Ahhh..agent here, agent there, agents are everywhere!!

For a while, it seems the solution to every human problem is an agent.

But, honestly how many of us really understand what an agent really is ?

We've been using AI agents right and left to get our works done quickly, say it be coding, writing, working with docs, or sometimes even to analyze data. Knowing how agents works helps you optimize your work for token efficiency, as well as get the output you desired.

In this blog, I'm going to tell you what exactly an AI agent really is, and how to use one efficiently to get your works done quickly without compromising on quality. 

First of all before I start explaining about agents, I highly advise all readers to ready my previous blog [prompt engineering for the layman](/posts/ai/prompt-engineering/) to understand how LLMs really work. LLMs are the foundation to understanding agents.

Any AI agent out there has 6 parts to it:
1. Model (LLM) 
2. Set of tools
3. Agentic Loops
4. Harness
5. Memory
6. Context

Let's look at each in brief:

### Model (LLM)
It's the brain of the agent. Takes decisions, and does summarizations. The are two types of outputs a model can produce:
1. Response + Tool calls request - The model can produce a response along with a request for tool calls. The harness then executes the tool calls and routes the response back to the model.
2. Just Response - If there is no tool call request, then the response is just displayed back to the user.
The most important thing to undersand here is that, the model doesn't take care of executing the tool calls, it just generates the plan for execution based on the context and its the harness which executes the tools.

### Set of tools
These are the hands of the agent. Every agent out there is packaged with a set of predefined tools, tools are essentially functions that the agent can request to the harness to be executed. The harness executes the tool call and returns the response back to the model. In addition to the predefined tools, external tools can be added using MCP and skills. We'll explore MCP and skills later in this blog. Some examples of tools are read/write files, bash, web search etc.

### Agentic Loop
![alt text](/imgs/agents/agent-loop.png)

The model receives the user's prompt along with system prompt, tool definitions, and the conversation history. The model evaluates the input and determines how to proceed. It can respond with text, request one or more tool calls, or sometimes even both. The harness can execute the tool calls, and feed the results back to the model for the next decision. If there are no tool calls, then it's given as the final answer to the user.

### Harness
The harness is the orchestrator for the agent. An anology to think about the harness are a set of rules that dictates how information, tool calls, memory flows through the agentic loop. The harness has several responsibilities which include:
1. Constructing the context to be sent to the model
2. Exposing tool defnitions
3. Executing tool calls
4. Managing the agent loop
5. Handling errors and retries
6. Managing context limits and compaction.
7. Enforcing permissions and execution constraints.
8. Determining when execution should terminate.

A single harness can work with any model. Github Copilot is an example of a harness, it works with any model we choose, the underlying orchestration process for any model remains same. Other examples include claude code, codex, pi, hermes etc. 

The harness is the environement where the agent operates...something that showed up in my mind just while writing this is what if the harness was a docker image where the tooling, permissions, and security can be controlled by docker files 🤔 Quite some thinking to do there..engineers if you are reading throw some of your views to my inbox (harlinblog@gmail.com)

### Memory
Memory is one the integral parts of an agent. We have multiple harnesses out there. But, some harnesses give us the desired results but others don't, why ? 
One possible reason is the quality of context available to them. You would have already seen in my previous blog, how context is important for an LLM to give us the desired output. 

The context is what steers the agent towards the expected outcome. One of core players that influences the context of the LLM is memory. 

There are several types of memory:
1. Short term memory (STM) - Information available in the current conversation
2. Long term memory (LTM) - Persistent useful information available across sessions

Latest advancements in the AI space suggest allowing the agents itself to decide when and how to update the memory via tool calls, this kind of memory management is Agentic memory.

Let's try understanding this with an example,

Suppose the user says, "I want to build an AI agent using python and claude opus 5.5".

The following tools are available to the agent for updating the LTM,
1. ADD - Store that the user is building an AI agent in python with claude opus 5.5 as the model
2. UPDATE - Suppose the user decides to switch to javascript at some point, the stored memory of python has to be updated to javascript
3. DELETE - Suppose the user decides, a feature is no longer required. All references to the old feature has to be removed

The following tools are available to the agent for updating the STM,
1. RETRIEVE - When user asks about agent memory, only retrieve information from the STM that relevant to agent memeory
2. SUMMARY - When the conversation thread becomes too long, compress it into a short summary
3. FILTER - Remove information that are irrelevant to the user query from the context

The important point is that the agent decides when to use these tools rather than a fixed memory management policy. 


### Context

Any harness out there sandwiches the user's query with some extra information before passing it to the model for decision making. Let's what these extra pieces of information are:
1. System instructions - Some agent role, behaviour, or rules configured by the user
2. Conversation history - Previous user messages and model responses. Sometimes the history can get incredibly long enough to sometimes take up a significant chunk of the context window of the model. In that case, the history is compacted by summarization to retain only relevant facts.
3. Tool defnitions - Available tools and their input schemas
4. Memory - Relevant information from the memory retrieved from the STM and LTM memory stores.
5. Current user prompt - The current demand of the user

And yes, before you ask it...we do have to pay for the input token cost for the context. Uhh..again if harness developers find a way to add more stuff to the context, they can pretty much extort a lot of money from us :(

**Alright! We have seen through all the fundamental building blocks of an AI Agent. Kudos to you for making it this far**

There are still a few things I'd like to cover in this blog :)
### MCP (Model Context Protocol)
By default agents cannot connect to external systems, unless the external system comes with a cli (command line interface) attached. In such cases, the agent can interact with the external system using the cli. Otherwise, developers have to write plugins to connect the agent to the external system's api. But, this became a tedious and repititive task. Imagine this, let's say you want to connect your agent to a database. Several developers would have faced the same problem as you, and some would have even written their own implementation. These lead to repititive plugins being written to solve the same problem. To solve this problem, an open standard called "Model Context Protocol" was introduced by Anthropic.

This protocol is like the USB-C for AI applications to connected with external systems. Just like how USB-C provides a standard way to connect electronic devices, MCP provides a standard way to connect AI applications to external systems.

![MCP image](/imgs/agents/mcp.png)
This is an image taken from [MCP site](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro), this helps you understand how useful MCP is. The site is pretty cool, although I'm just giving you an idea about what MCP is in this blog, the site covers every aspect of MCP in great detail from introduction to setup.

### Skills

Imagine a smart new colleague on their first day. They're capable, but they don't know your company's way of doing things. You could hand them a 2,000-page policy binder and hope they remember the right parts. A better approach is a shelf of short how-to guides: "How we write customer emails," "How we file expenses," "How we review a document before it goes out." They pull down the one that matches the job in front of them.

A skill is one of those guides. The AI agent is the colleague.

Agent skills are another way to extending an AI agent's capabilities. While MCP helps in agents communicating with external systems. Skills are a way of organizing instructions, knowledge, and scripts written by you. By default the domain expertise of any agent depends on the model powering it, which indirectly depends on the data on which the model is trained on. For most of our tasks, we have all the domain expertise and data available at our disposal, but we just happen to be lazy to do the task 🙃. 

In that case, a brute force approach will be to dump all the data and scripts at our end in to the prompt. But, that leads to a problem very well known in the LLM space as the "Needle in the haystack" problem. Which basically means, as the input sequence length approaches the context window of the model. The ability of the model to process relevant facts decreases. So, it's always a good practise to try to maintain the input sequence length as small as possible. Here, finding the relevant facts is analogous to finding a needle in a haystack.

So, the engineers at Anthropic thought what if we introduce a standard way of organizing data in to small, portable folders that the agent can load on demand. This gives the agents:
1. Domain expertise - information and tools to understand and work in a particular domain
2. Shareable knowledge - skills once created can distributed among teams
3. Cross product reuse - since agent skills are a open standard, a skill created in one agent can be reused in any other agent

Skills are extremely powerful when it comes to cost savings and work efficiency, to an extent that one Anthropic engineer famously said, "Don't build agents, build skills instead".

Here is my laymans guide to agent skills 🫣

A skill is just a folder containing the following files:

expense-report/
├── SKILL.md        ← required: name, description, instructions
├── scripts/        ← optional: code the agent can run
├── references/     ← optional: extra docs, read only if needed
└── assets/         ← optional: templates and images

The SKILL.md file has two parts:
1. The first is a name and a short description, which tell the agent what the skill does and when to use it. 
2. The second is the instructions themselves: plain-language steps, examples, and edge cases. 

The rest of the folder contents are optional, but in my experience the scripts folder is particularly useful. Scripts folder allows you define code files or functions that your agent can call when required. In a sense, it allows you to define custom tools that your agent can use while making use of that skill.

How will an agent use this skill ?
Skills rely on a principle called progressive disclosure. The agent doesn't read everything at once. It works in stages (Agent Skills overview):

1. Discovery: At startup, the agent sees only each skill's name and description. That's a small amount of information per skill, so it can know about many skills at once.
2. Activation: When your request matches a skill's description, the agent opens the full instructions.
3. Execution: The agent follows the steps and pulls in extra files or scripts only when the task requires them.

Think of a well-organized book. You read the table of contents first, then the relevant chapter, and only then the appendix if you need the detail.

Since agent skills are an open standard, a skill created can be used across agents. A skill is just a folder, so you can always share it with your team or colleagues as a zip file. It's as simple as that with zero drama. 

Skills can also be managed in version control like Git. This is particularly useful, when multiple people are updating the same skill at the same time or even to revert back to previous change if required.

uff..I talk so much about skills. You can tell I'm a huge fan of agent skills, they really changed the way I work. I highly recommend you try agent skills. 

To know more about skills, please refer this [site](https://agentskills.io/home)

**I know I didn't do justice to MCP and agent skills, both topics deserve a separate blog on thier own. But the main aim of this blog is to introduce the concepts to the reader. For indepth understanding about the concepts on how to configure MCP and how to create agent skills, please refer the cited official web pages.**

Here's is my hot take,
> Every organization has to maintain a centralized MCP registry and Skills repository, which are regularly kept up to date. Teams inside the org can utilize these resources with their agents to reduce their manual effort up to 70%.

I hope you, the reader loved this blog. Any feedback, suggestions, etc. feel free to drop them to my inbox.

My next blog **Agentic Wonderland-2** will be a practical one, where we create an agent from scratch using python, using the principles we learnt above.

Thank you so much for reading, see you again in my next blog!














