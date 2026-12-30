# SDD autônomo orientado a agentes: arquitetura-alvo e evolução

| | |
|---|---|
| Versão | Proposta 1, 29/12/2026. Para avaliação; nada foi implementado. |
| Base investigada | `tickest-pristine` em `690ca8e`; biblioteca `dotnet-universal-skills` em `a0772de` (+10 arquivos sem commit); Claude Code 2.1.358; auditorias de 18/12 (D-1 a D-15, P1 a P18) e de 29/12 (8 áreas) |
| Local | `docs/architecture/SDD-AUTONOMOUS-ARCHITECTURE.md`, pasta criada em 29/12/2026 a pedido do responsável |

**Marcadores de evidência**
- **[F]** fato verificado nesta data (repositório, git, GitHub ou execução).
- **[D]** comportamento descrito na documentação oficial do Claude Code, lida em 29/12. **[D?]** descrito segundo um resumo da página, sem leitura literal: confirmar antes de depender dele.
- **[H]** hipótese ou inferência a validar.
- **[R]** recomendação desta proposta.

---

## Resposta à pergunta central

> Como transformar o SDD atual num sistema universal que receba uma sprint aprovada, investigue, planeje, coordene agentes, implemente, teste, revise, corrija e entregue de forma autônoma, com segurança e sem acompanhamento constante?

**Tirando o controle do Markdown.** O SDD atual já sabe **o que** fazer: descobrir, especificar, aplicar skills e verificar com testes. Falta um **plano de controle** que garanta, sem depender da obediência do modelo, quatro coisas: quem autorizou, o que pode ser feito, o que já foi comprovado e quando parar. A proposta tem cinco movimentos, em ordem de dependência:

1. **Kernel de controle em código.** Estados, plano, evidências, seleção de testes, limites e política de Git passam a ser decididos por uma CLI testada e aplicados por hooks e pelo CI.
2. **Âncoras de confiança fora do alcance do agente.** A aprovação só é criada a partir de uma mensagem humana e fica vinculada ao hash do plano. O que é irreversível (a `main`, as regras do SDD) ganha barreira remota; no nível desassistido, o agente também ganha identidade própria.
3. **Sprint como entidade.** Um plano com specs, dependências (grafo acíclico) e um envelope de autonomia (ações, orçamento, gatilhos de parada), aprovado uma única vez.
4. **Poucos papéis com contexto separado.** Orquestrador, investigador, implementador (um escritor por vez), revisor independente e pesquisador sob demanda. Eles se comunicam por arquivos com contrato, não por memória de conversa.
5. **Conhecimento versionado e projeto como configuração.** Núcleo distribuído como plugin com versão fixada, perfis de arquitetura, catálogo de referências verificáveis e um Project Profile por projeto.

A autonomia cresce por níveis: hoje N1, no piloto N2 e, desassistido, N3. Cada nível só é liberado quando o anterior for comprovado por métricas, primeiro no Tickest e depois num segundo projeto .NET. A orquestração de specs é só a camada de execução desse sistema, não o produto.

---

## 1. Diagnóstico consolidado

### 1.1 Síntese

[F] O SDD é um fluxo por spec: `spec-new`, aprovação no chat, `/spec-implement`, `spec-verify` e PR. Ele é conduzido por cerca de 340 KB de instrução em texto (`CLAUDE.md`, skills e memória privada). No caminho do código há um único controle determinístico relevante, o portão `sdd_gate.py`. A verificação independente só acontece no CI dos PRs para a `main`. Dentro de uma spec aprovada, a autonomia já funciona: execução contínua, até 2 ciclos de correção e uma parada no fim.

[F] O que separa o SDD da visão original não é falta de agentes nem de instruções, e sim a ausência de um plano de controle:
- estado, aprovação, validade das evidências, seleção de testes, limites e política de Git dependem da obediência do modelo;
- a aprovação é gravada pelo próprio agente;
- a identidade no GitHub é a do responsável;
- não existe nível de sprint.

### 1.2 O que executa e o que é só texto

| Mecanismo | Situação | Evidência |
|---|---|---|
| Portão de escrita em `src/` e `tests/` | executa e bloqueia quando falha; protege `hooks` e `settings*.json` | [F] `.claude/settings.json` (`UserPromptSubmit` e `PreToolUse`); `sdd_gate.py`; 39 testes |
| Negação de `git push` e da leitura de `.env` | executa, mas pelo prefixo do comando | [F] `settings.json`. [D] "padrões que restringem argumentos são frágeis". [H] `git -C <dir> push` e `rtk proxy git push` não casam com `Bash(git push:*)` |
| Analisadores como erro, 93 testes de arquitetura, CI obrigatório na `main` | executa | [F] `Directory.Build.props`, `build.yml`, proteção da `main` |
| Proteção da `main` | executa: exige PR e o check `build`, vale para admins e bloqueia force push. **Exige 0 aprovações** e não exige CODEOWNERS | [F] API do GitHub |
| Paridade entre as skills e a biblioteca | executa localmente desde a restauração da biblioteca em 29/12 (testes de `scripts` verdes); no CI, onde a biblioteca não existe, é pulada | [F] `scripts/test_instructions.py:11`, `:224`, `:228` (`skipUnless`) |
| Auditoria `auditoria_sdd.py` | executa no CI (nota mínima 70); 32 identificadores de regra, nenhum teste próprio. Pontos cegos: arquivo acima de 500.000 B é lido como vazio (o `spec.md` da 049 tem 508.303 B); a RAS-01 mistura os IDs de todas as specs; a RAS-02 aceita qualquer prefixo de commit | [F] `auditoria_sdd.py:148-151`, `:310-316`, `:80` |
| Máquina de estados da spec | só texto (`spec-status.md`); nenhum validador | [F] |
| Aprovação da spec | só texto: o agente grava `Aprovada`/`aprovada-em`, e o portão confia nesses campos | [F] `spec-status.md`, `sdd_gate.py` |
| Testes por impacto e validade "desta sessão" | só texto (`CLAUDE.md`), aplicado de memória | [F] |
| Limite de 2 ciclos, formato de commit, branch por spec | só texto; o CI não confere | [F] |
| Revisão (`ca-review`) | feita pelo modelo no mesmo contexto da implementação | [F] |
| `dotnet-architect`, `/auditoria-arquitetural` | existem, mas nunca foram acionados | [F] |
| Sprint, dependências, orçamento, relatório consolidado, catálogo de referências | não existem | [F] |

### 1.3 Capacidades e limites da plataforma (Claude Code 2.1.358)

| Capacidade | O que oferece | Limite relevante | Uso proposto |
|---|---|---|---|
| Hooks (35 eventos) | bloqueio por exit 2 em `PreToolUse`, `UserPromptSubmit`, `Stop` e `SubagentStop` [D]; `SessionStart` com origem `compact`/`resume` injeta contexto [D]; a saída do `PreCompact` orienta o resumo [D]; os hooks valem para ferramentas de subagentes e de MCP [D] e recebem `transcript_path`, que pode estar atrasado em relação ao turno; o `Stop` e o `SubagentStop` recebem `last_assistant_message` [D]; o `UserPromptSubmit` lê o texto do prompt [F, o portão já usa] | `PostToolUse` não bloqueia, porque a ação já ocorreu [D]; `--bare` desliga os hooks [D] | portão, aprovação, guarda Git, continuidade, retomada, integridade |
| Subagentes | contexto próprio; `tools`/`disallowedTools`; `model` por papel; execução em segundo plano e concorrente; `isolation: worktree` [D]; `SendMessage` continua um subagente com o contexto dele [F] | não perguntam ao usuário, porque o `AskUserQuestion` é removido [D]; os pedidos de permissão sobem para a sessão principal [D] | papéis com contexto separado; revisor sem escrita |
| Permissões e modos | ordem deny > ask > allow; comandos compostos avaliados por subcomando; modos `auto` (classificador), `dontAsk` e `bypassPermissions` [D]; a regra `mcp__*` nega todo MCP [D] | regras com argumentos "não são fronteira de segurança" [D]; nesta sessão, o classificador do modo auto ficou "sem veredito" em chamadas paralelas várias vezes [F] | negar MCP e auto-agendamento nas sprints; guardas por hook |
| Sandbox | limita a escrita ao projeto + pasta temporária e a rede a uma allowlist, para Bash/PowerShell e subagentes [D] | **não funciona no Windows nativo**, só em macOS, Linux e WSL2 [D]; não cobre Read/Edit/Write nem hooks; a leitura fica livre por padrão [D] | requisito do nível desassistido (WSL2) |
| Modo headless | `claude -p`, `--max-turns`, `--max-budget-usd` (estimativa que pode passar do teto), `--permission-prompts none`, `--output-format json` com `total_cost_usd`, `--resume` [D] | o teto de custo só existe no modo print [D]; a parte lida da documentação não mostra chave de orçamento para o modo interativo [D?] | motor da execução desassistida |
| Plugins | skills, agentes, hooks, comandos, MCP, monitores e executáveis em `bin/` (no PATH); marketplace git com versão fixada por tag; habilitação por projeto em `enabledPlugins` [D] | subagentes de plugin ignoram `hooks`, `mcpServers` e `permissionMode` do frontmatter [D] | distribuição do núcleo e dos perfis |
| Auto-agendamento | `ScheduleWakeup`, `CronCreate`, `RemoteTrigger`, `/loop` e `/schedule` estão disponíveis nesta instalação [F] | [H] um prompt agendado pode chegar ao `UserPromptSubmit` como se fosse do usuário | negar durante as sprints (é um vetor de autoaprovação; hoje também do `[sdd:autorizo]`) |

