---
slug: let-the-ai-fill-the-table-then-open-each-source
title: Let the AI fill the table, then open each cell's source
summary: "Fill a table from the web with Gemini in Google Sheets or Claude, make the source and its supporting sentence part of every row, and decide in advance which cells you check."
service: training
format: Guide
level: Practitioner
date: '2026-12-15'
author: Mamdouh Alqudsi
series: work-with-ai
series_order: 20
tags: [google-sheets, gemini, claude, web-search, verification, prompts]
related: [check-ai-output-before-it-ships, ai-assisted-research-a-programme-officer-can-defend, the-verification-tax-what-checking-costs-and-when-it-exceeds-the]
linkedin_url: https://www.linkedin.com/pulse/let-ai-fill-table-open-each-cells-source-mamdouh-alqudsi-sijbe/
source_ref: 'AI Tips edition 59, brief l2-fill-the-table-check-the-source (state/personal/published.jsonl line 69, status published, "LinkedIn Published list shows it published 2026-12-15"); draft content/personal/drafts/let-the-ai-fill-the-table.md, verified 2026-11-22, revised 2026-11-28'
featured: false
---

Ask an AI for the official websites of fifteen export promotion agencies and the answers arrive in the same confident tone, found or not. Since late October, Gemini in Google Sheets shows the web page behind each cell it fills, and Claude can put its source in a column of its own. The fill is fast; the table becomes usable only when you open those sources.

*A cell an AI filled from the web is a guess until you have opened its source; check the cells you will use, and tell the AI to write NOT FOUND instead of guessing.*

**Try it in two minutes.** In Claude or Gemini, ask for a five-row table on something you already know, such as the official websites of five ministries you deal with, with a column for the source link. Open two of the links. If either page does not show what the cell says, you have found the problem this guide is about.

## Fill a column in Sheets without typing it

Fill with Gemini arrived in Google Sheets in April 2026 ([Google Workspace Updates, 22 April 2026](https://workspaceupdates.googleblog.com/2026/04/effortlessly-automate-data-entry-in-Google-Sheets-using-Fill-with-Gemini.html)). It writes a whole column from one instruction.

- **Two ways in.** Select an empty range and click Fill, either letting it guess what belongs there or writing your own prompt. If a column already has one completed cell, you can drag to fill the rest from the context of the table.
- **Who has it.** Google lists Business Standard and Plus, Enterprise Standard and Plus, and Google AI Pro and Ultra. Your administrator can switch it off.
- **What it saves.** Google's announcement says Fill is up to 55 times faster than typing on a 500-cell task, from an internal study of 95 people. That figure measures typing saved. Checking time is not in it, and checking is the part you have to plan for.

## Open the source behind each cell

On 28 October 2026 Google added sources at the level of the cell: when Gemini fills a value from the web, it shows "the exact web sources referenced directly within each individual cell" ([Google Workspace Updates, 28 October 2026](https://workspaceupdates.googleblog.com/2026/10/fill-with-gemini-now-provides-cell-level-citations-for-web-sources-and-supports-larger-requests.html)). Hover over the cell and click Sources.

- **Check that the page says it.** A source link shows that Gemini read a page, not that the page holds the value. Open it and find the name or figure with Ctrl+F.
- **The table does not update itself.** Values stay as generated until you refresh them. Add a column for the date you checked each row.
- **Your name is on it.** Google's [help page on the AI function in Sheets](https://support.google.com/docs/answer/15877199) says generated content is attributed to you in version history. If a cell is wrong, the sheet records that you wrote it.

> The AI saves you the typing. Only the checking makes the table safe to send.

## In Claude, make the source a column

In a Claude chat with web search on, Anthropic says "Every response includes citations, so you can easily verify sources yourself" ([Claude help centre](https://support.claude.com/en/articles/10684626-enable-and-use-web-search)). In a paragraph those citations sit next to the claim; in a table they are easy to lose, so ask for them as columns.

- **Turn search on.** Click + at the lower left of the chat and select Web search. On Team and Enterprise plans, an owner has to allow it first.
- **Ask for the link and the sentence.** A quoted sentence you can find on the page with Ctrl+F is quicker to check than a link alone.
- **Ask for the file.** Once the table holds up, ask for it as an .xlsx file instead of copying it out of the chat.

This prompt works in Claude, in the Gemini app, or as your own prompt for Fill in Sheets:

**"Fill this table from the web. For every value, add the URL of the page you took it from and the exact sentence on that page that supports it. Prefer the official website of the institution over news or directory sites. If you cannot find a value, write NOT FOUND. Do not estimate."**

Save this prompt where you can reuse it, so the next table starts from it.

## Decide which cells you check

Opening the source of every cell in a 300-cell table can take longer than the fill saved. Opening none turns a set of guesses into a document with your name on it. Decide before you start which cells carry weight.

- **Check every cell that will leave your desk.** Anything quoted in a report, sent to a partner or used to make a decision gets its source opened, every time.
- **Spot-check the rest.** Open five sources at random. If one of them does not hold up, check the whole column.
- **Treat NOT FOUND as a good result.** An empty cell sends you to look; a plausible wrong answer does not. Where the source is a directory, a blog or an old news item, replace it with the official page or leave the cell empty.

## The bottom line

**A table an AI fills from the web is only as good as the sources you open, so make the source part of every row and check every cell that will leave your desk.** This week, take a table you would otherwise fill by hand, run the prompt above, and open the source of every cell you plan to use.

*Product details checked on 22 November 2026 against Google's Workspace Updates posts of 22 April and 28 October 2026, Google's help page on the AI function in Sheets and Anthropic's help page on web search.*
