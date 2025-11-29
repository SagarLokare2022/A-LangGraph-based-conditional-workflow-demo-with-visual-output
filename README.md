✨ Conditional Workflow using **LangGraph** — **An Agentic AI Demo**

This project demonstrates how to build an agentic AI workflow using LangGraph, where the system analyzes user feedback, detects sentiment, and then takes different actions depending on the result.
It showcases conditional branching, multi-node execution, and automated reasoning—core ideas behind modern agentic AI systems.

<p align="center">
  <img src="conditional_workflow_image.png" alt="Workflow Diagram" width="450">
</p>

🚀 Overview

The workflow automatically:

Identifies the sentiment of a user’s input

Branches conditionally based on sentiment

If negative → runs a diagnosis step

Responds with either a positive or negative outcome

Ends the workflow gracefully

This demonstrates how LLM-driven systems can behave like agents, making autonomous decisions through structured graphs.

🧠 Architecture Diagram

The graph contains the following nodes:

1. find_sentiment

Uses an LLM (ChatOpenAI) to classify the user message into positive or negative sentiment. This is the decision-making core of the agent.

2. run_diagnosis (only for negative feedback)

If the sentiment is negative, the workflow triggers this node to analyze possible root causes and generate a diagnostic output.

3. positive_response

Creates a helpful and empathetic confirmation message for positive sentiment.

4. negative_response

Crafts a corrective or apologetic message for negative sentiment, informed by the diagnosis step.

5. __start__ → __end__

Defines the lifecycle boundaries of the graph.

🔀 Conditional Logic (Edges)

The graph routes execution based on sentiment:

From	To	Condition
__start__	find_sentiment	Always
find_sentiment	positive_response	If sentiment = positive
find_sentiment	run_diagnosis	If sentiment = negative
run_diagnosis	negative_response	Always
positive_response → __end__	Always	
negative_response → __end__	Always	

This shows how agentic systems can branch, reason, and act autonomously.

🛠️ Tech Stack

Python

LangGraph

LangChain

OpenAI Chat models

Pydantic

Jupyter Notebook

📁 Project Files
File	Description
conditional_workflow.ipynb	Main notebook containing the LangGraph implementation
conditional_workflow_image.png	Auto-generated workflow diagram
