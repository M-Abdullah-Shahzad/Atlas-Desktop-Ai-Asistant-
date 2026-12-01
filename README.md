# Atlas Desktop AI Assistant

![Python](https://img.shields.io/badge/Python-3.11%20%7C%203.12-blue?logo=python) ![Desktop](https://img.shields.io/badge/Desktop-PyQt6-41CD52) ![Voice](https://img.shields.io/badge/Voice-Gemini%20Live-blue) ![API](https://img.shields.io/badge/Backend-FastAPI-009688)

**Atlas** is a personal desktop assistant built around natural voice interaction, a PyQt6 HUD and a collection of computer, file, browser and connected-service tools. It uses Gemini Live for real-time voice conversations and can expose selected controls through a FastAPI phone dashboard.

## Demo video

[Watch the Atlas desktop assistant demo on LinkedIn](https://lnkd.in/p/dDmDtEUK)

> Atlas is actively developed. Available actions depend on the operating system, installed applications, API credentials, integration setup and permission policy. Review and understand actions before granting access.

## Core capabilities

- Real-time voice and typed interaction.
- PyQt6 desktop HUD with listening, thinking, speaking and status states.
- Screen and camera understanding when enabled and consented to.
- Supported desktop, browser and file-management actions.
- File and document workflows for common formats.
- Web search and browser interaction.
- Optional WhatsApp, Gmail, Spotify and YouTube integrations.
- System monitoring and configurable proactive assistance.
- FastAPI dashboard with remote command and permission controls.
- Read-only MetaTrader 5 market data and technical analysis integration.

**Trading safety:** the documented MetaTrader 5 integration is read-only; it does not place orders or manage positions.

## High-level architecture

```mermaid
flowchart TD
 U[User voice or typed command] --> UI[PyQt6 desktop HUD]
 UI --> CORE[Assistant orchestration]
 CORE --> LIVE[Gemini Live conversation]
 CORE --> POLICY[Permission and risk checks]
 POLICY --> TOOLS[Tool and integration layer]
 TOOLS --> DESKTOP[Desktop and file tools]
 TOOLS --> WEB[Web and browser tools]
 TOOLS --> SERVICES[Connected services]
 CORE --> OUTPUT[Text, audio and UI response]
 PHONE[Phone dashboard] <--> API[FastAPI and WebSockets]
 API <--> CORE
```

## Permission model

Atlas describes risk-based controls:
- **Low risk:** may run automatically when policy allows.
- **Medium/high risk:** require confirmation through supported controls.
- **Critical actions:** may be blocked by policy.
- Power actions such as sleep, restart and shutdown are confirmation-gated.

Always review permission prompts and avoid granting actions you do not understand.

## Requirements

For the full feature set:
- Windows 10/11 is the recommended environment.
- Python 3.11 or 3.12.
- Working microphone and audio output for voice mode.
- Internet access and Gemini API credentials.
- Additional integrations require their own dependencies and credentials.

Integration-specific examples:
- WhatsApp bridge: Node.js 18+.
- MetaTrader 5: installed and configured MT5 terminal.
- Gmail: Google OAuth credentials and API setup.
- Spotify: Spotify Desktop and Web API authorization.
- Phone dashboard: network access and dashboard configuration.

Some actions are Windows-specific; support varies by integration.

## Installation and run

Clone the repository:

```bash
git clone https://github.com/M-Abdullah-Shahzad/Atlas-Desktop-Ai-Asistant-.git
cd Atlas-Desktop-Ai-Asistant-
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Activate on macOS/Linux (where supported):

```bash
source .venv/bin/activate
```

Install Python dependencies:

```bash
python -m pip install -r requirements.txt
```

Start the assistant:

```bash
python main.py
```

On first run, follow the application's setup prompt for the Gemini API key. Keep credentials in the supported local configuration or secret mechanism; never commit populated secrets.

## Optional integrations

Enable integrations only after reviewing their setup instructions and credential requirements:
- **WhatsApp:** configure and run the local Baileys bridge; link the device using the intended QR flow.
- **Gmail:** complete Google OAuth setup.
- **Spotify:** authorize the Spotify Web API and have the supported desktop app available.
- **MT5:** connect to an installed terminal; the integration is read-only.
- **Phone dashboard:** configure the FastAPI service and secure network access before remote use.

Do not expose a local dashboard or webhook publicly without appropriate authentication and network protections.

## Test and validation guide

No single test command is asserted here because the exact test suite and optional integration environment vary. Start with the tests/scripts included in the repository, then use these manual smoke tests:

| Test area | Expected behaviour |
|---|---|
| Application startup | Desktop HUD opens or reports a clear setup error |
| Text command | A supported text request reaches orchestration and returns a response |
| Voice session | Microphone input and audio output work with permissions enabled |
| Permission gate | A confirmation-required action waits for approval |
| Cancel action | Denied/cancelled action is not executed |
| File operation | Test against a temporary file and verify resulting state |
| Dashboard health | Configured API health endpoint responds |
| Remote permission | Approve/deny event is reflected by the desktop session |
| Optional integration | Test with a sandbox account/recipient before enabling real actions |
| MT5 integration | Quotes/analysis are read; no order is placed |

These are recommended validation scenarios, not claims that every integration has been tested in this update.

## Troubleshooting

- **No microphone input:** check Windows privacy permissions, selected input device and audio dependencies.
- **No Gemini response:** verify network connectivity and API-key configuration.
- **Integration unavailable:** check that its external application, bridge, OAuth consent and credentials are configured.
- **Remote dashboard unreachable:** verify host/port, firewall and network configuration; do not disable security controls as a workaround.
- **Action not performed:** inspect the permission state, platform support and tool logs.

## Security and privacy

Atlas can interact with files, applications and connected services. Use least-privilege credentials, keep secrets out of Git, review confirmation prompts and test destructive actions only in disposable environments. Screen, camera, audio and file content may be sent to configured external services depending on the feature used; obtain consent and avoid sensitive data unless authorized.

## Limitations

- Feature availability varies by platform and installed software.
- Cloud voice and external services require connectivity and may have quotas.
- Computer-control tools can fail when application layouts change.
- AI-generated responses and actions can be incorrect; verify important outcomes.
- Remote access requires deliberate network and authentication configuration.

## License

See repository for licensing terms.
