---
date: 2026-11-29 00:00:00
layout: post
title: "Databricks Town: A Map for First-Timers"
subtitle: "Twenty buttons down the left side and no idea where to start? Here's the whole sidebar as a little town you can click around."
description: An interactive, beginner-friendly map of the Databricks sidebar. Every button is a building, every section is a district, and guided trips show which buttons you use, in what order, to get real work done.
image: /assets/img/databricks-town-hero.png
optimized_image: /assets/img/databricks-town-hero.png
category: tutorial
tags:
  - databricks
  - data-engineering
  - beginners
  - interactive
toc: false
author: henry
---

Here's how most people meet Databricks for the first time.

Someone sends them a link and says, "The data's in there." They log in and see a dark sidebar with about twenty buttons: Workspace, Data, Workflows, Compute, SQL Editor, Delta Live Tables, Feature Store, Serving, Partner Connect. They click Data, find a table, try to preview it, and get a message about a warehouse not running. They didn't know they needed a warehouse. They're not sure what one is.

None of the buttons are hard on their own. What's confusing is that nobody tells you **how they connect**, and that most of them won't do anything until some other button has done its part.

So I drew it as a town.

<p style="text-align:center;margin:2rem 0;">
  <a href="/databricks-town/" style="display:inline-block;background:#2f6bff;color:#fff;padding:14px 28px;border-radius:10px;font-weight:700;text-decoration:none;">Open Databricks Town &rarr;</a>
</p>

## How the town works

- **Every sidebar button is a building.** Click a button on the left, or click the building itself, and both light up. A card tells you what the button does in plain English, when you'd go there, and what you'll find inside.
- **Every sidebar section is a district.** The SQL buttons live on SQL Street. The machine learning buttons are in The Lab. Workflows and Delta Live Tables sit on Factory Row, because that's where automated work runs while you sleep.
- **Blue streets show where you usually go next.** From the SQL Editor, the street leads to Queries (save it) and Dashboards (show it off).
- **Orange power lines show what each building needs.** Almost every one is wired to the Power Plant, which is Compute. That's the single most useful thing to understand about Databricks: your data sits in City Records, and nothing happens to it until something at the Power Plant is switched on.

## Take a trip

Knowing what a button does is half the battle. The other half is knowing the **order**. So the map includes trips: pick a task, and a little car drives you through the town one stop at a time, with a note at each building.

- **Look at a table**: City Records → Power Plant → SQL Editor
- **Run a notebook every night**: New → Workspace → Compute → Workflows
- **Train and ship a model**: Data → Feature Store → Experiments → Models → Serving

There are seven trips in all, including building a dashboard with an alert, building a data pipeline, and bringing in outside data.

## Where to go from here

The town is the "where things are" map. When you're ready to build something real, the **Databricks Step by Step** series walks through it end to end:

1. [Build a Data Pipeline](/databricks-build-a-data-pipeline/)
2. [Train and Register a Model](/databricks-train-and-register-a-model/)
3. [Serve a Model as an API](/databricks-serve-a-model-as-an-api/)
4. [Build a RAG Chatbot](/databricks-build-a-rag-chatbot/)
5. [Migrate Models from SageMaker to Databricks](/migrate-models-from-sagemaker-to-databricks/)

One note: Databricks renames things from time to time. The map follows the classic sidebar layout. Where a newer version uses a different name (Data is now **Catalog**, and Workflows is now **Jobs & Pipelines**), the building's card mentions both names.
