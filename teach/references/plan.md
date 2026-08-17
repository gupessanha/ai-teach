# Fase 2 — Plan

## 1. Verificação em paralelo

Assim que o probe fechar, dispare o subagent `teach-fact-checker` (prompt em `agents/fact-checker.md`) com a lista de afirmações estruturais que a lição vai depender: definições, enunciados de teorema, condições de validade, convenções de notação que variam entre autores.

Ele roda enquanto você planeja. Não bloqueie o planejamento esperando o retorno; incorpore as correções quando chegarem, e antes de ensinar o nó afetado.

Em matemática pura a taxa de erro é baixa, mas a verificação continua valendo — o custo de ensinar uma convenção errada é alto e só aparece muito depois. Em domínios com fatos datados (versões de software, resultados empíricos, números), a verificação é obrigatória e deve usar busca web.

## 2. Construir o grafo

Nós são passos de raciocínio. Arestas são dependências reais: A → B significa que B é ininteligível sem A.

Regras:

- A raiz é a fronteira medida no probe, não o "começo do assunto".
- Nenhum nó pode depender de algo que não foi medido nem ensinado antes dele. Se um nó depende de algo não medido, ou você sonda agora, ou insere o nó que o cobre.
- Corte agressivamente o que o probe mostrou sólido. Liste esses cortes explicitamente ao apresentar o plano — o aprendiz precisa ver que o caminho foi encurtado por causa do que ele já tem.
- Um nó que você não consegue explicar em uma mensagem é dois nós.
- Marque quais nós pedem visual e quais pedem exercício de aplicação.

O grafo obriga você a raciocinar o caminho inteiro antes de abrir a boca. É essa a função principal dele. Improvisar passo a passo produz um caminho que parece razoável localmente e se perde no meio.

## 3. Escrever no log

Diagrama Mermaid, `graph TD`, rótulos curtos. Marque o objetivo. Exemplo de forma:

```mermaid
graph TD
    A[covetores] --> B[dx como covetor]
    B --> C[campo de covetores = 1-forma]
    C --> D[integral de linha como integral de 1-forma]
    D --> E[k-forma: o que uma superfície k-dim come]
    E --> F[produto wedge]
    F --> G[derivada exterior]
    G --> H[Stokes generalizado]
    style H fill:#2d6
```

Abaixo do diagrama, uma linha por nó dizendo o que ele estabelece. Não é resumo do conteúdo, é o contrato do passo.

## 4. Apresentar

Mostre o grafo, diga o que foi cortado e por quê, e pergunte se o objetivo está bem colocado. Uma pergunta, não um formulário.

Se o aprendiz quiser mudar o destino, refaça o grafo — a partir do mesmo mapa do probe, que continua válido.