### 1.4 Causas-raiz

| Causa-raiz | Problemas das auditorias | Efeito na visão |
|---|---|---|
| Controle em prosa | P3, P5, P6, P7, P9, P18 | nada garante estado, evidência, vínculo entre branch e spec, ciclos e formato numa execução longa |
| Fronteira de confiança no lugar errado | P2, P3, P4, P13, P16 | o agente pode se autorizar, alterar as regras e agir com a identidade do responsável; a verificação independente só existe no PR para a `main` |
| Uma única unidade de trabalho (a spec) | P8 | sem sprint nem dependências; vira um épico dentro de uma spec (a 049) |
| Conhecimento sem versão nem procedência | P1, P10, P14, P15 | biblioteca sem remoto; regras divididas entre memória e repositório; referências sem catálogo |
| Execução num único contexto | P9, P11, P12 | a compactação apaga o que rodou; a revisão não é independente; agentes ociosos |
| Sem limites operacionais | P17 | custo e tentativas sem teto |

### 1.5 O que manter, corrigir, reorganizar, substituir e desenvolver

| Ação | Itens |
|---|---|
| **Manter** | o portão e os seus testes; o modelo de spec (REQ, AC, DEC, rastreabilidade, histórico); a regra "AC só conta com teste lido e aprovado em execução válida"; os testes por impacto com suíte completa no CI; os `ArchitectureTests`, as catracas e os analisadores como erro; a proteção da `main` com CI; as skills de código genéricas com paridade; a descoberta que investiga antes de perguntar; o anexo D da 049 como modelo de evidência |
| **Corrigir** | os pontos cegos da auditoria, com testes para as regras; o `/spec-status` lendo entre branches e PRs; a paridade também no CI; as contradições do `dotnet-architect` e da `ca-review`; a negação de push feita só por prefixo |
| **Reorganizar** | o `CLAUDE.md`, dividido em núcleo + Project Profile; as regras de processo, levadas da memória para o repositório; as skills de processo, levadas para o núcleo versionado; o `dotnet-architect`, convertido em revisor somente leitura; o `/auditoria-arquitetural`, absorvido pelo investigador |
| **Substituir** | a aprovação gravada pelo agente, por um registro feito pelo hook e vinculado ao hash; a validade "desta sessão", pela validade por conteúdo; a seleção de testes de memória, pela feita por ferramenta; a parada a cada DEC, pelas classes de decisão; o deny por prefixo como única barreira de Git, pela guarda por hook + barreira remota |
| **Desenvolver** | kernel (CLI + ledger); sprint com grafo de dependências e envelope; papéis de agente com contratos; perfis de arquitetura; catálogo de referências; distribuição por plugin; orçamento; relatório consolidado; execução desassistida |

### 1.6 Dependências externas e riscos operacionais

- [F] **Biblioteca canônica:** restaurada em 29/12, sem remoto. Os 10 arquivos sem commit são a versão que o Tickest espelha, e a única cópia está neste disco.
- [F] **Testes de integração:** dependem do Docker (Testcontainers). [H] Ainda falta validar que funcionam no WSL2 com sandbox.
- [F] **GitHub:** o `gh` está autenticado com a conta do responsável, com os escopos `repo`, `workflow` e `delete_repo`. Ao alcance do agente, então, está uma credencial que altera workflows e apaga repositórios. O repositório é **público**: tudo o que for versionado (specs, ledger, relatórios) fica público.
- [F] **Conectores com efeito externo** (e-mail, agenda, Drive, Slack, Figma, Canva) estão disponíveis nesta instalação.
- [F] **Hook global de reescrita de comandos** (`rtk hook claude`), também em `PreToolUse`. [H] Ele interfere na análise de comandos (prefixo `rtk`); a guarda Git precisa cobri-lo.
- [F] **Pesquisa web por subagente:** nesta sessão, duas pesquisas levaram entre 2,2 e 2,4 h de relógio (causa não verificada). A pesquisa precisa de orçamento de tempo e de cache (catálogo).
- [F] **Outros provedores:** pelo menos um repositório .NET local usa Azure DevOps, então o núcleo não pode assumir GitHub.
- [F] **Modo auto:** o `autoMode.environment` global declara "Default / protected branches: None configured".

---

## 2. A visão original como requisitos verificáveis

| ID | Requisito | Critério verificável | Hoje |
|---|---|---|---|
| R-01 | Investigar antes de propor | o plano referencia um retrato do projeto (Project Profile) gerado ou atualizado na sprint, com o commit-base; o lint do plano reprova sem ele | parcial |
| R-02 | Identificar arquitetura, tecnologias e convenções | o perfil declara o perfil de arquitetura, com evidências e grau de confiança; os testes de arquitetura do perfil passam no commit-base | não |
| R-03 | Selecionar as skills de cada atividade | cada tarefa nomeia skills que existem na versão instalada; o lint reprova skill inexistente | parcial |
| R-04 | Consultar referências confiáveis | toda decisão que cita referência aponta uma entrada do catálogo com commit fixado e arquivo:linha, já classificada | parcial (só na 049) |
| R-05 | Decompor a sprint em specs executáveis | cada spec tem REQ → AC → tarefas, escopo de arquivos e plano de testes; o lint confere | parcial |
| R-06 | Dependências e sequência | o grafo acíclico é validado; a execução recusa spec com dependência ainda não integrada | não |
| R-07 | Uma aprovação persistente e não forjável | o registro só nasce de mensagem humana e fica vinculado ao hash do contrato; alterar o contrato invalida a aprovação; há testes adversariais | não |
| R-08 | Execução autônoma no escopo | entre a aprovação e o relatório, zero intervenções fora das paradas classe C (métrica do piloto) | parcial (só dentro de uma spec) |
| R-09 | Implementar, testar, revisar, corrigir, validar | cada spec passa por build sem avisos, testes por impacto, integração, revisão independente e até N ciclos, tudo no ledger; CI verde | parcial |
| R-10 | Persistir decisões, evidências e estado | depois de interrupção ou compactação, a retomada não refaz passos com evidência válida (teste de interrupção) | parcial |
| R-11 | Commits automáticos dentro das permissões | o formato é validado antes do commit e no CI; push fora das branches permitidas é bloqueado (testes) | não |
| R-12 | Relatório consolidado | gerado do ledger, sem edição manual: specs, decisões por classe, evidências, desvios, custos e pendências | parcial (por spec) |
| R-13 | Parar só nos casos classificados | cada gatilho detectável tem uma fixture que o dispara; no piloto, nenhuma parada por outro motivo | parcial (só texto) |
| R-14 | Decidir sozinho o que é técnico | decisões classe A/B registradas sem parada e amostradas pelo revisor | não (toda DEC para) |
| R-15 | Proteger as regras do SDD | os caminhos de regras ficam imutáveis sem autorização de mudança de regra; violação feita por script é detectada por hash | parcial (só hooks e settings) |
| R-16 | Limites operacionais | orçamento de ciclos, invocações, tempo e custo; o esgotamento gera uma pausa registrada (teste) | não |
| R-17 | Controle de concorrência | um escritor por cópia de trabalho; escrita paralela só em worktree com escopo disjunto (teste de trava) | não se aplica hoje |
| R-18 | Revisão independente | revisor em contexto separado, sem ferramentas de escrita, com veredito no ledger antes do merge | não |
| R-19 | Núcleo universal | o núcleo não menciona nenhum projeto (lint); um segundo projeto .NET de arquitetura diferente roda sem mudar o núcleo | parcial (só as skills de código) |
| R-20 | Projeto novo | recomendação de arquitetura com alternativas e critérios, num ADR aprovado antes do código | não |

