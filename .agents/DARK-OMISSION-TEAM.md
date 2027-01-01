# Equipe de Agentes Poteto — Dark Omission

Documentação operacional da equipe local definida em `.agents/` para auditoria técnica e correção localizada de bugs no projeto **Dark Omission** (`PelequeticosClube`, projeto Godot em `ascencaozeta-pelequeta/`).

> **Isolamento**: Esta configuração é exclusiva deste repositório. Ela não altera o pstack global (`C:\Users\mathe\.gemini\config\plugins\pstack`), não altera `C:\Users\mathe\.agents\pstack-models.md` e não afeta outros projetos (como Mercadinho Santa Terezinha).

## Regra Central de Preservação

Toda tarefa deve corrigir bugs sem alterar desnecessariamente mecânicas, balanceamento, interface ou identidade visual.

Preservar obrigatoriamente:
- Regras de combate, dados D6, Pontos de Ação, 5 regiões corporais (cabeça incluída em `Torso`), Estresse regional, velocidade, distâncias, atributos e progressão.
- Personagens (`Escolhido`, `JP`, `Mob`), inimigos, narrativa, diálogos e fluxos de exploração.
- Interface, layout (`320 × 192`), animações, sprites, tilesets, paleta e arquivos `.aseprite`/`.ase`.
- Versão efetiva do motor (`Godot 4.8.stable.steam`), sem atualização automática.

## Os 6 Agentes e Suas Fronteiras

| Agente | Arquivo | Papel Principal | Edita Arquivos do Jogo? | Revisa Diffs? | Tier Recomendado |
| --- | --- | --- | --- | --- | --- |
| `dark-omission-architect` | `.agents/agents/dark-omission-architect.md` | Coordena investigações, mapeia dependências, define prioridades e impede refatorações excessivas. | Não (somente leitura) | Não (coordena) | `pro` |
| `godot-gdscript-specialist` | `.agents/agents/godot-gdscript-specialist.md` | Diagnostica e corrige bugs de GDScript, tipagem, sinais, ciclo de vida e compatibilidade Godot 4.8. | Sim, apenas quando autorizado e em escopo fechado | Não (autor) | `flash` (bug-fix) / `pro` (complexo) |
| `combat-systems-auditor` | `.agents/agents/combat-systems-auditor.md` | Audita mecânicas Oblívio (turnos, PA, D6, regiões, estresse, fardos, próteses, IA) e reporta em 5 itens. | Não (somente leitura) | Não (auditor de regras) | `pro` |
| `scene-resource-integrity` | `.agents/agents/scene-resource-integrity.md` | Verifica `.tscn`, `res://`, `uid://`, `.tres`, `.import`, case-sensitivity, tilesets e `.aseprite`/`.ase`. | Não por padrão (apenas referência quebrada autorizada) | Não | `flash` |
| `game-qa-regression` | `.agents/agents/game-qa-regression.md` | Executa o projeto/cenas, reproduz bugs, verifica regressões e separa testes executados de planejados. | Não altera código de produção (apenas testes isolados autorizados) | Valida em runtime | `flash` |
| `independent-code-reviewer` | `.agents/agents/independent-code-reviewer.md` | Revisa diffs em sessão independente, detecta regressões, checa preservação e pode reprovar patches. | Não (somente leitura) | **Sim (independente)** | `pro` |

### Complementaridade Sem Sobreposição

- **Quem coordena**: `dark-omission-architect`. Ele define a ordem de investigação, separa frentes paralelas independentes e impede que dois agentes disputem o mesmo arquivo.
- **Quem diagnostica regras vs. código vs. cenas**:
  - `combat-systems-auditor` responde *"esta regra bate com o sistema Oblívio?"*. Dúvidas sem fonte viram `DÚVIDA`, não `BUG`.
  - `godot-gdscript-specialist` responde *"o script quebra em sintaxe, runtime, sinal, `await`, tipagem ou API Godot 4.8?"*.
  - `scene-resource-integrity` responde *"a cena, UID, caminho `res://`, `.import`, spritesheet ou tileset está íntegro?"*.
