
# AI-Powered Virtual Mall Assistant

## Project Overview

This project focuses on developing an AI-powered virtual assistant designed to improve the visitor experience in a shopping mall located in Istanbul, Türkiye.

The assistant, named **ASYA**, is designed as a digital receptionist that interacts with visitors through natural language conversations. It aims to provide information about stores, restaurants, facilities, and other mall services while helping visitors find their way around the building.

The project combines conversational AI, Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), backend development, and 3D character technologies.

<img width="960" height="600" alt="Ekran görüntüsü 2026-12-11 193352" src="https://github.com/user-attachments/assets/3b14f6d7-3d04-4b42-9866-1232853d8daf" />



## Project Goals

- Provide visitors with quick and accessible information about the shopping mall.
- Answer questions about stores, restaurants, facilities, and services.
- Support natural language interactions in multiple languages.
- Improve visitor engagement through a realistic 3D virtual assistant.
- Explore AI-powered solutions for personalized and context-aware conversations.

## Technologies & Tools

### Backend
- Python
- FastAPI
- PostgreSQL
- SQLAlchemy
- REST API

### Artificial Intelligence
- Large Language Models (LLMs)
- Retrieval-Augmented Generation (RAG)
- Convai
- OpenAI API

### 3D Character Development
- Unreal Engine
- C++
- MetaHuman

## System Architecture

### 1. Virtual Character

The virtual assistant was designed as a realistic digital human using MetaHuman technology in Unreal Engine.

The character serves as the visual interface through which visitors interact with the system.

<img width="269" height="255" alt="Ekran görüntüsü 2026-12-11 195027" src="https://github.com/user-attachments/assets/9c3a2d9c-ac0c-4600-91f5-74c789fd92fa" />


### 2. Conversational AI Integration

Convai was selected as the conversational AI platform to enable natural language interactions.

The system was designed to understand visitor questions and generate contextually relevant responses using LLM-based conversational capabilities.

<img width="1762" height="797" alt="Ekran görüntüsü 2025-09-11 150258" src="https://github.com/user-attachments/assets/48a109ad-53b7-451d-8c52-1809c600d39a" />


### 3. Backend Development

A backend architecture was developed using Python and FastAPI.

The backend was designed to manage shopping mall information and provide structured data through REST API endpoints.

PostgreSQL was used as the relational database, while SQLAlchemy was used for database interaction and ORM operations.

### 4. Retrieval-Augmented Generation (RAG)

A RAG-based approach was explored to improve response accuracy by grounding AI-generated answers in shopping mall-specific information.

The intended approach was to retrieve relevant information from the knowledge base before generating responses, reducing unsupported or inaccurate answers.

**Note:** The RAG architecture was part of the development and integration work; its complete production implementation was not finalized.

<img width="500" height="500" alt="Ekran görüntüsü 2025-09-11 150229" src="https://github.com/user-attachments/assets/4b8107ad-b4c6-40a9-8b21-c788c7f80ac9" />


## Key Features

### Conversational Visitor Assistance
- Answering visitor questions about stores, restaurants, and facilities.
- Providing information about shopping mall services.
- Supporting natural language-based interactions.

### Multilingual Interaction
- Turkish as the primary language.
- English and Arabic considered as additional supported languages.
- Language detection and language-switching capabilities explored during development.

### Character Interaction
- Realistic MetaHuman-based virtual receptionist.
- AI-powered conversational interaction through Convai.
- Integration between the Unreal Engine character and conversational AI services.

### Emergency-Related Conversation Scenarios
Conversation scenarios were designed for situations such as:
- Lost children.
- Emergency exits.
- First aid and assistance requests.
- Lost property inquiries.

**Note:** These scenarios were designed as conversational response flows and should not be considered fully integrated emergency management or security systems.

## My Contributions

As part of the software development team, my responsibilities included:

- Contributing to the backend architecture using Python and FastAPI.
- Working on PostgreSQL database structures and SQLAlchemy integration.
- Developing and organizing REST API functionality for shopping mall information.
- Researching and contributing to the integration of LLM-based conversational capabilities.
- Exploring RAG approaches for retrieving relevant information from structured and unstructured data sources.
- Participating in Convai integration and testing.
- Contributing to the communication design between the Unreal Engine virtual character and backend services.
- Supporting technical testing, troubleshooting, and system architecture discussions.

## Future Development

The following features were considered as potential future enhancements and were not fully implemented within the project scope:

- Complete production-level RAG integration with an extensive shopping mall knowledge base.
- Further improvements to multilingual conversation capabilities.
- Facial emotion recognition to adapt the assistant's responses based on visitors' expressions.
- More advanced personalization and context-aware interactions.
- Additional virtual characters to create more engaging conversational experiences.
- Further optimization of response times and system performance.

## Project Summary

This project explores how conversational AI and realistic virtual characters can be combined to create an interactive digital receptionist for shopping malls.

By bringing together backend technologies, LLM-based conversational systems, RAG concepts, and Unreal Engine MetaHuman technology, the project aims to demonstrate the potential of AI-powered virtual assistants in real-world customer-facing environments.