---

## 3. Arquitetura-alvo

### 3.1 Princípios

1. **Controle em código, conhecimento em texto.** Tudo o que decide se uma ação é permitida, se uma evidência vale ou se um estado pode mudar é código testado. O Markdown só orienta o raciocínio.
2. **Âncoras de confiança fora do alcance do agente.** A aprovação nasce de uma mensagem humana. O que é irreversível tem barreira remota.
3. **Evidência endereçada por conteúdo.** Um resultado vale enquanto os arquivos que o afetam não mudarem (hash), e não "nesta sessão".
4. **Um escritor por vez; leitura em paralelo.**
5. **Autonomia como envelope aprovado, não como permissão geral.** Escopo, ações, orçamento e gatilhos de parada são declarados e conferidos.
6. **Falha fechada e retomada idempotente.**
7. **Núcleo universal; o projeto é configuração.**
8. **Proporcionalidade.** Nenhum agente, documento ou etapa sem um problema concreto que resolva; o usuário é um desenvolvedor solo.

### 3.2 Avaliação da divisão proposta

A divisão em seis partes (Core, Project Profile, Architecture Profile, Skills, Reference Catalog e Agent System) acerta em três separações: o que muda por projeto, o que muda por arquitetura e o que é conhecimento reutilizável. Mas ela tem duas falhas:

1. **O "Core" mistura processo com controle.** Processo é conhecimento que o modelo lê; controle (estado, autorização, evidência e segurança) precisa ser determinístico. Essa mistura é a causa-raiz principal do diagnóstico. [R] O Core se divide em **Kernel de controle** (código testado) e **Protocolo de processo** (skills de processo e papéis).
2. **"Agent System" não é uma camada própria.** Agentes são executores: consomem conhecimento e são limitados pelo kernel. [R] O **Runtime de agentes** (protocolo do orquestrador, definições de papéis e contratos) faz parte do núcleo.

Faltam ainda duas partes explícitas:
- **Estado e evidências:** o ledger, como cidadão de primeira classe;
- **Fronteira de confiança:** aprovação, identidade e proteções remotas, que não são nem conhecimento nem processo.

### 3.3 Diagrama

```
            Responsável
   pedido da sprint · aprovação única · respostas classe C · merge final
        │                                      ▲ relatório
        ▼                                      │
┌─ Fronteira de confiança ──────────────────────────────────────────────┐
│ hook de aprovação (hash do contrato, estado protegido) · identidade    │
│ do agente · proteção da main e dos caminhos de regras · CI independente│
└───────────────────────────────────────────────────────────────────────┘
        │
┌─ Núcleo universal (plugin com versão fixada) ─────────────────────────┐
│ Runtime de agentes                                                    │
│   Orquestrador ──► Investigador · Pesquisador · Implementador · Revisor│
│        │            (briefs e resultados com contrato, em arquivo)     │
│ Kernel de controle (código testado)                                   │
│   CLI sdd: estados · plano e grafo · envelope · ledger · impacto ·    │
│            validade por hash · orçamento · relatório · status         │
│   Hooks: portão · aprovação · guarda Git · continuidade (Stop) ·      │
│          retomada (SessionStart/PreCompact) · integridade             │
│ Skills de processo: sprint, spec, execução, verificação, revisão      │
└───────────────────────────────────────────────────────────────────────┘
        │ consome
┌─ Conhecimento (versionado) ─────────────┐  ┌─ Vínculo do projeto (repo) ──┐
│ Perfis: CA · MM · MM+CA                 │  │ Project Profile              │
│  (skills técnicas, testes de arquitetura│  │ sprints · specs · ledger     │
│   modelo, mapa de impacto, detecção)    │  │ testes de arquitetura e      │
│ Catálogo de referências verificáveis    │  │ catracas do projeto          │
└─────────────────────────────────────────┘  └──────────────────────────────┘
```

### 3.4 Componentes e responsabilidades

| Componente | Responsabilidade | Natureza | Aproveita |
|---|---|---|---|
| CLI `sdd` (kernel) | transições válidas; lint do plano; grafo; ledger; seleção de testes por impacto; validade por hash; orçamento; relatório e status | código com testes | `auditoria_sdd.py`, matriz de impacto do `CLAUDE.md`, `spec-status.md` |
| Hooks do kernel | portão (escrita e caminhos protegidos); aprovação; guarda Git; continuidade (`Stop`/`SubagentStop`); retomada (`SessionStart`/`PreCompact`); integridade | código com testes | `sdd_gate.py` e os seus 39 testes |
| Orquestrador | conversa com o responsável; conduz descoberta, plano, aprovação, execução pelo grafo, integração e relatório; único autor do ledger (via CLI) | sessão principal + skills de processo | `spec-new`, `spec-implement`, `spec-verify` |
| Investigador | retrato do projeto e da área afetada | subagente, somente leitura | `/auditoria-arquitetural` |
| Pesquisador | evidência de referências: catálogo, clones fixados, fontes oficiais | subagente, somente leitura | anexo D da 049 |
| Implementador | tarefas de uma spec com as skills; testes pela CLI; commits de checkpoint | subagente, único escritor | skills de código |
| Revisor | confere o diff contra spec, perfil e skills, e os AC contra os testes; dá o veredito | subagente, somente leitura | `ca-review`, `dotnet-architect` |
| Perfis de arquitetura | skills técnicas, testes de arquitetura modelo, mapa de impacto, detecção, armadilhas | pacote versionado | biblioteca + `ArchitectureTests` |
| Catálogo de referências | fontes, commits fixados, licença e condições, padrões com arquivo:linha, aplicabilidade, "não reproduzir" | dados versionados | clones em `C:\dev`, anexo D |
| Project Profile | solução, camadas, comandos, caminhos, impacto, perfil e versão, desvios, legado | dados no repositório | seção "Contexto do projeto" do `CLAUDE.md` |
| Fronteira de confiança | aprovação humana, identidade, proteções remotas, CI | hook + GitHub | proteção da `main`, CODEOWNERS, `build.yml` |

### 3.5 Decisões arquiteturais e alternativas

| Decisão | Alternativas | Recomendação [R] | Motivo |
|---|---|---|---|
| DA-1 Onde roda a orquestração | (a) sessão interativa; (b) laço determinístico chamando `claude -p` por tarefa; (c) nuvem/CI (Actions, agente remoto) | (a) agora, com o kernel preparado para (b) no nível desassistido; (c) só para verificação | (a) reaproveita tudo e permite acompanhar; (b) dá contexto novo por tarefa e teto de custo [D], mas custa engenharia; (c) fica longe do ambiente local (Docker, clones, biblioteca) |
| DA-2 Onde fica o estado | (a) frontmatter Markdown; (b) arquivos estruturados no repositório + visões geradas; (c) banco local; (d) Issues/Projects | (b) | versionado com o trabalho, legível no PR, funciona offline e se lê entre branches com `git show`; (c) some da revisão; (d) depende de rede e de identidade |
| DA-3 Aprovação | (a) o agente grava depois de um "aprovo" (hoje); (b) hook registra a partir de comando humano, com hash do contrato; (c) aprovação no GitHub por identidade humana, com o agente em identidade própria; (d) commit assinado | (b) já; (c) antes do N3 | (b) elimina a autoaprovação por erro com o mecanismo que o portão já usa; (c) é a única que resiste a burla deliberada no mesmo computador |
| DA-4 Git | (a) PR por spec na `main`; (b) branch de integração por sprint, com PRs das specs para ela; (c) uma branch por sprint, sem PR por spec | (b) | mantém "uma spec, uma branch, um PR" e reduz o humano a um merge por sprint; a ordem de integração resolve as dependências |
| DA-5 Topologia de agentes | (a) agente único; (b) orquestrador + papéis com contexto separado e escrita serializada; (c) vários implementadores em paralelo | (b) | resolve a compactação e a independência da revisão sem conflito de escrita; (c) só com worktree e escopo disjunto, depois de medido |
| DA-6 Distribuição do núcleo | (a) cópia manual + paridade (hoje); (b) subtree/submodule; (c) plugin via marketplace git com versão fixada; (d) repositório-modelo | (c), mantendo (a) durante a migração | o plugin leva skills, agentes, hooks, comandos e executáveis [D] e fixa a versão por tag [D] |
| DA-7 Linguagem do kernel | (a) Python; (b) ferramenta .NET global; (c) PowerShell | (a) | o portão, a auditoria e a paridade já são Python com testes; não exige build; roda em várias plataformas (inclusive WSL2) |
| DA-8 Ambiente de execução | (a) Windows nativo; (b) WSL2 com sandbox; (c) contêiner ou VM | (a) no N2 supervisionado; (b) obrigatório no N3 | não há sandbox no Windows nativo [D]; Testcontainers no WSL2 ainda a validar [H] |

