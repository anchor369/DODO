# DODO — Desktop AI Assistant

DODO is an experimental personal desktop-assistant project exploring voice interaction, LLM-powered responses, Windows application and system automation, file operations, and companion-style interaction.

The repository preserves multiple prototypes and iterations rather than presenting them as one fully integrated release. The goal of this documentation is to make the project understandable and navigable without hiding its experimental history.

## Project highlights

- **Voice interaction:** speech-recognition and text-to-speech components appear across the assistant prototypes.
- **LLM integration:** the primary desktop assistant iteration uses LangChain with Google's Gemini API.
- **Desktop automation:** Windows-oriented modules interact with applications, processes, keyboard/mouse input, audio, and display settings.
- **File workflows:** prototype modules explore file handling and document-related operations.
- **Remote input experiments:** a separate FastAPI WebSocket server/client pair relays commands between connected machines.
- **Companion interface experiments:** the repository includes avatar and Java-based desktop companion prototypes.

## Technology observed in the repository

Python, LangChain, Gemini API, FastAPI, WebSockets, SpeechRecognition, pyttsx3, PyAutoGUI, psutil, Pillow, pystray, Windows APIs / pywin32, and Java.

Dependencies differ between prototypes. There is no single root dependency manifest that guarantees every historical iteration can be installed together.

## Repository guide

| Path | Purpose |
|---|---|
| `apps/` | Main desktop-assistant iterations and supporting modules |
| `apps/DODO-LATEST-03042025_1.py` | A substantial Windows desktop assistant iteration |
| `prototype 1/dodobuddy/` | Modular companion prototype: conversation, persona, command, and response components |
| `avatar/` | Avatar and companion experiments |
| `protype/` | Earlier client/server prototype (directory spelling retained) |
| `socket/` | WebSocket-based remote command experiments |
| `client.py`, `server.py` | Small remote input relay prototype |
| `LLM_Quantization.txt` | Notes on LLM quantization |

## Getting started

### 1. Clone

```bash
git clone https://github.com/anchor369/DODO.git
cd DODO
```

### 2. Choose a prototype

The repository contains multiple versions with different dependencies and capabilities. Start by reviewing the selected script and its imports. The main desktop-assistant iteration under `apps/` is Windows-specific: it imports Windows registry, COM, audio, and process-control libraries.

Create an isolated environment:

```bash
python -m venv .venv
```

Activate it:

- Windows PowerShell: `.venv\\Scripts\\Activate.ps1`
- macOS / Linux: `source .venv/bin/activate`

Install only the dependencies required by the prototype you intend to run. For the app collection, inspect `apps/requirements.txt`; it is a partial, prototype-specific list, not a complete universal lockfile.

### 3. Configure the model API

The assistant code loads a Gemini API key from an environment variable named `GEMINI_API_KEY`. Set it in your local environment or an untracked `.env` file before running a compatible prototype.

Never commit API keys, tokens, logs containing personal data, or private files. The root `.env.example` lists the environment variables used by the credential-aware versions. Copy it to `.env` locally and fill in your own values. The desktop/network-share prototypes use `GEMINI_API_KEY`, `SMB_USERNAME`, and `SMB_PASSWORD`; some older iterations may require additional configuration.

## Remote WebSocket experiment

The small root-level client/server pair demonstrates command forwarding between connected clients:

- `server.py` exposes a FastAPI WebSocket endpoint at `/ws`.
- `client.py` connects to a configured server address and maps received text commands to local keyboard/mouse actions.

This is a prototype, not a secure remote-control product. Do not expose it to the public internet. It currently has no authentication, authorization, encryption configuration, or robust command validation. Use only on a trusted isolated network and with machines you own.

## Safety and platform notes

- Desktop automation can open, close, or control applications and may affect unsaved work. Review actions before running.
- Several modules are Windows-only and will not run unchanged on macOS or Linux.
- Keep API credentials in environment variables and exclude local logs, caches, and personal data from commits.
- Treat old scripts as historical experiments until dependencies and runtime behavior are checked.

## Development roadmap

1. Select one canonical assistant entry point and label older versions as prototypes.
2. Consolidate dependency declarations and add a reproducible setup guide.
3. Separate speech, model, command-routing, and desktop-control layers.
4. Add explicit user confirmation for consequential desktop actions.
5. Add unit tests with mocked OS and model integrations.
6. Add screenshots and a short demonstration of verified workflows.

## Project status

DODO is a substantial collection of assistant and automation experiments. The repository documents explored capabilities; it should not be interpreted as a single production-ready application or as proof that every prototype currently runs end-to-end.