- **Quem modifica arquivos**: em regra geral, apenas `godot-gdscript-specialist` (para `.gd`) ou `scene-resource-integrity` (para referência quebrada em `.tscn`/`.tres`, somente com autorização explícita). `game-qa-regression` pode criar scripts de teste pequenos e isolados se autorizado, sem tocar no código de produção.
- **Quem verifica em execução**: `game-qa-regression`, antes da correção (repro) e depois da correção (regressão na mesma superfície).
- **Quem revisa**: `independent-code-reviewer`, sempre em subagente novo e distinto do autor da mudança.

## Regras para Evitar Conflitos

1. **Um único escritor por arquivo central**: `ascencaozeta-pelequeta/scripts/battle/combat_manager.gd` (2.303 linhas), `combatente_data.gd` (688 linhas), autoloads (`Global.gd`, `GrupoAtual.gd`, `dialogos.gd`, `audio_manager.gd`) e `project.godot` só podem ter um responsável de escrita por vez.
2. **Paralelismo apenas em leitura ou arquivos disjuntos**:
   - Leituras de `combat-systems-auditor`, `scene-resource-integrity` e `godot-gdscript-specialist` (modo diagnóstico) podem rodar em paralelo.
   - Edições simultâneas só são permitidas em arquivos sem dependência direta nem risco de conflito de cena/UID.
3. **Revisão independente obrigatória**: o agente que aplicou um patch nunca revisa o próprio diff.
4. **Higiene Git obrigatória**: proibido executar `git commit`, `git push`, `git pull`, `git merge`, `git checkout` de outra branch, excluir arquivos ou substituir assets.

## Matriz de Escolha de Agentes por Tipo de Tarefa

| Tipo de Tarefa | Ordem Sugerida de Agentes | Playbooks / Skills pstack |
| --- | --- | --- |
| Auditoria inicial / mapeamento geral | `dark-omission-architect` → em paralelo: `combat-systems-auditor` + `scene-resource-integrity` + `godot-gdscript-specialist` (leitura) | `investigation`, `blast-radius` |
| Bug de regra de combate (D6, PA, regiões, estresse, IA) | `combat-systems-auditor` → `dark-omission-architect` (se cruzar módulos) → `godot-gdscript-specialist` (correção) → `game-qa-regression` → `independent-code-reviewer` | `investigation`, `bug-fix`, `blast-radius` |
| Crash, null reference, sinal quebrado ou warning GDScript | `game-qa-regression` (repro) → `godot-gdscript-specialist` (diagnóstico e fix) → `game-qa-regression` (verificação) → `independent-code-reviewer` | `bug-fix`, `blast-radius` |
| Cena/UID quebrado, textura ausente ou erro de importação | `scene-resource-integrity` → `godot-gdscript-specialist` (se o caminho estiver em `.gd`) → `game-qa-regression` → `independent-code-reviewer` | `investigation`, `bug-fix` |
| Mudança de alto risco em `combat_manager.gd` | `dark-omission-architect` → `godot-gdscript-specialist` → `independent-code-reviewer` (revisão adversarial) → `game-qa-regression` | `multi-phase-plan`, `blast-radius`, `interrogate` |
| Retomar auditoria interrompida | `dark-omission-architect` lendo `.agents/checkpoints/DARK-OMISSION-AGENTS.md` | `session-pickup` |
| Pausar auditoria com segurança | Atualizar checkpoint em `.agents/checkpoints/` (sem commits proibidos) | `pause-safely` (adaptado à proibição de `git commit`) |

## Como Invocar no Antigravity (Situação Real do Harness)

As definições ficam em `.agents/agents/<nome>.md` (convenção de workspace documentada em `pstack/docs/harness/antigravity.md`).

> **Limitação real verificada**: na sessão atual, `invoke_subagent` lista apenas os tipos pré-registrados (`self`, `research`, `browser`, `image-generator`, `comment-sicko`, `poteto-agent`). Os arquivos em `.agents/agents/*.md` **não** aparecem automaticamente como `TypeName` nativo dentro de `invoke_subagent` até que o harness suporte/carregue agentes de workspace.

Use uma das duas formas suportadas hoje:

### Opção A — `invoke_subagent` com leitura obrigatória do arquivo do agente (recomendada para uso imediato)

