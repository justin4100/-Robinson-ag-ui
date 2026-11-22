# JARVIS (Robinson)

Starting point for Justin's JARVIS control center on AG-UI. Right now it is the AG-UI Python quickstart: a FastAPI
server that streams a "Hello from AG-UI!" message as AG-UI events.

Run it:

    python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
    .venv/bin/uvicorn server:app --port 8000

Next: replace the canned reply with the real agents (Claude, Codex, Hermes) and add a front end.
