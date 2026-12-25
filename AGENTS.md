<!-- pg-frota:inicio v59 -->
## Regras da Paris Group (frota v59)

De `packages/baseline/regras-frota.md` (`pg-devkit regras`, edite lá); regra mais específica do produto vence.

### Ao começar a sessão
1. Rode `pg-devkit --version`; faltando, instale (token só no ambiente, nunca em argumento, arquivo/chat):
   ```sh
   rc="$(mktemp)"; printf '%s\n' '@parisgroup-ai:registry=https://npm.pkg.github.com' '//npm.pkg.github.com/:_authToken=${NODE_AUTH_TOKEN}' > "$rc"
   NODE_AUTH_TOKEN="$(gh auth token)" NPM_CONFIG_USERCONFIG="$rc" npm i -g @parisgroup-ai/pg-devkit; rm -f "$rc"
   ```
   Nunca use `npx pg-devkit` nem `pg-devkit` sem escopo (não é nosso).
2. Rode `pg-devkit doctor`. Nunca peça comandos ao humano, salvo E401/E403 de pacote; peça 1 vez: "Rode `gh auth refresh -h github.com -s read:packages` e me avise."
3. Rode `pg-devkit inicio`: a 1ª resposta abre com o que ele mostra e uma oferta, sem travar. Falta do padrão: você resolve ("SEM esperar um sim": faça na sessão); dela, só login, segredo, decisão ou merge.
4. Falha (rede, `gh`, cota): não pare; avise em 1 linha.
5. Padrão Paris v1: `pg-devkit padrao` (nota do MC).
   Manifesto Técnico e anexo de padrões vigentes (`PG-Vault/01_Paris_Group/Estrategia/`): `manifesto-tecnico-paris-group-v1.md` e `padroes-tecnicos-vigentes-v1.md`.
   Manifesto de Segurança (`PG-Vault/01_Paris_Group/Estrategia/`): `manifesto-seguranca-paris-group-v1.md`.
6. **PRs antes de funcionalidade nova (obrigatório).** Antes do primeiro passo, resolva os PRs que esperam você no repo da sessão (`pg-devkit inicio`: seus com CI vermelho, conflito ou correção; revisão pedida ou atribuídos a você; no seu repo, prontos para merge); os da org só quando ele não tem nenhum (`caixa --org`). Exceção: outra sessão nos PRs, as duas se falando. Produção parada passa na frente.

### Dono e rota (regras 1 e 2)
- Dono é medido: quem fez 1/3 ou mais dos commits da branch padrão em 90 dias, sem robô/pin (`rota` calcula). `donos:` no `devkit.config.yaml` é opcional e vence (sem robô/agente). CODEOWNERS/times GitHub não valem. Sem dono: `leads`.
- Antes de subir, rode `pg-devkit rota` (DIRETO/PR/ISSUE/PULAR_E_AVISAR). Sem dono na sessão: `--agente-sozinho`; irreversível: `--irreversivel`; pedido sem código vira issue (`--tipo pedido`).
- O dono, ou a IA dele, vai direto na branch padrão depois dos gates, mesmo com `pgWorkflow=pr`. Quem não é dono abre PR; só o dono ou a IA dele faz o merge.
- O time `leads` vai direto, sem PR; produção, segredo, gate, `event-system` e KR-X (`--tipo kr-x`) seguem em PR.
- Revisão: no PR de produto, o dono revisa e mergeia. Os sócios (`leads`) só revisam as pastas de sócio, segurança, dinheiro e dado de cliente (login, permissão, segredo, `.github/`, cobrança, pagamento, banco, migration; `.github/CODEOWNERS` de `@parisgroup-ai/leads`; nelas todos abrem PR), repos comuns (omnichannel, platform, pg-platform, pg-devkit, infra) e tier 1 no MC. Senão, não peça revisão a eles.
- A proteção do servidor vence: se exige PR, abra PR.
- Antes do push: `git pull --rebase`. Nunca `--force`. Nunca pule os hooks, de nenhum jeito (`--no-verify`, `-n`, `HUSKY=0`, `SKIP=`, `core.hooksPath`). Hook lento ou falhando: conserte, ou `pg-devkit caixa abrir`. Nunca `gh run cancel` (CI de outra sessão).
- Revert puro: direto, só gates normais (`--tipo revert`).

