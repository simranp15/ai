# ai=========================================================
BUILDING ENTERPRISE AI APPLICATIONS
From LLMs to AI Agents on Azure
=========================================================

Presenter: Simran Pandey

---------------------------------------------------------
SLIDE 1: TITLE
---------------------------------------------------------

Building Enterprise AI Applications
From LLMs to AI Agents on Azure

Understanding how modern AI systems are designed,
integrated, and deployed.

---------------------------------------------------------
SLIDE 2: RECAP - WHAT WE LEARNED
---------------------------------------------------------

Completed Topics

✓ Artificial Intelligence
✓ Machine Learning
✓ Neural Networks
✓ Generative AI
✓ Agentic AI
✓ Azure Basics

Today's Question:

How do organizations build and integrate AI into real applications?

---------------------------------------------------------
SLIDE 3: AI EVOLUTION JOURNEY
---------------------------------------------------------

Artificial Intelligence
          ↓
Machine Learning
          ↓
Deep Learning
          ↓
Transformers
          ↓
Large Language Models
          ↓
Generative AI Applications
          ↓
AI Agents

Key Message:
Every modern AI solution is built on top of this evolution.

---------------------------------------------------------
SLIDE 4: ANATOMY OF AN AI APPLICATION
---------------------------------------------------------

Traditional Application

User
 ↓
Frontend
 ↓
Backend
 ↓
Database

AI Application

User
 ↓
Frontend
 ↓
Backend
 ↓
AI Model (LLM)
 ↓
Database
 ↓
Response

Key Message:
AI is just one component of a larger system.

---------------------------------------------------------
SLIDE 5: WHAT IS A LARGE LANGUAGE MODEL?
---------------------------------------------------------

Popular LLMs

• GPT
• Claude
• Gemini
• Llama

What LLMs Do

• Understand language
• Generate responses
• Summarize information
• Write code
• Answer questions

Simple Flow

Input Text
    ↓
Transformer Model
    ↓
Predicted Output

---------------------------------------------------------
SLIDE 6: HOW CHATGPT WORKS
---------------------------------------------------------

User Request

"Write a project status email"

Process

Prompt
  ↓
Tokenizer
  ↓
Transformer
  ↓
Prediction
  ↓
Response

Important Point:
LLMs predict the next most probable token repeatedly.

---------------------------------------------------------
SLIDE 7: MODEL INTEGRATION
---------------------------------------------------------

Question:
How do companies use GPT inside applications?

Architecture

React Application
        ↓
Backend API
        ↓
Azure OpenAI
        ↓
GPT Model
        ↓
Response

Key Learning:
Applications access AI through APIs.

---------------------------------------------------------
SLIDE 8: APIS EXPLAINED
---------------------------------------------------------

API = Messenger

Request

{
  "prompt":"Summarize this meeting"
}

Response

{
  "summary":"Meeting discussed project timeline."
}

Benefits

• Easy integration
• Secure communication
• Scalable architecture

---------------------------------------------------------
SLIDE 9: LIMITATIONS OF LLMS
---------------------------------------------------------

Question

"What is our company's leave policy?"

Problem

ChatGPT does not automatically know internal company data.

Reason

LLMs only know:
• Training data
• Information provided in prompts

Solution

RAG (Retrieval Augmented Generation)

---------------------------------------------------------
SLIDE 10: WHAT IS RAG?
---------------------------------------------------------

Retrieval Augmented Generation

Architecture

Company Documents
       ↓
Embeddings
       ↓
Vector Database
       ↓
Semantic Search
       ↓
GPT
       ↓
Answer

Benefits

• Answers company-specific questions
• Uses private knowledge
• Increases accuracy

---------------------------------------------------------
SLIDE 11: VECTOR DATABASES
---------------------------------------------------------

Traditional Database

Searches exact words

Example:
"Leave Policy"

Vector Database

Searches meaning

Example:
"Vacation rules"
and
"Leave policy"

can return similar results

Popular Tools

• Azure AI Search
• Pinecone
• ChromaDB
• Weaviate

---------------------------------------------------------
SLIDE 12: AZURE AI ECOSYSTEM
---------------------------------------------------------

Users
  ↓
Web Application
  ↓
Azure App Service
  ↓
Azure OpenAI
  ↓
Azure AI Search
  ↓
Blob Storage

Key Azure Services

• Azure OpenAI
• Azure AI Search
• Azure Blob Storage
• Azure Functions
• Azure Monitor

Purpose

Provides a complete platform for enterprise AI systems.

---------------------------------------------------------
SLIDE 13: FROM GEN AI TO AGENTIC AI
---------------------------------------------------------

Gen AI

Prompt
  ↓
Answer

Agentic AI

Goal
  ↓
Plan
  ↓
Use Tools
  ↓
Execute Actions
  ↓
Validate Result
  ↓
Complete Task

Example

Book a Meeting

Agent Actions

• Check calendar
• Find available slot
• Create invite
• Send email
• Update CRM

---------------------------------------------------------
SLIDE 14: REAL WORLD ENTERPRISE USE CASES
---------------------------------------------------------

Human Resources

• Resume screening
• Employee chatbot

Banking

• Fraud detection
• Virtual assistants

Healthcare

• Medical report summarization
• Patient follow-up automation

Software Engineering

• Code generation
• Test case generation
• Incident analysis

Customer Support

• Ticket triaging
• Automated responses

---------------------------------------------------------
SLIDE 15: AI LEARNING ROADMAP
---------------------------------------------------------

Python
   ↓
Machine Learning
   ↓
Deep Learning
   ↓
Transformers
   ↓
Large Language Models
   ↓
Prompt Engineering
   ↓
RAG
   ↓
Azure OpenAI
   ↓
LangChain / Semantic Kernel
   ↓
AI Agents

Final Takeaway

AI creates content.

RAG provides knowledge.

Agents take action.

Azure powers the entire solution.

