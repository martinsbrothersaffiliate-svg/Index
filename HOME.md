---
tags: [vault, dashboard, index]
updated: 2026-04-02
---

# ✝️ INDEX — Central de Operações

> [!abstract] O que é o INDEX?
> Plataforma de conteúdo católico centrada em **Dea Camargos** e **Tiba**, construída sobre um sistema de **agentes de IA** especializados. Missão: levar formação espiritual para famílias católicas brasileiras por meio de conteúdo autêntico e estratégico.

---

## 🧭 Navegação Rápida

| 📂 Seção | 🔗 Link | 📝 Descrição |
|----------|---------|--------------|
| 🏢 Empresa | [[_vault/EMPRESA]] | Contexto, pessoas, produto e estratégia |
| 🤖 Agentes | [[_vault/AGENTES]] | Perfis completos da equipe de agentes |
| ⚡ Squads | [[_vault/SQUADS]] | Squads ativos e seus objetivos |
| 🔁 Pipeline | [[_vault/PIPELINE]] | Fluxo de trabalho e etapas do processo |
| 📊 Status | [[_vault/STATUS]] | Painel de status e progresso em tempo real |
| 🎨 Cores | [[_vault/CORES]] | Sistema de cores e guia de callouts |

---

## 📊 Dashboard de Status

| Squad / Projeto | Status | Etapa Atual | Atualizado |
|----------------|--------|-------------|------------|
| 🔍 Investigação Instagram | 🟢 Ativo | Análise de padrões | 2026-04-02 |
| 📸 Dea Camargos `@deacamargos` | 🟢 Concluído | Voice Profile gerado | 2026-04-02 |
| 🙏 Tiba Camargos `@tibacamargos` | 🟢 Concluído | Voice Profile gerado | 2026-04-02 |
| 🏆 Concorrentes | 🔴 Pendente | Aguardando definição | — |
| 📋 Análise Consolidada | 🟡 Aguardando | Falta dados de concorrentes | — |

> 🔴 Pendente &nbsp;&nbsp; 🟡 Em progresso &nbsp;&nbsp; 🟢 Concluído &nbsp;&nbsp; ⚫ Pausado

---

## ⚡ Squads Ativos

> [!tip] 🔍 Squad — Investigação Instagram
> **Missão:** Mapear padrões de conteúdo, engajamento e voz dos perfis próprios e concorrentes no nicho católico.
> 
> **Agentes:** 🕵️ Samuel · 🎙️ Tomás · 📊 Pedro · 🏆 Bruno
> 
> 🔗 [[_vault/SQUADS#investigacao-instagram|Ver Squad Completo]]

---

## 🤖 Agentes Disponíveis

> [!example] 🕵️ Samuel Scraper
> Extrai dados de Instagram via Apify. Especialista em coleta sistemática e validação de dados brutos.

> [!example] 🎙️ Tomás Transcrição
> Transcreve vídeos com fidelidade cirúrgica usando AssemblyAI. Nunca resume, nunca parafraseia.

> [!example] 🎯 Pedro Padrão
> Analisa padrões de conteúdo cruzando metadados + transcrições. Produz análises baseadas em dados.

> [!example] 🏆 Bruno Benchmark
> Consolida análises comparativas entre perfis próprios e concorrentes. Gera insights estratégicos.

🔗 [[_vault/AGENTES|Ver todos os agentes →]]

---

## 📁 Investigações Recentes

- 🟢 [[squads/investigacao-instagram/_investigations/deacamargos/voice-profile|Voice Profile — @deacamargos]] — Completo
- 🟢 [[squads/investigacao-instagram/_investigations/deacamargos/pattern-analysis|Análise de Padrões — @deacamargos]] — Completo
- 🟢 [[squads/investigacao-instagram/_investigations/tibacamargos/voice-profile|Voice Profile — @tibacamargos]] — Completo
- 🟢 [[squads/investigacao-instagram/_investigations/tibacamargos/pattern-analysis|Análise de Padrões — @tibacamargos]] — Completo
- 🔴 `consolidated-analysis.md` — Aguardando análise de concorrentes

---

## 🗺️ Mapa da Estrutura

```
INDEX DATABASE/
├── 🏠 HOME.md                     ← você está aqui
├── _vault/                         ← hub de navegação
│   ├── EMPRESA.md
│   ├── AGENTES.md
│   ├── SQUADS.md
│   ├── PIPELINE.md
│   └── STATUS.md
├── _index/                         ← memória e contexto
│   ├── _memory/company.md
│   └── core/prompts/
├── skills/                         ← integrações externas
│   ├── apify/
│   ├── assemblyai/
│   └── supabase-connector/
└── squads/                         ← operações por squad
    └── investigacao-instagram/
        ├── agents/
        ├── pipeline/
        ├── output/
        └── _investigations/
```

---

---

## 🛠️ Skills e Integrações

- [[skills/apify/SKILL|🕷️ Apify — Scraping de Reels]]
- [[skills/apify-posts/SKILL|🖼️ Apify Posts — Scraping de Carrosseis]]
- [[skills/assemblyai/SKILL|🎙️ AssemblyAI — Transcrição pt-BR]]
- [[skills/mistral-ocr/SKILL|🔍 Mistral OCR — Leitura de Slides]]
- [[skills/supabase-connector/SKILL|🗄️ Supabase — Armazenamento]]

---

## 📚 Contexto e Memória

- [[_index/_memory/company|🏢 Contexto da Empresa]]
- [[_index/_memory/preferences|⚙️ Preferências e Regras]]
- [[_index/core/prompts/sherlock-instagram|🔍 Prompt Sherlock Instagram]]
- [[analise_reuniao_agentes|📋 Análise da Reunião de Agentes]]

---

> [!note] 📅 Como manter este vault vivo
> - Atualize o **Dashboard de Status** acima a cada nova investigação concluída
> - Adicione novas investigações em **Investigações Recentes**
> - Quando um novo squad for criado, adicione em [[_vault/SQUADS]]
> - Quando um novo agente for criado, adicione em [[_vault/AGENTES]]

*Última atualização: 2026-04-03*
