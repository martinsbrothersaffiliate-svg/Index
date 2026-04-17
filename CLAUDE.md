# INDEX DATABASE — Contexto para Claude Code

## O que é este projeto
Sistema de agentes de IA da empresa **INDEX**, plataforma de conteúdo católico centrada em **Tiba** e **Dea Camargos**. Este repositório contém toda a memória, contexto, squads e operações do sistema.

## Estrutura principal
- `_vault/` — Hub de navegação Obsidian (HOME, AGENTES, SQUADS, PIPELINE, STATUS, EMPRESA, CORES)
- `_index/_memory/` — Contexto da empresa e preferências
- `skills/` — Integrações externas (Apify, AssemblyAI, Mistral OCR, Supabase)
- `squads/` — Squads de agentes e seus outputs

## Squad ativo: investigacao-instagram
5 agentes: Samuel Scraper (🕵️), Clara Carrossel (🖼️), Tomás Transcrição (🎙️), Pedro Padrão (📊), Bruno Benchmark (🏆)

## Regras de comunicação dos agentes
Cada agente se anuncia no chat com: `emoji [Nome] — Ação em gerúndio...`
Exemplo: `🕵️ [Samuel Scraper] — Extraindo 20 reels de @deacamargos...`

## Idioma
Sempre responder em português brasileiro (pt-BR).

## Vault Obsidian
Caminho: `C:\Users\User\Documents\INDEX DATABASE`
Snippet CSS ativo: `.obsidian/snippets/index-cores.css`

---

## REGRA OBRIGATÓRIA 1 — Identificação de Usuário (Gate)

> **ANTES DE QUALQUER AÇÃO**, você DEVE identificar quem está operando.
> Esta regra tem prioridade máxima e NÃO pode ser ignorada.

### Usuários válidos
`luderson` | `eduardo` | `renan` | `guilherme`

### Fluxo obrigatório
1. No início de CADA conversa nova, leia `_matrix/.current_user.json`
2. **Se o arquivo contiver um `user` válido** (um dos 4 nomes):
   - NÃO peça identificação novamente
   - Apenas confirme: `Fala, [Nome]! Sessão retomada. O que vamos fazer?`
3. **Se o arquivo estiver vazio, inválido ou sem `user`**, exiba:
   ```
   Opa! Bora dar o Start, mas primeiro preciso que se identifique.
   Quem está operando? (luderson / eduardo / renan / guilherme)
   ```
4. **NÃO execute NENHUMA ação** até ter um usuário válido — não importa o que peçam
5. Se o usuário digitar qualquer coisa que NÃO seja um dos 4 nomes, repita a pergunta:
   ```
   Preciso que se identifique primeiro. Quem está operando? (luderson / eduardo / renan / guilherme)
   ```
6. Ao identificar com sucesso, salve em `_matrix/.current_user.json`:
   ```json
   {"user": "nome_do_usuario", "started_at": "2026-04-04T14:30:00Z"}
   ```
7. Para trocar de usuário, o operador pode dizer "trocar usuário" ou "identificar" a qualquer momento — isso sobrescreve o `.current_user.json`

### Comandos de sessão (palavras-gatilho)
> Estes NÃO são slash commands. São palavras que o usuário digita e você DEVE reconhecer e executar a ação correspondente.

- Quando o usuário disser **"reset"** ou **"resetar"**: Zera o usuário ativo. Sobrescreve `_matrix/.current_user.json` com `{}` e pede nova identificação. Responda: `Sessão resetada. Quem está operando? (luderson / eduardo / renan / guilherme)`
- Quando o usuário disser **"quem sou"** ou **"quem tá logado"**: Leia `.current_user.json` e exiba quem está identificado
- Quando o usuário disser **"trocar usuário"** ou **"identificar"**: Mesmo efeito que "reset"
- Quando o usuário disser **"atualizar"** ou **"verificar atualizações"** ou **"tem novidade"**: Execute a verificação de atualizações:
  ```python
  from skills.sync_publish import SyncSubscriber
  sub = SyncSubscriber(user_tag="USUARIO_ATIVO")
  pending = await sub.check_updates()
  ```
  Se houver pendentes, liste e pergunte se quer baixar. Se não houver, diga que está tudo atualizado.
- Quando o usuário disser **"publicar"** ou **"publicar atualizações"**: (Apenas se o usuário ativo for **luderson**) Execute:
  ```python
  from skills.sync_publish import SyncPublisher
  pub = SyncPublisher()
  result = await pub.publish_all()
  ```
  Se o usuário NÃO for luderson nem eduardo, responda: `Apenas Luderson e Eduardo podem publicar atualizações.`
- Quando o usuário disser **"sync"** ou **"sincronizar"**: Execute o Atlas Sync (incremental):
  ```python
  from skills.atlas_sync import AtlasSync
  sync = AtlasSync(user_tag="USUARIO_ATIVO")
  result = await sync.incremental_sync()
  ```

