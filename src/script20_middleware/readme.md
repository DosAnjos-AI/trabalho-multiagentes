# script20_middleware

## Papel

Contador unico da sessao: latencia por no, custo acumulado e parada dura no teto. Nao e no do grafo, nao tem aresta e nenhum
no o conhece: o construtor (`script10_orquestracao.construir_grafo`) embrulha a funcao de cada no com `Medidor.embrulhar`.
E rede de protecao contra laco, nao controle fino.

## Entrada

`Medidor(teto_usd)`. `embrulhar(nome, funcao, zera_custo)` recebe a funcao do no. A funcao embrulhada le `custo_turno` do
estado de entrada e do estado devolvido.

## Saida

- Antes de cada no: se `acumulado >= teto`, levanta `ErroTeto` dizendo acumulado, teto e o no bloqueado; o no nao roda.
- Depois de cada no: soma a latencia (segundos, tres casas, em `latencias_turno`), conta a chamada (`chamadas`) e soma ao
  `acumulado` o `custo_turno` devolvido. O medidor nao calcula custo. Nos que recomecam `custo_turno` do zero (entrada e
  persistencia, `FUNCOES_QUE_ZERAM_CUSTO` no script10) entram sem descontar o valor do turno anterior.
- `fechar_turno()` devolve as latencias do turno e as zera.

## Configuracao

`TETO_SESSAO_USD` (`config.py`): US$ 0,60 = 5 x US$ 0,0147 (media medida por turno) x 8 turnos, arredondado para cima.
Conta modelo de linguagem, embedding e fala; BigQuery nao conta. No `agente.py` o teto e esse valor; na interface do
navegador e o valor inicial do campo da barra lateral, que a pessoa pode mudar so para a propria sessao (vale a partir da
proxima chamada de no; `app.py` altera `medidor.teto`, nao o `config.py`).

## Servicos externos

Nenhum.

## Prompt

Nenhum.

## Erros

`ErroTeto` (`RuntimeError`): acumulado maior ou igual ao teto. O `agente.py` imprime a mensagem e encerra a sessao; o
`app.py` bloqueia a entrada e libera de novo se a pessoa subir o teto acima do acumulado.

## Custo

Nenhum; so soma o custo que os nos ja devolveram.

## Limites

O acumulado vale enquanto o processo (terminal) ou a sessao do navegador viver; nova execucao do `agente.py` zera o
contador. Sem aviso antes do teto. O teto e conferido antes do no, entao o ultimo no pode ultrapassar o valor em um turno.
Nada e escrito em disco.
