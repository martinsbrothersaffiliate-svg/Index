# Analise da Reuniao - Time de Agentes de IA (Index)

**Data da reuniao:** 2026-04-03 (00:31 ~ 00:40 UTC)
**Fonte:** Tabela `transcricoes_gather` - Supabase
**ID do registro:** `c0e42dd7-b0ae-433a-a3df-8dfadb12751a`
**Status:** recebido

---

## 1. Resumo Executivo da Reuniao

### Participantes Identificados

| Pessoa | Papel | Identificacao |
|--------|-------|---------------|
| **Luderson** | Consultor / Arquiteto de IA (Zenyth) | Speaker principal - explica a arquitetura dos agentes |
| **Vinicius** | Membro tecnico da equipe Index | Ouvinte principal - mencionado na fala 45: "Vinicius ja ta com uma cara" |
| **Tiba** | Lider espiritual / Rosto da marca (DI do Tiba) | Figura central do posicionamento - todo conteudo gira em torno da sua linguagem |
| **Renan / Gui** | Operacional da equipe Index | Apoio em anuncios e uploads |
| **Jose / Luthor** | Nucleo de lancamento | Junto com Luderson, formam o trio que toca o lancamento |

### O que foi decidido

1. **Prioridade imediata:** Marketing de lancamento + Aplicativo funcional
2. **Estrutura:** Montar um "time de 80 agentes" organizados em departamentos hierarquicos com cadeia de comando
3. **Divisao de responsabilidades:** O lancamento fica com Luderson, Luthor e Jose. A equipe operacional (Renan, Gui) apoia com tarefas especificas
4. **Contexto de negocio:** Lancamento de um aplicativo no nicho catolico, vinculado a marca "DI do Tiba" e a empresa "Index"

### Dores e Necessidades do Cliente (Index)

- Precisam de **Reels que convertam** dentro do contexto catolico
- Precisam de uma **pagina de vendas** eficaz
- Precisam de **comunicacao alinhada** com o tom de voz do Tiba
- Precisam de **roteiros de conteudo** prontos para gravacao
- Precisam de **automacao de chat** (mini chat) com copy adequada
- Precisam de **comunicacao em grupo WhatsApp** para aquecimento
- O aplicativo precisa ser **reconstruido com seguranca**
- Precisam **centralizar informacoes macro** da empresa em um lugar acessivel

### Propostas e Direcionamentos do Consultor (Luderson - Zenyth)

- Criar **agentes-pai (Matrix)** que guardam o contexto macro da empresa
- Montar **skills fixas** (ex: Index Context) para evitar alucinacao
- Criar **times de agentes especializados** por departamento
- Cada departamento tem **agentes com funcoes atomicas** (ex: so escreve legenda)
- **Cadeia de comando hierarquica:** agentes de base > time de aprovacao > time Index
- O time de copy **protege branding e tom de voz** do Tiba
- Usar APIs e ferramentas para **transcrever videos do Instagram** do Tiba e de perfis catolicos
- **Cruzar dados** de benchmarking com a estrategia de copy propria

---

## 2. Mapeamento do Escopo Discutido

### Frentes de Trabalho

```
FRENTE 1: MARKETING DE LANCAMENTO
  |-- Pesquisa de mercado e benchmarking
  |-- Criacao de copy (legendas, roteiros, pagina de vendas)
  |-- Aquecimento de audiencia
  |-- Comunicacao em grupo WhatsApp
  |-- Conversao para live
  |-- Anuncios

FRENTE 2: APLICATIVO
  |-- Redesenvolvimento com seguranca
  |-- Alinhamento com a marca Index + DI do Tiba

FRENTE 3: INFRAESTRUTURA DE CONTEXTO
  |-- Skills fixas com informacoes macro da empresa
  |-- Repositorio central de dados (Index Context)
  |-- Agentes Matrix (pais) com contexto global
```

---

## 3. Arquitetura do Time de Agentes de IA

### Visao Geral da Hierarquia

