<div align="center">

# 🌌 Nova Conversation (2026 Edition)
**The high-performance bridge for Local & Cloud AI in Home Assistant.**
</div>
<p align="center">
  <a href="https://github.com/DonTranQuiL/HA-Weerplaza/releases">
    <img src="https://img.shields.io/github/v/release/DonTranQuiL/nova-conversation?style=for-the-badge&color=007ec6" alt="Latest Release">
  </a>
  <a href="https://github.com/DonTranQuiL/HA-Weerplaza/blob/main/LICENSE">
    <img src="https://img.shields.io/github/license/DonTranQuiL/HA-Weerplaza?style=for-the-badge&color=007ec6" alt="License">
  </a>
  <a href="https://github.com/DonTranQuiL/HA-Weerplaza/actions/workflows/hass-ci.yml">
    <img src="https://github.com/DonTranQuiL/HA-Weerplaza/actions/workflows/hass-ci.yml/badge.svg" alt="Home Assistant CI" style="height:28px;">
  </a>

  <a href="https://github.com/DonTranQuiL/HA-Weerplaza/actions">
    <img src="https://img.shields.io/github/actions/workflow/status/DonTranQuiL/HA-Weerplaza/codechecker.yml?style=for-the-badge&label=CODE%20CHECKS&color=5dbb0f" alt="Code Checks">
  </a>
  <a href="https://github.com/DonTranQuiL/HA-Weerplaza/actions">
    <img src="https://img.shields.io/github/actions/workflow/status/DonTranQuiL/HA-Weerplaza/pytest.yml?style=for-the-badge&label=TESTS&color=5dbb0f" alt="Tests">
  </a>
  <a href="https://github.com/DonTranQuiL/HA-Weerplaza/actions">
    <img src="https://img.shields.io/github/actions/workflow/status/DonTranQuiL/HA-Weerplaza/hacs.yaml?style=for-the-badge&label=HACS%20VALIDATION&color=5dbb0f" alt="HACS Validation">
  </a>
  <a href="https://github.com/DonTranQuiL/Nova-Conversation/actions/workflows/codeql.yml">
    <img src="https://img.shields.io/github/actions/workflow/status/DonTranQuiL/Nova-Conversation/codeql.yml?style=for-the-badge&label=CodeQL" alt="CodeQL">
  </a>

  <a href="https://github.com/pre-commit/pre-commit">
    <img src="https://img.shields.io/badge/pre--commit-enabled-5dbb0f?style=for-the-badge" alt="pre-commit">
  </a>
  <a href="https://github.com/astral-sh/ruff">
    <img src="https://img.shields.io/badge/code%20style-ruff-000000?style=for-the-badge" alt="Ruff">
  </a>
  <a href="https://codecov.io/gh/DonTranQuiL/HA-Weerplaza">
    <img src="https://codecov.io/gh/DonTranQuiL/HA-Weerplaza/branch/main/graph/badge.svg" alt="Coverage" style="height:28px;">
  </a>

  <a href="https://hacs.xyz/">
    <img src="https://img.shields.io/badge/HACS-CUSTOM-ff6e27?style=for-the-badge" alt="HACS">
  </a>
  <a href="https://www.home-assistant.io/">
    <img src="https://img.shields.io/badge/Home%20Assistant-2024.5%2B-007ec6?style=for-the-badge" alt="Home Assistant">
  </a>

  <a href="https://github.com/DonTranQuiL">
    <img src="https://img.shields.io/badge/maintainer-%40DonTranQuiL-007ec6?style=for-the-badge" alt="Maintainer">
  </a>
  <a href="https://ko-fi.com/DonTranQuiL">
    <img src="https://img.shields.io/badge/buy%20me%20a%20coffee-donate-ffdd00?style=for-the-badge" alt="Donate">
  </a>
  <a href="https://liberapay.com/Malosaaa/donate">
    <img src="https://liberapay.com/assets/widgets/donate.svg" alt="Donate using Liberapay" height="28">
  </a>
  <a href="https://liberapay.com/Malosaaa/donate">
    <img src="https://img.shields.io/liberapay/patrons/Malosaaa.svg?logo=liberapay&style=for-the-badge" alt="Liberapay patrons">
  </a>
  <a href="https://liberapay.com/Malosaaa/donate">
    <img src="https://img.shields.io/liberapay/goal/Malosaaa.svg?logo=liberapay&style=for-the-badge" alt="Liberapay goal">
  </a>
  <a href="https://community.home-assistant.io/">
    <img src="https://img.shields.io/badge/community-forum-007ec6?style=for-the-badge" alt="Community">
  </a>
  <a href="https://discord.gg/qaHPTTKHae">
    <img src="https://img.shields.io/badge/Discord-join%20community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord">
  </a>
</p>


