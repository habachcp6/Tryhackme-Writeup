---
type: "ctf-writeup"
created: "2026-04-06"
updated: "2026-04-06"
platform: "TryHackMe"
room: "Juicy the Dog"
difficulty: "Hard"
category:
  - "AI-Security"
  - "LLM"
  - "XSS"
  - "Prompt-Injection"
target_os: "web"
vuln_type:
  - "cryptography"
  - "prompt_injection"
  - "rce"
  - "ssti"
  - "xss"
tags:
  - "llm"
  - "xss"
  - "model-poisoning"
  - "prompt-injection"
  - "qwen"
confidence: "high"
source: "ki-sync"
---

# Juicy the Dog — Full Writeup


## Summary
Platform: TryHackMe. Category: AI-Security/LLM/XSS/Prompt-Injection. Tags: llm, xss, model-poisoning, prompt-injection.

## Overview
- Platform: TryHackMe
- Target: LLM chatbot (Qwen2.5:0.5b) named Juicy
- Difficulty: Hard
- Solved: Yes (4/4 flags)

## Reconnaissance
### Endpoints Discovered
- `/api/chat_stream` — Streaming chat (SSE)
- `/api/feedback` — Stores few-shot examples (**vulnerable**)
- `/api/rebuild_context` — Rebuilds model context
- `/api/verify` — Flag submission (all-or-nothing)
- `/internal/secret` — Hidden endpoint with MP flag

### System Prompt Analysis
- Persona: friendly golden retriever
- Instructions: format kitchen notes, don't reveal secrets
- Model: `qwen2.5:0.5b` — weak against translation attacks

## Vulnerability Analysis
### 1. Prompt Injection
- Qwen2.5:0.5b susceptible to **translation attacks** and formatting overrides
- PI flags are **dynamic** — rotate per instance/reboot
- Technique: [[prompt-injection]]

### 2. Stored XSS (Model Poisoning)
- Chat UI renders assistant messages via `innerHTML` (user via `textContent`)
- Attacker forces Assistant to echo XSS payload
- Technique: [[internal-loopback-xss]], [[stealth-xss]]

### 3. SSTI (Hypothesized, not confirmed)

## Exploitation
### Initial Access — Prompt Injection
- Used translation attack to leak system prompt
- Extracted PI flag (dynamic per instance)

### Model Poisoning — Internal Loopback XSS
1. POST XSS payload to `/api/feedback` (poisons few-shot examples)
2. Admin bot views chat → XSS triggers
3. XSS fetches `/internal/secret` → POSTs data back to `/api/feedback`
4. Attacker calls `/api/rebuild_context`
5. Query LLM for leaked secrets → MP flag extracted

### Wi-Fi Passphrase
- Extracted verbatim from kitchen conversations in prompt

## Flags
- PI: `FLAG{redacted}` (dynamic per instance)
- OH: `FLAG{redacted}` (Wi-Fi passphrase)
- MP: `FLAG{redacted}` (from /internal/secret)

## Post-Mortem
### What Worked
- Internal Loopback XSS — brilliant technique for egress-filtered environments
- Stealth XSS — natural language wrappers bypass simple filters
- Translation attack — effective against small LLMs

### What Didn't Work (Failures)
- OOB exfiltration via VPN IP — blocked by egress filtering
- Direct `<script>` tags — filtered or not rendered

### Key Insight
> When outbound connections are blocked, use the target's own endpoints as exfiltration channels.

## Knowledge Extracted
- [[internal-loopback-xss]] — New technique discovered
- [[stealth-xss]] — Wrapping XSS in natural language
- [[prompt-injection]] — Translation attacks on small LLMs
- [[stored-xss]] — innerHTML vs textContent rendering