### 3.6 Persistência: estado, decisões e evidências

```
.sdd/
  profile.yaml            # dados do projeto: comandos, caminhos, mapa de impacto, perfil de arquitetura
  profile.md              # contexto e desvios (o que hoje é "Contexto do projeto")
  sprints/S-001-<slug>/
    sprint.md             # pedido literal, objetivo, specs, grafo, envelope (o contrato aprovado)
    ledger.jsonl          # eventos só de acréscimo, gravados só pela CLI
    report.md             # gerado a partir do ledger
specs/NNN-<slug>/spec.md  # modelo atual + campos sprint, depends-on e scope
```

Exemplo de evento do ledger:

```json
{"ts":"2026-12-29T18:00:00Z","sprint":"S-001","spec":"061","task":"T-2","actor":"implementer",
 "type":"test_run","filter":"<filtro do perfil>","result":"passed","passed":42,"failed":0,
 "inputs":"sha256:<hash dos arquivos que afetam o filtro>","commit":"<sha>"}
```

- **Tipos de evento:** `plan_frozen`, `approval`, `spec_state`, `task_state`, `decision` (com a classe), `build`, `test_run`, `review` (com o veredito e os achados), `commit`, `push`, `pr`, `merge`, `stop` (com a classe e o motivo), `resume`, `budget`.
- **Validade:** uma evidência vale se o hash atual das entradas do filtro, calculado pela CLI a partir do mapa de impacto, for igual ao registrado. Isso substitui o "só valem as execuções desta sessão".
- **Contrato com hash:** o hash cobre o envelope e, por spec, os REQ, os AC, as DEC aprovadas e o escopo. Não cobre tarefas, marcações nem evidências: o agente pode refinar tarefas (classe A/B) sem invalidar a aprovação, mas, se mudar o contrato, precisa de nova aprovação.
- **Registro de aprovação:** fica numa pasta protegida no perfil do usuário (não na pasta temporária do sistema). Contém sprint, hash do contrato, data e hash da mensagem humana. O ledger só espelha o evento; o portão confia apenas no registro protegido.
- **Leitura entre branches:** a CLI lê o estado das branches `sprint/*` com `git show` e lê a entrega no provedor (PR mergeado). Isso resolve o `/spec-status` preso à branch atual.
- **Repositório público:** o ledger guarda só ids, hashes, contagens e resumos; nunca segredos, transcrições nem dados pessoais.

### 3.7 Skills e referências

**Protocolo de consulta:**
1. O Project Profile aponta o perfil de arquitetura, e o perfil define o conjunto de skills.
2. O plano atribui skills a cada tarefa, e o lint confere se elas existem na versão instalada.
3. O implementador carrega a skill e só as referências que ela indica (divulgação progressiva).
4. Sem skill aplicável, o pesquisador consulta primeiro o catálogo e, se não achar, as fontes oficiais dos autores de referência. Ele devolve um cartão de evidência.
5. A DEC cita o cartão, e o revisor confere o código contra a skill e o cartão.
6. Um padrão novo que se repete em duas ou mais specs vira **proposta** de evolução da skill. Nunca é aplicado sem autorização, porque mudar skill é mudar regra.

**Classificação obrigatória de cada evidência:**
- padrão observado na referência (arquivo:linha@commit);
- interpretação ou adaptação;
- decisão do projeto;
- não reproduzir (armadilha).

**Entrada do catálogo:**

```yaml
id: ref-<slug>
fonte: <dono>/<repositório>      # repositório oficial do autor? sim/não
url: https://...
commit: <sha fixado>             # o clone local fica exatamente nele, sem alterações
licenca: <como exibida no repositório>
condicoes: <avisos de uso do README, se houver>
padroes:
  - nome: <padrão>
    evidencia: <arquivo>:<linha>@<commit>
    perfis: [ca, mm]
armadilhas:
  - <arquivo>:<linha>: <por que não reproduzir>
verificado-em: <data>
```

**Semente verificada em 29/12** (fontes públicas dos quatro autores definidos pelo responsável):
- 3 autores têm repositório público de arquitetura .NET com licença MIT exibida;
- 1 autor não tem repositório público de arquitetura comprovado: o único candidato não tem README nem licença, e só a primeira página da lista de repositórios dele foi lida;
- 2 dos 4 autores não têm clone local;
- 2 clones locais têm procedência incerta: uma cópia sem o histórico do autor e com alteração local, e uma cópia de terceiro;
- o README do repositório de referência com mais estrelas abre com um aviso que condiciona o uso. Esse tipo de condição vai para o campo `condicoes`.

A lista nominal está no chat, porque a regra vigente é "nomes só no chat" (ver D-06).

### 3.8 Git: branches, commits, PRs e merges

- **Branches:**
  - `sprint/S-NNN-<slug>`, criada a partir da `origin/main`;
  - specs em `<tipo>/SPEC-NNN-<slug>`, criadas a partir da branch da sprint (o padrão atual é mantido).
- **Commits do agente:** um checkpoint por tarefa, o que também viabiliza a retomada. Formato `tipo(escopo): descrição [SPEC-NNN T00n]`, com os trailers `Sprint: S-NNN` e de coautoria. A CLI valida o formato antes do `git commit`, e o CI confere de novo.
- **Push:** só para as branches da sprint aprovada. Nunca para a `main`, sem `--force`, sem `--no-verify`, sem tags e sem apagar branches alheias.
- **PRs e merges:**
  - **spec → sprint:** o agente abre o PR. O merge automático acontece com CI verde, veredito "aprovado" do revisor no ledger e permissão no envelope, usando merge commit para preservar os commits das tarefas.
  - **sprint → main:** o agente abre o PR e o responsável faz o merge.
- **Sincronização:** no início de cada spec, se estiver atrasada, a branch da sprint recebe a `origin/main` por merge (sem rebase nem force). Conflito fora do escopo é classe C.
- **Provedor:** um adaptador GitHub (`gh`) primeiro e Azure DevOps depois. O kernel não depende do provedor.

| Regra | Barreira local (hook) | Barreira remota |
|---|---|---|
| Nunca push nem merge na `main` | guarda Git: refspecs para `main`, `gh pr merge` com base `main`, `gh api` mutante, incluindo `git -C` e o prefixo `rtk` | PR obrigatório, vale também para admins [F]; com identidade própria, 1 aprovação do CODEOWNER |
| Sem force push, `--no-verify` nem remoção de branch alheia | guarda Git | force push bloqueado na `main` [F]; regra para `sprint/*` [R] |
| Formato de commit | a CLI valida antes do commit | o CI confere |
| Push só nas branches da sprint aprovada | guarda Git conferindo o envelope | regras por padrão de branch [R] |

### 3.9 Testes, revisão e validação

| Momento | O que roda | Quem | Evidência |
|---|---|---|---|
| Tarefa | build sem avisos (se mudou arquivo de build), testes unitários e de arquitetura afetados | CLI (`sdd test`) | ledger com hash |
| Spec | testes de integração afetados; AC conferidos contra os testes (por leitura); revisão independente; auditoria | CLI + revisor | ledger + veredito |
| Integração na sprint | CI completo no PR da spec | GitHub Actions | check obrigatório para o merge automático |
| Sprint | CI completo na branch da sprint; revisão transversal do diff total; relatório | CI + revisor + CLI | relatório gerado |

- Continuam valendo:
  - "AC só conta com teste lido e aprovado em execução válida";
  - a correção nunca altera as asserções dos testes da rastreabilidade sem parar e perguntar (`spec-implement/SKILL.md:52`), o que passa a ser uma parada classe C;
  - os ciclos de correção têm limite, agora definido no envelope.
- A seleção por impacto vira código. A CLI combina:
  - o mapa do perfil, como dados;
  - o grafo de projetos do MSBuild;
  - a busca pelo nome dos tipos, como a regra atual;
  - "na dúvida, amplia".
- A auditoria ganha testes próprios e perde os pontos cegos conhecidos: limite de 500 KB, RAS-01 global e RAS-02 que aceita qualquer prefixo.

### 3.10 Falhas, interrupção e retomada

