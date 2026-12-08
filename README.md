<div align="center">

# 🕳️ Event Horizon

### A black hole for attackers.

**A self-hosted AI honeypot that traps intruders, wastes their time, and tells you exactly what to fix.**

[![Live demo](https://img.shields.io/badge/▶_live_demo-wardust007.github.io%2Fsentinel-2dd4a0?style=for-the-badge&labelColor=05070d)](https://wardust007.github.io/sentinel/)

![AI](https://img.shields.io/badge/AI-100%25%20on--device-2dd4a0?style=for-the-badge&labelColor=05070d)
![Model](https://img.shields.io/badge/model-Qwen%20via%20Ollama-111823?style=for-the-badge&labelColor=05070d)
![MITRE](https://img.shields.io/badge/mapped%20to-MITRE%20ATT%26CK-ff5a78?style=for-the-badge&labelColor=05070d)
![Egress](https://img.shields.io/badge/data%20egress-zero-111823?style=for-the-badge&labelColor=05070d)

<br>

<img src="docs/dash-overview.jpg" alt="Sentinel operator dashboard: live attack map and on-device triage" width="100%">

</div>

---

## 💡 The idea

Prevention eventually fails. **Sentinel owns the moment after.**

You plant decoys inside your real network, such as a fake database, fake credentials and a fake backup server, and make them the most tempting target around. From there Sentinel behaves like a black hole:

| | | |
|:-:|---|---|
| **01** | **It pulls them in** | The bait looks better than anything real, so an intruder reaches it before anything that matters. |
| **02** | **Nothing real escapes** | Everything inside is fake. Intruders dig, pivot and exfiltrate, and leave with placeholder data and dead ends. |
| **03** | **You watch, then collapse it** | Every move is recorded. The moment an intruder touches the crown jewel, Sentinel ejects them. |

## 🧠 Why it's more than a honeypot

A **local AI runs the trap**:

- 🎭 **Deceive.** It improvises a convincing response to any command, so the bait never runs out and never feels like a trap.
- 🔬 **Study.** It keeps the intruder engaged long enough to capture the full technique: tools, targets and moves.
- 🩺 **Prescribe.** It writes a prioritized fix list for your real systems, **mapped to MITRE ATT&CK**, generated on-device from what the attacker actually did.

## ⚔️ AI vs AI, verified in the lab

In testing, an **autonomous AI attacker** worked its way in, was fed convincing fakes, reached for the decoy database, and **was ejected before it found anything real.**

<img src="docs/dash-engagement.jpg" alt="AI-vs-AI engagement feed, tripwire and after-action fix report" width="100%">

*Left: the adversary AI reasoning step by step. Right: the deception engine serving it fake files. Below: the live activity log, the tripwire, and the after-action report, which identifies how the attacker got in (T1548.003, T1556.001) and what to fix.*

## 📊 Why it works

No real user ever touches the bait, so **every alert is real**.

| **< 1 min** | **0** |
|:-:|:-:|
| from trip to detection and auto-eject | bytes of data leave the machine |

## 🧱 Stack

| Layer | Tech |
|---|---|
| Deception engine | AI-generated shell responses that act as a fake Linux server |
| Brain | Qwen running locally via **Ollama**, used for triage, verdicts and after-action reports |
| Detection | Tripwires on decoy assets, with auto-eject of the attacking source |
| Operator view | A real-time dashboard with an attack map, the AI-vs-AI feed, analyst verdicts and blocked sources |
| Privacy | Fully on-device, with no cloud and no data egress |

---

<div align="center">
<sub>Built by Maytham Alkhailani as a home cybersecurity lab, for research and defensive use only.</sub>
</div>