### 🚀 A Community Revival 
Huge thanks to [Michelle Avery](https://github.com/michelle-avery) for the original project. Since the original repo has been inactive, I have fully rewritten the core architecture to bring it up to 2026.1+ standards, focusing on speed, reliability, and native streaming. 

This repo does have CL passing that means github installs the addon into hass and test it. 



Bring the power of advanced Language Models to Home Assistant. This integration doesn't just chat—it physically controls your smart home and streams responses in real-time. Because it uses the universal OpenAI API standard, you can point this at **OpenRouter, LM Studio, LocalAI, Groq, Ollama**, or any compatible endpoint.

---

## 🌟 The "Next Level" Updates
This **Community Revived** version supercharges the original vision with modern architectural fixes:

* **Ultra-Low Latency:** Optimized for efficiency. In testing on modest hardware (HP T630 via Proxmox), response times dropped from **~50s down to ~10s**. On high-end systems, it is nearly instant.
* **Live Text Streaming:** Responses type out on your screen token-by-token. 
* **Native Tool Buffering:** Includes a custom background buffer that safely catches and executes fragmented JSON tool calls without breaking the chat UI or causing "vanishing text."
* **2026.1+ Ready:** Fully migrated to the new `LLMContext` and `ChatLog` structures. 
* **Dynamic Model Sync:** The integration automatically connects to your provider (OpenRouter, LM Studio, etc.) and builds a searchable dropdown of every available model.
* **Safe Chat Toggle:** Sever the LLM's connection to your devices with a single UI switch—perfect for using smaller models for general chat without risking hallucinations.
* **Circuit Breaker:** Built-in loop protection prevents models from getting stuck in endless tool-calling loops, saving your API credits and system resources.

---

## ✨ Core Features
* **Smart Home Control:** Fully integrated with Home Assistant's `llm_hass_api`. The AI can toggle lights, check sensors, and run scripts via natural language.
* **Custom Base URLs:** Running a local model on an old gaming PC? Just point the Base URL to your local IP.
* **Wide Compatibility:** Continues to support `max_tokens` for maximum compatibility with older or open-source local model providers.

---

## 🚀 Installation & Setup

### Marketplace (Home Assistant 2026.11 and newer, recommended)

[![Open your Home Assistant instance and open this repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=DonTranQuiL&repository=Nova-Conversation&category=integration)

1. In Home Assistant, go to **Settings > Marketplace** and search for **Nova Conversation** (or use the button above).
2. Open it and select **Install**. The setup starts right away, no restart needed.

> **Not in the Marketplace catalog yet?** Nova Conversation is not in the HACS default list yet, so it does not show up in the Marketplace search. Until it is, select **Add from link** in the upper-right corner of the Marketplace, enter `https://github.com/DonTranQuiL/Nova-Conversation`, select **Add**, then open Nova Conversation and select **Install**.

### HACS (Home Assistant before 2026.11)

1.  In **HACS**, click the three dots (⋮) in the top right → **Custom repositories**, paste `https://github.com/DonTranQuiL/Nova-Conversation` with category **Integration** and click **Add**.
2.  Search for **Nova Conversation**, click **Download** and restart Home Assistant.
3.  Go to **Settings > Devices & Services > Add Integration** and search for **Nova Conversation**.

### Manual

1.  Copy the `nova_conversation` folder into your `custom_components` directory.
2.  Restart Home Assistant.
3.  Go to **Settings > Devices & Services > Add Integration**.
4.  Search for **Nova Conversation**.

### Setup

1.  Enter your **API Key** and **Base URL** (defaults to `https://api.openai.com/v1`).
2.  Go to the integration **Configure** menu. Uncheck "Recommended" and click submit to reveal the advanced options, including the dynamic model dropdown!

---

## ⚠️ Model Recommendations
* **Local Models:** For reliable house control, use at least a **20B+ parameter** model. Smaller models (2B - 8B) are great for chat but may struggle with JSON tool formatting.
* **Cloud Models:** `openai/gpt-4o-mini` or `anthropic/claude-3-haiku` provide exceptional speed and accuracy.

---

## 🖼️ Interface
The selector interface auto-populates from your chosen provider (Example using OpenRouter):
<img width="753" height="905" alt="Interface Animation" src="https://github.com/user-attachments/assets/fbddb5fc-c8d0-4c38-93f6-d7fbaeefdf08" />

---

## 📈 Real-World Performance
Experience a massive leap in speed.
<img width="753" height="905" alt="Performance Question" src="https://github.com/user-attachments/assets/ec07a6bb-1576-4367-a661-960c59f484fa" />

## 🔒 Security & Privacy

- **Automated security scanning:** Continuously scanned on every commit, pull request, and weekly schedule with [GitHub CodeQL](https://github.com/DonTranQuiL/Nova-Conversation/actions/workflows/codeql.yml) and **Dependabot** vulnerability alerts.
- **No telemetry or tracking:** This integration does not collect analytics or phone home — it only communicates with its configured data source and your local Home Assistant instance.
- **Responsible disclosure:** Private vulnerability reporting is enabled. See [SECURITY.md](https://github.com/DonTranQuiL/Nova-Conversation/security/policy) to report a security issue privately.
