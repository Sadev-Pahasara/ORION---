# ORION — Personal AI Assistant

<p align="center">
  <img src="assets/orion-logo.png" alt="ORION Logo" width="180"/>
</p>

<h3 align="center">Your Personal Intelligence. Your Digital Universe.</h3>

<p align="center">
  A lightweight, intelligent desktop AI assistant built for Windows.
  Designed to bring AI, automation, and productivity together in one futuristic interface.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white" />
  <img src="https://img.shields.io/badge/Interface-PySide6-41CD52?style=for-the-badge&logo=qt&logoColor=white" />
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" />
</p>

---

## Overview

**ORION** is a personal AI assistant designed to make everyday computer interactions smarter, faster, and more intuitive.

Built with Python, ORION aims to combine local system automation, conversational intelligence, and AI-powered assistance in a single desktop application.

Rather than depending entirely on cloud-based AI services, ORION follows a hybrid-ready architecture that prioritizes lightweight local operations while allowing integration with external AI providers and local language models.

The ultimate vision is to create a personal digital assistant that understands commands, assists with everyday tasks, and evolves into a more capable intelligent system.

## Vision

- Build a personalized AI assistant for desktop environments.
- Enable natural interactions through text and voice.
- Automate repetitive computer tasks safely.
- Support local AI models for greater control and privacy.
- Create an extensible architecture for future AI capabilities.
- Deliver a futuristic, responsive, and intuitive user experience.

## Core Features

The following represents the planned feature set.

| Feature | Description |
|---|---|
| AI Chat Interface | Interact with ORION through a conversational interface. |
| Smart Commands | Execute predefined local commands. |
| Application Launcher | Open approved desktop applications. |
| Website Navigation | Launch frequently used websites. |
| Voice Interaction | Support speech input and voice responses. |
| AI Integration | Connect to hosted AI providers. |
| Local AI | Integrate local language models through Ollama. |
| Conversation History | Store and retrieve conversations using SQLite. |
| Task Automation | Perform approved desktop operations with confirmation. |
| Error Handling | Handle invalid commands and unexpected failures. |

## Technology Stack

| Technology | Purpose |
|---|---|
| Python 3.12+ | Core application development |
| PySide6 | Desktop graphical interface |
| SQLite | Local data storage |
| Ollama | Optional local LLM integration |
| Python-dotenv | Environment configuration |
| Git & GitHub | Version control |

## Architecture

ORION follows a modular architecture to keep the application maintainable and expandable.

```text
                 ORION AI ASSISTANT
                         |
              +----------+----------+
              |                     |
          Desktop UI           Intelligence
           (PySide6)             Layer
              |                     |
              |              +------+------+
              |              |             |
              |         Local Logic    AI Providers
              |              |             |
              |              |        +----+----+
              |              |        |         |
              |              |     Hosted    Ollama
              |              |       AI      Local AI
              |              |
              +--------------+
                     |
                Action Layer
                     |
             +-------+-------+
             |       |       |
           Apps   Websites  Tasks
                     |
                SQLite Storage
```

### Modular Components

- **Interface Layer:** Handles the desktop interface and user interactions.
- **Intelligence Layer:** Processes user input and determines how requests should be handled.
- **Provider Layer:** Manages optional hosted and local AI integrations.
- **Action Layer:** Executes approved system operations.
- **Voice Layer:** Handles future speech recognition and voice output.
- **Storage Layer:** Maintains settings, conversations, and application data.

## Project Structure

Proposed modular directory structure:

```text
ORION/
│
├── assets/
│   ├── images/
│   ├── icons/
│   └── animations/
│
├── core/
│   ├── assistant.py
│   ├── command_processor.py
│   └── intelligence.py
│
├── providers/
│   ├── base_provider.py
│   ├── local_provider.py
│   └── cloud_provider.py
│
├── actions/
│   ├── app_launcher.py
│   ├── browser.py
│   └── system_actions.py
│
├── voice/
│   ├── speech_recognition.py
│   └── speech_output.py
│
├── database/
│   ├── database.py
│   └── models.py
│
├── ui/
│   ├── main_window.py
│   ├── components/
│   └── styles/
│
├── config/
│   └── settings.py
│
├── .env.example
├── .gitignore
├── main.py
├── requirements.txt
└── README.md
```

## Getting Started

### Prerequisites

- Windows 10 or Windows 11
- Python 3.12 or later
- pip package manager
- Git

Ollama is optional and can be installed when local AI integration is configured.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/YOUR_USERNAME/ORION.git
```

**2. Navigate to the project directory**

```bash
cd ORION
```

**3. Create a virtual environment**

```bash
python -m venv venv
```

**4. Activate the environment**

```bash
venv\Scripts\activate
```

**5. Install dependencies**

```bash
pip install -r requirements.txt
```

**6. Configure environment variables**

Create a `.env` file using `.env.example` as a reference.

**7. Launch ORION**

```bash
python main.py
```

## Local AI Integration

ORION is designed to support local language models through [Ollama](https://ollama.com/).

This allows AI inference to run locally without requiring a cloud API for local model requests.

Example model setup:

```bash
ollama pull gemma3:1b
```

The application can communicate with the local Ollama API through:

```text
http://localhost:11434/api
```

Actual model selection will depend on available system memory and hardware.

## User Interface Design

ORION follows a futuristic desktop interface concept.

**Design direction:**
- Dark futuristic interface.
- Neon cyan and blue accent colors.
- Minimal and modern typography.
- Animated audio waveform.
- Smooth interface transitions.
- Interactive assistant visualization.
- Clean conversational layout.

## Development Roadmap

The development is organized into multiple phases.

- [ ] **Phase 01 — Foundation**
  - Desktop application setup.
  - Main interface.
  - Text-based interaction.
  - Local command processing.
  - SQLite integration.
  - Application and website launching.

- [ ] **Phase 02 — Voice Intelligence**
  - Speech recognition.
  - Text-to-speech.
  - Voice interaction.
  - Animated waveform synchronization.

- [ ] **Phase 03 — AI Integration**
  - Hosted AI provider integration.
  - Ollama local model integration.
  - Context-aware conversations.
  - Provider management.

- [ ] **Phase 04 — Smart Automation**
  - Advanced system commands.
  - Controlled desktop automation.
  - User confirmation mechanisms.
  - Improved task execution.

- [ ] **Phase 05 — ORION 1.0**
  - UI refinement.
  - Performance optimization.
  - Improved reliability.
  - Testing and documentation.
  - Initial stable release.

## Privacy & Security

ORION is designed with user control in mind.

- Prioritize local processing where practical.
- Keep API credentials outside source control.
- Restrict system operations to approved actions.
- Require confirmation for sensitive operations.
- Provide clear error handling.
- Avoid executing arbitrary commands from AI-generated responses.

## Project Status

**Development Stage:** Initial development / planned architecture.

ORION is an evolving project. Features listed in the roadmap represent development goals and should not be considered implemented until released.

## Future Vision

ORION aims to become more than a conventional chatbot.

The long-term goal is to develop an intelligent desktop companion capable of understanding user intent, assisting with daily workflows, managing approved system operations, and providing personalized AI experiences.

**One assistant. Multiple capabilities. A smarter digital environment.**

---

<p align="center">
  <b>ORION</b>
  <br/>
  Your Personal Intelligence.
  <br/><br/>
  Built with Python.
</p>
