# Checkpoint — Equipe de Agentes Poteto (Dark Omission)

Data de criação: `2027-01-01`
Repositório: `C:\Users\mathe\Documents\GitHub\PelequeticosClube`
Projeto Godot: `ascencaozeta-pelequeta/project.godot`
Estado desta etapa: **CONCLUÍDA** (verificação final de arquivos, frontmatter e `git status` executada; somente `?? .agents/` criado, zero alterações em arquivos existentes).

## 1. Estado do Git (Somente Leitura)

- Branch atual: `main` (`## main...origin/main`)
- Último commit: `1ded998f788b6af62956251fef2ee7338a6f680c` — `Merge branch 'main' of https://github.com/Matheus-Nogueira1/PelequeticosClube` (`Tue Dec 22 01:33:13 2026 -0300`)
- Árvore antes desta etapa: limpa (nenhuma alteração preexistente rastreada ou não rastreada).
- Operações Git proibidas executadas: **nenhuma** (somente `git rev-parse`, `git branch`, `git log -1`, `git status`).

## 2. Ambiente e Projeto Verificados

- Identidade confirmada: `README.md` descreve **Dark Omission** (RPG tático em turnos, Fatec Ourinhos, 2026).
- `ascencaozeta-pelequeta/project.godot`:
  - `config_version=5`
  - `config/name="PelequeticosClube"`
  - `config/features=PackedStringArray("4.8", "Mobile")`
  - `renderer/rendering_method="mobile"`
  - `run/main_scene="uid://k8gfl42dcq0v"`
  - Autoloads: `Dialogos`, `Global`, `GrupoAtual`, `AudioManager`
  - Resolução lógica: `320 × 192` (`window/size/mode=3`, `window/stretch/mode="canvas_items"`)
- Godot local encontrado via `ascencaozeta-pelequeta/.vscode/settings.json`:
  - `C:\Program Files (x86)\Steam\steamapps\common\Godot Engine\godot.windows.opt.tools.64.exe`
  - Versão reportada nos metadados do executável: `4.8.stable.steam`
- Referências históricas confirmadas vs. pendentes:
  - **Confirmado**: resolução `320 × 192`; 5 regiões (`Torso`, `Braço Direito`, `Braço Esquerdo`, `Perna Direita`, `Perna Esquerda`); limites padrão de Estresse (`6` para `Torso`, `3` para os demais); personagens principais (`Escolhido`, `JP da Maldade`, `Mob`); sistema D6 (`dados.gd`, `rolagens-dados-d6.gd`, `click-dados-d6.gd`); `GrupoAtual.gd` (19 linhas totais); `combatente_data.gd` (688 linhas totais); `combat_manager.gd` (2.303 linhas totais; histórico mencionava ~2.294); `ui_util.gd` (41 linhas não vazias); presença de `Documentação/Oblivio2.2.pdf` e `ascencaozeta-pelequeta/docs/Oblivio2.2.pdf`.
  - **Nomes ajustados frente ao histórico**: `CombatManager` → `scripts/battle/combat_manager.gd`; `CombatenteData.gd` → `scripts/battle/data/combatente_data.gd`; `UiUtil.gd` → `scripts/ui/ui_util.gd`; `click-dado-d6.gd` → `scripts/animations/click-dados-d6.gd`.
  - **A confirmar na auditoria futura**: dimensões reais de todos os sprites (histórico: `32 × 32`); inclusão da cabeça em `Torso` na lógica real de combate; aderência de `combat_manager.gd` ao `Oblivio2.2.pdf`; ausência aparente de `addons/UniversalFade/Patterns` citado em `project.godot`; finalidade dos arquivos `.tmp` em `scenes/battle/` e `scenes/world/mapas/` e dos dois arquivos de 0 bytes `Array[CombatenteData]` e `CombatenteData` em `ascencaozeta-pelequeta/`; diferença entre a pasta raiz `Assets/` e `ascencaozeta-pelequeta/assets/`.
- Assets inventariados (contagem rápida, sem alteração):
  - `ascencaozeta-pelequeta/assets/`: 70 `.png`, 70 `.import`, 13 `.aseprite`, 1 `.tres`, 1 `.gif`.
  - `Assets/` (raiz): 52 `.png`, 35 `.import`, 17 `.aseprite`, 8 `.gif`, 2 `.tres`.

## 3. Instalação e Convenções do pstack

- Plugin global: `C:\Users\mathe\.gemini\config\plugins\pstack` (versão `0.15.51`).
- Guia de harness lido: `docs/harness/antigravity.md`.
- Guia de customizações lido: `C:\Users\mathe\.gemini\antigravity\builtin\skills\agy-customizations\SKILL.md` e `docs/rules.md`.
- Configuração global de modelos lida (NÃO modificada): `C:\Users\mathe\.agents\pstack-models.md` (`# defaults: 3`, `# budget: small (medium)`).
  - `feature, refactoring: pro`
  - `bug-fix: flash`
  - `perf-issue: flash`
  - `hillclimb: flash`
  - `judgment and prose: pro`
  - `arena runners: pro, flash`
  - `arena cross-judge pool: pro`
  - `swarm workers: flash`
  - `interrogate reviewers: pro, flash`
