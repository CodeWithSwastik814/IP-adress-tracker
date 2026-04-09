# IP Tracker

A lightweight Flask app that logs visitor IP addresses when they open a shared link, with a real-time admin dashboard to view the captured data.

---

## Features

- **/track** — A shareable URL that silently logs the visitor's IP, timestamp, and user-agent, then displays their IP on a styled page
- **/admin** — A live admin dashboard showing all captured visits, auto-refreshing every 10 seconds
- **/api/logs** — Raw JSON endpoint exposing the full visit log

---

## Requirements

- Python 3.7+
- Flask

---

## Installation

```bash
pip install flask
```

---

## Usage

```bash
python ip_tracker.py
```

The server starts on `http://localhost:5000`.

| URL | Purpose |
|---|---|
| `http://localhost:5000/track` | Share this link to log visitor IPs |
| `http://localhost:5000/admin` | View all captured IPs |
| `http://localhost:5000/api/logs` | Raw JSON log |

---

## Running Behind a Proxy / ngrok

The app respects the `X-Forwarded-For` header, so real visitor IPs are captured correctly when the server is exposed via a reverse proxy or tunneling tool like [ngrok](https://ngrok.com/).

```bash
ngrok http 5000
# Share the generated ngrok URL + /track
```

---

## Data Storage

Visit data is stored **in-memory** by default and is lost when the server restarts. To persist data across restarts, replace the `visit_log` list with a database (SQLite, PostgreSQL, etc.).

---

## Project Structure

```
ip_tracker.py   # Main application file (routes + HTML templates)
README.md       # This file
```

---

## ⚠️ Disclaimer

This tool is intended for **educational and legitimate use only** (e.g., link analytics, self-hosted tracking). Collecting someone's IP address without their knowledge may be subject to privacy laws depending on your jurisdiction. Use responsibly.
