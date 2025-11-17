# Traffic Signal Optimization with LLM using Prompt Engineering & Multi-Modal Features  
_A POSTECH UGRP Project_  

## Overview
This repository contains the implementation and experimental results of the POSTECH UGRP project **“Traffic Signal Optimization Using Large Language Models (LLMs) with Prompt Engineering and Multi-Modal Features.”**  
The project explores whether LLMs — traditionally used for text generation — can be applied to **real-world optimization tasks**, specifically **traffic signal scheduling**.

By integrating **TextGrad**, **SUMO simulation**, and **GPT-4o mini**, our system iteratively improves traffic signal phases to reduce congestion at a real intersection in Pohang, South Korea.


---

## Research Motivation
Modern urban environments suffer from **increasing traffic congestion**.  
Traditional traffic optimization algorithms require complex modeling and domain-specific tuning.

This project investigates:

- Can LLMs optimize **traffic signal cycles** through natural language reasoning?
- Can **TextGrad** provide gradient-like improvement loops without numerical derivatives?
- How well can LLM-based reasoning integrate with **SUMO traffic simulation**?

---

## Theoretical Background

### **1. TextGrad**
Instead of numerical gradients, a model updates its inputs (prompts) through **textual feedback**.  
The process:

1. Run prompt → get model's output  
2. Evaluate output (loss system prompt)  
3. LLM returns improved prompt  
4. Iterate

This allows LLMs to optimize tasks **without backpropagation**.

### **2. SUMO (Simulation of Urban Mobility)**
SUMO provides microscopic traffic simulation.  
We model:

- A real 6-way intersection (Yeonsan Intersection, Busan)
- 14 traffic signal phases
- Poisson-distributed vehicle arrivals
- Route-level vehicle flow constraints

---

## Target Intersection: Yeonsan Intersection (Busan)
Key characteristics:

- 6-way major intersection  
- 14 signal phases  
- Multi-directional lane flows  
- High real-world congestion

SUMO files in this repository reproduce the geometry and traffic flows using:

- Lane definitions  
- Route distributions  
- Signal phase plans  

---

**Step-by-step process:**

1. **Initial signal phases** provided to LLM  
2. LLM generates a new signal timing proposal  
3. Parser extracts numeric values  
4. SUMO simulates traffic results  
5. Loss System Prompt evaluates the result  
6. TextGrad updates the prompt  
7. Repeat for N iterations

---

## Experiment Results

### **Optimization Performance**

| Metric | Initial | Best (Iter. 47) | Improvement |
|--------|---------|------------------|-------------|
| **Traffic Value (waitingTime + departDelay)** | 348.72 | 284.69 | **18% ↓** |
| **Simulation duration** | 5668 steps | 4653 steps | **17% ↓** |

### ** Key Findings**
- LLM successfully adjusted the duration of multiple signal phases  
- TextGrad enabled steady, monotonic improvement of traffic metrics  
- The system converged around iteration ~47  
- Demonstrated potential for **LLM-driven urban optimization**

---

## 📝 Prompt Design

### **System Prompt**
Defines:
- Traffic metric definition  
- Signal phase meaning & format  
- Vehicle distribution  
- Output constraints  

### **Role Prompt**
Declares LLM as a **traffic engineering expert**.

### **Loss System Prompt**
Evaluates:
- Did LLM follow the system rules?  
- Did performance improve?  
- How to update the next signal cycle?  

---

## Expected Applications
1. **Scalability to various fields**
   - Urban planning  
   - Scheduling/optimization  
   - Scientific computation  

2. **High Accessibility**
   - Natural language–based traffic control  
   - No specialized software skills needed  
