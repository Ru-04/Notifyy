# Notify

## Overview

Busy chat rooms bury the messages that need action. Notify watches Google Chat, asks Gemini whether each new message is critical, and raises a desktop notification only when it is. It is a prototype made of a Chrome extension and a local Python server.

## Features

- Content script that picks up the newest message in Google Chat
- Local Flask server with a triage prompt: which intents count as critical, which count as routine, and a list of priority senders
- Desktop notification with a title and short summary for critical messages
- Each decision and its reason printed in the server console

## Technology stack

Chrome extension (Manifest V3), JavaScript, Python, Flask, Gemini (`gemini-2.5-flash`) and `plyer` for notifications.

## Architecture

```mermaid
flowchart LR
    Chat[Google Chat page] --> CS[content.js]
    CS -->|POST /triage| S[Flask server]
    S --> G[Gemini]
    G --> S
    S -->|critical only| N[Desktop notification]
```

Endpoints: `GET /ping` and `POST /triage` with `{"sender": "...", "message": "..."}`.

## Project structure

```text
manifest.json      extension definition
content.js         reads the chat page and calls the server
main.py            triage server and prompt
requirements.txt
```

## Installation

Needs Python 3.10 or later, Chrome and a Gemini API key.

```bash
git clone https://github.com/Ru-04/Notifyy.git
cd Notifyy
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create a `.env` file (git-ignored):

```text
API_KEY=your_gemini_api_key
```

## Running

```bash
python main.py                     # http://127.0.0.1:5000
```

In Chrome, open `chrome://extensions`, turn on **Developer mode**, choose **Load unpacked**, select the repository folder, and open Google Chat.

## Testing

The server starts and `/ping` responds. Gemini triage and the page reading have not been tested end to end.

## Limitations

- The extension sends every sender as "Unknown Sender", so the priority-sender rules never apply.
- It finds messages by a Google Chat CSS class, which can change without notice.
- Message text is sent to Google's Gemini API. Check that your workplace allows this.
- The priority list is written into the prompt in `main.py`.

## Future improvements

- Read the sender's name from the page.
- Move the priority list to a local configuration file.

## Author

GitHub: https://github.com/Ru-04
