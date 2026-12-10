---
date: 2026-12-10 00:00:00
layout: post
title: "Call It What It Is: An AI Glossary for People Who Are Tired"
subtitle: "I spent an entire afternoon trying to understand what an MCP is. It's a Python function. Here's the rest of the dictionary, translated into English."
description: A snarky, plain-English translation of AI jargon. MCP, RAG, agents, embeddings, guardrails and more, explained as what they actually are.
image: /assets/img/call-it-what-it-is.png
optimized_image: /assets/img/call-it-what-it-is.png
category: ai-engineering
tags:
  - ai
  - jargon
  - mcp
  - rag
  - agents
toc: false
author: henry
---

I build AI systems for a living. I write Python every day. I have shipped apps that call large language models in production.

And last week I spent an entire afternoon, with increasing volume, trying to understand what an **MCP** is.

Here's how it went. It's a protocol. Okay. It's a server. Sure. It's a tool. Wait, is it a tool, or does it *have* tools? It's not a program, it's a standard. But I just looked at one, and it's Python. It's a document. No, it's code. It's both. It's the rules for the code. The code follows the rules. Here's a diagram.

Somewhere around hour two, I finally got the real answer, and I'm going to save you the afternoon:

**An MCP server is some Python functions that an AI can choose to run.**

That's it. That's the whole thing. Somebody wrote a function, put a label on it, and opened a door so Claude can knock. Then the industry gave it an acronym, a spec, three conference keynotes, and a logo.

So, in the public interest, here's the AI dictionary, translated into what things actually are.

## The Dictionary

**MCP (Model Context Protocol)**
*What it sounds like:* A classified military communications standard.
*What it is:* Python functions an AI can choose to run, plus an agreed-upon way to ask for them.
*In fairness:* The "agreed-upon" part is real. It's why the same tool works in Claude Desktop, Claude Code, and VS Code without anyone rewriting it. It's USB for AI. We just didn't need to make it sound like a Bond villain's mainframe.

**RAG (Retrieval-Augmented Generation)**
*What it sounds like:* A rock band from 1994.
*What it is:* Search your documents, paste the good parts into the prompt, then ask the question.
*Translation:* An open-book test.

**Agent**
*What it sounds like:* A sentient digital employee with a LinkedIn profile.
*What it is:* An AI in a `while` loop. It asks itself "what should I do next?", runs a function, looks at the result, and asks again until it decides it's done.
*The tell:* If the AI's answer decides which line of your code runs next, it's an agent. If it just writes text that you save, it's not. Calling an LLM once does not make your app an agent, no matter what the pitch deck says.

**Agentic Workflow**
*What it is:* A workflow, with an agent in it. Possibly. It's mostly a word that raises a seed round by about 30%.

**System Prompt**
*What it sounds like:* The AI's operating system.
*What it is:* Instructions at the top of the conversation that say who the AI should be. "You are a friendly writing coach. Ask questions. Don't write their story for them."
*Translation:* An employee handbook. One page long.

**Prompt Engineering**
*What it is:* Writing clear instructions, then rewriting them when they don't work.
*Translation:* Writing. We used to call this writing.

**Tool Use / Function Calling**
*What it is:* The AI says "please run `get_weather('Atlanta')`," your code runs it, and you hand back the answer. The AI never runs anything itself. It asks politely, and your code decides whether to do it.

**Guardrails**
*What it sounds like:* Advanced AI safety infrastructure.
*What it is:* `if` statements. A limit on how many steps the loop can take. A rule that says "you can save drafts but you can't publish." Some of them are very good `if` statements. They are still `if` statements.

**Embeddings**
*What it sounds like:* Something you'd find in a geology textbook.
*What it is:* A long list of numbers that represents what a piece of text *means*, so you can find similar text even when the words don't match. "Car" and "automobile" get similar numbers.
*Translation:* GPS coordinates for meaning.

**Vector Database**
*What it is:* A database that's good at finding the closest GPS coordinates from the entry above. That's what powers the "search" part of RAG.

**Fine-Tuning**
*What it is:* Taking an existing model and training it a little more on your own examples, so it picks up your style or your domain.
*Translation:* Sending the new hire to a weekend workshop. Often less useful than just giving them a better handbook (see: System Prompt).

**Context Window**
*What it sounds like:* A feature on a luxury car.
*What it is:* How much text the AI can look at in one go. Your prompt, the documents you pasted in, and the conversation so far all have to fit.
*Translation:* Desk size.

**Token**
*What it is:* A chunk of a word, roughly three-quarters of one on average. It's how AI companies count usage, and how they bill you.
*Translation:* The meter in the taxi.

**Hallucination**
*What it sounds like:* Something mystical and slightly concerning.
*What it is:* The AI said something false with total confidence.
*Translation:* Being wrong. When a person does it at a meeting, we don't call it a hallucination. We call it Kevin.

**Inference**
*What it is:* Running the model to get an answer. The thing that happens every single time you hit Enter.
*Translation:* Using it.

**Orchestration**
*What it sounds like:* Something with violins.
*What it is:* Code that decides what runs in what order. Sometimes an AI does the deciding (see: Agent). Sometimes it's a Python script with a `for` loop that someone gave a very good name.

**AI-Native**
*What it is:* We started the company after 2023.

**Copilot**
*What it is:* An assistant built into a product you already use. Notice that nobody ever names their AI "Pilot." The legal team has opinions.

## Why this matters (the non-snarky part)

I'm poking fun, but here's the serious version of my complaint.

When I couldn't understand what MCP was, I didn't think "this explanation is bad." I thought "maybe I'm not smart enough for this." I've been building software for years, and the jargon still made me feel stupid for an afternoon.

Now imagine you're a business owner trying to decide whether you need "an agentic RAG pipeline with MCP integration." You don't. Probably. But the vocabulary is designed, sometimes on purpose and sometimes by accident, to make you feel like you can't ask.

So ask. Every one of these terms translates into plain English in one sentence. If someone can't give you that sentence, the problem isn't you.

## The one-line cheat sheet

Print it out. Tape it to the monitor. Hand it to the next consultant who says "agentic."

| They say | It means |
|---|---|
| MCP | Python functions an AI can choose to run |
| RAG | Look it up, paste it in, then ask |
| Agent | An AI in a loop, choosing its next step |
| System prompt | The instructions for who the AI should be |
| Tool use | The AI asks your code to run a function |
| Guardrails | `if` statements, but important ones |
| Embeddings | GPS coordinates for meaning |
| Fine-tuning | Extra training on your own examples |
| Context window | How much the AI can read at once |
| Hallucination | Being confidently wrong |

Call it what it is. Your brain will thank you, and you'll get your afternoon back.
