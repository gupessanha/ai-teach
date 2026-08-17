# teach

Skill de Claude Code para ensino um-para-um. Mede onde o seu entendimento termina de fato, planeja um caminho dali até o tópico que você quer, e o percorre um passo de raciocínio por mensagem — escrevendo a sessão inteira no seu vault do Obsidian enquanto anda.

[Read in English](README.md)

## A ideia

Pedir uma explicação a um modelo devolve uma explicação dirigida a ninguém em particular. Ela repete o que você já sabe, pula exatamente o passo que faltava, e soa como toda outra saída de modelo — o que torna difícil separar uma afirmação sólida de uma afirmação fluente.

A skill ataca as três coisas. Mede antes de ensinar, anda um passo por vez, e carrega uma lista explícita dos tiques que fazem prosa de modelo ser difícil de confiar.

## Os dois princípios

**O ensino ótimo depende inteiramente do entendimento atual desta pessoa.** O caminho ideal minimiza tanto ensinar o que ela já sabe quanto ensinar o que ela ainda não consegue absorver. Ele opera exatamente na borda do entendimento dela — e você não sabe onde está essa borda até medir.

**Todo o esforço cognitivo do aprendiz vai para o material.** Não menos dificuldade, e sim dificuldade concentrada. Planejar, achar fontes, verificar fatos, decidir a ordem dos tópicos: o sistema absorve tudo isso silenciosamente. Se o aprendiz está pensando em logística, o sistema falhou.

## As três fases

**Probe.** Decompor o tópico-alvo nos fios de dependência que a lição vai efetivamente usar, e fazer busca binária pela borda em cada fio, com perguntas de múltipla escolha. Não ensinar durante o probe, não comentar as respostas, uma pergunta por vez — corrigir no meio contamina todas as medidas seguintes. Tipicamente de 8 a 25 perguntas. Termina quando, para cada fio, dá para nomear o último conceito dominado e o primeiro não dominado.

**Plan.** Construir o grafo de dependências do ponto medido até o objetivo: nós são passos de raciocínio, arestas são dependências reais. Vai para o log como diagrama Mermaid. O grafo não é enfeite — é o que obriga a raciocinar o caminho inteiro antes da primeira palavra, em vez de improvisar passo a passo. Um subagent `teach-fact-checker` verifica definições, hipóteses de teorema e convenções de notação em paralelo, enquanto o plano é montado.

**Teach.** Um passo de raciocínio por mensagem: exatamente um objeto novo, ou exatamente uma afirmação nova sobre um objeto já introduzido. Quiz a cada um a três passos, testando aplicação em vez de recall. Resposta errada não é motivo para repetir a mesma explicação mais devagar — dispara uma pergunta diagnóstica para achar qual sub-passo quebrou, e depois outro caminho pelo grafo. Errar duas vezes no mesmo nó por dois caminhos diferentes significa que o grafo está errado e existe uma dependência abaixo dele que nunca foi medida.

## O que tem aqui

```
teach/
├── SKILL.md              núcleo: princípios e as três fases
├── config.md             vault, perfil do aprendiz, ajustes   <- edite primeiro
├── references/
│   ├── style.md          proibições de LLM-ismo               <- o coração
│   ├── probe.md          busca binária pela borda
│   ├── plan.md           grafo de dependências
│   ├── teaching.md       um passo por vez                     <- a opinião
│   └── log.md            formato do markdown no Obsidian
├── agents/
│   ├── fact-checker.md   verificação, sem pedagogia
│   └── visualizer.md     SVG que se renderiza e se confere
└── commands/
    └── teach.md          o slash command /teach
```

`style.md` é o arquivo que faz diferença na prática. Ele proíbe dezoito construções específicas — contraste por negação, elogio reflexo, anunciar importância em vez de entregá-la, adjetivo de hype, minimizar dificuldade com "é só" ou "basicamente" — cada uma com o que fazer no lugar. Fecha com o teste que importa: esta mensagem seria idêntica para qualquer outro aprendiz? Se sim, o probe foi desperdiçado.

`visualizer.md` merece atenção por outro motivo. Escrever SVG às cegas produz eixos trocados e rótulos sobrepostos com frequência alta o bastante para o subagent rasterizar a própria figura, olhar o PNG, e corrigir antes de devolver.

## Instalação

Veja [INSTALL.md](INSTALL.md) para macOS, Linux e Windows.

Versão curta: copie `teach/` para `~/.claude/skills/`, copie os dois arquivos de agent para `~/.claude/agents/` com os nomes `teach-fact-checker.md` e `teach-visualizer.md`, copie o slash command para `~/.claude/commands/`, e ponha o caminho do seu vault em `config.md`.

## Requisitos

- Claude Code, com o tool `AskUserQuestion` disponível. Sem ele, os quizzes viram texto numerado e nada mais no protocolo muda.
- Um vault do Obsidian, ou qualquer pasta onde markdown com LaTeX seja renderizado. O log é escrito ao vivo durante a sessão, não no fim.
- Um rasterizador de SVG, só se você quiser as figuras verificadas: `rsvg-convert`, Inkscape ou CairoSVG. Chrome headless serve de alternativa e não precisa instalar nada.

## Uso

```
/teach formas diferenciais
```

Ou simplesmente diga que quer uma introdução sólida a alguma coisa. A description dispara sozinha.

Para retomar, peça para continuar: a skill lê o log mais recente do tópico, faz um probe curto de retenção nos nós já cobertos, e volta de onde parou. Nó que falhou na retenção é reensinado antes de avançar.

## Ajustando

`references/teaching.md` é o arquivo para editar. Ele guarda a pedagogia — ritmo, política de quiz, o que fazer com resposta errada, quando uma figura se justifica. O resto é encanamento.

Se o modelo voltar a soar como modelo, quase sempre é `style.md` que saiu do contexto numa sessão longa. Adicione ao final de `SKILL.md` uma instrução de reler o arquivo a cada N passos, ou mova para dentro do próprio `SKILL.md` as cinco proibições que mais te incomodam.

## Créditos

O sistema de ensino que esta skill implementa vem de [**How I Use AI to Learn Things**](https://youtu.be/kzcI5F4tGiU), de [Eero Alvar](https://www.youtube.com/@EeroAlvar) — os dois princípios, a divisão probe/plan/teach e a regra de um passo por mensagem são todos dele. Este repositório é um porte daquele sistema para o Claude Code; a [seção de diferenças](INSTALL.md#diferenças-em-relação-ao-sistema-original) no INSTALL.md lista o que mudou no caminho.

## Licença

[MIT](LICENSE).
