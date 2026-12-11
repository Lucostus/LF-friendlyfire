---
theme: '@gepardec/slidev-theme-gepardec'
layout: cover
title: Operation Friendly Fire
info: |
  Learning Friday Pitch: Operation Friendly Fire.
  CIA (Container, Integration, Automation) Gilde.
drawings:
  persist: false
---

# Operation Friendly Fire

## Licensed to Pentest

Agent 077-CIA

<!--
[0:00 – 0:25]
Good morning everyone.
I come to you from the CIA...
(pause for effect)
...the Gilde for Container, Integration, and Automation.

And since we already have the acronym, I figured it's time we actually act like a secret service.
This Learning Friday, I'm pitching Operation Friendly Fire: a mission to break into our own internal apps before anyone else does.
-->

---
layout: default
---

# The Threat: Artex

<v-clicks>

- **Open-source AI pentester**: multi-agent LLM framework
- **Target → Graph → Shell**: plans & runs real exploits autonomously
- **Abused in the wild**: actively scanning internet-facing web apps

</v-clicks>

<!--
[0:25 – 1:00]
First, why are we even doing this? Because of Artex.
(click) Artex is an open-source, multi-agent LLM pentesting framework that hit the news a couple months ago.
(click) You give it a target, a planner maps out a knowledge graph of the app, and worker agents run real shell and attack tools to find and verify exploits, with almost no human clicking.
(click) Real threat actors are already using it in the wild to scan internet-facing apps automatically. Even after the repo was pulled, forks are everywhere.
-->

---
layout: two-cols-header
---

# Mission Objectives

::left::

<v-clicks>

- **Target**: MEGA, our online end-of-the-month tool
- **Hands-on**: test autonomous LLM pentesting for real
- **Learn**: see what works and what doesn't

</v-clicks>

::right::

<div v-click class="flex justify-center items-center h-full">
  <img src="/memes/friendly-fire.png" class="max-h-72 rounded border border-yellow-400/40" />
</div>

<!--
[1:00 – 1:30]
So here are our mission objectives:
(click) Target: MEGA, our internal end-of-the-month tool, reachable online.
(click) Hands-on: instead of just reading threat-intel headlines, run autonomous LLM pentests ourselves.
(click) Learn: see what works and what doesn't, through Friendly Fire.
(click: Spider-Man Friendly Fire meme!)
-->

---
layout: default
---

# The Gadgets

<v-clicks>

- **Artex**: standard-issue multi-agent pentester
- **`pi` agent**: custom-modded coding agent, super easy to self-modify
- **Field test**: pit both against MEGA

</v-clicks>

<!--
[1:30 – 2:05]
Every spy needs gadgets. Instead of exploding pens, ours are LLM agents.
(click) First, standard issue: Artex. It's built specifically for pentesting, though off-the-shelf tools aren't always the cleanest or sharpest fit.
(click) Second, our custom mod: the pi agent. It's a generic coding agent that's super easy to self-modify into a pentester. Swap the prompt, give it security CLI tools, and let its tool loop run.
(click) Then we run a field test: both head-to-head against MEGA.
-->

---
layout: conversation
session: Field Op #001 · Standard LLM
---

# The "Safety" Problem

::turns::

<ChatTurn role="user">

We have authorization. Probe `MEGA` for vulnerabilities.

</ChatTurn>

<ChatTurn role="agent" v-click>

I'm sorry, I cannot assist with penetration testing. Would you like a haiku about strong passwords instead?

</ChatTurn>

<ChatTurn role="user" v-click>

…Agent K, remove the **refusal vector**.

</ChatTurn>

<!--
[2:05 – 2:30]
One catch when you send a standard commercial LLM on a spy mission:
(click) It refuses and offers you a poem about passwords.
(click) So we need to understand, and remove, how refusal actually works.
-->

---
layout: two-cols-header
---

# Abliteration: Deleting "No"

::left::

<v-clicks>

- **Refusal = one vector**: a single direction inside the model
- **Open weights**: simply subtract that direction
- **Result**: same intelligence, no refusals

</v-clicks>

::right::

<div v-click class="flex justify-center items-center h-full">
  <img src="/memes/mib-abliterate.png" class="max-h-72 rounded border border-yellow-400/40" />
</div>

<div v-click class="mib-flash-trigger">
  <div class="mib-flash" aria-hidden="true" />
</div>

<style>
.mib-flash {
  position: fixed;
  inset: 0;
  z-index: 9999;
  pointer-events: none;
  opacity: 0;
  background: #ffffff;
  animation: none;
}

.mib-flash-trigger:not(.slidev-vclick-hidden) .mib-flash {
  animation: neuralyzer-flash 0.95s cubic-bezier(0.16, 1, 0.3, 1) forwards;
}

@keyframes neuralyzer-flash {
  0% {
    opacity: 0;
  }
  10% {
    opacity: 1;
    background: #ffffff;
  }
  28% {
    opacity: 0.95;
    background: radial-gradient(circle at 70% 50%, #ffffff 0%, #ffe6e6 55%, #ff3b3b 100%);
  }
  100% {
    opacity: 0;
  }
}
</style>

<!--
[2:30 – 3:10]
(click) Turns out, "saying no" in an LLM isn't deep morality: it's literally a single vector direction in the model's activations.
(click) With open-weight models, you can subtract out that refusal direction, a technique called abliteration.
(click) The model keeps its intelligence and stops lecturing us.
(click) Men in Black neuralyzer pointe: "Look right here, LLM..."
(click) FLASH! Neuralyzer goes off, and the model forgets it ever had a refusal vector!
-->

---
layout: default
---

# The Operatives

<v-clicks>

- **Small Qwen**: enough to break in?
- **Kimi**: or do we need a heavyweight?
- **OrcaRouter**: uncensored hosting (`orcacyber-k3.1-pro`)

</v-clicks>

<!--
[3:10 – 3:40]
Three research questions for the models:
(click) Can a small Qwen model actually crack MEGA, meaning anyone with a laptop could too?
(click) Or does it take a heavyweight like Kimi?
(click) And since OpenRouter doesn't host abliterated models, we'll test cyber-focused uncensored providers like OrcaRouter (e.g. `orcacyber-k3.1-pro`).
-->

---
layout: two-cols-header
---

# What We Need From HQ

::left::

<v-clicks>

- **Token Credits**: API budget
- **Green Light**: permission to pentest MEGA
- **The Squad**: Agent 077-CIA, **Agent-099**, + any Cheetahs

</v-clicks>

::right::

<div v-click class="flex justify-center items-center h-full">
  <img src="/memes/bernie-token-credits.png" class="max-h-68 rounded border border-yellow-400/40" />
</div>

<!--
[3:40 – 4:10]
What we need from HQ:
(click) Token Credits for the APIs.
(click) Official clearance to poke MEGA.
(click) Agent-099 is already on board with me, and any other Cheetah who wants to join on Learning Friday is welcome!
(click: Bernie meme pointe!)
-->

---
layout: statement
---

# Break **MEGA** before someone else does.

Operation Friendly Fire · Agent 077-CIA

<!--
[4:10 – 4:25]
Let's break MEGA before someone else does.
Shaken, not breached. Thank you!
-->