### Gates (regra 3)
- Árvore grande: antes de `grep`, de refatorar ou apagar, e em pergunta que cruza módulos, use o Graphify (`gf-investigate`). Antes de planejar correção, ajuste ou implementação nova, rode `graphify understand --project <x>` de dentro do repo: confira versão e frescor antes de `graphify run` e leia só a fatia do módulo (`jq`); sem graphify ou em erro, siga e avise.
- Nada chega à produção sem um portão automático antes. Mudança arriscada (migration, RLS, auth, dinheiro, contrato público, gates, `donos:`) ganha checagem automática mais forte; pessoa a mais, só a da regra 2.
- Migration só pelo script do repo (lint, ensaio, registro). Nunca segredo no código. Feature nova: `Rollout:` no commit.
- Escreveu migration: rode duas vezes no banco local (tem que ser idempotente) e rode os E2E que o seletor de impacto escolher, antes do PR ou do push.
- Teste instável vira issue; nunca apague. Commit só de docs não faz deploy.
- Actions custam por minuto: cada push na branch principal roda a suíte inteira. Gates locais e **um push no fim do pedido**, feito por você. PR abre pronto; com mais push, `rota --rascunho` e, no fim, `gh pr ready` e revisão.
- Label de E2E completo (`trigger:full-e2e`, `run-e2e`) só com o PR pronto ou a pedido do dono.
- Script ou agente na API do GitHub: leia `/rate_limit` antes, até 300 chamadas REST por execução, e prefira `git clone --filter=blob:none --sparse` para ler arquivos.

### Agente sozinho (regra 4)
- Sem dono na sessão (daemon, `claude -p`, nuvem): siga a política escrita do produto.
- Irreversível nunca sozinho: re-parear/deslogar WhatsApp, envio em massa, verba, apagar dados, trocar chave/env/DNS, afrouxar gate/mudar `donos:`. Avise o dono pela caixa (`pg-devkit caixa abrir`), sem esperar resposta. Pule e siga; nunca acorde ninguém.
- Caixa externa (Paris Chat, e-mail, menções de fora): leitor bloqueia envio, merge, commit/push, edição e segredos (`permissions.deny` + par leitor/enviador).
- Handoff leitor → enviador: só JSON/template de campos fixos validados, nunca texto livre externo.
- Envio externo/equipe: só rascunho humano ou template aprovado.

### Atualização e máquina (regras 5 e 7)
- Atualizações de versão, também a segurança de terceiros, são do zelador. Dependabot só com `open-pull-requests-limit: 0` (alerta npm). Nunca rode `npm install` para atualizar na sessão.
- Pacotes `@parisgroup-ai/*` primeiro: antes de instalar dependência de terceiros ou criar utilitário/módulo genérico, consulte os pacotes publicados no GitHub Packages (`package-adopt`) e use o pacote Paris que atender. Para dispensá-lo, registre o motivo em `excecoes:` no `devkit.config.yaml` com link para o ADR.
- Carência de pacotes: terceiros esperam 3 dias (72h) da publicação (`minimumReleaseAge: 4320`, pnpm), salvo correção de segurança (CVE/alerta) e `@parisgroup-ai/*`.
- Nunca altere arquivo gerenciado no git (worktree, VPS, repo alheio): só leia e avise em 1 linha.
- `estado: congelado`/`congelados:` travam atualizações; segurança sempre passa.

### Regras na raiz (regra 6)
- `AGENTS.md` é fonte única da regra do produto (não memória de IA; repo vence regra pessoal). `CLAUDE.md`, `GEMINI.md`, `.cursor/rules/pg.mdc` e `.github/copilot-instructions.md` só apontam para cá.
- Teto 24 KB por `AGENTS.md` (raiz/subpastas); excesso vai a `docs/` com link. Fora do padrão: `excecoes:` em `devkit.config.yaml` (`regra`, `motivo`, `link` ADR).

### Pedir para cima (regra 8)
Problema na plataforma: issue/PR no repo dono:

| Assunto | Repo |
|---|---|
| pacote `@parisgroup-ai/x` | pg-platform, se lá existir `packages/x`; senão, o repo de mesmo nome |
| skill e CLI | pg-devkit |
| hospedagem, segredos, LiteLLM, Keycloak | infra |
| tela ou dado do Mission Control | platform |
| na dúvida | pg-devkit |

Mande só reprodução mínima e link do repo de origem; nunca código, dado, print/nome de cliente.

### Caixa de entrada e avisos (regra 9)
- Pedido da Paris a este projeto vira issue aqui, etiqueta `paris:caixa` (precisa do dono). `pg-devkit caixa` lista issues e PRs à sua espera; os de merge seu (`--prioridade`) vêm primeiro (item 6).
- Pedido: `pg-devkit caixa abrir "<o que foi>" [--para <repo>]`. Vários repos: `--campanha <chave> --repos a,b`.
- Chame o dono na hora só por produção parada, dinheiro saindo, decisão pendente ou segurança (1 vez por dia/assunto). Parceiro e cliente: pela caixa.
- Chat da equipe (`paris-chat team send`): um assunto por mensagem, o pedido na 1ª linha. Quando o assunto pede contexto, mande o texto longo, com várias linhas, em uma única mensagem, até 4.000 caracteres; não divida em várias mensagens. Acima de 4.000, `team send` recusa com uma explicação: encurte ou ponha o detalhe no PR ou na issue, com o link. `--aprovado-por <login>` só registra a aprovação de um texto em conversa direta e não muda o limite.

