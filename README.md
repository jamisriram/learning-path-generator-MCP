# 🚀 Learning Path Generator (MCP Powered AI Agent)

An advanced AI-powered learning planner built with n8n that uses **MCP (Model Context Protocol)** to dynamically connect tools and generate structured learning paths, resources, documents, and calendar schedules.

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [What's New](#-whats-new-mcp-upgrade)
- [How It Works](#-how-it-works)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Setup Instructions](#-setup-instructions)
- [What is MCP?](#-what-is-mcp)
- [AI Agent Logic](#-ai-agent-logic)
- [Scheduling Rules](#-scheduling-rules)
- [Document Format](#-document-format)
- [Calendar Events](#-calendar-events)
- [Important Rules](#-important-rules)
- [Example](#-example)
- [Why This Matters](#-why-this-matters)
- [Future Improvements](#-future-improvements)
- [Contributing](#-contributing)

---

## 📌 Overview

This project upgrades the traditional AI workflow by integrating **MCP**, enabling scalable and modular tool usage.

### 📌 Features

The agent can:

- 📅 Create day-wise learning plans  
- 🔍 Fetch real learning resources (with actual URLs)  
- 📄 Generate structured Google Docs  
- 🗓️ Schedule sessions in Google Calendar  

All from a single prompt.

---

## ✨ What's New (MCP Upgrade)

- 🔌 MCP-based tool integration (standardized & scalable)
- ⚡ Dynamic connection to external tools via MCP servers
- 🧠 Improved reasoning using Mistral AI
- 🔄 Decoupled architecture (agent ≠ tools)

---

## 🧠 How It Works

The workflow follows this sequence:

```
Chat Trigger → AI Agent → MCP Client → External Tools
```

1. User sends a prompt via chat trigger
2. AI Agent (Mistral) processes the request
3. MCP Client connects to external tools
4. Tools execute actions (search, create docs, schedule events)
5. Results returned to user

---

## 🏗️ Architecture

### Core Nodes

- **Chat Trigger** - Entry point for user requests
- **AI Agent** - Decision-making and planning engine
- **Mistral Cloud Chat Model** - LLM for reasoning
- **MCP Client Tool** - Interface to external tools

### Workflow Diagram

![Learning Path Generator Workflow](screenshots/Workflow.png)

### Workflow JSON

Import the `Learning Path Genarator-MCP.json` file directly into n8n to set up the complete workflow.

---

## ⚙️ Tech Stack

- n8n (automation)
- Mistral AI (mistral-medium)
- MCP (Model Context Protocol)
- Composio MCP Server (or any MCP provider)

---

## 🔧 Setup Instructions

### Prerequisites

- n8n instance running
- Mistral AI API key
- MCP Client access (e.g., Composio)

### Step 1: Clone Repository

```bash
git clone https://github.com/jamisriram/learning-path-generator-MCP.git
cd learning-path-generator-MCP
```

### Step 2: Import Workflow

1. Open n8n
2. Click **Import Workflow**
3. Upload `Learning Path Genarator-MCP.json` file

### Step 3: Configure Credentials

#### 🔹 Mistral AI

1. Get API key from [Mistral AI Console](https://console.mistral.ai)
2. In n8n, navigate to **Credentials**
3. Add new credential: **Mistral Cloud API**
4. Paste your API key

#### 🔹 MCP Client Setup

1. Add **MCP Client Tool** node to your workflow
2. Configure the following:

| Setting | Value |
|---------|-------|
| **Endpoint URL** | `https://connect.composio.dev/mcp` |
| **Authentication** | Header Auth (Bearer Token) |
| **Tools** | Select from MCP server catalog |

3. Select required tools (Web Search, Google Docs, Google Calendar)

---
## 🔌 What is MCP?

**MCP (Model Context Protocol)** is a standardized protocol for how AI agents interact with external tools and data sources.

### Traditional vs. MCP Approach

**❌ Traditional Architecture:**
```
AI → Docs API
AI → Calendar API
AI → Search API
(Direct, tightly coupled)
```

**✅ MCP Architecture:**
```
AI → MCP Client → MCP Server → Tools
(Modular, scalable, decoupled)
```

### 🎯 Benefits of MCP

| Benefit | Description |
|---------|-------------|
| 🔄 **Plug-and-Play Tools** | Add/remove tools without rewriting agent logic |
| 📦 **Centralized Integrations** | Single point of tool management |
| 🚀 **Easier Scaling** | Add new tools as needed |
| 🧩 **Modular Architecture** | Separate concerns (agent vs. tools) |
| 🔧 **Less Maintenance** | Standardized interfaces |

---
## 🧾 AI Agent Logic

The agent follows these steps to generate learning paths:

1. **Plan Curriculum** - Structure content from beginner to advanced
2. **Determine Start Date** - Parse user input for start date
3. **Search Resources** - Query web for real learning materials
4. **Extract URLs** - Fetch actual resource links
5. **Create Document** - Generate structured Google Doc
6. **Insert Content** - Add curriculum with learning points
7. **Schedule Events** - Create calendar entries with reminders
8. **Return Output** - Provide final consolidated results

---
## 📅 Scheduling Rules

- **Duration:** 2 hours per day
- **Time:** 11:00 AM – 1:00 PM
- **Timezone:** +05:30 (IST)

---

## 📄 Document Format

Each learning path document follows this structure:

```markdown
Day 1: Topic Name

Description: [Detailed topic overview]

Key Learning Points:
- Point 1
- Point 2
- Point 3

Reference Links:
- Video: https://...
- Article: https://...
- Documentation: https://...

Duration: 2 hours
```

---

## 🗓️ Calendar Events

Calendar entries are created with:

| Field | Details |
|-------|---------|
| **Title** | Day X: Topic Name |
| **Description** | Includes all reference links (full https URLs) |
| **Time** | 11:00 AM – 1:00 PM |
| **Timezone** | +05:30 |
| **Reminders** | Auto-enabled |

---

## ⚠️ Important Rules

1. ✅ All links **MUST** be full URLs (e.g., `https://example.com`)
2. ✅ No link titles — only direct URLs
3. ✅ Each day must include:
   - Video resource
   - Article resource
   - Documentation link
4. ✅ Calendar descriptions must contain all reference links
5. ✅ Maintain consistent formatting across all documents

---

## 🧪 Example

### Input

```
Create a 5-day React learning plan starting tomorrow
```

### Output

- 📄 **Google Doc** with full structured roadmap including resources
- 🗓️ **5 calendar events** scheduled with learning materials
- 🔗 **Real learning resource links** for each day

---
## 🚀 Why This Matters

This project demonstrates how MCP enables:

- ✅ **Cleaner AI Architecture** - Separation of concerns
- ✅ **Scalable Tool Integrations** - Add tools without rewiring
- ✅ **Production-Ready AI Systems** - Enterprise-grade patterns
- ✅ **Reduced Maintenance** - Standardized protocols

---

Made with ❤️ using n8n + Google Gemini + MCP (Composio)