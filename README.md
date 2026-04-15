# 🛍️ AI Conversational Sales Agent

## EY Techathon 6.0 Project
This project is an attempt to simulate how a real-world AI-powered sales assistant works behind the scenes. Instead of focusing only on chat responses, it explores the data, logic, and system design required to make intelligent sales decisions.

The idea is simple:
How can we combine data + modular agents to create a smooth and personalized shopping experience?

## 🚀 What this project does
The notebook builds a mini ecosystem where different components work together to simulate a customer journey:

- Generates realistic business datasets (customers, products, inventory, promotions)
- Performs basic analysis to understand patterns in the data
- Uses multiple “agents” to handle different parts of the sales process
- Connects everything through a central orchestrator

## 🤖 How it works

The system is designed using an agent-based approach, where each agent has a specific role:

- Recommendation Agent → suggests relevant products
- Inventory Agent → checks stock availability
- Payment Agent → simulates transactions
- Fulfillment Agent → handles delivery flow
- Loyalty Agent → manages rewards

All these are coordinated by a Sales Agent, which acts like the brain of the system.

## 🔄 End-to-End Flow
A typical interaction looks like this:

Recommendation → Inventory Check → Payment → Order Fulfillment → Loyalty Update

This structure reflects how modern conversational commerce systems operate in real applications.

## 🛠️ Tech Stack
Python
Pandas, NumPy
Jupyter Notebook

## 💡 Why this project matters
This project highlights:

- How data drives decision-making in AI systems
- The importance of modular design (agents)
- A practical approach to building intelligent workflows

It’s a simple implementation, but the concept can be scaled into:
Chatbots, E-commerce assistants, AI-driven customer platforms.

## 🔮 Future Improvements
Integrate LLM-based conversational interface, 
Connect with real-time databases, 
Deploy as a web application, 
add user interface for interaction.
