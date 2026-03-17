# Product Strategy Builder

A step-by-step process for building product strategy using Claude Code. Based on the **Product Strategy Bridge** (Patterson & Hilton) and **Playing to Win** (Lafley & Martin).

**One central question: "Who is this for and why should they care?"**

## What This Is

This is a guided strategy process that runs entirely inside Claude Code. You drop your documents into a folder, then work through a series of commands — each one a structured conversation with Claude acting as your strategic thinking partner.

By the end, you'll have:
- A clear picture of who your product serves today (and where the mismatches are)
- An explicit choice about which segments to prioritise and which to leave behind
- An honest assessment of your differentiation — what's genuinely hard to copy vs. table stakes
- A strategy document you can share with your CEO, your engineers, or your board
- Pre-built responses to the objections stakeholders will raise

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and working
- Open this project folder in your terminal or IDE

## How It Works

### Step 0: Get Set Up

Run `/strategy-setup` in Claude Code. This creates the folder structure and walks you through what to prepare.

### Step 1: Feed the Machine — "What do we know?"

**You do:** Drop your documents into the `/inputs/` subfolders. See `inputs/README.md` for a full guide on what goes where. Any format works — PDFs, screenshots, text files, pasted notes, spreadsheets.

The inputs are organised into three folders:
- **`inputs/company/`** — what you build, how the business runs, how you go to market
- **`inputs/customers/`** — what customers say, what they do, who they are
- **`inputs/market/`** — competitors and industry trends

🚫 `company/` and `customers/` are **required** — the process won't start without at least one file in each.
⚠️ `market/` is **recommended** — without it, Step 3 (differentiation) will block.

**Then run:** `/strategy-feed`

Claude checks your inputs against the requirements, reads everything, synthesises it, and works with you to map your **current customer segments** across dimensions like type, region, size, vertical, and use case. This "before picture" is critical — you need to understand who you serve today before you can decide how that should change.

**Output:** `strategy/01-context-base.md`

### Step 2: Who Do We Serve?

**Run:** `/strategy-who`

Starting from your current segment map, Claude guides you through:
- Where are the **mismatches** between effort and value?
- Reframing segments around **needs** rather than demographics
- **Choosing 1-3 primary segments** to serve
- **Explicitly naming who you will NOT serve** — this is the strategic choice

Expect to be pushed. "Everyone" is not a segment. If you can't say who you're *not* for, you don't have a strategy yet.

**Output:** `strategy/02-who-we-serve.md`

### Step 3: What's Our Right to Win?

**Run:** `/strategy-win`

For each chosen segment, Claude works through:
- What's **delightful** — what do customers love?
- What's **margin-enhancing** — what drives business results?
- What's **hard to copy** — what can't competitors replicate in 6 months?
- Where's the **gap** between what you claim and what you actually deliver?

You'll end up with a sharp value proposition for each segment:

> "For [segment], we are the [differentiated position] because [right to win]."

**Output:** `strategy/03-right-to-win.md`

### Step 4: Write the Strategy

**Run:** `/strategy-narrative`

Claude pulls Steps 1-3 together into a single strategy document: vision, playing field, how you win, what you choose not to do, and key assumptions to test.

Before finalising, it **war-games likely objections** from stakeholders — Sales, Execs, Engineering, Customer Success — and helps you build a "Questions We've Considered" section. The goal: walk into the room having already thought through the pushback.

**Output:** `strategy/04-strategy-on-a-page.md`

## Utility Commands

| Command | What it does |
|---|---|
| `/strategy-status` | Shows where you are in the process and what's done |
| `/strategy-challenge` | Pressure-tests your strategy with 6 lenses — including a **stakeholder simulation** mode where Claude role-plays specific people in your org |

### The Challenge Command

`/strategy-challenge` is designed to make your strategy stronger. You can use it at any point after Step 2. Options include:

- **"What would have to be true?"** — reverse-engineers each strategic bet (from Playing to Win)
- **Competitor response test** — how would competitors react if you succeed?
- **Customer honesty test** — would customers agree with your claims?
- **"Say no" test** — should anything on your yes list actually be on the no list?
- **Clarity test** — could a new PM make a prioritisation call from this document?
- **Stakeholder simulation** — you name the real people who'll read the document, Claude plays each one and pushes back in character, then you rehearse your responses

## Folder Structure

```
inputs/
├── company/                      # Everything about you
│   ├── product/                  #   What you build and sell
│   ├── business/                 #   Goals, finances, team, operations
│   └── go-to-market/             #   How you sell, price, position
├── customers/                    # Everything about your customers
│   ├── research/                 #   What customers say (interviews, surveys, feedback)
│   └── data/                     #   What customers do (analytics, CRM, segments)
├── market/                       # Everything about the world around you
│   ├── competitors/              #   Who else solves this problem
│   └── trends/                   #   Industry shifts, market reports
└── README.md                     # Full guide on what goes where

strategy/
  01-context-base.md              # Step 1 output
  02-who-we-serve.md              # Step 2 output
  03-right-to-win.md              # Step 3 output
  04-strategy-on-a-page.md        # Step 4 output

.claude/commands/                 # The slash commands (don't edit unless customising)
```

## Tips

- **Each step is one conversation.** Run the command, work through it with Claude, produce the output. Start a new conversation for the next step.
- **You can re-run any step.** If you get new customer research, run `/strategy-feed` again. If your segment thinking evolves, re-run `/strategy-who`. Each step reads the previous outputs.
- **Add documents any time.** Drop new files into the right subfolder in `/inputs/` whenever you get them. Run `/strategy-status` to see if any artefacts need updating.
- **Be honest.** The process only works if you are. Claude will push you on aspirational claims — let it.
- **Strategy is choice.** If your strategy doesn't make you uncomfortable about what you're *not* doing, it's probably not a strategy yet.

## Credits

Built on the frameworks from:
- **The Product Strategy Bridge** by Bruce Patterson & Simon Hilton
- **Playing to Win** by A.G. Lafley & Roger Martin
- **DHM Model** by Gibson Biddle
