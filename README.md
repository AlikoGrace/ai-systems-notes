# AI Systems Security Notes

This repository is a **long-term personal knowledge archive** documenting my journey building **LLM-based automation systems** and systematically studying how they **fail, get abused, or break**, and how to **engineer against those failures**.

The focus is **system-centric security of AI applications**, not abstract AI ethics, governance, or model alignment.

This repository is intentionally:

- simple
- text-based
- tool-agnostic
- durable over many years

---

## Purpose

The goals of this repository are to:

- Document real AI systems I build (e.g. LLM-powered automation)
- Capture **failure modes, misuse cases, and abuse patterns**
- Record security and robustness insights as they emerge
- Support academic writing (MPhil thesis, papers)
- Build a long-term archive that may later inform:
  - publications
  - talks
  - teaching
  - a book

This is **not** a polished blog or tutorial repository.  
It is a working notebook for serious system thinking.

---

## Folder Structure

ai-systems-notes/
├── systems/
├── failures/
├── concepts/
├── weekly/

---

### systems/

Descriptions of AI systems I build or modify.

Each file typically includes:

- system purpose
- architecture overview
- design decisions
- assumptions
- trade-offs

---

### failures/

Documented cases where a system:

- behaved unexpectedly
- was abused or misused
- leaked information
- failed under adversarial input

Each entry focuses on:

- trigger (input / condition)
- expected behavior
- actual behavior
- impact
- mitigation attempt

This folder is treated as **primary research material**.

---

### concepts/

Short, self-written concept notes derived from:

- reading
- experiments
- reflection

Rules:

- one idea per note
- written in my own words
- explicitly mapped to real systems

Example topics:

- prompt injection
- access control in LLM apps
- logging and auditability
- threat modeling for AI systems

---

### weekly/

Weekly reflection and decision logs.

Each file answers:

- What did I build?
- What failed or surprised me?
- What patterns am I noticing?

These notes prevent loss of context over time.

## Long-Term Vision

Over time, this archive may support:

- academic publications
- applied research
- teaching material
- consulting frameworks
- a future book on **engineering secure LLM-based systems**

For now, the only objective is **consistent, honest documentation**.

---

## Author

This repository reflects an ongoing learning process.  
Accuracy improves over time. Mistakes are expected and documented. signed Grace Aliko 23/12/2025

---

## Final Note (to self of course 😂)

> This repository is not about looking smart.  
> It is about thinking clearly over a long period of time.
