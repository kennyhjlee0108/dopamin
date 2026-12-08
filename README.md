# Dopamin

Dopamin is a study productivity prototype that combines a focus timer, task planning, and an AI study assistant.

## What it includes

- A focus timer with saved preferences and session tracking
- A task list, calendar notes, and study statistics
- An assistant for breaking down tasks and estimating study time
- Google sign-in and a Stripe subscription prototype

The browser interface lives under `static/`. `main.py` contains the FastAPI routes, and `stripe_client.py` handles the Stripe integration. The project uses Python, FastAPI, Supabase, and Google Gemini.

This is an experimental snapshot. The integrations require a separately configured development environment.
