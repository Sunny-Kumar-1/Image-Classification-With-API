# Image Classification With API

Lightweight recycling-identifier web application pairing a **Flask REST API backend** (`backend.py`) with a **browser frontend** (`index.html`), powered by the **Nyckel** classification API.

## Overview

This project accepts an image URL from the browser UI, authenticates with Nyckel via OAuth2 `client_credentials`, forwards the image for recycling classification, and returns the prediction JSON to the frontend with CORS enabled.

## Request Flow

```mermaid
flowchart LR
    U[Browser UI<br/>index.html] -->|POST /invoke<br/>image_url| B[Flask Backend<br/>backend.py]
    B -->|client_credentials| T[Nyckel OAuth<br/>/connect/token]
    T -->|Bearer Token| B
    B -->|POST image URL| N[Nyckel Invoke API<br/>recycling-identifier]
    N -->|JSON Prediction| B
    B -->|Response| U
```

1. User submits an image URL from `index.html`.
2. `backend.py` exposes `POST /invoke` and validates the `image_url` field.
3. `get_access_token()` requests a short-lived Bearer token from Nyckel's token endpoint.
4. Backend calls `https://www.nyckel.com/v1/functions/recycling-identifier/invoke` and returns the JSON response to the UI.
5. `GET /` acts as a simple health check (`"Backend is running!"`).

## Repository Structure

```text
Image-Classification-With-API/
├── backend.py          # Flask API server + Nyckel OAuth & invoke integration
├── index.html          # Lightweight frontend UI
├── requirements.txt    # Original dependency note (see setup below)
└── README.md
```

## Tech Stack

`Python` · `Flask` · `Flask-CORS` · `Requests` · `HTML` · `Nyckel API`

## How to Run

1. **Install runtime packages** (note: `requirements.txt` currently lists `python` and `nyckel`; install the packages imported by `backend.py` directly):
   ```bash
   pip install flask flask-cors requests
   ```
2. **Add your Nyckel credentials** in `backend.py` (`CLIENT_ID` and `CLIENT_SECRET`) — recommended: load them from environment variables rather than committing secrets.
3. **Start the Flask server:**
   ```bash
   python backend.py
   ```
4. **Open `index.html`** in your browser and send an image URL to test `POST http://127.0.0.1:5000/invoke`.

## API Endpoints

| Method | Path | Body | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | — | Health check (`"Backend is running!"`) |
| `POST` | `/invoke` | `{"image_url": "https://..."}` | Authenticates with Nyckel and returns classification JSON |

---
<sub>Built by [Sunny Kumar](https://github.com/Sunny-Kumar-1) · Portfolio: [sunny-kumar-1.github.io](https://sunny-kumar-1.github.io)</sub>
