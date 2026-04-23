# OpenClaw EA Setup: Prayag Narula (CEO, Hey Marvin)

This repository contains a starter OpenClaw configuration tailored for **Prayag Narula**, CEO and Co-founder of [Hey Marvin](https://heymarvin.com/), an AI-native user research repository.

## Rationale for this Setup

As a founder with a background in HCI, design research, and marketing tech, your day is split between high-level company strategy, interacting with key enterprise clients, and shaping the future of AI-powered qualitative research. 

This EA setup is designed to:
1. **Manage the Chaos:** Integrates with Google Calendar and Gmail to actively filter the noise, draft responses, and optimize your schedule so you can focus on building the business.
2. **Synthesize Feedback:** Equipped with PDF analysis, Notion integration, and web search, this agent can ingest unstructured data (much like Marvin does) and summarize key takeaways from investor updates, product specs, or customer calls.
3. **The "Marvin" Spirit:** Designed to have a "brain the size of a planet," but focused entirely on keeping you unblocked and efficient.

## Included Files

- `openclaw.json`: The core gateway configuration linking tools like Google Workspace, Slack, and Notion.
- `SOUL.md`: The system prompt defining your EA's personality, boundaries, and priorities.
- `MEMORY.md`: A structured template for the agent to store your preferences, VIP contacts, and ongoing context.

## Installation Guide

1. **Install OpenClaw:** Follow the main OpenClaw installation instructions to get the daemon running on your macOS machine.
2. **Clone/Copy this Workspace:** Place this folder in `~/.openclaw/workspace/prayag-openclaw-setup`.
3. **Apply the Config:**
   ```bash
   cp openclaw.json ~/.openclaw/openclaw.json
   ```
4. **Authenticate Integrations:**
   Run the OpenClaw auth commands for your necessary services:
   ```bash
   openclaw auth google
   openclaw auth slack
   openclaw auth notion
   ```
5. **Start the Agent:**
   Use the Aight app or the CLI to start chatting with your new EA.

## Personalization & Optimization

- **Train Your EA:** Update the `MEMORY.md` file with names of your leadership team, key investors (e.g., Sam Altman), your brother/co-founder, and top enterprise clients.
- **Adjust the Tone:** Edit `SOUL.md` to make the agent more concise, more formal, or lean further into the sci-fi humor.
- **Connect Marvin:** If Hey Marvin has an internal API or Webhook, you can add a custom tool in OpenClaw to allow your EA to query your own platform for user insights directly!
