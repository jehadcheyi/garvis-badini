# GARVIS Badini

<p align="center">
  <img src="assets/images/banner.png" alt="GARVIS Badini desktop AI assistant" width="100%">
</p>

<p align="center">
  <strong>Your Desktop. Your Intelligence. Your Control.</strong><br>
  A modular desktop AI assistant that brings voice, AI models, memory, automation and connected services into one workspace.
</p>

<p align="center">
  <a href="https://github.com/jehadcheyi/garvis-badini/actions/workflows/tests.yml?query=branch%3Amain"><img src="https://github.com/RustamovAkrom/JARVIS/actions/workflows/tests.yml/badge.svg?branch=main" alt="Tests — main"></a>
  <a href="https://github.com/jehadcheyi/garvis-badini/actions/workflows/tests.yml?query=branch%3Aglm-ui-ux-modernization"><img src="https://github.com/RustamovAkrom/JARVIS/actions/workflows/tests.yml/badge.svg?branch=glm-ui-ux-modernization" alt="Tests — glm-ui-ux-modernization"></a>
  <img src="https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white" alt="Python 3.14">
  <img src="https://img.shields.io/badge/UI-PyQt6-41CD52?logo=qt&logoColor=white" alt="PyQt6">
  <img src="https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux-555" alt="Windows, macOS and Linux">
  <a href="https://github.com/jehadcheyi/garvis-badini/releases/latest"><img src="https://img.shields.io/github/v/release/RustamovAkrom/JARVIS?display_name=tag&sort=semver" alt="Latest release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="MIT License"></a>
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#capabilities">Capabilities</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#ai-engine-and-providers">AI providers</a> ·
  <a href="#connected-apps-and-mcp">Connected Apps & MCP</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#development">Development</a>
</p>

---

## Overview

GARVIS Badini is a cross-platform desktop AI assistant built to connect conversational AI with the user's desktop environment. It combines real-time voice interaction, configurable AI engines, persistent memory, computer tools, extensible plugins and external integrations in a single desktop application.

GARVIS Badini is designed around a separation of responsibilities:

- **The AI proposes; the application enforces.** Models can request declared tools, but local runtime code validates and dispatches every operation.
- **Capabilities are explicit.** Tool availability depends on the selected engine, permissions, application mode and enabled integrations.
- **Extensions are modular.** Core services, built-in actions, plugins and connected apps have separate responsibilities.
- **User data is persistent.** Configuration, conversations, memory, tasks, logs and plugin data are stored separately from replaceable application files.
- **The interface is operational, not decorative.** The HUD, chat, activity, system telemetry, project workspace, editor and terminal are integrated into the application workflow.

GARVIS Badini is actively developed. The repository's default branch is `main`; this README describes the implementation in the `glm-ui-ux-modernization` development branch. Stable packaged releases are currently produced for Windows. macOS and Linux users can run the application from source, subject to platform-specific limitations.

## Capabilities

### Voice and conversation

- Real-time voice conversations with Gemini Live.
- Text-based chat with persistent conversation history.
- Streaming speech responses and interruption controls.
- Microphone selection, audio output configuration and push-to-talk.
- Optional local **Hey GARVIS Badini** wake-word detection.
- Configurable assistant identity and voice.
- File, image and screenshot attachments for contextual requests.

Wake-word detection can run locally. This does not make the entire conversation pipeline offline: audio and prompts are processed by the currently selected engine.

### Vision and desktop interaction

- Screen capture and visual question answering.
- Webcam capture for supported camera workflows.
- Application launching and URL opening.
- Screen inspection and supported UI element discovery.
- Mouse, keyboard, clipboard and window operations.
- Supported operating-system controls such as volume and brightness.
- Approval gates for selected high-impact operations.

Computer interaction is permission-controlled. Chat mode blocks mutating computer actions; Agent mode enables eligible operations only when the relevant permissions are granted. Platform APIs and desktop-session restrictions affect feature availability.

### AI-assisted workspace

- Select a project directory and browse its files.
- Read project files and inspect the active editor context.
- Open files in the built-in editor or the system application.
- Start terminal sessions in the selected project directory.
- Use coding tools to create, explain, modify and run code.
- Process supported documents, spreadsheets, images, media and archives.

The project workspace's dedicated file-reading capability is scoped to the selected project. Other coding and file tools can have write or execution capabilities and are governed separately.

### Memory and productivity

- Separate persistent conversations and long-term memory.
- Search and manage saved memory entries.
- Background research tasks with status, results and cancellation.
- Topic monitoring and timed reminders.
- Task reports and persistent task workspaces.
- Optional productivity features provided by plugins.

Chat history and long-term memory are different data stores. Removing one does not automatically remove the other.

### HUD and system monitoring

- Animated orbital assistant interface and live status.
- CPU, memory, network and supported GPU/temperature telemetry.
- Resource history and diagnostic views.
- Chat, conversations, activity and background task panels.
- Project explorer, editor and terminal.
- Optional live dashboards provided by plugins.

Sensor availability depends on the host hardware, drivers and operating system. Unsupported metrics may display as unavailable.

### Remote access

GARVIS Badini provides optional remote workflows, including a paired-device Remote Dashboard and a Telegram Remote plugin. They use different connection models and have separate configuration and security requirements. Review [Remote access security](#remote-access-security) before enabling them.

## Architecture

GARVIS Badini uses a layered architecture. The desktop UI presents state and collects input; the runtime coordinates sessions; AI engines handle conversation; registries expose approved tools; and core services manage persistence, permissions and execution.

### High-level flow

```mermaid
flowchart TD
    USER["User input<br/>Voice · Text · Files · Screen"] --> UI["Desktop UI<br/>PyQt6"]
    UI --> RUNTIME["GARVIS Badini Runtime"]
    RUNTIME --> ENGINE{"AI engine"}
    ENGINE --> LIVE["Gemini Live"]
    ENGINE --> PIPE["Pipeline Engine"]
    PIPE --> STT["Speech-to-text"]
    STT --> LLM["Language model"]
    LLM --> TTS["Text-to-speech"]
    LIVE --> TOOLS["Tool declarations"]
    TTS --> TOOLS
    TOOLS --> REGISTRY["Tool registries"]
    REGISTRY --> CORE["Core services"]
    REGISTRY --> ACTIONS["Built-in actions"]
    REGISTRY --> PLUGINS["Plugins"]
    REGISTRY --> APPS["Connected Apps / MCP"]
    CORE --> POLICY["Permissions · Confirmation · Runtime policy"]
    ACTIONS --> POLICY
    PLUGINS --> POLICY
    APPS --> POLICY
    POLICY --> OS["Desktop and operating system"]
    POLICY --> SERVICES["External services"]
    OS --> RESULT["Tool results"]
    SERVICES --> RESULT
    RESULT --> RUNTIME
    RUNTIME --> DATA["Persistent user profile"]
