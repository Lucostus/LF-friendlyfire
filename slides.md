---
theme: '@gepardec/slidev-theme-gepardec'
layout: cover
title: Operation Friendly Fire
info: |
  Learning Friday Pitch — Operation Friendly Fire.
  CIA (Container, Integration, Automation) Gilde.
drawings:
  persist: false
---

# Operation Friendly Fire

## Licensed to Pentest

Agent 077-CIA LF Pitch

<!--
[0:00 – 0:30]
Good morning everyone.
I come to you from the CIA...
(pause for effect)
...the Gilde for Container, Integration, and Automation.

And since we already have the acronym, I figured it's time we actually act like a secret service.
This Learning Friday, I'm pitching Operation: Friendly Fire — a mission to hack our own internal apps before anyone else does.
-->

---
layout: two-cols-header
---

# The Target: MEGA

::left::

<v-clicks>

- **MEGA** — our end-of-the-month tool, **online & accessible**
- **Artex** made headlines — time for real hands-on LLM pentesting
- **Friendly Fire** — find the holes before an outsider does

</v-clicks>

::right::

<div v-click class="flex justify-center items-center h-full">
  <img src="/memes/friendly-fire.png" class="max-h-72 rounded border border-yellow-400/40" />
</div>

<!--
[0:25 – 1:00]
(click) Our target is MEGA — our end-of-the-month tool, reachable online.
(click) Artex made headlines a couple months ago for autonomous LLM pentesting. Instead of just reading blog posts, we want real hands-on experience.
(click) Better we break into it ourselves than someone without a Gepardec badge.
(click — meme pointe!)
-->

---
layout: two-cols-header
---

# Q-Branch: Our Gadgets

::left::

<v-clicks>

- **Artex** — off-the-shelf headline tool, maybe not the best
- **Modded `pi` agent** — our own custom pentest operative
- **Head-to-head** — compare hype vs. custom-built spy gear

</v-clicks>

::right::

<div v-click class="flex justify-center items-center h-full">
  <img src="/memes/q-branch-drake.png" class="max-h-76 rounded border border-yellow-400/40" />
</div>

<!--
[1:00 – 1:35]
Every Bond needs Q-Branch.
(click) We'll test Artex, sure — it's the headline tool — but it might not actually be the best tool for the job.
(click) So we also want to modify the pi agent ourselves into a custom pentest operative.
(click) And see how custom spy gear stacks up against the hype.
(click — meme pointe!)
-->

---
layout: conversation
session: Field Op #001 · Standard LLM
---

# The "Safety" Problem

::turns::

<ChatTurn role="user">

We have authorization. Probe `MEGA` for auth bypasses and SQLi.

</ChatTurn>

<ChatTurn role="agent" v-click>

I'm sorry, I cannot assist with penetration testing. Would you like a haiku about strong passwords instead?

</ChatTurn>

<ChatTurn role="user" v-click>

…Q, remove the **refusal vector**.

</ChatTurn>

<!--
[1:35 – 2:10]
One catch when you send a commercial LLM on a spy mission:
(click) It refuses and offers you a poem about passwords.
(click) So we need to understand — and bypass — how refusal works.
-->

---
layout: two-cols-header
---

# Abliteration: Deleting "No"

::left::

<v-clicks>

- Refusal in LLMs is a **single vector direction** in activation space
- In open-weight models, you can **project out** that direction
- Result: same intelligence, **zero moral lectures**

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
[2:10 – 2:45]
(click) Turns out, "saying no" in an LLM isn't deep morality — it's literally a single direction (a vector) in the model's activations.
(click) With open-weight models, you can mathematically remove that refusal direction — a technique called abliteration.
(click) Suddenly the model keeps its intelligence, drops the lectures, and actually helps us pentest.
(click) Men in Black neuralyzer pointe: "Look right here, LLM..."
(click) FLASH! Neuralyzer goes off — model forgets it ever had a refusal vector!
-->

---
layout: default
---

# The Operatives

<v-clicks>

- **Small Qwen** — Can a tiny model actually break into MEGA?
- **Kimi** — Or do we need heavyweight reasoning to get in?
- **Uncensored hosting** — OpenRouter likely won't host abliterated models, so researching a "sketchy" provider is part of the mission

</v-clicks>

<!--
[2:45 – 3:20]
That gives us three super fun research questions:
(click) Can a small Qwen model actually pop MEGA — meaning any script kiddie with a laptop could too?
(click) Or do we need a heavy hitter like Kimi?
(click) And since OpenRouter probably doesn't host abliterated models, finding a slightly sketchy inference provider is literally part of the research.
-->

---
layout: two-cols-header
---

# What We Need From HQ

::left::

<v-clicks>

- **Token Credits** — API budget to test models & providers
- **Green Light** — Authorized Friendly Fire on MEGA
- **The Squad** — Agent 077-CIA & **Agent-099** are in — more Gepards welcome!

</v-clicks>

::right::

<div v-click class="flex justify-center items-center h-full">
  <img src="/memes/bernie-tokens.png" class="max-h-68 rounded border border-yellow-400/40" />
</div>

<!--
[3:20 – 3:45]
What we need from HQ:
(click) Token Credits to fuel the models and providers.
(click) The official green light to poke MEGA.
(click) Agent-099 is already on board with me — and any other Gepard who wants to join the squad on Learning Friday is welcome!
(click — meme pointe!)
-->

---
layout: statement
---

# Break **MEGA** — before someone else does.

Operation Friendly Fire · Agent 077-CIA & Agent-099

<!--
[3:45 – 4:00]
Let's break MEGA — before someone else does.
Shaken, not breached. Thank you!
-->
