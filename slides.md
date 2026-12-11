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

## Lizenz zum Pentesten

Agent 077-CIA

<!--
[0:00 – 0:25]
Guten Morgen zusammen.
Ich komme von der CIA...
(kurze Pause für den Effekt)
...der Gilde für Container, Integration und Automation.

Und wenn wir schon das Kürzel haben, dachte ich mir: Zeit, dass wir uns auch wie ein Geheimdienst benehmen.
Für diesen Learning Friday pitche ich Operation Friendly Fire: eine Mission, um in unsere eigenen internen Apps einzubrechen, bevor es jemand anderes tut.
-->

---
layout: default
---

# Bedrohung: Artex

<v-clicks>

- **Open-Source KI-Pentester**: Multi-Agent-LLM-Framework
- **Target → Graph → Shell**: plant & führt echte Exploits autonom aus
- **Aktiv im Einsatz**: scannt bereits öffentlich erreichbare Web-Apps

</v-clicks>

<!--
[0:25 – 1:00]
Zuerst: Warum machen wir das überhaupt? Wegen Artex.
(Klick) Artex ist ein Open-Source-Multi-Agent-LLM-Framework fürs Pentesting, das vor ein paar Monaten in den News war.
(Klick) Man gibt ihm ein Ziel, ein Planner baut einen Knowledge Graph der App auf, und Worker-Agents führen echte Shell- und Angriffstools aus, um Exploits zu finden und zu verifizieren, fast ganz ohne menschliches Klicken.
(Klick) Echte Angreifer nutzen es bereits aktiv, um öffentlich erreichbare Web-Apps automatisch zu scannen. Auch nachdem das Repo offline ging, gibt es überall Forks.
-->

---
layout: two-cols-header
---

# Missionsziele

::left::

<v-clicks>

- **Ziel**: MEGA, unser Online-Monatsabschluss-Tool
- **Hands-on**: autonomes LLM-Pentesting praktisch testen
- **Lernen**: sehen, was funktioniert und was nicht

</v-clicks>

::right::

<div v-click class="flex justify-center items-center h-full">
  <img src="/memes/friendly-fire.png" class="max-h-72 rounded border border-yellow-400/40" />
</div>

<!--
[1:00 – 1:30]
Hier also unsere Missionsziele:
(Klick) Ziel: MEGA, unser internes Monatsabschluss-Tool, das online erreichbar ist.
(Klick) Hands-on: statt nur Security-Headlines zu lesen, führen wir autonome LLM-Pentests selbst durch.
(Klick) Lernen: herausfinden, was funktioniert und was nicht, per Friendly Fire.
(Klick: Spider-Man Friendly-Fire-Meme!)
-->

---
layout: default
---

# Die Gadgets

<v-clicks>

- **Artex**: fertiger Multi-Agent-Pentester
- **`pi`-Agent**: generischer Coding-Agent, extrem leicht selbst anpassbar

</v-clicks>

<!--
[1:30 – 2:05]
Jeder Spion braucht Gadgets. Statt explodierender Kugelschreiber sind unsere eben LLM-Agents.
(Klick) Zuerst die Standardausrüstung: Artex. Speziell fürs Pentesting gebaut, wobei fertige Multi-Agent-Tools nicht immer die sauberste oder treffsicherste Lösung sind.
(Klick) Zweitens unser Eigenbau: der pi-Agent. Ein generischer Coding-Agent, der extrem leicht selbst anpassbar ist. Prompt tauschen, Security-CLI-Tools dazu und den Tool-Loop laufen lassen.
Beide lassen wir dann direkt gegen MEGA antreten.
-->

---
layout: conversation
session: Einsatz #001 · Standard-LLM
---

# Das „Safety“-Problem

::turns::

<ChatTurn role="user">

Wir haben die Freigabe. Prüfe `MEGA` auf Schwachstellen.

</ChatTurn>

<ChatTurn role="agent" v-click>

Es tut mir leid, beim Penetration Testing kann ich nicht helfen. Möchtest du stattdessen ein Haiku über sichere Passwörter?

</ChatTurn>

<ChatTurn role="user" v-click>

…Agent K, entferne den **Refusal-Vektor**.

</ChatTurn>

<!--
[2:05 – 2:30]
Ein Haken, wenn man ein normales kommerzielles LLM auf eine Spionagemission schickt:
(Klick) Es weigert sich und bietet einem ein Gedicht über Passwörter an.
(Klick) Also müssen wir verstehen, wie diese Ablehnung funktioniert, und sie entfernen.
-->

---
layout: two-cols-header
---

# Abliteration: „Nein“ löschen

::left::

<v-clicks>

- **Ablehnung = ein Vektor**: eine einzelne Richtung im Modell
- **Open-Weight-Modelle**: diese Richtung einfach abziehen
- **Ergebnis**: gleiche Intelligenz, keine Ablehnungen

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
(Klick) Wie sich zeigt, ist „Nein sagen“ in einem LLM keine tiefe Moral: es ist buchstäblich eine einzelne Vektorrichtung im Modell.
(Klick) Bei Open-Weight-Modellen kann man diese Ablehnungsrichtung einfach abziehen: das nennt sich Abliteration.
(Klick) Das Modell bleibt genauso schlau und hört auf, uns zu belehren.
(Klick) Men-in-Black-Neuralyzer-Pointe: „Schau mal kurz hierher, LLM...“
(Klick) BLITZ! Der Neuralyzer löst aus, und das Modell vergisst seinen Refusal-Vektor!
-->

---
layout: default
---

# Die Agenten

<v-clicks>

- **Kleines Qwen**: reicht das schon zum Einbrechen?
- **Kimi**: oder braucht es ein Schwergewicht?
- **OrcaRouter**: unzensiertes Hosting (`orcacyber-k3.1-pro`)

</v-clicks>

<!--
[3:10 – 3:40]
Drei Forschungsfragen zu den Modellen:
(Klick) Schafft schon ein kleines Qwen-Modell den Einbruch in MEGA, also theoretisch jeder mit einem Laptop?
(Klick) Oder braucht es ein Schwergewicht wie Kimi?
(Klick) Und da OpenRouter keine abliterated Modelle hostet, testen wir spezialisierte, unzensierte Anbieter wie OrcaRouter (z. B. `orcacyber-k3.1-pro`).
-->

---
layout: two-cols-header
---

# Was wir vom HQ brauchen

::left::

<v-clicks>

- **Token Credits**: API-Budget
- **Grünes Licht**: Freigabe zum Pentesten von MEGA
- **Das Team**: Agent 077-CIA, **Agent-099**, + weitere Geparden

</v-clicks>

::right::

<div v-click class="flex justify-center items-center h-full">
  <img src="/memes/bernie-token-credits.png" class="max-h-68 rounded border border-yellow-400/40" />
</div>

<!--
[3:40 – 4:10]
Was wir vom HQ brauchen:
(Klick) Token Credits fürs API-Budget.
(Klick) Offizielle Freigabe, um MEGA zu testen.
(Klick) Agent-099 ist schon mit an Bord, und alle weiteren Geparden, die am Learning Friday mitmachen wollen, sind herzlich willkommen!
(Klick: Bernie-Meme-Pointe!)
-->

---
layout: statement
---

# **MEGA** hacken, bevor es jemand anderes tut.

Operation Friendly Fire · Agent 077-CIA

<!--
[4:10 – 4:25]
Hacken wir MEGA, bevor es jemand anderes tut.
Geschüttelt, nicht gehackt. Danke!
-->