- Agentes nativos do pstack encontrados: `poteto-agent.md`, `comment-sicko.md`.
- Convenção adotada para o projeto: `.agents/agents/<nome>.md` com frontmatter YAML (`name`, `description`), documentação da equipe em `.agents/DARK-OMISSION-TEAM.md` e checkpoint em `.agents/checkpoints/DARK-OMISSION-AGENTS.md`.
- Nenhum arquivo global do pstack ou de outros projetos foi alterado.

## 4. Agentes Criados (Isolados no Projeto)

| Arquivo | Nome | Modo Padrão | Tier |
| --- | --- | --- | --- |
| `.agents/agents/dark-omission-architect.md` | `dark-omission-architect` | Somente leitura (coordenador) | `pro` |
| `.agents/agents/godot-gdscript-specialist.md` | `godot-gdscript-specialist` | Leitura (diagnóstico) / escrita autorizada (fix localizado) | `flash` / `pro` |
| `.agents/agents/combat-systems-auditor.md` | `combat-systems-auditor` | Somente leitura (auditoria de regras em 5 itens) | `pro` |
| `.agents/agents/scene-resource-integrity.md` | `scene-resource-integrity` | Somente leitura (sem excluir/renomear/substituir) | `flash` |
| `.agents/agents/game-qa-regression.md` | `game-qa-regression` | Execução/QA (sem editar código de produção) | `flash` |
| `.agents/agents/independent-code-reviewer.md` | `independent-code-reviewer` | Somente leitura (independente, pode reprovar) | `pro` |

Documentação complementar:
- `.agents/DARK-OMISSION-TEAM.md`

## 5. Playbooks e Skills Selecionados

- Playbooks: `investigation`, `bug-fix` (sem etapa de PR), `feature` (apenas se autorizada), `multi-phase-plan`, `session-pickup`, `pause-safely` (sem `wip:` commit).
- Skills: `blast-radius`, `interrogate`, `how`, `why`, `architect`, `no-comments`, `unslop`, `tdd`, `benchmark-checklist`.

## 6. Ferramentas Disponíveis e Limitações Identificadas

- Ferramentas da sessão: `read_file`, `write_file`, `edit_file`, `run_command` (PowerShell 5.1 em sandbox Windows), `invoke_subagent`, `define_subagent`, `send_message`, `manage_subagents`, `search_web`, `ask_question`, `schedule`.
- Limitação 1 (agentes customizados): os arquivos `.agents/agents/*.md` seguem a convenção de workspace, mas não aparecem automaticamente como `TypeName` nativo em `invoke_subagent` nesta sessão. É necessário invocá-los via `invoke_subagent` (`TypeName: "research"` ou `"self"`) passando o caminho do arquivo do agente no `Prompt`, ou registrá-los transitoriamente via `define_subagent`.
- Limitação 2 (modelos e diversidade): `invoke_subagent` aceita apenas 4 tiers (`inherit`, `flash_lite`, `flash`, `pro`), sem seleção de fornecedor específico ou nível de esforço explícito. Painéis `interrogate` não garantem fornecedores distintos.
- Limitação 3 (superfície gráfica Godot): `Godot 4.8.stable.steam` foi localizado localmente, mas o sandbox Windows restringe janelas gráficas interativas; `--headless` funciona para validação CLI, enquanto testes visuais/mouse/teclado reais podem precisar de execução externa pelo usuário.
- Limitação 4 (adaptação de playbooks ao Git): regras locais proíbem `git commit`, `git push`, `git pull`, `git merge` e `git checkout` de outra branch. Passos de PR (`bug-fix.md`) e `wip:` commit (`pause-safely.md`) não se aplicam neste modo.

## 7. Próximas Etapas Sugeridas (Não Iniciadas)

1. Iniciar a auditoria técnica somente leitura com `dark-omission-architect` coordenando:
   - `godot-gdscript-specialist` (checagem `--headless` de erros/warnings de parse e runtime em `Godot 4.8.stable.steam`).
   - `scene-resource-integrity` (auditoria de `res://`, `uid://`, case-sensitivity, `.import`, `addons/UniversalFade/Patterns`, e inventário comparativo `Assets/` vs `ascencaozeta-pelequeta/assets/`).
   - `combat-systems-auditor` (leitura de `Oblivio2.2.pdf` e comparação com `combat_manager.gd`, `combatente_data.gd`, `rolagens-dados-d6.gd`, `inimigo_ia.gd`).
2. Confirmar se os arquivos `.agents/` devem permanecer não rastreados ou ser versionados posteriormente pelo usuário.
3. Antes de qualquer correção em código, aprovar escopo mínimo com `dark-omission-architect` e reservar revisão obrigatória com `independent-code-reviewer` + validação com `game-qa-regression`.
