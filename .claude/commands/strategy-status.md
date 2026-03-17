# Strategy Process — Status Check

Check the current state of the product strategy process and report back.

## Your Task

### 1. Check for input documents
Read the `/inputs/` folder. List what's there and categorise by type:
- Company/vision documents
- Customer research
- Product/feature information
- Competitor/market data
- Sales/business data

### 2. Check strategy artefacts
Check which of these files exist in `/strategy/` and give a brief summary of each:
- `01-context-base.md` — Step 1: What we know
- `02-who-we-serve.md` — Step 2: Who we serve
- `03-right-to-win.md` — Step 3: Our right to win
- `04-strategy-on-a-page.md` — Step 4: Strategy narrative

### 3. Report status
Present a simple status board:

| Step | Command | Status | Notes |
|------|---------|--------|-------|
| Setup | `/strategy-setup` | Done/Not done | |
| 1. What we know | `/strategy-feed` | Done/Not done | |
| 2. Who we serve | `/strategy-who` | Done/Not done | |
| 3. Right to win | `/strategy-win` | Done/Not done | |
| 4. Strategy narrative | `/strategy-narrative` | Done/Not done | |

### 4. Recommend next step
Based on where they are, tell the user which command to run next.

If artefacts exist but are stale (e.g., new input documents have been added since the context base was written), flag this and suggest re-running the relevant step.

Keep this brief and actionable.
