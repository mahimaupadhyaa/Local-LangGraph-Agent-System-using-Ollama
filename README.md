# LangGraph Lessons

A collection of practical examples demonstrating how to build workflows, loops, memory, tools, and agents using LangGraph and LangChain.

## Features

This project includes:

1. Simple conditional edge graphs
2. Looping workflows
3. Stateful graph execution
4. LLM integration with Ollama
5. Conversation memory
6. REACT-style agents with tools
7. Document drafting agents

---

# Requirements

Install the required dependencies:

```bash
pip install langgraph langchain langchain-core langchain-ollama
```

You also need:

- Python 3.10+
- Ollama installed locally
- A downloaded Ollama model such as:

```bash
ollama pull qwen2.5
```

---

# Imports Used

```python
from typing import TypedDict, Dict, List, Union, Annotated, Sequence, Any
from langgraph.graph import StateGraph, START, END
import operator
import random

from langchain_core.tools import tool
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode

from langchain_ollama import ChatOllama
from langchain_core.messages import (
    HumanMessage,
    AIMessage,
    ToolMessage,
    BaseMessage,
    SystemMessage
)
```

---

# Lesson 1 — Simple Conditional Edge Graph

This example demonstrates:

- Conditional routing
- Multiple nodes
- Arithmetic workflows
- Shared state management

## Concepts

- `StateGraph`
- `add_conditional_edges`
- Routers
- State updates

## Flow

```text
START
  ↓
router1
  ├── adder1
  └── subtractor1
        ↓
     router2
       ├── adder2
       └── subtractor2
              ↓
             END
```

## Example

```python
response = agent1.invoke(agent1_shared_state)
print(response)
```

---

# Lesson 2 — Simple Looping Graph

This example demonstrates:

- Graph loops
- Counters
- Dynamic state accumulation

The graph repeatedly generates random numbers until a stopping condition is reached.

## Concepts

- Looping edges
- Conditional continuation
- Aggregated state with `Annotated[List[int], operator.add]`

---

# Lesson 3 — Number Guessing Loop Agent

This graph creates a guessing game agent.

## Features

- Random target number
- Dynamic bounds
- Guess evaluation
- Max attempts handling

## Workflow

```text
setup_guesser
      ↓
number_guesser
      ↓
evaluate_guess
      ↓
 continue? ── yes ──> number_guesser
      │
      no
      ↓
     END
```

---

# Lesson 4 — Integrating an LLM into LangGraph

This example introduces:

- `ChatOllama`
- Message-based state
- LLM node execution

## Example

```python
llm = ChatOllama(model="qwen2.5:latest")
```

The graph processes user messages and returns model responses.

---

# Lesson 5 — LLM with Conversation Memory

This lesson extends the previous graph by adding memory.

## Features

- Persistent conversation history
- Human + AI message tracking
- Conversation logging to file

## Output

A `logging.txt` file is created with the full conversation transcript.

---

# Lesson 6 — Simple REACT Agent

This lesson demonstrates:

- Tool calling
- Agent loops
- REACT-style workflows

## Included Tool

```python
@tool
def add(a: int, b: int) -> int:
    return a + b
```

## Agent Workflow

```text
User Input
    ↓
LLM Agent
    ↓
Tool Needed?
 ├── Yes → Tool Node → Agent
 └── No  → END
```

---

# Lesson 7 — Document Drafter Agent

A more advanced multi-step agent that:

- Updates document content
- Saves documents
- Uses tools dynamically
- Maintains agent interaction loops

## Included Tools

### update_document

Updates the current document state.

### save_document

Saves the document to a `.txt` file.

## Features

- Interactive drafting
- Stateful editing
- Tool-driven workflow
- Persistent document storage

---

# Running the Project

Run the Python file:

```bash
python main.py
```

---

# Generated Files

The scripts generate:

| File | Purpose |
|---|---|
| `graph1.png` | Conditional graph visualization |
| `graph2.png` | Loop graph visualization |
| `graph3.png` | Guessing graph visualization |
| `graph4.png` | LLM graph visualization |
| `graph5.png` | Memory graph visualization |
| `graph6.png` | REACT graph visualization |
| `graph7.png` | Document agent visualization |
| `logging.txt` | Conversation log |

---

# Key LangGraph Concepts Covered

- StateGraph
- Nodes
- Edges
- Conditional edges
- Loops
- Shared state
- Memory
- Tool calling
- REACT agents
- LLM integration

---

# Suggested Improvements

You can extend this project with:

- Streaming responses
- Multi-agent systems
- RAG pipelines
- Vector databases
- Human-in-the-loop workflows
- API integrations
- Web interfaces with FastAPI or Streamlit

---

# License

This project is for educational purposes.

---

# Author Notes

This repository is a strong beginner-to-intermediate walkthrough for learning LangGraph by building progressively more advanced workflows and agents.
