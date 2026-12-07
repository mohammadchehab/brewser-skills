<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/lockup-dark.svg">
    <img src="assets/lockup-light.svg" alt="Brewser" height="56">
  </picture>
</p>

<h3 align="center">Agent skills for Brewser, the browser where you watch the agent work.</h3>

## Status: no skills yet

This repository is the home of Brewser's agent skills. **It has none today, on purpose.**
A skill teaches a coding agent how to drive Brewser, and the connection that lets an agent
drive Brewser is not built yet. We will not publish a skill for something that does not work.

The first skill lands here when an agent can open a Space and act in it in a released build.

## What Brewser is

Brewser is a browser built on Chromium. The idea: an agent that uses your browser works in the
window you are looking at, not in a hidden one, and you can take control back at any moment.

**Built today** (the interface only; no agent is connected to it yet):

- A cursor with a label that names the agent and what it is doing.
- A glowing edge while an agent holds control.
- A bar at the bottom that says who is in control, with **Take over** and **Stop**.

**Coming:**

- The connection that lets a coding agent drive Brewser. Skills depend on it.
- One **Space** per task, with its own tabs and its own agent.
- The agent stopping to ask you at a sign-in or CAPTCHA instead of guessing.

## Install a skill

Once a skill exists, one line installs it for your agent:

```sh
npx skills add mohammadchehab/brewser-skills
```

Until then there is nothing to install.

## Skills

| Skill | What it does | Status |
| --- | --- | --- |
| _none yet_ | | |

To write one, copy [`skills/_template`](skills/_template/SKILL.md).

## Licence

The skills and this README are MIT licensed, see [LICENSE](LICENSE).
Brewser itself is proprietary software and is not open source; this licence does not cover it.