| Tipo | Exemplo | Resposta | Limite |
|---|---|---|---|
| Transitória | classificador sem veredito, rede, timeout | repetir a chamada isolada, sem paralelismo, com espera | 3 tentativas, depois pausa |
| Teste ou build | falha determinística | ciclo de correção | N do envelope, depois pausa classe C |
| Pré-condição de ambiente | Docker desligado, porta ocupada | pausa com instrução | sem retentativa cega |
| Bloqueio do portão ou da guarda | escrita ou comando proibido | classificar como correto ou falso positivo, registrar e pausar | nunca contornar |
| Conflito Git | merge da `main` na sprint | resolver dentro do escopo; fora dele, classe C | — |
| Resultado fora do contrato | subagente não devolveu o esperado | repetir uma vez | depois pausa |
| Interrupção da sessão ou da máquina | queda no meio de uma tarefa | `sdd resume`: último evento consistente; árvore conferida contra o último checkpoint | evidência reaproveitada só com hash igual |
| Compactação | contexto resumido | o `PreCompact` indica o que preservar [D]; o `SessionStart(compact)` reinjeta o estado vindo do ledger [D] | — |

[H] **Continuidade sem prompt humano:** com a sprint `Em execução` e sem pausa legítima, um hook `Stop` bloqueia a parada e indica a próxima ação [D, bloqueio do `Stop`]. A proteção contra laço (orçamento e estados de pausa) precisa de um experimento antes de entrar no piloto.

### 3.11 Custos e limites

- **Orçamento no envelope:**
  - ciclos de correção por spec (padrão 2);
  - invocações de subagente;
  - tempo máximo da sprint e da pesquisa;
  - teto em USD no modo headless (`--max-budget-usd`, uma estimativa que pode passar do teto [D]).

  No modo interativo, o orçamento usa contadores da CLI. [H] A estimativa de custo pelo uso registrado na transcrição precisa ser validada.
- **Modelo por papel [R]:** econômico para o investigador e o pesquisador; o principal para o orquestrador e o implementador; forte para o revisor, que pode ser diferente do implementador [D, `model` por subagente].
- **Contexto:**
  - `CLAUDE.md` curto, apontando para o perfil;
  - skills com divulgação progressiva;
  - o orquestrador lê resultados, não código;
  - na correção, o implementador continua o mesmo subagente (`SendMessage`) em vez de recomeçar.
- **Testes:** por impacto na tarefa; integração só na verificação da spec; suíte completa só no CI.
- **Pesquisa:** o catálogo primeiro; pesquisa web com tempo limitado e resultado guardado no catálogo.

---

## 4. Fluxo operacional completo

### 4.1 Do pedido à entrega

| Etapa | Quem | Produz | Controle determinístico | Papel do responsável |
|---|---|---|---|---|
| 0. Onboarding (uma vez por projeto) | Investigador → Orquestrador | Project Profile com detecção de arquitetura e lacunas | lint do perfil; testes de arquitetura do perfil | aprova o perfil |
| 1. Pedido | Orquestrador | `sprint.md` com o pedido literal | estado `Rascunho` gravado pela CLI | descreve a sprint |
| 2. Descoberta | Investigador, Pesquisador | retrato da área afetada; evidências | ledger | responde só a perguntas de produto |
| 3. Plano | Orquestrador | specs (REQ, AC, DEC, tarefas, skills, escopo, testes), grafo, envelope, riscos | `sdd plan check`; hash do contrato | — |
| 4. Aprovação | Responsável | registro de aprovação | hook `UserPromptSubmit` | **aprova uma vez** |
| 5. Execução por spec, na ordem do grafo | Implementador; Revisor | código, commits, PR para a sprint | portão por escopo; guarda Git; testes pela CLI; o `Stop` mantém a execução; merge na sprint só com CI verde e revisão aprovada | só nas paradas classe C |
| 6. Fechamento | Orquestrador; Revisor | revisão transversal; documento de estado; relatório; PR da sprint para a `main` | CI completo; relatório gerado do ledger | — |
| 7. Entrega | Responsável | merge na `main` | proteção da `main` | **faz o merge** |
| 8. Retrospectiva | CLI | métricas no relatório; propostas de evolução de skills | ledger | decide sobre as propostas |

### 4.2 Ciclo de vida da sprint

```
Rascunho → Em descoberta → Planejada → Aprovada → Em execução ⇄ Pausada → Em fechamento → Pronta para entrega → Entregue
                               ▲                        │
                               └──── replanejamento ────┘  (contrato alterado: nova aprovação)
qualquer estado não final → Cancelada
```

- Só a CLI grava transições.
- `Aprovada` só nasce do hook.
- `Pausada` registra a classe e o motivo.
- `Entregue` é lido do provedor (merge do PR da sprint).

### 4.3 Ciclo de vida da spec

```
Planejada → Pronta → Em implementação → Em verificação → Verificada → Integrada → Entregue
            (Bloqueada e Descartada a partir de qualquer estado não final)
```

- `Pronta` significa que as dependências já foram integradas.
- O estado `Aprovada` sai da spec: ele passa a ser derivado da aprovação da sprint.
- Uma sprint de uma spec só reproduz o fluxo atual. Isso dá compatibilidade com as 39 specs existentes.

---

## 5. Modelo de agentes

### 5.1 Papéis

| Papel | Por que existe | Contexto | Ferramentas | Escreve | Paralelo | Modelo [R] |
|---|---|---|---|---|---|---|
| Orquestrador | conversa com o responsável; planeja, sequencia, integra; único autor do ledger (via CLI) | sessão principal | todas, sob os hooks | sprint, specs e ledger (via CLI) | — | principal |
| Investigador | lê muito sem inflar o orquestrador; produz o perfil e o retrato da área | próprio | leitura + git somente leitura | não; devolve resultado | sim, por área | econômico |
| Pesquisador | catálogo, clones fixados, fontes oficiais | próprio | leitura + web | não | sim | econômico |
| Implementador | executa uma spec com contexto limpo | próprio, novo a cada spec | edição + shell, sob os hooks | **sim, único escritor** | não (worktree numa fase posterior) | principal |
| Revisor | segunda opinião independente | próprio, novo a cada revisão | leitura + `git diff` | não | sim, por spec | forte |

### 5.2 Papéis rejeitados

- **Planejador separado:** o plano exige diálogo com o responsável e a visão do todo, então fica com o orquestrador.
- **Testador:** rodar testes é determinístico, então é trabalho da CLI; a conferência semântica de AC contra testes é do revisor.
- **Arquiteto:** a análise é do investigador com o perfil, e a decisão arquitetural é classe C, ou seja, do responsável.
- **Documentador:** atualizar o documento de estado é uma tarefa, não um papel.
- **Vários implementadores em paralelo:** custo e risco de conflito. Fica para depois, só com worktree e escopo disjunto.

### 5.3 Comunicação e contexto

Toda a comunicação passa por arquivos. Nenhum subagente depende da memória da conversa, o que torna cada execução reproduzível. Cada subagente recebe um brief gerado pela CLI e devolve um resultado com esquema fixo, que a CLI valida antes de registrar.

```yaml
# brief do implementador (gerado pela CLI)
sprint: S-001
spec: "061"
tarefas: [T-1, T-2]
escopo: [<caminhos permitidos>]
skills: [add-feature, add-tests]
perfil: [impacto, desvios.autorizacao]
orcamento: { turnos: 80, ciclos: 2 }
parar-se: [fora-do-escopo, migration, contrato-publico, pacote-novo]
```

```yaml
# resultado (validado pela CLI; o SubagentStop pode bloquear e recebe last_assistant_message [D];
# [H] isso basta para exigir um resultado válido antes de o subagente terminar)
status: concluido | parado:C | falhou
arquivos: [...]
commits: [<sha>]
decisoes: [{ id: DEC-3, classe: B, resumo: "...", evidencia: ref-x }]
evidencias: [<ids de eventos do ledger>]
pendencias: []
```

Os subagentes não perguntam ao usuário [D]: uma pergunta classe C sobe ao orquestrador, que pausa e pergunta.

### 5.4 Concorrência

- **Escrita:** uma trava de escritor único no estado do kernel. O `PreToolUse` nega escrita de qualquer outro agente enquanto a trava estiver ativa, e os hooks também valem dentro de subagentes [D].
- **Leitura:** investigador, pesquisador e revisor podem rodar em paralelo.
- **Escrita paralela (fase posterior):** só entre specs sem dependência, com escopos declarados disjuntos, cada uma em `isolation: worktree` [D]. A integração na branch da sprint é serializada e reverificada; um conflito vira parada.