```
                    +========================+
                    |   AGENTES MATRIX (PAIS) |
                    |  Contexto Global Index  |
                    |  + Posicionamento Tiba  |
                    +============+===========+
                                 |
              +------------------+------------------+
              |                                     |
    +---------v----------+             +------------v-----------+
    | DEPARTAMENTO COPY  |             | DEPARTAMENTO MARKETING |
    | (Branding & Tom)   |             | (Lancamento & Growth)  |
    +----+------+--------+             +----+------+-----+------+
         |      |                           |      |     |
      Times  Times                       Times  Times  Times
    Legenda Roteiro                    Aquec. WhatsApp Conversao
```

### 3.1 Camada 0 - Agentes Matrix (Pais)

| Agente | Funcao | Tools | Goal |
|--------|--------|-------|------|
| **INDEX CONTEXT KEEPER** | Guardar e servir todas as informacoes macro da empresa Index (missao, valores, oferta, mecanismo unico de valor, Big Idea) | RAG sobre documentos internos, Supabase read | Garantir que nenhum agente filho alucine sobre o posicionamento da empresa |
| **TIBA VOICE GUARDIAN** | Manter o tom de voz, linguagem e posicionamento da DI do Tiba como referencia absoluta | Embeddings de transcricoes do Tiba, perfil de comunicacao | Proteger o branding e garantir coerencia em toda copy gerada |

### 3.2 Departamento de Copy

#### Time de Pesquisa e Inteligencia

| Agente | Nome Sugerido | Funcao | Tools | Goal |
|--------|---------------|--------|-------|------|
| Pesquisador de Instagram | **Claudio** | Analisar Instagram do Tiba, da DI e de perfis catolicos; encontrar padroes de engajamento | Instagram API / Apify scraper, Vision API para analise visual, Supabase write | Identificar padroes de conteudo que mais entregam metricas no nicho catolico |
| Transcritor de Video | **Transcriber** | Baixar e transcrever videos do Instagram/TikTok do Tiba e de referencia | yt-dlp / Instaloader, Whisper API, Supabase write | Gerar base textual de todo conteudo audiovisual relevante |
| Analista de Visao Computacional | **Vision Analyst** | Processar thumbnails, capas de Reels, identidade visual | GPT-4 Vision / Claude Vision, analise de imagens | Mapear padroes visuais que performam no nicho |
| Benchmarker de Mercado | **Market Scout** | Pesquisar tendencias, concorrentes e melhores praticas de lancamento de apps | Web Search, SimilarWeb API, analise de ASO | Trazer inteligencia de mercado atualizada para embasar decisoes |

#### Time de Legenda

| Agente | Nome Sugerido | Funcao | Tools | Goal |
|--------|---------------|--------|-------|------|
| Escritor de Legendas | **Rogerio** | Escrever legendas para posts do Instagram baseadas nos padroes encontrados | LLM com prompt especializado, Index Context skill, Tiba Voice skill | Gerar legendas que convertam, mantendo o tom catolico autentico |
| Revisor de Legendas | **Revisor Copy** | Revisar e aprovar legendas contra o branding | Checklist de brand guidelines, Tiba Voice Guardian | Garantir alinhamento com tom de voz antes de publicar |

#### Time de Roteiro

| Agente | Nome Sugerido | Funcao | Tools | Goal |
|--------|---------------|--------|-------|------|
| Roteirista de Reels | **Ana** | Criar roteiros para Reels que convertam | LLM + dados de pesquisa de mercado, padroes de TikTok/Reels | Produzir roteiros prontos para gravacao com ganchos de conversao |
| Revisor de Roteiro | **Edgar** | Revisar roteiros contra dados de mercado e tom de voz | Benchmarking data, Tiba Voice Guardian | Garantir que roteiro esta otimizado e alinhado |
| Pesquisador de Formatos | **Trend Watcher** | Analisar videos virais no TikTok e Reels para encontrar formatos que performam | TikTok API / scraper, analise de metricas | Alimentar o time de roteiro com os formatos mais eficazes |

#### Time de Comunicacao e Oferta

| Agente | Nome Sugerido | Funcao | Tools | Goal |
|--------|---------------|--------|-------|------|
| Copywriter de Pagina de Vendas | **Sales Page Writer** | Escrever copy da pagina de vendas (headline, bullets, CTA) | LLM + Big Idea + Mecanismo Unico de Valor, Index Context | Criar pagina de vendas com alta taxa de conversao |
| Estrategista de Oferta | **Offer Architect** | Definir estrutura da oferta, bonus, ancoragem de preco | Dados de benchmarking, frameworks de oferta (Stack, Irresistible Offer) | Montar oferta irresistivel alinhada ao posicionamento |

