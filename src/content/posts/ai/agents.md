---
title: 'Agentic Wonderland - 1'
description: "Exploring agents from first principles."
date: 2026-11-19
topics: ["Artificial Intelligence"]
draft: true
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
2. UPDATE - Suppose the user decides to switch to javascript at some point, the stored memory of python has to updated to javascript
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

And yes, before you ask it...we do have to pay for the input token cost for the context. Uhh..again if harness developers find a way to add more stuff to the context, they can pretty much extort a lot of money from us. I think I'll discuss on cost in a separate section.

**Alright! We have seen through all the fundamental building blocks of an AI Agent. Kudos to you for making it this far**

There are still a few things I'd like to cover in this blog :)
### MCP (Model Context Protocol)
By default agents cannot connect to external systems, unless the external system comes with a cli (command line interface) attached. In such cases, the agent can interact with the external system using the cli. Otherwise, developers have to write plugins to connect the agent to the external system's api. But, this became a tedious and repititive task. Imagine this, let's say you want to connect your agent to a database. Several developers would have faced the same problem as you, and some would have even written their own implementation. These lead to repititive plugins being written to solve the same problem. To solve this problem, an open standard called "Model Context Protocol" was introduced.

This protocol is like the USB-C for AI applications to connected with external systems. Just like how USB-C provides a standard way to connect electronic devices, MCP provides a standard way to connect AI applications to external systems.

![MCP image](/imgs/agents/mcp.png)
This is an image taken from [MCP site](https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro), this helps you understand how useful MCP is.

### Skills


### Cost
### Prompt caching