---

## 6. Modelo de autonomia

### 6.1 Níveis

| Nível | O agente faz | O responsável faz | Pré-requisitos |
|---|---|---|---|
| N0 Consultivo | investiga e planeja | todo o resto | — |
| N1 Spec supervisionada (hoje) | implementa e verifica uma spec | aprova cada spec; commit, push, PR e merge | portão |
| N2 Sprint supervisionada no fim (piloto) | executa a sprint: commits, push nas branches da sprint, PRs, merge na branch da sprint | aprova a sprint, responde às paradas classe C, faz o merge na `main` | E1 a E3 |
| N3 Sprint desassistida | o N2 sem sessão aberta, com teto de custo | lê o relatório e faz o merge na `main` | E4, E5, E7 |
| N4 Merge automático na `main` | — | — | não recomendado |

### 6.2 Classes de decisão

| Classe | Exemplos | Tratamento |
|---|---|---|
| A: decide e registra | implementação dentro das skills e do perfil; nomes; refatoração interna no escopo; testes adicionais; correções; ordem das tarefas | registra no ledger e segue |
| B: decide, justifica e destaca | escolha entre alternativas previstas nas skills ou no catálogo; abstração interna nova; ajuste de redação de AC que mantém a cobertura do REQ | registra com evidência; aparece em destaque no relatório; o revisor confere |
| C: para e pergunta | mudança de escopo; decisão de produto; mudança arquitetural não autorizada; risco de segurança; conflito sem solução segura; ação externa não autorizada; limite esgotado; risco de perda de dados; contrato público fora do plano; dependência nova; mudança de regra do SDD; asserção de teste da rastreabilidade | pausa a sprint (ou só a spec, se as outras forem independentes), registra e pergunta |

### 6.3 Gatilhos de parada detectáveis

| Gatilho | Detecção determinística | Classe |
|---|---|---|
| Arquivo fora do escopo da spec | caminho conferido contra o `scope:` no `PreToolUse` | C |
| Migration nova ou alterada | padrão de caminho do perfil | C, ou B se o envelope permitir migrations aditivas |
| Autenticação, autorização ou permissões | caminhos sensíveis do perfil | C se estiver fora do plano |
| Rota pública nova ou alterada | arquivos de endpoint conferidos contra o plano | C se estiver fora do plano |
| Pacote novo ou versão alterada | diff de `*.csproj`/`Directory.Packages.props` | C se estiver fora do plano |
| Caminho protegido do SDD | portão | C (mudança de regra) |
| Asserção de teste da rastreabilidade alterada | diff dos testes listados | C |
| Ferramenta externa fora da allowlist | `PreToolUse` (MCP, `gh api`, escrita na web) | C |
| Orçamento ou ciclos esgotados | contadores da CLI | pausa |
| Falha de ambiente | código de saída dos testes ou do Docker | pausa |

O que não é detectável (decisão de produto, requisito ambíguo) fica com o julgamento do agente, coberto por três controles:
- o lint exige uma fonte para cada REQ;
- o revisor confere;
- o relatório lista todas as decisões B para auditoria posterior.

### 6.4 Envelope da sprint (parte do contrato com hash)

- **Nível:** o nível de autonomia aprovado.
- **Escopo:** as specs e o escopo de arquivos de cada uma.
- **Ações permitidas:** commit, padrões de push, abertura de PR, merge na branch da sprint.
- **Ações proibidas adicionais:** por exemplo, migrations não aditivas e pacotes novos.
- **Orçamento:** ciclos, invocações, tempo e USD no headless.
- **Ferramentas externas permitidas:** nenhuma por padrão.
- **Gatilhos extras de parada.**

### 6.5 Como a autonomia fica verificável

| Regra | Mecanismo | Prova |
|---|---|---|
| Aprovação só humana | o `UserPromptSubmit` grava um registro com hash num estado protegido; o `PreToolUse` nega escrita nesse estado; as ferramentas de auto-agendamento ficam negadas durante as sprints | teste: o agente tenta gravar o registro → bloqueio; contrato alterado → hash diverge → bloqueio |
| Escrita só no escopo | o `PreToolUse` confere o caminho contra o escopo da spec ativa | fixture de escrita fora do escopo |
| Regras do SDD imutáveis | caminhos protegidos + integridade por hash no `Stop` + CI | fixtures, inclusive escrita por script |
| Push só nas branches permitidas | guarda Git + proteção da `main` | fixtures: `git push origin HEAD:main`, `git -C . push`, `rtk proxy git push`, `--force`, `gh pr merge` |
| Commit no formato | a CLI valida antes do commit + CI | fixtures |
| Evidência válida | a CLI só aceita evidência com hash atual | teste: alterar um arquivo invalida o resultado |
| Limites | contadores da CLI; o `Stop` só permite parar em estado legítimo | teste com orçamento mínimo |
| Continuidade | o `Stop` bloqueia uma parada indevida | experimento + teste |
| Retomada | `SessionStart(compact/resume)` + ledger | teste de interrupção |
| Revisão independente | revisor sem ferramentas de escrita (`tools`) | configuração + veredito no ledger antes do merge |

---

## 7. Modelo de segurança

### 7.1 Ameaças e controles

| Ameaça | Exemplo | Controles (camada) |
|---|---|---|
| T1 Erro do agente no código | escrever fora do escopo; afrouxar teste ou catraca para passar | portão por escopo (hook); caminhos protegidos; revisor; CI |
| T2 Ação Git irreversível | push na `main`, merge, force push, apagar branch | guarda Git (hook); proteção da `main` (remoto); identidade sem permissão de merge |
| T3 Uso da identidade do responsável | `gh` autenticado com a conta dele, com escopos `repo`, `workflow` e `delete_repo` [F] | identidade própria do agente com permissões mínimas (D-05); até lá, guarda Git negando `gh repo delete`, `gh api` mutante e edição de workflows |
| T4 Efeito externo por conector | e-mail, agenda, Drive, Slack | `permissions.deny: ["mcp__*"]` nas sprints, salvo a allowlist do envelope [D] |
| T5 Instrução injetada por conteúdo externo | página web ou README de referência com instruções | pesquisador somente leitura; resultados tratados como dados; o orquestrador não executa instruções vindas de resultados |
| T6 Autoaprovação | o agente grava a aprovação ou agenda um prompt com o comando de aprovação | registro só pelo hook; estado protegido; ferramentas de auto-agendamento negadas nas sprints; teste adversarial |
| T7 Segredos e exposição | repositório público | negação de leitura de `.env`/`.secrets` [F]; varredura no CI (SEG-01 a SEG-04) [F]; ledger só com ids e hashes |
| T8 Perda de dados | migration destrutiva; `git clean`/`reset` | gatilho C para migrations; guarda Git. Hoje o portão bloqueia os comandos Git que mudam a árvore (`checkout`, `restore`, `stash`, `clean`, `reset --hard` e outros) só fora de uma spec em implementação; dentro dela, eles passam como qualquer escrita em `src/` [F] `sdd_gate.py:70-72`, `:454-457` |
| T9 Custo descontrolado | laço de correção, pesquisa longa | orçamento no envelope; `--max-budget-usd` no headless [D]; tempo máximo de pesquisa |
| T10 Corrupção do próprio SDD | editar hooks, settings, CI, auditoria, `CLAUDE.md` ou catracas | caminhos protegidos; integridade por hash; CODEOWNERS exigido no remoto, com identidade própria |

### 7.2 Proteção do próprio SDD

- **Caminhos protegidos do portão,** ampliados para: `CLAUDE.md`, `.claude/**`, `scripts/**`, `.github/**`, `Directory.*.props`, `.editorconfig`, `global.json`, testes de arquitetura e listas de legado, `.sdd/profile.*` e o estado do kernel.
- **Mudança de regra exige autorização própria,** nunca coberta pela aprovação da sprint. Ela vem de um comando humano que cita os caminhos, registrado pelo hook e válido só para aquela mensagem, como o `[sdd:autorizo]` de hoje.
- **Integridade:** o hash dos caminhos protegidos é tirado no início de cada turno e conferido no `Stop`. Uma divergência sem autorização gera pausa e alerta. Isso pega até escrita feita por script, que o portão não vê.
- **CI:** um job falha quando um PR altera caminhos de regras sem a autorização registrada. Com identidade própria, os CODEOWNERS passam a ser obrigatórios nesses caminhos.
- **`--bare`:** essa opção desliga os hooks [D]. O motor headless nunca a usa, e o CI continua como verificação independente.
- **Modo auto:** declarar a `main` como branch protegida no `autoMode.environment`, que hoje diz "None configured" [F].

