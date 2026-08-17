# Instalação

## Estrutura

```
teach/
├── SKILL.md              núcleo: princípios e as três fases
├── config.md             vault, perfil do aprendiz, ajustes  ← edite primeiro
├── references/
│   ├── style.md          proibições de LLM-ismo             ← o coração
│   ├── probe.md          busca binária pela borda
│   ├── plan.md           grafo de dependências
│   ├── teaching.md       um passo por vez                   ← sua filosofia vive aqui
│   └── log.md            formato do markdown no Obsidian
├── agents/
│   ├── fact-checker.md   verificação
│   └── visualizer.md     SVG com verificação visual
└── commands/
    └── teach.md          slash command /teach
```

Os subagents são copiados duas vezes de propósito. O Claude Code só registra subagents que estão em `~/.claude/agents/`; as cópias dentro de `teach/agents/` existem para o repositório ficar autocontido e para a skill poder referenciar os prompts.

## macOS / Linux

```bash
# 1. skill (pessoal; use .claude/skills/ para escopo de projeto)
mkdir -p ~/.claude/skills
cp -r teach ~/.claude/skills/

# 2. subagents — precisam ficar em agents/, não dentro da skill
mkdir -p ~/.claude/agents
cp teach/agents/fact-checker.md ~/.claude/agents/teach-fact-checker.md
cp teach/agents/visualizer.md   ~/.claude/agents/teach-visualizer.md

# 3. slash command
mkdir -p ~/.claude/commands
cp teach/commands/teach.md ~/.claude/commands/teach.md

# 4. rasterizador para o visualizer verificar as figuras
brew install librsvg              # macOS
# sudo apt install librsvg2-bin   # Debian/Ubuntu
```

## Windows (PowerShell)

```powershell
# 1. skill
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills" | Out-Null
Copy-Item -Recurse -Force teach "$env:USERPROFILE\.claude\skills\"

# 2. subagents
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\agents" | Out-Null
Copy-Item teach\agents\fact-checker.md "$env:USERPROFILE\.claude\agents\teach-fact-checker.md"
Copy-Item teach\agents\visualizer.md   "$env:USERPROFILE\.claude\agents\teach-visualizer.md"

# 3. slash command
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\commands" | Out-Null
Copy-Item teach\commands\teach.md "$env:USERPROFILE\.claude\commands\teach.md"
```

Não existe `rsvg-convert` no Windows sem instalar algo. O `visualizer` cai para Chrome ou Chromium headless, que já costuma estar na máquina — sem passo 4. Duas armadilhas ficam documentadas dentro de `agents/visualizer.md`: o Chrome exige caminhos absolutos em formato `C:\...`, e o `convert` do PATH do Windows é a ferramenta de disco do sistema, não o ImageMagick.

## Configurar

Edite `~/.claude/skills/teach/config.md`:

- `VAULT` com o caminho do seu vault do Obsidian. Sem isso a skill pergunta uma vez e cria o arquivo.
- `VERIFICAÇÃO` e `VISUAIS` vêm com alternativas separadas por `|`. Escolha uma de cada e apague o resto.
- A seção `Aprendiz` pode ficar em branco. O que estiver preenchido ali o probe não sonda, então preenchê-la encurta toda sessão futura.

## Uso

```
/teach formas diferenciais
```

ou simplesmente "quero uma introdução sólida a formas diferenciais" — a description dispara sozinha.

## Diferenças em relação ao sistema original

O sistema original é o de [How I Use AI to Learn Things](https://youtu.be/kzcI5F4tGiU), de [Eero Alvar](https://www.youtube.com/@EeroAlvar). O que muda aqui é o encanamento, não o método.

| Original (harness PI) | Aqui |
|---|---|
| extensão de quiz | tool `AskUserQuestion` nativo |
| extensão MD-log | `Write`/`Edit` direto no vault |
| sub-agentes do PI | subagents em `~/.claude/agents/` |
| estilo não configurado | `references/style.md` |

O `AskUserQuestion` aceita no máximo quatro alternativas por pergunta e permite resposta livre, o que cobre o "não sei". Se ele não estiver disponível na sua sessão, as perguntas viram texto numerado sem outra mudança no protocolo.

## Ajustando

`references/teaching.md` é o arquivo para editar. Ele controla as duas coisas que importam de verdade: o arco do caminho e os passos individuais ao longo dele. O resto é encanamento.

Se o modelo voltar a soar como IA, o problema é quase sempre que `style.md` saiu do contexto numa sessão longa. Adicione ao final de `SKILL.md` uma instrução de reler o arquivo a cada N passos, ou mova as cinco proibições que mais te incomodam para dentro do próprio `SKILL.md`.