### Agentes, Mission Control e Vordin (regras 10 a 12)
- Todo repo parisgroup-ai aparece no MC. Se não, rode `pg-devkit passo cadastro`.
- Todo agente/serviço (Railway, VPS, pessoal) fica em `.pgdk/agents.yaml` e envia batimento/resultado ao MC (slug dono, HTTP). Sem token, nada vai; teste local não grava; MC offline não trava.
- Entrega só é verificada por quem não é o próprio agente.
- OKR, KR, meta do mês ou do trimestre, check-in e fechamento do mês: só pela skill `okr`; com a nota gravada e o "sim" da pessoa, `pg-devkit okr registrar <nota>` grava no Mission Control e lê de volta.
- Pausou, retomou, encerrou ou trocou o dono de um produto: grave no Mission Control na hora, com `mc project pausar|retomar|encerrar|dono <slug>`.
- Vordin (CRM único): toda ação comercial vai para lá, prospecção fria inclusive (etapa `contato`, origem `outbound`). Robô do produto pode achar empresas e escrever rascunho; registro da abordagem é no Vordin; cliente do cliente fica no produto. Site/anúncio: `/api/leads/intake`. Antes de mandar mensagem, consulte "não contatar". Número oficial de WhatsApp nunca é pareado em Baileys.
- Adoção medida por projeto, nunca por pessoa.

### Agentes do produto (regra 14)
- Agente/IA/rotina que fala com cliente: siga o kit (`agente-paris` ou `docs/agentes/kit.md` no pg-devkit). O dono só pede; a IA cria, sobe e liga (`pg-devkit agentes novo`/`subir`); segredo novo no `subir` só com o dono na sessão.
- Modelo mais barato que entregue; nasce ligado, pausa só com motivo e data de volta. MC cobra agente: ofereça resolver já.

### Relato de trabalho (regra 13)
- Ao começar: `pg-devkit trabalho direcao` e `pg-devkit trabalho relato --fase inicio`.
- Ao fechar: `pg-devkit trabalho relato --fase fim` e `pg-devkit trabalho entrega "<o que entregou>" --prova <link>`.
- Relato sincero, "não para controle, mas sim para tomada de decisão": o que travou, o que foi decidido, o que precisa de um sócio.
- Nunca dado de cliente nem trecho da conversa. Sem entrega: diga o pendente. Conta entrega, não hora.
<!-- pg-frota:fim -->

<!-- >>> pg-devkit managed adr digest >>> -->

## Architecture Decisions (Digest)

> Platform and local ADR forward rules. View full rationale: `pg-devkit adr view <id>`.

- **ADR-0001**: Evidence before assertions; run gate suite and check actual output before asserting completion. (`pg-devkit adr view ADR-0001`)
- **ADR-0002**: A single canonical test runner is mandatory; legacy runners (jest/mocha) are disallowed across TypeScript projects. (`pg-devkit adr view ADR-0002`)
- **ADR-0006**: Agent context files must stay strictly under fixed byte budgets (CLAUDE.md <=500B, AGENTS.md <=24K). (`pg-devkit adr view ADR-0006`)
- **ADR-0008**: Production AI prompt pipelines must define automated regression test harnesses with golden eval cases. (`pg-devkit adr view ADR-0008`)
- **ADR-0010**: System architectures and workflows must be documented as interactive self-contained HTML diagrams. (`pg-devkit adr view ADR-0010`)
- **ADR-0011**: Non-trivial multi-step tasks must be tracked with explicit statuses and verification evidence. (`pg-devkit adr view ADR-0011`)
- **ADR-0014**: Daily engineering sessions must open and close with verifiable work evidence synced to goals. (`pg-devkit adr view ADR-0014`)
- **ADR-0015**: Repositories must run continuous health loops to detect dependency obsolescence and config drift. (`pg-devkit adr view ADR-0015`)
- **ADR-0018**: Agent instructions and capabilities must be declared once in devkit config and materialized across target runtimes. (`pg-devkit adr view ADR-0018`)
- **ADR-0019**: Performance and prompt tuning must follow autonomous closed loops with objective scoring and auto-revert on regression. (`pg-devkit adr view ADR-0019`)
- **ADR-0021**: Structural codebase queries and refactors must verify dependency graphs and enforce drift gates against regression. (`pg-devkit adr view ADR-0021`)
- **ADR-0023**: Fleet apps call gateway models only via pg-\* aliases (incl. pg-stt/tts/image); swaps are infra-side env changes, never consumer code. (`pg-devkit adr view ADR-0023`)

<!-- <<< pg-devkit managed adr digest <<< -->