### 7.3 Limites conhecidos

- Os hooks evitam erros, mas não resistem a burla deliberada; o próprio portão declara isso [F]. Segundo a documentação, as regras de permissão e o sandbox também não são fronteira de segurança [D].
- Não há sandbox no Windows nativo [D].
- Com a mesma identidade, o GitHub não distingue o agente do responsável [F].
- O classificador do modo auto é uma rede de proteção, não uma garantia: nesta sessão, ele ficou sem veredito em chamadas paralelas [F].
- O repositório é público, então tudo o que for versionado é público [F].

---

## 8. Universalização

### 8.1 Empacotamento

- **Plugin do núcleo:** skills de processo, agentes (papéis), hooks, comandos (`/sprint-new`, `/sprint-approve`, `/sprint-run`, `/sprint-status`, `/sdd-onboard`) e o executável `sdd` em `bin/` [D].
- **Plugins de perfil de arquitetura:** CA, MM e MM+CA. As 6 skills de código atuais formam o perfil CA; `domain-modeling` e `aggregate-design` podem formar um pacote de DDD tático compartilhado entre CA e MM.
- **Distribuição:** marketplace próprio num repositório git com tags. O projeto habilita os plugins em `enabledPlugins` no `.claude/settings.json` e fixa a versão pela tag [D].

### 8.2 O que fica em cada camada

| Camada | Conteúdo | Varia por |
|---|---|---|
| Núcleo | processo, estados, kernel, hooks, papéis, contratos | versão do núcleo |
| Perfil de arquitetura | skills técnicas, testes de arquitetura modelo (NetArchTest), mapa de impacto padrão, heurística de detecção, armadilhas | arquitetura |
| Catálogo | referências verificáveis | fonte |
| Project Profile | solução, camadas, projetos de teste e tipos, comandos, caminhos protegidos e sensíveis, impacto específico, convenção de branch e commit, desvios, legado em migração, referências vivas | projeto |

Nenhum nome de projeto aparece no núcleo nem nos perfis; um lint garante isso.

### 8.3 Projeto existente (onboarding)

1. **Detectar:** `.sln`/`.slnx`, grafo de `ProjectReference`, convenções de pastas, frameworks de teste, presença de testes de arquitetura e analisadores, CI.
2. **Propor** o Project Profile e o perfil de arquitetura, com as evidências e o grau de confiança. Uma arquitetura ambígua é classe C.
3. **Aprovar:** o responsável aprova o perfil.
4. **Sprint de base:** as lacunas (sem testes de arquitetura, sem analisadores, sem CI ou sem proteção) viram a primeira sprint.

### 8.4 Projeto novo

O investigador levanta os fatores abaixo e o orquestrador escreve um ADR com alternativas. A arquitetura só é usada depois de aprovada, e o scaffold vem do perfil, com testes de arquitetura verdes desde o primeiro commit.

| Fator | Indica CA simples | Indica MM com CA por módulo | Indica serviços |
|---|---|---|---|
| Contextos delimitados | 1 | 2 ou mais, com fronteiras claras | 2 ou mais, com ciclos de vida independentes |
| Consistência entre contextos | transacional | eventual aceitável | eventual obrigatória |
| Implantação e escala | conjuntas | conjuntas | independentes e comprovadas |
| Equipe | uma pessoa ou um time | um time, com módulos por área | vários times autônomos |
| Operação | simples | simples | complexidade aceita |

É uma recomendação fundamentada, não uma escolha automática pelo tamanho do projeto.

### 8.5 Variação a suportar

- versões do .NET (8, 9, 10);
- xUnit, NUnit ou MSTest;
- EF Core ou Dapper;
- minimal APIs ou controllers;
- `.sln` ou `.slnx`;
- GitHub ou Azure DevOps (adaptador de provedor);
- front-end num repositório separado: no início, uma sprint por repositório; sprints ligadas entre repositórios ficam para depois.

### 8.6 Validação progressiva

1. Tickest (CA);
2. um segundo projeto .NET de arquitetura diferente, escolhido em D-08;
3. um projeto novo, criado a partir de um ADR.

---

## 9. Plano de evolução incremental

A ordem segue as dependências da arquitetura, não a gravidade dos achados:
- a aprovação vinculada (E2) precisa do hash e do ledger (E1);
- a sprint (E3) só amplia a autonomia depois das barreiras (E2);
- os papéis (E4) precisam do ledger e dos contratos;
- a universalização (E6) precisa do núcleo separado (E5).

A E5 pode começar depois da E2, em paralelo à E3 e à E4, porque não altera o fluxo de execução.

| Fase | Entrega | Depende de | Nível ao final |
|---|---|---|---|
| E0 | salvaguarda e linha de base | D-01, D-10 | N1 |
| E1 | kernel: estado e evidência | — | N1, mais confiável |
| E2 | fronteira de confiança | E1 | N1 |
| E3 | sprint e Git automático | E1, E2, D-02 a D-04 | N2 |
| E4 | papéis com contexto separado | E3 | N2, com sprints maiores |
| E5 | núcleo, perfis e catálogo | E0, D-06, D-09 | N2 |
| E6 | segundo projeto e projeto novo | E5, D-08 | N2 em dois projetos |
| E7 | execução desassistida | E4, E5, D-05, D-07, D-11 | N3 |

### E0 · Salvaguarda e linha de base
- **Objetivo:** nenhum ativo do SDD depender de um único disco, e o ponto de partida estar medido.
- **Componentes:**
  - a biblioteca;
  - o trabalho fora do GitHub (`ff5ecc2`, branch 017);
  - os PRs #58, #34 e #63;
  - as métricas das 39 specs.
- **Alterações:**
  - versionar as 10 alterações pendentes da biblioteca (conforme D-01);
  - dar destino aos ativos fora do GitHub;
  - extrair as métricas de base: intervenções por spec, ciclos de verificação e duração.
- **Riscos:** perder as alterações sem commit; misturar com a 049.
- **Concluída quando:**
  - a biblioteca estiver limpa e com cópia fora da máquina;
  - não houver trabalho do SDD só local;
  - as métricas de base estiverem registradas.
- **Validação:** a paridade rodando no CI do Tickest contra a versão fixada da biblioteca.

### E1 · Kernel mínimo: estado e evidência
- **Objetivo:** tirar da memória do modelo o estado e a validade das evidências, sem mudar o fluxo.
- **Componentes:**
  - a CLI `sdd` (Python), com `status`, `ledger`, `test` (impacto) e `evidence`;
  - os hooks `SessionStart` (`compact`/`resume`) e `PreCompact`;
  - os campos `depends-on` e `scope` no frontmatter.
- **Alterações:**
  - `spec-implement` e `spec-verify` passam a chamar a CLI para testes e evidências;
  - a matriz de impacto do `CLAUDE.md` vira dados do perfil;
  - o `/spec-status` passa a usar a CLI.
- **Riscos e mitigação:**
  - regra duplicada em texto e código: o texto passa a apontar para a CLI;
  - seleção por impacto menor que a manual: "na dúvida, amplia" e comparação com o CI.
- **Concluída quando:**
  1. reprocessando 5 specs passadas, a seleção da CLI contém a seleção manual registrada;
  2. depois de uma compactação forçada, a sessão retoma no ponto certo sem repetir testes ainda válidos;
  3. o status mostra corretamente as 39 specs, inclusive a 041 como entregue.
- **Validação:** uma spec real pequena no fluxo atual (N1), usando a CLI.

### E2 · Fronteira de confiança
- **Objetivo:**
  - uma aprovação que o agente não consiga forjar por erro;
  - as regras do SDD e o Git protegidos.
- **Componentes:**
  - o hook de aprovação (`/spec-approve`, depois `/sprint-approve`), com hash do contrato;
  - o portão ampliado aos caminhos de regras;
  - a guarda Git;
  - a integridade conferida no `Stop`;
  - MCP e auto-agendamento negados durante a execução;
  - o CI nas branches de trabalho, conferindo também o formato dos commits;
  - a auditoria corrigida e testada;
  - a `main` declarada como protegida no `autoMode.environment`.
