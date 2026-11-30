# ⚡ InelCode IDE (macOS Apple Silicon)

[🇺🇸 **English**](#-english) • [🇧🇷 **Português**](#-português)

---

## 🇺🇸 English

**Ultra-low latency native IDE built in C++23, Swift/AppKit, and Lua 5.4 — featuring Local (Ollama) and Hybrid (BYOK) AI.**

No Electron. No invasive telemetry. Engineered for instant startup, minimal RAM footprint, and Zero-Trust AI orchestration.

### 🍺 Quick Install via Homebrew
```bash
brew install --cask hakootunix/inelcode/inelcode
```
* **Direct Download:** [InelCode v1.0.0-beta (.dmg — 5,3 MB)](https://github.com/hakootunix/inel-code-releases/releases/download/v1.0.0-beta/InelCode-1.0.0-arm64.dmg)
* **SHA-256:** `aa1cb73525f280fb4d3f0d7f13fc99e96506c4fc73920e90ec458ec51e1aa7e4`

---

## 🖥️ Interface Overview / Visão Geral da Interface

### 1. Zero-Config Welcome Screen & Silent AI Discovery
*Tela Inicial Zero-Config & Descoberta Silenciosa de IA*
[![Welcome Screen](./interface.png)](https://github.com/hakootunix/inel-code-releases/releases/download/v1.0.0-beta/InelCode-1.0.0-arm64.dmg)

### 2. Universal Semantic Hover + Live Preview
*Busca Semântica Universal no Hover + Preview Ao Vivo*
[![Semantic Hover & Live Preview](./busca.png)](https://github.com/hakootunix/inel-code-releases/releases/download/v1.0.0-beta/InelCode-1.0.0-arm64.dmg)

### 3. Integrated AI Agent & Multi-Language Editing
*Agente de IA Integrado & Edição Multi-Linguagem*
[![AI Agent & Multi-Language](./linguagem.png)](https://github.com/hakootunix/inel-code-releases/releases/download/v1.0.0-beta/InelCode-1.0.0-arm64.dmg)

### 4. Drag & Drop Visual Designer for TOTVS Protheus + SmartClient
*Designer Visual Drag & Drop TOTVS Protheus + SmartClient*
[![Protheus Visual Designer](./visual.png)](https://github.com/hakootunix/inel-code-releases/releases/download/v1.0.0-beta/InelCode-1.0.0-arm64.dmg)

---

## 📊 Real Benchmarks (Apple M4 • macOS)/   INELCODE IDE — BENCHMARK OFICIAL DE PERFORMANCE
  Data: 30/11/2026 10:00:56

| Metric | InelCode (Native C++23 / Swift) | Electron-based IDEs |
| :--- | :---: | :---: |
| **Cold Start** | **95.4 ms** | ~1,500 – 3,000 ms |
| **RAM Usage (RSS)** | **172.5 MB** | ~900 – 1,400 MB |
| **Installer Size** | **~5.3 MB** | > 300 MB |
| **Search & RAG Engine** | **C++23 + USearch Vector** | Node.js / IPC |

---

## ✨ Key Highlights

* **🧠 Hybrid & Dual-Model AI:** Auto-discovers local **Ollama** instances (backed by a C++23 USearch vector index) or lets you bring your own API keys (**Claude, OpenAI, Gemini, xAI Grok, DeepSeek**) with *Dual-Model Hot-Swap*.
* **🔍 Universal Semantic Hover:** Hover for `0.5s` over any symbol across **21+ languages** to inspect its original creation commit via `git log`, workspace occurrences, and local AI usage examples.
* **🛠️ Multi-File Composer & Inline Diff:** Refactor multiple files at once with colorized diffs (`+` / `-`) before writing to disk, using context mentions like `@Workspace`, `@Git`, and `@Errors`.
* **🛡️ Zero-Trust Security & SHA-256 Vault:** Explicit user approval required before any agent reads/modifies sensitive files (`.env`, `.key`, `.sqlite`) or runs destructive commands.
* **🚀 Built-in Native Suites:**
  * **Python & PHP 8.5 Pro:** Visual variable inspector (`🐞 Vars`), `venv`/Composer manager, test runner, and live web/JSON preview.
  * **TOTVS Protheus (ADVPL / TLPP):** Drag & Drop Visual Designer with 16 native components, syntax auditor, and live **SmartClient Preview**.
  * **Lua 5.4 Extensibility:** Embedded Lua VM inside the C++23 core with REPL console and native API (`inel.*`).

---

## 📦 Manual Installation (Beta)

1. Download **`InelCode-1.0.0-arm64.dmg`** from [Direct Download](https://github.com/hakootunix/inel-code-releases/releases/download/v1.0.0-beta/InelCode-1.0.0-arm64.dmg).
2. Open the `.dmg` and drag **InelCode** to your **Applications** folder.
3. Since this evaluation build uses ad-hoc code signing, run the following command in **Terminal** before first launch:
   ```bash
   xattr -cr /Applications/InelCode.app
   ```

---

## 🇧🇷 Português

**IDE nativo de ultra-baixa latência construído em C++23, Swift/AppKit e Lua 5.4 — com IA Local (Ollama) e Híbrida (BYOK).**

Sem Electron. Sem telemetria invasiva. Projetado para abrir instantaneamente, consumir o mínimo de memória e orquestrar agentes de IA locais ou na nuvem com segurança Zero-Trust.

### 🍺 Instalação Rápida via Homebrew
```bash
brew install --cask hakootunix/inelcode/inelcode
```
* **Download Direto:** [InelCode v1.0.0-beta (.dmg — 5,3 MB)](https://github.com/hakootunix/inel-code-releases/releases/download/v1.0.0-beta/InelCode-1.0.0-arm64.dmg)

### ✨ Principais Diferenciais

* **🧠 IA Híbrida & Dual-Model Hot-Swap:** Rode 100% offline com **Ollama** (busca vetorial local em C++23 via USearch) ou conecte suas próprias chaves (**Claude, OpenAI, Gemini, xAI Grok e DeepSeek**) pareando 2 modelos simultaneamente.
* **🔍 Busca Semântica Universal no Hover:** Repouse o cursor por `0,5s` sobre qualquer função ou classe (**21+ linguagens**) para ver a origem no `git log`, ocorrências no projeto e exemplos gerados pela IA local.
* **🛠️ Composer Multi-Arquivo & Inline Diff:** Refatore múltiplos arquivos de uma vez com revisão visual antes de gravar no disco (`@Workspace`, `@Git`, `@Errors`).
* **🛡️ Segurança Zero-Trust & Cofre SHA-256:** Nenhum agente altera arquivos sensíveis (`.env`, `.key`, `.sqlite`) ou executa comandos destrutivos sem sua autorização explícita.
* **🚀 Suítes Nativas Integradas:** **Python & PHP 8.5 Pro** (inspetor visual de variáveis + preview ao vivo), **TOTVS Protheus (ADVPL/TLPP)** (Designer Visual Drag & Drop + SmartClient Preview) e **Lua 5.4** embarcada.

### 📦 Instalação Manual (Beta)
1. Baixe o **`InelCode-1.0.0-arm64.dmg`** pelo [Link Direto](https://github.com/hakootunix/inel-code-releases/releases/download/v1.0.0-beta/InelCode-1.0.0-arm64.dmg) e arraste o **InelCode** para **Applications**.
2. Execute no Terminal antes de abrir pela primeira vez:
   ```bash
   xattr -cr /Applications/InelCode.app
   ```

---

## 🐛 Feedback & Community

Found a bug, bottleneck, or have feature suggestions? **[Open an Issue here](https://github.com/hakootunix/inel-code-releases/issues)** with your Mac model and macOS version.

---
*Legal Notice / Aviso Legal: TOTVS®, Protheus®, ADVPL®, TLPP® and SmartClient® are registered trademarks of TOTVS S.A. InelCode is an independent project and is not affiliated with or endorsed by TOTVS S.A.*
