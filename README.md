
# ⚡ InelCode IDE (macOS Apple Silicon)

**IDE nativo de ultra-baixa latência construído em C++23, Swift/AppKit e Lua 5.4 — com IA Local (Ollama) e Híbrida (BYOK).**

Sem Electron. Sem telemetria invasiva. Projetado para abrir instantaneamente, consumir o mínimo de memória e orquestrar agentes de IA locais ou na nuvem com segurança Zero-Trust.

### 📥 [Baixar InelCode v1.0.0-beta (.dmg — 5.1 MB)](https://github.com)

---

## 🖥️ Visão Geral da Interface

### 1. Tela Inicial Zero-Config & Descoberta Silenciosa de IA
*(Cole aqui a **4ª 
imagem** — Tela Inicial com os 21 templates e selo Ollama detectado)*

### 2. Busca Semântica Universal no Hover + Preview Ao Vivo
*(Cole aqui a **1ª imagem** — Hover semântico sobre `PHP_VERSION` com Timeline Git + Preview rodando)*

### 3. Agente de IA Integrado & Edição Multi-Linguagem
*(Cole aqui a **2ª imagem** — Editor de 3 colunas com código ADVPL e Chat do Agente gerando funções)*

### 4. Designer Visual Drag & Drop TOTVS Protheus + SmartClient
*(Cole aqui a **3ª imagem** — Designer Visual com 16 componentes gerando `FWDialogModal` em tempo real)*

---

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
<img width="5120" height="3200" alt="Captura de Tela 2026-11-28 às 10 50 19" src="https://github.com/user-attachments/assets/b582e715-fc59-4f9c-827f-5d3e14332b58" />
<img width="5120" height="3200" alt="Captura de Tela 2026-11-28 às 10 47 54" src="https://github.com/user-attachments/assets/59dfc413-d44e-424b-8647-1bb646bbae7b" />
<img width="5120" height="3200" alt="Captura de Tela 2026-11-28 às 10 46 13" src="https://github.com/user-attachments/assets/5b2048e5-045c-428c-81ee-5a06187c71fb" />
<img width="5120" height="3200" alt="Captura de Tela 2026-11-28 às 10 45 32" src="https://github.com/user-attachments/assets/1a22bac4-3331-403e-8bb9-212f4fa6bcea" />






