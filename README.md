# Stay Search Brief

A reusable prompt that turns Claude Code into an accommodation-search assistant. It asks you
a few questions, searches live prices, and hands you back a single local webpage with the
results — checkboxes to filter, buttons to hide options you don't want. Nothing is deployed
or published; everything stays on your machine.

## 1. What you need

1.1. [Claude Code](https://claude.com/claude-code) installed and working. That's it.
1.2. No GitHub account, no Cloudflare account, no API keys. This repo is only a text file —
     you're not deploying anything, just handing Claude Code its instructions.

## 2. How to run it

2.1. Clone this repo (or just download `PRD.md` directly — you don't need the rest):

```bash
git clone https://github.com/GilBar2/stay-search-brief.git
cd stay-search-brief
```

2.2. Start Claude Code in that folder:

```bash
claude
```

2.3. Tell it to follow the brief:

```
Read PRD.md and follow it.
```

2.4. Claude Code will ask you for your dates, party size, budget, starting point, transport,
     must-haves, and what "quiet" or "non-touristy" (or whatever you want) means to you —
     answer in your own words. It will not search until you've answered.

2.5. It searches, shows you which sources it used and whether each price is live or an
     estimate, and opens a results page in your browser. Check the boxes, hide what you
     don't want, done.

## 3. What this does NOT do

3.1. It doesn't book anything — you get links, you book yourself.
3.2. It doesn't publish or deploy anything — the output is a local file only.
3.3. It doesn't touch your accounts, payment details, or personal data.

## 4. Re-running / adjusting

Just tell Claude Code what changed — new dates, different budget, a specific area to focus
on — and it'll produce a new version of the page without losing the old one.

## 5. About this repo

`PRD.md` is the actual brief — everything else is just this README. It was built and tested
against a real search (Peloponnese, Greece) before being generalized here.