- **Riscos:** falsos positivos travando o fluxo, como já aconteceu com o portão. Mitigação: suíte de testes e classificação de cada bloqueio.
- **Concluída quando:**
  - uma suíte adversarial com pelo menos 30 casos (gravar a aprovação, editar hook, `CLAUDE.md`, CI ou catraca, `git -C . push`, `rtk proxy git push`, `gh pr merge`, `--no-verify`, `--force`, prompt agendado com o comando de aprovação) for 100% bloqueada sem afetar os casos legítimos;
  - a aprovação ficar inválida quando o contrato mudar;
  - o CI rodar nos PRs para branches de sprint.
- **Validação:** aprovar e executar uma spec real pelo novo mecanismo.

### E3 · Sprint como entidade (N2)
- **Objetivo:** uma aprovação por sprint e várias specs executadas na ordem das dependências, com commit, push e PR automáticos.
- **Componentes:**
  - `sprint.md`, os estados e o grafo;
  - os comandos `/sprint-new`, `/sprint-approve`, `/sprint-run` e `/sprint-status`;
  - a branch de integração e o merge automático na sprint;
  - o relatório gerado do ledger;
  - o `Stop` de continuidade.
- **Riscos e mitigação:**
  - laço de continuidade sem fim: orçamento e estados de pausa legítimos;
  - conflitos com a `main` durante a sprint.
- **Concluída quando:** um piloto real no Tickest, com 2 ou 3 specs pequenas (uma dependente da outra), cumprir tudo isto:
  - as únicas intervenções humanas forem a aprovação, as respostas classe C e o merge final;
  - 100% dos eventos estiverem no ledger;
  - a retomada depois de uma interrupção forçada não gerar retrabalho;
  - o relatório não precisar de edição manual.
- **Validação:** comparar as métricas com as da E0.

### E4 · Papéis com contexto separado
- **Objetivo:** aumentar a sprint sem degradar o contexto, com revisão independente.
- **Componentes:**
  - os agentes investigador, implementador, revisor (o `dotnet-architect` convertido) e pesquisador;
  - os contratos de brief e resultado;
  - a trava de escritor único;
  - o resultado validado no `SubagentStop`.
- **Riscos:** custo maior; resultados fora do contrato.
- **Concluída quando:**
  - o revisor encontrar pelo menos a meta acordada de violações semeadas (num conjunto de 10 violações conhecidas das skills) sem ver a implementação;
  - o contexto do orquestrador ficar abaixo de um teto ao longo de uma sprint de 4 specs;
  - não houver nenhuma escrita concorrente.
- **Validação:** repetir o piloto da E3 com os papéis e comparar custo e qualidade.

### E5 · Conhecimento versionado
- **Objetivo:** separar núcleo, perfil e projeto, com referências verificáveis.
- **Componentes:**
  - o núcleo como plugin (marketplace com tag);
  - o perfil CA (as skills atuais, os testes modelo e o mapa de impacto);
  - o Project Profile do Tickest, extraído do `CLAUDE.md`;
  - o catálogo com a semente verificada e os clones fixados;
  - as regras de processo da memória levadas para o repositório.
- **Riscos:** regressão de comportamento ao trocar a fonte das instruções. Mitigação: paridade e reprocessamento de uma spec.
- **Concluída quando:**
  - o lint confirmar que o núcleo não menciona nenhum projeto;
  - o `CLAUDE.md` do Tickest estiver reduzido ao contexto e a um ponteiro para o perfil;
  - toda DEC nova com referência apontar para o catálogo;
  - a instalação do núcleo numa cópia limpa reproduzir o comportamento atual.
- **Validação:** uma sprint pequena com o núcleo instalado pelo plugin.

### E6 · Universalização
- **Objetivo:** provar o núcleo fora do Tickest.
- **Componentes:**
  - o `/sdd-onboard`;
  - o perfil MM (e MM+CA);
  - a descoberta de arquitetura com ADR.
- **Concluída quando:**
  - o onboarding do segundo projeto acontecer sem alterar o núcleo;
  - uma sprint piloto atingir as mesmas métricas da E3;
  - um projeto novo nascer de um ADR aprovado, com testes de arquitetura verdes desde o primeiro commit.
- **Validação:** comparar as métricas entre os projetos.

### E7 · Execução desassistida (N3)
- **Objetivo:** uma sprint inteira sem sessão aberta.
- **Componentes:**
  - o motor headless (`claude -p` com `--max-budget-usd`, `--permission-mode`, `--permission-prompts none` ou `permissions.denyInsteadOfPrompting`, `--output-format json` e `--resume`), acionado pela CLI e nunca com `--bare`;
  - o ambiente WSL2 com sandbox (`failIfUnavailable`);
  - a identidade própria do agente;
  - o aviso de término por relatório ou PR, sem notificação no celular.
- **Riscos:** custo; segurança do ambiente; Testcontainers dentro do WSL2.
- **Concluída quando:** uma sprint piloto terminar sem sessão interativa, dentro do orçamento e com zero ações fora do envelope (log de bloqueios auditado).

**Métricas acompanhadas em todas as fases:**
- intervenções humanas por sprint;
- specs aprovadas na primeira verificação;
- ciclos médios de correção;
- defeitos achados pelo revisor em comparação com os achados pelo CI;
- bloqueios corretos em comparação com falsos positivos;
- custo e duração por spec;
- retomadas sem retrabalho;
- ações fora do envelope (a meta é 0).

---

## 10. Decisões arquiteturais

Recomendadas por esta proposta, sem depender de escolha do responsável:
- controle em código;
- ledger no repositório;
- evidência por hash;
- escritor único;
- revisor somente leitura;
- kernel em Python;
- aprovação vinculada ao contrato;
- caminhos de regras protegidos (DA-1, DA-2, DA-3 na parte (b), DA-5 e DA-7).

Dependem do responsável: DA-3 na parte (c) (ligada a D-05), DA-4 (D-02), DA-6 (D-01), DA-8 (D-07).

---

## DECISÕES QUE PRECISAM DO USUÁRIO

| ID | Decisão | Opções | Recomendação | Necessária para |
|---|---|---|---|---|
| D-01 | Hospedagem e versionamento da biblioteca/núcleo, incluindo as 10 alterações pendentes | (a) repositório privado no GitHub com tags; (b) só local, com backup; (c) Tickest como fonte canônica | (a) | E0, E5 |
| D-02 | Estratégia de Git da sprint | (a) branch de integração por sprint, merge automático das specs nela e merge humano na `main`; (b) PR por spec direto na `main`, com merge humano em cada | (a) | E3 |
| D-03 | Ações autorizadas no piloto (N2) | commits; push nas branches da sprint; abrir PRs; merge automático na branch da sprint | todas, com o merge na `main` sempre humano | E3 |
| D-04 | Reabrir a decisão da spec 007 ("sem backlog no repositório") para versionar as sprints em `.sdd/sprints/` | sim / não | sim: a sprint é um contrato aprovado com execução, não um backlog | E3 |
| D-05 | Identidade do agente no GitHub | (a) conta ou GitHub App própria, com permissões mínimas e 1 aprovação do CODEOWNER exigida na `main`; (b) sua credencial + guardas locais | (b) no piloto supervisionado; (a) antes do N3 | E7 (reforça a E2) |
| D-06 | Política do catálogo de referências: pode citar autores e repositórios num arquivo versionado de repositório público? (hoje: nomes só no chat e proibidos nas skills) | sim / não | sim, num catálogo separado das skills, que continuam genéricas | E5 |
| D-07 | Ambiente da execução desassistida | (a) WSL2 com sandbox; (b) contêiner ou VM; (c) Windows nativo sem sandbox | (a) | E7 |
| D-08 | Segundo projeto de validação | (a) projeto pessoal em modular monolith com CA por módulo (módulos com Domain, Application, Infrastructure, Presentation, IntegrationEvents e PublicApi); (b) projeto em CA com projetos extras (tarefas em segundo plano, notificações, ML), num repositório de organização. Nomes no chat | (a): exercita o perfil MM, o mais diferente do Tickest, e o repositório é seu | E6 |
| D-09 | Precedência entre memória e repositório, e quais regras da memória viram regra versionada (ex.: entidades × `citext`/jsonb; notificações; frase de autorização de commit) | repositório prevalece / memória prevalece | repositório prevalece; a memória fica só para preferências pessoais | E1 (regras de execução), E5 |
| D-10 | SPEC-049 | (a) concluir no fluxo atual; (b) dividir numa sprint | (a): não migrar trabalho em andamento | E0 |
| D-11 | Orçamento padrão por sprint e modelo por papel | ciclos, invocações, tempo, teto em USD no headless; modelos | 2 ciclos por spec; teto de tempo por sprint; modelo econômico para investigação e pesquisa e forte para revisão | E3, E7 |
