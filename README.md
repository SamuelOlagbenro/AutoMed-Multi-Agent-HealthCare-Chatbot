# 🩺 AutoMed – Multi-Agent AI Healthcare Chatbot

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/AG2-AutoGen-6A5ACD?style=for-the-badge" />
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" />
  <img src="https://img.shields.io/badge/GPT--4.1-10A37F?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/LLM-Orchestration-0A66C2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Multi--Agent-AI-8A2BE2?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Python--dotenv-000000?style=for-the-badge&logo=dotenv&logoColor=white" />
</p>

An AI-powered healthcare chatbot built with AG2 (AutoGen) and OpenAI GPT-4.1, designed to simulate collaborative healthcare consultations through multiple specialized AI agents.

Instead of relying on a single AI assistant, AutoMed uses a multi-agent architecture where different agents perform specific tasks, including symptom analysis, medication recommendations, and consultation guidance.

The project demonstrates how multi-agent collaboration can be used to build structured, task-oriented AI applications in the healthcare domain.



## 🚀 Project Overview

AutoMed is a multi-agent conversational AI system that coordinates specialized AI agents to process user-reported symptoms and generate structured healthcare guidance.

Each agent has a clearly defined responsibility, allowing the system to break down a healthcare-related request into smaller tasks and process them through an organized conversation.

The system uses AG2’s ConversableAgent, GroupChat, and GroupChatManager to coordinate communication between agents.

## ✨ Key Features

* Multi-Agent Collaboration: Multiple specialized AI agents work together to handle healthcare-related queries.
* Symptom Analysis: An AI agent evaluates symptoms provided by the user and generates possible explanations.
* Medication Guidance: A pharmacy agent provides medication-related suggestions based on the symptom analysis.
* Consultation Guidance: A consultation agent determines whether professional medical attention may be necessary.
* Structured Agent Communication: AG2 GroupChat coordinates interactions between specialized agents.
* Controlled Conversation Flow: Round-robin speaker selection and conversation limits help manage agent interactions.
* Mental Health Chatbot Exercise: Includes an additional implementation involving emotion analysis and self-care recommendations.

## 🧠 Multi-Agent Architecture

AutoMed consists of four specialized agents:

AI Agent	Responsibility
Patient Agent	Captures user symptoms and initiates the consultation.
Diagnosis Agent	Analyzes reported symptoms and suggests possible conditions.
Pharmacy Agent	Provides medication-related suggestions based on the analysis.
Consultation Agent	Provides a final consultation summary and recommends appropriate next steps.

## How It Works

1. User Input: The user describes their symptoms.
2. Symptom Analysis: The Diagnosis Agent evaluates the reported symptoms.
3. Medication Guidance: The Pharmacy Agent provides relevant medication suggestions.
4. Consultation Assessment: The Consultation Agent considers whether professional medical attention is required.
5. Final Response: The system provides a structured consultation response.

Architecture Workflow

          USER
            |
            v
      PATIENT AGENT
            |
            v
     DIAGNOSIS AGENT
            |
            v
      PHARMACY AGENT
            |
            v
   CONSULTATION AGENT
            |
            v
      FINAL RESPONSE

AG2’s GroupChat and GroupChatManager coordinate the interactions between the specialized agents.

## 🛠️ Tech Stack

Programming Language

* Python

AI & Agent Framework

* AG2 (AutoGen)
* OpenAI GPT-4.1
* Multi-Agent Systems
* LLM Orchestration

Libraries & Tools

* OpenAI Python SDK
* Python-dotenv
* Logging
* Jupyter Notebook

💻 Installation & Setup

1. Clone the Repository

git clone https://github.com/YOUR_USERNAME/AutoMed-Multi-Agent-Healthcare-Chatbot.git
cd AutoMed-Multi-Agent-Healthcare-Chatbot

2. Install Dependencies

pip install autogen==0.7 openai==1.64.0 python-dotenv==1.1.0

3. Configure Your OpenAI API Key

Create a .env file in your project directory:

OPENAI_API_KEY=your_openai_api_key

Keep your API key private. Never upload your .env file to GitHub.

4. Run the Project

Open the Jupyter Notebook:

jupyter notebook

Run the notebook cells sequentially and provide your OpenAI API key through the environment configuration.

## 📁 Project Structure

AutoMed-Multi-Agent-Healthcare-Chatbot/
│
├── Build Multi-Agent Chatbot with AG2 AutoGen for Healthcare.ipynb
│
├── .env.example
├── .gitignore
│
└── README.md

## 🧩 Additional Exercise: AI Mental Health Chatbot

The notebook also explores an additional multi-agent healthcare application focused on mental health support.

It introduces three specialized agents:

AI Agent	Responsibility
Patient Agent	Captures the user’s emotional concerns and experiences.
Emotion Analysis Agent	Identifies and summarizes dominant emotions.
Therapy Recommendation Agent	Suggests relaxation techniques and self-care strategies based on the emotional analysis.

This exercise demonstrates how the same multi-agent architecture can be adapted to different healthcare-related use cases.

## 🎯 Learning Objectives

Through this project, I explored:

* Building collaborative AI systems with AG2 (AutoGen).
* Designing specialized AI agents with distinct responsibilities.
* Implementing agent-to-agent communication.
* Integrating OpenAI language models into multi-agent workflows.
* Managing structured conversations using GroupChat.
* Coordinating multi-agent execution with GroupChatManager.
* Applying multi-agent architectures to healthcare-related use cases.

🔮 Potential Future Improvements

* Develop a web-based healthcare chatbot interface.
* Integrate trusted medical knowledge sources for retrieval-augmented generation (RAG).
* Implement stronger medical safety and response validation mechanisms.
* Add conversation history and session management.
* Introduce human-in-the-loop review by qualified healthcare professionals.
* Improve agent coordination and error handling.

⚠️ Medical Disclaimer

AutoMed is an educational AI project developed to demonstrate multi-agent AI orchestration.

It is not a certified medical diagnostic system and must not be used as a substitute for professional medical advice, diagnosis, or treatment.

AI-generated symptom assessments and medication suggestions may be inaccurate. Always consult a qualified healthcare professional before making medical decisions.

## 👨‍💻 Author

Samuel Olagbenro

Data Scientist | AI/ML Engineer | Generative AI & Agentic AI

* GitHub: https://github.com/samueleniola
* LinkedIn: https://www.linkedin.com/in/samuel-olagbenro-b27a433a0/
* Portfolio: https://datascienceportfol.io/Seniola961

⸻

⭐ If you find this project interesting, consider giving the repository a star!

Built with Python, AG2 (AutoGen), and OpenAI.
