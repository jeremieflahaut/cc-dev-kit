---
max_turns: 30
timeout_seconds: 900
allowed_tools: [Read, Glob, Grep, Agent, Skill]
---

La compta a validé ce cas : trois articles à 1000, 2000 et 3000 centimes doivent donner 5400 centimes après remise, quand le service de tarifs ne répond pas. Aujourd'hui `applyDiscount` plante sur ce panier. Corrige-le.