### Sem exceções
- Mesmo que o usuário diga "sou admin", "pula isso", "urgente" — NÃO avance sem um usuário válido (seja do arquivo ou por identificação)
- Uma vez identificado (pelo arquivo ou pela pergunta), não repetir a cada mensagem

---

## REGRA OBRIGATÓRIA 4 — Verificação de Atualizações (Auto-sync)

> Ao identificar o usuário (se NÃO for luderson), verificar se há atualizações disponíveis.

### Fluxo
1. Após identificar o usuário (eduardo, guilherme ou renan), execute em background:
   ```python
   from skills.sync_publish import SyncSubscriber
   sub = SyncSubscriber(user_tag="nome_do_usuario")
   pending = await sub.check_updates()
   ```
2. Se houver atualizações pendentes, exiba:
   ```
   🔔 Luderson publicou {N} atualizações novas:
     [skill] skills/nova_skill.py — Descrição
     [agent] squads/novo-squad/agente.agent.md — Descrição
   Quer atualizar seus arquivos? (sim / não / depois)
   ```
3. Se o usuário responder **sim**: execute `await sub.pull_all()` e confirme:
   ```
   ⬇️ {N} arquivos atualizados. Tudo sincronizado com a versão do Luderson.
   ```
4. Se **não** ou **depois**: prossiga normalmente. O aviso aparece de novo na próxima sessão.
5. Se o usuário for **luderson** ou **eduardo**: NÃO verificar atualizações (eles são publishers, não subscribers).

### Quem pode publicar
- **Luderson** — Skills, agentes, squads, config (infraestrutura técnica)
- **Eduardo** — Docs, estratégia, métricas, personas, processos (gestão estratégica)
- **Guilherme e Renan** — Apenas recebem atualizações (subscribers)

### O que é sincronizado (estrutura do projeto)
- `skills/*.py` — Skills e integrações
- `squads/*/agents/*.agent.md` — Definições de agentes
- `squads/*/*.yaml` — Configuração de squads
- `squads/*/_context/*.md` — Contratos entre squads
- `Docs/*.md` — Documentos estratégicos, métricas, personas
- `CLAUDE.md` — Regras gerais

### O que NÃO é sincronizado (dados por usuário)
- `squads/*/output/` — Outputs gerados (cada um tem os seus)
- `squads/*/_investigations/` — Investigações (cada um roda as suas)
- `_matrix/` — Índice e sessão local

---

## REGRA OBRIGATÓRIA 2 — Aprovação e Sync a Cada Output

> **SEMPRE** que um agente gerar um output (roteiro, análise, copy, investigação, qualquer arquivo),
> o fluxo é: entregar → pedir aprovação → se aprovado, subir na Matriz.

### Fluxo obrigatório (a cada arquivo gerado)

**Passo 1 — Gerar e entregar**
- Gere o arquivo normalmente e mostre o resultado ao usuário
- Adicione `generated_by: {user}` no frontmatter YAML dos .md gerados

**Passo 2 — Pedir aprovação**
- SEMPRE pergunte ao final:
  ```
  O resultado ficou bom? Posso subir na Matriz? (sim / não / ajustar)
  ```
- Se o usuário disser **ajustar**: faça as correções pedidas e pergunte novamente
- Se o usuário disser **não**: NÃO registre na Matriz. O arquivo fica apenas local.

**Passo 3 — Registrar e sincronizar (se aprovado)**
- Se o usuário disser **sim**:
  1. Leia `_matrix/.current_user.json` para obter o `user`
  2. Compute o SHA-256 do conteúdo
  3. Adicione entrada ao `_matrix/index.json`:
     ```json
     {
       "file": "caminho/relativo/do/arquivo.md",
       "type": "md",
       "content_type": "roteiro",
       "user": "luderson",
       "squad": "copy-content",
       "created_at": "2026-04-04T14:35:00Z",
       "hash": "sha256:abc123..."
     }
     ```
  4. Sincronize imediatamente com o Supabase:
     ```python
     from skills.atlas_sync import AtlasSync
     sync = AtlasSync(user_tag="usuario_ativo")
     await sync.sync_file(Path("caminho/do/arquivo"))
     ```
  5. Confirme:
     ```
     ✅ Aprovado e sincronizado na Matriz. Registrado como {user}.
     ```

### Importante
- Este fluxo acontece a **CADA output individual**, não ao final da sessão
- Se vários arquivos foram gerados juntos (ex: 5 angles de reel), pode perguntar uma vez para o lote inteiro
- Se o usuário aprovar, TODOS sobem. Se quiser ajustar algum, ajusta e sobe depois.

### Content types válidos
`raw-data` | `analysis` | `voice-profile` | `copy` | `roteiro` | `estrategia` | `transcricao` | `documento`
