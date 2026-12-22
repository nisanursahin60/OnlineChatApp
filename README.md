# OnlineChatApp

A desktop chat application with a client-server architecture, written in Python with PyQt5 and TCP sockets. It supports private chats, groups and communities, encrypts private and group messages on the client, and includes a Gemini-based assistant.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![PyQt5](https://img.shields.io/badge/GUI-PyQt5-41CD52?logo=qt&logoColor=white)

<!-- Add screenshots to docs/ and remove these comment markers:
| Login | Chat | Communities |
|---|---|---|
| ![Login](docs/login.png) | ![Chat](docs/chat.png) | ![Communities](docs/communities.png) |
-->

## Features

- **Messaging:** private chats, group chats, communities and image sharing
- **Live status:** typing indicator, read receipts, online status and last seen
- **Encryption:** RSA-2048 and AES-256 hybrid encryption for private and group messages
- **Privacy:** user blocking, plus settings to hide online status and last seen
- **Starred messages:** save messages and find them again in settings
- **AI assistant:** built-in chatbot that uses the Gemini API

## Architecture

```mermaid
flowchart LR
    UI[PyQt5 UI] <--> C[Controllers]
    C <--> S[Services]
    S <--> N[Network client]
    N <-->|JSON over TCP| SV[Chat server]
    SV <--> R[Repositories]
    R <--> D[(JSON files)]
```

- The server handles each connected client in its own thread.
- The client listens for packets on a background thread and updates the UI through `pyqtSignal`, so the window stays responsive.
- Each packet is a JSON object followed by an `<END>` delimiter, which separates messages in the TCP stream:

```text
{"type": "typing_indicator", "payload": {"chat_id": "...", "sender": "...", "is_typing": true}}<END>
```

## Project structure

```text
├── main.py           # Client entry point
├── server_run.py     # Server entry point
├── ui/               # PyQt5 pages and dialogs
├── controllers/      # Connect the UI to the services
├── services/         # Client-side logic and encryption
├── network/          # TCP client, protocol and packet routing
├── server/           # Multi-threaded chat server
├── database/         # Repositories over JSON files
├── models/           # Data classes
└── chatbot/          # Gemini API integration
```

## Getting started

Requires Python 3.10 or later.

```bash
git clone https://github.com/nisanursahin60/OnlineChatApp.git
cd OnlineChatApp
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install PyQt5 cryptography google-genai
```

The chatbot needs your own Gemini API key.

Set `host` in `network/client.py` to the server's address (`127.0.0.1` if both run on the same computer). Then start the server and the client in separate terminals:

```bash
python server_run.py
python main.py
```

## Known limitations

This is a learning project and is not ready for production use.

- Passwords are stored without hashing, and connections do not use TLS.
- Community messages are not encrypted. Private and group text messages wait until the recipients' public keys are available.
- Data is kept in JSON files, and concurrent writes are not locked.

## Contributors

Developed as a team project by Ekin, Burak and Nisanur Şahin. Original repository: [ekinergenn/OnlineChatApp](https://github.com/ekinergenn/OnlineChatApp).