### 3.3 Departamento de Marketing de Lancamento

| Agente | Nome Sugerido | Funcao | Tools | Goal |
|--------|---------------|--------|-------|------|
| Especialista em Aquecimento | **Warm-Up Agent** | Planejar e gerar conteudo de aquecimento pre-lancamento | Calendario de publicacao, templates de stories/posts, LLM | Criar expectativa e desejo antes do lancamento |
| Comunicador de Grupo WhatsApp | **WhatsApp Comms** | Gerar mensagens de engajamento, enquetes, conteudo exclusivo para grupo | Templates de mensagem, integracao WhatsApp API / Z-API | Manter o grupo aquecido e engajado ate a conversao |
| Especialista em Conversao para Live | **Live Converter** | Criar estrategia e copy para converter audiencia em espectadores da live de lancamento | LLM + dados de engajamento, scripts de urgencia/escassez | Maximizar audiencia na live de vendas |
| Gestor de Anuncios | **Ad Manager** | Criar copy e briefing de criativos para anuncios pagos | LLM + dados de publico, frameworks de anuncios (AIDA, PAS) | Gerar pecas de anuncio com alto CTR e conversao |
| Automacao de Chat (Mini Chat) | **Chat Automator** | Criar fluxos de automacao e copy para DM/mini chat | ManyChat / ChatPro API, LLM para copy | Automatizar captacao e qualificacao de leads via DM |

### 3.4 Fluxo da Cadeia de Comando

```
1. PESQUISA E INTELIGENCIA
   Claudio, Transcriber, Vision Analyst, Market Scout
   --> Geram insumos e padroes
       |
2. PRODUCAO (Times especializados)
   Rogerio (legendas), Ana (roteiros), Sales Page Writer, etc.
   --> Geram pecas de conteudo/copy
       |
3. REVISAO E APROVACAO (Guardioes)
   Edgar, Revisor Copy
   --> Validam contra Tiba Voice Guardian
       |
4. APROVACAO FINAL
   Tiba Voice Guardian + Index Context Keeper
   --> Garantem alinhamento com branding e oferta
       |
5. DISTRIBUICAO
   Warm-Up Agent, WhatsApp Comms, Live Converter, Ad Manager, Chat Automator
   --> Executam a distribuicao nos canais
```

---

## 4. Skills (Contextos Fixos) Necessarias

| Skill | Descricao | Uso |
|-------|-----------|-----|
| `index_context` | Informacoes macro da empresa Index (missao, valores, produto, publico) | Injetada em todos os agentes para evitar alucinacao |
| `tiba_voice` | Tom de voz, expressoes, estilo de comunicacao do Tiba | Usada por todos os agentes de copy e revisao |
| `catholic_lexicon` | Glossario e linguagem do contexto catolico | Garante autenticidade na comunicacao |
| `offer_framework` | Estrutura da oferta (Big Idea, Mecanismo Unico, Stack) | Usada pelos agentes de conversao e pagina de vendas |
| `brand_guidelines` | Identidade visual e regras de marca Index | Usada pelos agentes de conteudo visual |

---

## 5. Proximos Passos Recomendados

1. **Imediato:** Configurar os Agentes Matrix (Index Context Keeper + Tiba Voice Guardian) com todos os documentos e transcricoes disponiveis
2. **Semana 1:** Ativar o Time de Pesquisa (Claudio, Transcriber, Vision Analyst, Market Scout) para gerar a base de inteligencia
3. **Semana 2:** Com os insumos prontos, ativar os Times de Producao (Legenda, Roteiro, Pagina de Vendas)
4. **Semana 3:** Ativar o Departamento de Marketing de Lancamento com toda a copy pronta
5. **Continuo:** Cadeia de revisao e aprovacao rodando em loop ate o dia do lancamento

---

*Documento gerado automaticamente a partir da transcricao da reuniao armazenada no Supabase.*
