# 48 AI Agents — Company OS (screen-based reconstruction)

A responsive React + Vite frontend reconstructed from the uploaded video.

## Run locally
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (usually http://localhost:5173).

## Production build
```bash
npm run build
npm run preview
```

## Included screens and interactions
- Overview for the “0 employees / 48 AI agents” company concept
- Department cards for Sales, Marketing, Support, Finance, Operations and Product
- Department tabs and agent search
- Agent detail modal and demo run action
- Live activity/task list
- Human approval actions
- Pause/resume company control
- Claude Code-style command panel

## Important implementation note
This is a **visual and interaction reconstruction** based on the video frames, not the original source code. The source video does not expose the original application code. All tasks, statuses, agent runs, approvals and command-panel messages are local demo state. No real AI agents, Claude API, email, CRM, invoicing, payment, social media or external integrations are connected. Connect real services and secure backend endpoints before production use.

## Stack
React, Vite, Lucide React, CSS.
