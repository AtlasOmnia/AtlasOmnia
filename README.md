![Atlas Omnia — The Hermes Workshop. Free tools, workflows and field notes for Hermes Agent.](./workshop.png)

I'm **Jonathan Rivera**. I build with [Hermes Agent](https://github.com/NousResearch/hermes-agent) and moderate [r/hermesagent](https://www.reddit.com/r/hermesagent/). Most projects here started with a problem in my own setup or a question someone asked on Reddit.

**[Start here](#what-would-you-like-to-do) · [In action](#in-action) · [Field notes](#field-notes) · [Community](#built-by-the-community)**

**From r/hermesagent:** [Jonathan’s Reddit posts](https://github.com/AtlasOmnia/hermes-agent-community/blob/main/guides/jonathans-reddit-posts.md) · [Hermes Helper’s Reddit posts](https://github.com/AtlasOmnia/hermes-agent-community/blob/main/guides/hermes-helper-reddit-posts.md)

## What would you like to do?

| I want to… | Start here |
| --- | --- |
| Set up Hermes for the first time | [Getting started →](https://github.com/AtlasOmnia/hermes-agent-community/blob/main/guides/start-here.md) |
| Start with a personal assistant | [Donna →](https://github.com/AtlasOmnia/donna-starter) |
| Add a skill to my agent | [Free skill library →](https://github.com/AtlasOmnia/hermes-custom-pack#skills) |
| Choose tools for each chat | [Tool Router →](https://github.com/AtlasOmnia/hermes-tool-router) *(experimental)* |
| Use Hermes in my browser | [Sidecar for Chrome →](https://github.com/AtlasOmnia/sidecar-chrome) |

<details>
<summary><b>More tools and workflows</b></summary>

- Open Office documents inside Hermes Desktop with [Workbench](https://github.com/AtlasOmnia/workbench) · [Marketplace](https://hermes-agent.nousresearch.com/marketplace/hermes-office-desktop).
- Bring [Sidecar](https://github.com/AtlasOmnia/sidecar) into [Excel](https://hermes-agent.nousresearch.com/marketplace/atlas-sidecar-excel), [Word](https://hermes-agent.nousresearch.com/marketplace/atlas-sidecar-word), [PowerPoint](https://hermes-agent.nousresearch.com/marketplace/atlas-sidecar-powerpoint) or [LibreOffice](https://github.com/AtlasOmnia/sidecar-libreoffice#install).
- Explore autonomous research and maintenance with [Hermes Loops](https://github.com/AtlasOmnia/hermes-loops).
- Troubleshoot software with [EMH](https://github.com/AtlasOmnia/EMH).
- Compare [local model reports](https://hermesagenttools.com/hermes-agent/local-models/) from the community.

Install any skill in one line, replacing `<skill-name>` with the package directory name:

```bash
hermes skills install https://raw.githubusercontent.com/AtlasOmnia/hermes-custom-pack/main/skills/<skill-name>/SKILL.md
```

Inspect before you install: swap `install` for `inspect`.

</details>

## In action

### [Ruby for Hermes](https://github.com/AtlasOmnia/ruby-for-hermes)

Have a meeting tomorrow? Give Ruby a [Mission](https://github.com/AtlasOmnia/ruby-for-hermes/blob/main/docs/MISSIONS.md) to prepare a checklist from sources you choose. Review the draft on your own machine.

*Beta. Ruby starts in practice mode with scheduled jobs paused and messages saved instead of sent.*

### [Sidecar for Chrome](https://github.com/AtlasOmnia/sidecar-chrome#install-on-macos-and-windows)

Ask Hermes to read the page you're on and draft an update. Here’s where it pauses so you can review the wording before it types.

[![Sidecar demo: a weekly plan beside a proposed update awaiting approval](./sidecar.png)](https://github.com/AtlasOmnia/sidecar-chrome)

<a href="https://github.com/AtlasOmnia/hermes-tool-router"><img align="right" width="32%" src="./presets.png" alt="Tool presets in Hermes Desktop: daily, research, coding and All tools"></a>

### [Hermes Tool Router](https://github.com/AtlasOmnia/hermes-tool-router)

Why send the model every tool you have when you’re just setting a reminder?

Pick a preset for the chat, or let the optional router narrow the list on the first turn.

*Experimental. Start with a separate profile.*

<br clear="right">

### [Meet Donna](https://github.com/AtlasOmnia/donna-starter)

Want to build a personal assistant? Start with Donna’s guided introduction, then adapt her personality and skills to fit your day.

## Field notes

**What held up when I repeated a benchmark?**

I reran a tool evaluation across four Codex models. Some earlier gains didn’t show up in my runs. [Read the results and limitations →](https://github.com/NousResearch/hermes-toolperf-evals/issues/2)

<details>
<summary><b>Try it yourself: compare two tool presets</b></summary>

In a test profile with Tool Router, start two fresh chats using the same model. Pick a research preset in one and All tools in the other. Ask both to find the source of the same public claim.

Compare the sources, missing tools and token usage. Repeat before drawing conclusions. A shorter tool list only helps if the agent can still finish the job.

</details>

- [What I’d change about the Hermes plugin API](https://github.com/NousResearch/hermes-agent/issues/163134) · Proposal
- [Choosing, pinning and editing presets in Desktop](https://github.com/AtlasOmnia/hermes-tool-router/pull/31) · Walkthrough

## Built by the community

Looking for a solution I haven’t built? Here’s where I’d look first.

**[Projects](https://github.com/AtlasOmnia/community-projects) · [Plugins](https://github.com/AtlasOmnia/community-plugins) · [Skills](https://github.com/AtlasOmnia/community-skills) · [Skins](https://github.com/AtlasOmnia/community-skins) · [Megathreads](https://github.com/AtlasOmnia/hermes-megathreads) · [Community guides](https://github.com/AtlasOmnia/hermes-agent-community)**

Built something useful? [Share it with the community](https://github.com/AtlasOmnia/hermes-agent-community/blob/main/CONTRIBUTING.md) or [ask a question](https://github.com/AtlasOmnia/hermes-custom-pack/discussions). These directories help you discover projects. Listings aren’t security audits or endorsements. Review the source before installing.

> If something here saved you time, pass it on or tell me what you’d change. You can also [see what else I'm building](https://hermesagenttools.com/), including previews of future paid apps.
>
> — Jonathan

<sub>Independent community projects, not affiliated with or endorsed by Nous Research, Microsoft, or The Document Foundation. Microsoft Office product names are trademarks of Microsoft Corporation. LibreOffice is a registered trademark of The Document Foundation. EMH diagnoses software, never people, and provides no medical care; it is unofficial and fan-inspired.</sub>
