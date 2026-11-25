# script10_orquestracao

## Papel

Monta o grafo do agente (LangGraph) a partir do mapa declarativo `orquestracao.py` (raiz) e traz as funcoes dos nos, que
adaptam os nos 30, 50, 60, 80 e 90 ao estado do grafo. O mapa (estado, agentes, tools, nos, arestas) nao vive aqui: para
mudar uma ligacao, edite `orquestracao.py`. Nao escreve em disco; no BigQuery so o no 90 escreve.

## Entrada

`construir_grafo(config, orquestracao, medidor, contextos=None)`: valida o mapa, le o contexto de cada no uma vez no
BigQuery (ou usa `contextos`, vindos de `construir_contextos(config, orquestracao)`, para a interface reaproveitar a leitura
entre sessoes) e compila o grafo com memoria em processo (`MEMORIA = "em_memoria"`). O `medidor` (script20) nao tem valor
padrao: sem ele nao ha teto. Cada no le do estado os campos que o seu modulo precisa (tabela abaixo).

## Saida

Grafo compilado. Forma conferida em 2026-11-25: 7 nos (`entrada`, `normalizacao`, `normalizacao_pedido`, `recuperacao`,
`geracao`, `geracao_reexecucao`, `persistencia`) e 12 arestas, tres delas condicionais na origem (`START`, `entrada`,
`recuperacao`):

| Origem | Campo olhado | Destinos |
|---|---|---|
| `START` | `aprovacao` | vazio: `entrada`; preenchido: `persistencia` |
| `entrada` | `status_entrada`, depois `pedido_mudanca` | `incompleto` ou `fora_de_escopo`: `END`; senao vazio: `normalizacao`, preenchido: `normalizacao_pedido` |
| `recuperacao` | `pedido_mudanca` | vazio: `geracao`; preenchido: `geracao_reexecucao` |

Fixas: `normalizacao` e `normalizacao_pedido` vao a `recuperacao`; `geracao`, `geracao_reexecucao` e `persistencia` vao a `END`.

Campos do estado que cada no devolve:

| No do grafo | Funcao | Campos devolvidos |
|---|---|---|
| `entrada` (30) | `classificar_entrada_turno` | `tipo_entrada`, `descricao_usuario` (primeiro turno) ou `pedido_mudanca` (mudanca), `status_entrada` (`aprovado`, `incompleto`, `fora_de_escopo`), `faltantes`, `custo_turno` (recomeca do zero) |
| `normalizacao`, `normalizacao_pedido` (50) | `normalizar_descricao`, `normalizar_descricao_com_pedido` | `descricao_normalizada`, `regras_consulta`, `sem_chave`, `metadados_normalizado`, `custo_turno` |
| `recuperacao` (60) | `recuperar_exemplos` | `recuperacao` (dict), `custo_turno` |
| `geracao`, `geracao_reexecucao` (80) | `gerar_primeira`, `gerar_reexecucao` | `gobr_atual`, `metadados_geracao`, `historico` (um registro por turno), `custo_turno` |
| `persistencia` (90) | `persistir_regra` | `exemplo_gravado`, `aprovacao` (esvaziada), `custo_turno` (so o embedding; recomeca do zero) |

`entrada_bruta` fica no estado so como registro. O campo `sem_chave` leva ao usuario o que o manual nao cobriu: o
`agente.py` e o `app.py` o mostram como ressalva depois da regra, e a ressalva nunca entra no `.gobr`.

## Configuracao

Nenhuma chave propria. Usa `config.py` apenas por meio dos modulos dos nos. `ARQ_ORQUESTRACAO = "orquestracao.py"` nomeia o
arquivo do mapa nas mensagens de erro. `FUNCOES_QUE_ZERAM_CUSTO` (`classificar_entrada_turno`, `persistir_regra`) diz ao
medidor quais nos recomecam `custo_turno`.

## Servicos externos

Nenhum direto. Cada contexto de no abre os seus (BigQuery, OpenAI, Vertex AI, Speech-to-Text); ver o readme de cada no.

## Prompt

Nenhum. Os prompts sao lidos pelos nos 30, 50 e 80.

## Erros

- `ErroOrquestracao`: mapa invalido (campo, no ou destino fora dos aceitos), com o valor recebido e o arquivo `orquestracao.py`.
- `ErroNo`: no 50 ou 80 devolveu falha (`ok` falso); `normalizacao_pedido` sem `gobr_atual`; `persistencia` sem `gobr_atual`.
- `ErroTeto` do `Medidor` (script20) sobe pelo grafo quando o acumulado da sessao atinge o teto.

## Custo

O construtor nao chama servico pago. O custo do turno e a soma dos nos (ver readmes deles) e vem em `custo_turno`.

## Limites

Memoria do grafo em processo: a conversa some quando o processo termina. Um `thread_id` por conversa (`agente.py`:
argumento, padrao `conversa1`; `app.py`: `web-<8 hex>`). A partida (leitura do contexto dos nos) leva cerca de 8 s na nuvem.

## Portas de entrada

- `agente.py` (terminal): `.venv/bin/python -B agente.py [id_da_conversa]`. A primeira linha e a descricao da regra ou o
  caminho de um arquivo (`.png`, `.pdf`, `.wav`; um arquivo por linha, `misto` nao e montado aqui; e o unico lugar onde audio entra por arquivo `.wav`). Depois de cada regra gerada
  pergunta `Aprovar a regra? (sim/nao)`; sim chama o grafo com `aprovacao` preenchida e imprime o `exemplo_id` e o status
  `pendente`; nao imprime `PERGUNTA_MUDANCA` e a linha seguinte e um pedido de mudanca, no mesmo `thread_id`. Entrada
  `incompleto`: pergunta uma frase por token faltante (`PERGUNTAS_FALTANTES`, em `config.py`), soma a resposta ao texto anterior
  e chama o grafo de novo, sem limite de voltas. `fora_de_escopo`: mensagem padrao e a conversa continua. Linha vazia encerra.
- `app.py` (navegador): `.venv/bin/python -B -m streamlit run app.py`; mesmo grafo, um `Medidor` por sessao.