- Para agentes **somente leitura** (`dark-omission-architect`, `combat-systems-auditor`, `scene-resource-integrity`, `independent-code-reviewer`):
  - Use `TypeName: "research"` (ou `TypeName: "self"` com instrução explícita de não editar arquivos se precisar rodar comandos `git diff` / PowerShell de leitura).
  - Use `Model: "pro"` para Architect, Combat Systems Auditor e Independent Code Reviewer; `Model: "flash"` para Scene & Resource Integrity.
- Para agentes que **editam ou executam comandos** (`godot-gdscript-specialist` em fix autorizado, `game-qa-regression`):
  - Use `TypeName: "self"`, `Model: "flash"` (ou `"pro"` se o problema for complexo).
- Início obrigatório do `Prompt` (seguindo `poteto-mode` e `docs/harness/antigravity.md`):
  1. `Read C:\Users\mathe\.gemini\config\plugins\pstack\skills\poteto-mode\worker.md before anything else.`
  2. `Read C:\Users\mathe\.gemini\config\plugins\pstack\skills\poteto-mode\SKILL.md in full, including its Principles section, before any work.`
  3. `Leia C:\Users\mathe\Documents\GitHub\PelequeticosClube\.agents\agents\<agente>.md na íntegra e siga todas as suas restrições.`
  4. Objetivo do usuário, escopo exato de arquivos, se está em modo leitura ou escrita autorizada, e formato de relatório esperado.

### Opção B — `define_subagent` (registro transitório durante uma conversa)

- Ler `.agents/agents/<agente>.md` e passar o conteúdo como `SystemPrompt`.
- `EnableWriteTools: false` para os 4 agentes somente leitura (`dark-omission-architect`, `combat-systems-auditor`, `scene-resource-integrity`, `independent-code-reviewer`).
- `EnableWriteTools: true` apenas para `godot-gdscript-specialist` (em modo fix autorizado) e `game-qa-regression`.
- `EnableSubagentTools: false` (exceto opcionalmente para `dark-omission-architect`, se explicitamente desejado).
- `EnableMCPTools: false` (nenhum MCP necessário para Godot local).

## Playbooks e Skills pstack Aproveitados

Verificados localmente em `C:\Users\mathe\.gemini\config\plugins\pstack\`:

- **Playbooks** (`skills/poteto-mode/playbooks/`):
  - `investigation.md` — compreensão e diagnóstico somente leitura.
  - `bug-fix.md` — reprodução, causa raiz e correção localizada.
  - `feature.md` — somente se uma nova funcionalidade for explicitamente autorizada.
  - `multi-phase-plan.md` — planos grandes em fases verificáveis.
  - `session-pickup.md` — retomada a partir de checkpoint/histórico.
  - `pause-safely.md` — encerramento seguro (nota: neste projeto, **substituir** o passo `wip:` commit por atualização de checkpoint em arquivo devido à proibição de `git commit`).
- **Skills**:
  - `blast-radius` — impacto fora do diff e prova do fato de segurança.
  - `interrogate` — revisão adversarial (com a ressalva de que `invoke_subagent` usa tiers e não garante fornecedores distintos).
  - `how` e `why` — explicar fluxo e histórico antes de alterar código.
  - `architect` — apenas quando uma correção cruzar fronteiras de função.
  - `no-comments` — limpeza apenas sobre comentários adicionados/alterados antes da revisão.
  - `unslop` — escrita direta em relatórios.
  - `tdd` — apenas para testes pequenos e isolados quando barato.

## Limitações Conhecidas

- `invoke_subagent` aceita apenas 4 tiers de `Model` (`inherit`, `flash_lite`, `flash`, `pro`), sem slugs de fornecedor nem nível de esforço explícito.
- Em painéis `interrogate` ou `arena`, não há garantia de diversidade real de fornecedores via `invoke_subagent`.
- O binário `Godot 4.8.stable.steam` está instalado localmente, mas execução gráfica interativa (cliques, renderização visual) dentro do sandbox Windows pode não ser visível; `--headless` cobre parse, carregamento e lógica isolada.
- Nenhuma operação Git mutável é permitida pelos agentes desta equipe (inclusive o passo de PR de `bug-fix.md` e o passo `wip:` commit de `pause-safely.md` devem ser ignorados).
