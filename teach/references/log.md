# Log da sessão

Substitui a extensão de MD-log do sistema original. O aprendiz lê o LaTeX renderizado no Obsidian; você escreve lá em tempo real.

## Onde

`{{VAULT}}/{{PASTA}}/AAAA-MM-DD-topico.md`, com os valores vindos de `config.md`.
Anexos em `{{VAULT}}/{{PASTA}}/attachments/`.

## Quando escrever

Ao vivo, não no fim. Use `Write` para criar o arquivo logo após o probe e `Edit` para acrescentar cada bloco conforme a sessão anda. O aprendiz tem o arquivo aberto ao lado; um log que aparece só no encerramento não serve para nada durante a aula.

Escreva o bloco do passo **antes** de enviar a mensagem do passo, para o que ele lê no Obsidian e o que aparece no terminal estarem em sincronia.

## Estrutura

```markdown
---
tags: [aprendizado, {{topico-slug}}]
data: AAAA-MM-DD
status: em-andamento
---

# {{Tópico}}

**Objetivo:** {{o que se quer entender ao final}}

## Mapa de entendimento

### {{fio 1}}
- Sólido: ...
- Parcial: ... (faltou especificamente: ...)
- Ausente: ...

### {{fio 2}}
...

**Aproveitamentos:** conceitos já sólidos que serão usados como âncora.
**Cortado do plano:** nós removidos por domínio já demonstrado.

## Plano

```mermaid
graph TD
...
```

| Nó | Estabelece | Status |
|----|-----------|--------|
| 1  | ...       | ✓ / — |

## Sessão

### 1. {{título do nó}}

{{o conteúdo do passo, com LaTeX}}

![[nome-do-arquivo.svg]]

**Quiz.** {{pergunta}} → resposta: {{dada}} ({{certa/errada}})
{{se errada: o sub-passo que falhou e o caminho alternativo usado}}

### 2. ...

## Pendências

- Resultados aceitos de face, a demonstrar depois
- Lacunas encontradas no meio do caminho
- Onde a sessão parou
```

## Convenções

- LaTeX inline com `$...$`, display com `$$...$$`. O Obsidian renderiza ambos.
- Imagens embedadas com `![[arquivo.svg]]`, sintaxe de wikilink do Obsidian, não markdown padrão.
- Um arquivo por sessão. Sessões do mesmo tópico se ligam por `[[link]]` no topo.
- `status: concluido` no frontmatter quando o objetivo do grafo for alcançado.
