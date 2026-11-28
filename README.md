# ⚡ InelCode IDE (macOS Apple Silicon)

[🇺🇸 **English**](#-english) • [🇧🇷 **Português**](#-português)

---

## 🇺🇸 English

**Ultra-low latency native IDE built in C++23, Swift/AppKit, and Lua 5.4 — featuring Local (Ollama) and Hybrid (BYOK) AI.**

* Zero Electron, zero invasive telemetry, instant launch times, and low memory overhead.
* **Quick Install via Homebrew:** `brew install --cask hakootunix/inelcode/inelcode`
* **Direct Download:** [InelCode v1.0.0-beta (.dmg — 5.1 MB)](https://github.com)
* **Highlights:** Hybrid AI (Ollama + BYOK for Claude, OpenAI, Gemini, etc.), Universal Semantic Hover (21+ languages), Multi-File Composer with Inline Diff, Zero-Trust security, and native suites for Python/PHP, TOTVS Protheus (ADVPL/TLPP), and Lua 5.4.
* **Benchmarks (Apple M4):** Cold Start in **99.1 ms** (vs. ~1.5–3s for Electron), RAM usage around **196.9 MB**, and installer size of **~5.1 MB**.
* For manual installation or SHA-256 verification, please refer to the full template in the source document.

*Legal Notice / Aviso Legal: TOTVS®, Protheus®, ADVPL®, TLPP® e SmartClient® are registered trademarks of TOTVS S.A. InelCode is an independent project and is not affiliated with or endorsed by TOTVS S.A.*
---

## 🇧🇷 Português

**IDE nativo de ultra-baixa latência construído em C++23, Swift/AppKit e Lua 5.4 — com IA Local (Ollama) e Híbrida (BYOK).**

* Sem Electron, sem telemetria invasiva, abertura instantânea e baixo consumo de memória.
* **Instalação Rápida via Homebrew:** `brew install --cask hakootunix/inelcode/inelcode`
* **Download Direto:** [InelCode v1.0.0-beta (.dmg — 5.1 MB)](https://github.com)
* **Principais Diferenciais:** IA Híbrida (Ollama + BYOK para Claude, OpenAI, Gemini, etc.), Busca Semântica no Hover (21+ linguagens), Composer Multi-Arquivo com Inline Diff, segurança Zero-Trust e suítes nativas para Python/PHP, TOTVS Protheus (ADVPL/TLPP) e Lua 5.4.
* **Benchmarks (Apple M4):** Cold Start em **99.1 ms** (contra ~1,5–3s em Electron), RAM em **196.9 MB** e instalador de **~5.1 MB**.
* Para instruções de instalação manual e verificação SHA-256, consulte o documento original completo.

*Aviso Legal: TOTVS®, Protheus®, ADVPL®, TLPP® e SmartClient® são marcas registradas da TOTVS S.A. O InelCode é um projeto independente e não possui vínculo ou endosso da TOTVS S.A.*
---


### 1. Tela Inicial Zero-Config & Descoberta Silenciosa de IA
![Tela Inicial](./interface.png)

### 2. Busca Semântica Universal no Hover + Preview Ao Vivo
![Busca Semântica e Preview](./busca.png)

### 3. Agente de IA Integrado & Edição Multi-Linguagem
![Agente de IA e Multi-Linguagem](./linguagem.png)

### 4. Designer Visual Drag & Drop TOTVS Protheus + SmartClient
![Designer Visual Protheus](./visual.png)



## 📊 Benchmarks Reais (Apple M4 • macOS)

| Métrica | InelCode (Nativo C++23 / Swift) | IDEs Baseados em Electron |
| :--- | :---: | :---: |
| **Cold Start (Abertura)** | **99.1 ms** | ~1.500 – 3.000 ms |
| **Consumo de RAM (RSS)** | **196.9 MB** | ~900 – 1.400 MB |
| **Tamanho do Instalador** | **~5.1 MB** | > 300 MB |
| **Motor de Busca & RAG** | **C++23 + USearch Vetorial** | Node.js / IPC |

---

## ✨ Principais Diferenciais

* **🧠 IA Híbrida & Dual-Model Hot-Swap:** Rode 100% offline com **Ollama** (descoberta automática na máquina ou rede local) ou conecte suas próprias chaves (**BYOK**) para **Claude, OpenAI, Gemini, xAI Grok e DeepSeek**, podendo parear 2 modelos simultaneamente (ex: modelo rápido para *Fill-in-the-Middle* e modelo profundo para arquitetura).
* **🔍 Busca Semântica Universal no Hover:** Repouse o cursor por `0,5s` sobre qualquer função ou classe (em **21+ linguagens**) para ver onde e quando ela foi criada no histórico do **Git**, todas as ocorrências no projeto e exemplos gerados pela IA local.
* **🛠️ Composer Multi-Arquivo & Inline Diff:** Refatore múltiplos arquivos de uma vez com revisão visual (`+` / `-`) antes de gravar no disco, usando atalhos de contexto como `@Workspace`, `@Git` e `@Errors`.
* **🛡️ Segurança Zero-Trust & Cofre SHA-256:** Nenhum agente altera arquivos sensíveis (`.env`, `.key`, `.sqlite`) ou executa comandos destrutivos sem sua autorização explícita. Inclui auditoria opcional de integridade via SQLite SHA-256.
* **🚀 Suítes Nativas Integradas:**
  * **Python & PHP 8.5 Pro:** Inspetor visual de variáveis (`🐞 Vars`), gerenciador de `venv`/`Composer`, executor de testes e preview web/JSON ao vivo.
  * **TOTVS Protheus (ADVPL / TLPP):** Designer Visual *Drag & Drop* com 16 componentes nativos, auditor de sintaxe e simulador **SmartClient Preview** ao vivo.
  * **Extensibilidade Lua 5.4:** VM Lua embarcada no núcleo C++23 com console REPL e API nativa (`inel.*`).

---

## 📦 Como Instalar (Beta)

### 🍺 Instalação Rápida via Homebrew (Recomendado)
```bash
brew install --cask hakootunix/inelcode/inelcode
```


1. Baixe o **`InelCode-1.0.0-arm64.dmg`** na aba [Releases](https://github.com).
2. Abra o `.dmg` e arraste o **InelCode** para a pasta **Applications**.
3. Como esta build de teste utiliza assinatura *ad-hoc*, execute o comando abaixo no **Terminal** antes de abrir pela primeira vez:
   ```bash
   xattr -cr /Applications/InelCode.app
   ```

### 🔒 Verificação SHA-256 (`v1.0.0-beta`)
```text
9b488752879a4f86902d8dec7608ce00a4c9979f76f6066ff03842986a3a613e
```

---

## 🐛 Feedback & Comunidade

Esta é uma versão pública de avaliação para a comunidade. Encontrou algum bug, gargalo ou tem sugestões de melhoria? **[Abra uma Issue aqui](https://github.com)** informando o modelo do seu Mac e a versão do macOS.

---
*Aviso Legal: TOTVS®, Protheus®, ADVPL®, TLPP® e SmartClient® são marcas registradas da TOTVS S.A. O InelCode é um projeto independente e não possui vínculo ou endosso da TOTVS S.A.*










