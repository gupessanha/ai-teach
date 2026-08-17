# Fase 1 — Probe

Objetivo: um mapa detalhado da borda do entendimento, não uma nota. Você não está avaliando a pessoa, está localizando onde começar.

## 1. Decompor em fios

Antes da primeira pergunta, liste (para si) os fios de dependência dos quais o tópico-alvo depende. Um fio é uma linha de pré-requisitos que a lição vai efetivamente usar. Se você não vai usar, não sonde.

Exemplo, para formas diferenciais:
- dualidade em álgebra linear (funcionais lineares, base dual)
- cálculo vetorial integral (integral de linha, fluxo, divergência, rotacional)
- teoremas do tipo Stokes (Green, Stokes clássico, divergência)
- orientação e antissimetria (determinante como volume com sinal)
- a motivação física, se houver (eletromagnetismo, relatividade)

Cada fio recebe sua própria busca binária.

## 2. Busca binária em cada fio

Comece por uma pergunta de dificuldade média-alta do fio. Acertou: suba um degrau. Errou ou disse não saber: desça. Pare quando a distância entre o último acerto e o primeiro erro for de um conceito.

Uma pergunta por vez. A resposta anterior decide a próxima — perguntar em lote joga fora a informação que torna isso uma busca binária. A única exceção é abrir com uma pergunta por fio, já que os fios são independentes entre si.

Volume típico: de 8 a 25 perguntas. Contexto inicial escasso significa probe longo, e isso é esperado. Se o aprendiz já declarou domínio de algo com precisão, aceite a declaração e não sonde aquele degrau.

## 3. Escrever boas perguntas

Use `AskUserQuestion`: enunciado, até quatro alternativas, header curto com o nome do fio.

- Os distratores são os erros conceituais reais daquele ponto, não absurdos. Alternativas obviamente erradas fazem a pergunta não medir nada. No exemplo da integral de linha, "trabalho realizado" versus "trabalho realizado apenas se o campo for conservativo" separa entendimentos de verdade.
- Teste aplicação, não vocabulário. "O que a divergência mede num ponto" mede mais que "o que significa a palavra divergência".
- Inclua sempre uma saída honesta ("Não sei"). Chute polui o mapa, e o custo de um falso positivo é ensinar a partir de um degrau que a pessoa não tem.
- Uma ideia por pergunta. Se acertar exige duas coisas, um erro não te diz qual delas faltou.
- Nada de pegadinha. Você quer o estado de conhecimento, não a atenção a detalhe de enunciado.

## 4. Silêncio durante o probe

Não diga se está certo. Não explique a resposta. Não diga "quase". Não ensine nada.

Duas razões: correções durante o probe contaminam as medidas seguintes, e o aprendiz responde de forma mais honesta quando não está sendo avaliado a cada passo. Registre e siga.

Se o aprendiz perguntar diretamente como se saiu, responda de forma neutra ao final do probe, junto com o mapa.

## 5. Encerrar

Critério de parada: para cada fio, você consegue nomear o último conceito dominado e o primeiro não dominado.

Escreva no log a seção de mapa, fio a fio, com as três categorias: sólido / parcial / ausente. Onde a resposta foi parcial, registre exatamente qual componente faltou — é isso que a Fase 2 vai usar para cortar nós.

Sinalize também os aproveitamentos: conceitos que a pessoa já tem e que servirão de âncora para o novo material. Uma explicação que se prende em algo já sólido custa menos que uma que constrói do zero.
