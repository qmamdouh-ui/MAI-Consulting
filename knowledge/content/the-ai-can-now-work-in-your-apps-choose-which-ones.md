---
slug: the-ai-can-now-work-in-your-apps-choose-which-ones
title: The AI can now work in your apps. Choose which ones
summary: "Before an owner switches on Claude's computer use on a Team or Enterprise plan, decide who gets it, which few apps it may open, what its screenshots capture and which gaps you accept."
service: agents
format: Guide
level: Practitioner
date: '2026-12-17'
author: Mamdouh Alqudsi
series: work-with-ai
series_order: 21
tags: [claude, computer-use, governance, allow-list, agent-security, pilots]
related: [browser-agents-in-a-logged-in-session-a-risk-model, your-teams-ai-already-has-settings, before-the-ai-joins-your-calls]
linkedin_url: https://www.linkedin.com/pulse/ai-can-now-work-your-apps-choose-which-ones-mamdouh-alqudsi-p4che/
source_ref: 'AI Tips edition 60, brief dm-computer-use-pick-the-apps (state/personal/published.jsonl line 70, status published, "LinkedIn Published list shows it published 2026-12-17"); draft content/personal/drafts/the-ai-can-now-work-in-your-apps.md, verified 2026-11-28, revised 2026-11-28'
featured: false
---

Since 20 November 2026, Claude can see a user's screen and work in the desktop apps they allow, on Anthropic's Team and Enterprise plans ([Claude release notes](https://support.claude.com/en/articles/12138966-release-notes)). It arrives switched off, and only an owner of the account can switch it on. That leaves time to decide how before anyone asks.

*Before an owner switches computer use on, decide four things: who gets it, which few apps it may open, what its screenshots will capture and which gaps you accept.*

**Try it in two minutes.** If you are an owner of a Claude Team or Enterprise organisation, open Organization settings, then Capabilities, and find Computer use under Claude Desktop. Leave it as it is. Note one thing: whether your plan lets you limit it by role, or whether it would cover everyone.

## It is off until an owner acts

The default is safe, so the real risk is an owner agreeing to the first request without a plan. The feature is in beta and reaching organisations gradually.

- **Off by default, owner only.** Anthropic's [set-up page](https://support.claude.com/en/articles/18483812-set-up-computer-use-for-team-and-enterprise-plans) says: "Computer use is in beta on Team and Enterprise plans, and it's off by default." Only an Owner or Primary Owner can change it.
- **On Team, it is everyone or nobody.** "Team plans have no custom roles, so the setting covers every user." On Enterprise, an owner can give it to some roles only.
- **Some organisations cannot turn it on.** The page excludes those with a HIPAA-ready configuration, Zero Data Retention for Claude Code, customer-managed encryption keys, or FERPA or K-12 settings.

## Choose the apps the job needs

The owner can name apps in two ways: a block list of apps Claude may never use, or an allow list, where "Every app is denied except the ones on your allow list." The choice decides what happens when someone installs a new tool next month.

- **Start from an allow list.** Name three to five apps for one task, such as the spreadsheet and the document editor a monthly report uses. A block list fails open: every app you forgot to list is allowed.
- **Keep sensitive apps off it.** Anthropic's [page on using Cowork safely](https://support.claude.com/en/articles/13364135-use-claude-cowork-safely) says: "Block sensitive apps (healthcare portals, banking, dating apps)." For most organisations, keep the finance system, the HR system and email off the list until a pilot shows otherwise.
- **Users still approve each app.** Claude asks before it opens each one. That second check happens mid-task, at the keyboard, and does not replace the owner's list.

> Hand over the few keys this job needs, then add one at a time as the pilot earns it.

## The screenshots are part of the record

Claude works by looking, and each step means a screenshot. The set-up page is plain about where they go: "Claude takes screenshots to see and navigate the screen, and they're saved with the chat."

- **Whatever is on screen goes into the chat.** An open partner email or a salary column beside the window Claude is using can end up in a screenshot. The automated check that reviews Claude's actions can see the latest screenshot, and Anthropic can keep a copy.
- **Folder limits do not apply.** "Computer use isn't limited to the folders a user has connected." Through an approved app, Claude can open, change or delete files outside those folders.
- **There is no wall between Claude and the apps.** The page says: "Computer use has no sandbox between Claude and a user's applications." Text on screen, such as a web page or an email, could push Claude into actions nobody asked for.

## Write down what the list does not stop

The set-up page also lists what the block and allow lists do not cover. Name these gaps in your rules so nobody assumes the list closes them.

- **Copied text crosses the line.** Text copied from a denied app can still reach Claude, "such as by pasting it into an app that a user approves". Claude in Chrome, Claude Code, websites and apps inside a remote desktop are also outside the lists.
- **Some computers can stay off.** Your IT team can keep the feature off on named computers through a device-management setting. It cannot switch the feature on for anyone.
- **Off is not instant.** Turning it off "can take about an hour, sometimes longer, to reach each user's Claude Desktop." Plan the pilot so that an hour's delay does no harm.

A pilot rule to adapt and send with the switch:

**"Computer use is on for [names or role] for [one task] until [date]. Claude may use only [apps on the allow list]. Close every other window before you start, stay at the computer while it works, and stop it if it opens anything you did not expect. Never use it with finance, HR, email or partner data. Report what worked and what did not to [name] by [date]."**

Anthropic gives users the same advice: "Start with lower-stakes tasks and build trust gradually, like you would with a new colleague."

## The bottom line

**Computer use lets the AI act inside the apps on your colleagues' computers, so decide who gets it, which few apps it may open, how confidential screens stay out of its screenshots and which gaps you accept, before an owner switches it on.** These are the minimum decisions for one pilot. If your organisation has an IT security or data-protection policy, add them to it.

*Product details checked on 28 November 2026 against Anthropic's help pages on setting up computer use and using Cowork safely, and its release notes.*
