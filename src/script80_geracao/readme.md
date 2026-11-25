# script80_geracao

## Papel

Escreve o `.gobr` a partir da descricao normalizada, dos exemplos e do recorte do manual; na reexecucao reescreve a regra
anterior com o pedido de mudanca. Nao confere, nao corrige e nao escreve em disco nem no BigQuery: devolve um objeto. No grafo
corre nos nos `geracao` e `geracao_reexecucao`.

## Entrada

`gerar_gobr(descricao, exemplos, secoes_manual, apoio, ctx)`: os tres ultimos vem da `Recuperacao` do no 60 (estado:
`descricao_normalizada` e `recuperacao`). `ctx` e o `Contexto`, criado uma vez por `construir_contexto(config)`.

Reexecucao: `gerar_gobr(..., ctx, gobr_anterior=..., pedido=...)` (os dois juntos; estado: `gobr_atual` e `pedido_mudanca`). O
prompt ganha o adendo da linha ativa de `prompts` com `tipo` `adendo_reexecucao_gobr`, a mensagem leva o `.gobr` anterior e o
pedido, e `id_prompt`/`hash_prompt` dos metadados passam a descrever o conjunto enviado.

## Saida

Um `Resultado`: `ok`, `texto_gobr` (a resposta do modelo, sem tratamento; `None` se cortada ou se a API falhou), `metadados`
(`modelo`, `tokens_entrada`, `tokens_saida`, `custo_usd`, `tempo_segundos`, `id_prompt`, `hash_prompt`, `timestamp`), `erros` e
`resposta_crua`. No grafo vira `gobr_atual`, `metadados_geracao`, um registro em `historico` e soma em `custo_turno`.

## Configuracao

| Parametro | Papel |
|---|---|
| `MODELO_NO80` | Modelo da geracao. Padrao: `gpt-6-luna` (US$ 0,10 entrada e US$ 0,50 saida por 1M) |
| `MODELOS_NO80` | Lista fechada aceita: `gpt-6-luna`, `gpt-6.1-terra`, `gpt-6.1-sol`. Precos vem de `MODELOS` |
| `TIPO_PROMPT_NO80` | Tipo do prompt na tabela `prompts` (`geracao_gobr`) |
| `TIPO_ADENDO_NO80` | Tipo do adendo da reexecucao (`adendo_reexecucao_gobr`) |
| `TETO_GASTO_NO80_USD` | Teto de gasto da execucao (US$ 0,50), com projecao antes de cada chamada |
| `MAX_TOKENS_SAIDA` | Limite de saida por chamada (16 000) |

Tambem usa `CARACTERES_POR_TOKEN_PESSIMISTA`, `VARIAVEL_CHAVE`, `PROJETO_GCP`, `DATASET` e `TABELA_PROMPTS`.

## Servicos externos

OpenAI (`chat.completions`), chave da variavel `CHAVE_OPENAI` (terminal: `.env` pelo `config.py`; nuvem: Secret Manager).
BigQuery, so leitura dos dois prompts na partida (ADC).

## Prompt

Tabela `prompts`, linha unica ativa por `tipo`; o hash gravado precisa regerar do texto, senao o no interrompe. Ativos
(consulta de 2026-11-25): `geracao_gobr` = `prompt_geracao_gobr_v2c.md`; `adendo_reexecucao_gobr` =
`prompt_adendo_reexecucao_gobr_v1.md`. A v3 e a v1 do `geracao_gobr` estao gravadas e inativas. Trocar o prompt e trocar a
linha ativa no banco, nao editar arquivo.

## Erros

- `ErroConfig`: variavel da chave ausente; `MODELO_NO80` fora de `MODELOS_NO80`; descricao vazia; reexecucao sem `gobr_anterior`
  ou sem `pedido`.
- `ErroContexto`: linhas ativas de prompt diferentes de 1 ou hash que nao confere.
- `ErroTeto`: projecao acima de `TETO_GASTO_NO80_USD`.
- Falha da API ou resposta cortada nao levanta: vem em `Resultado.erros`, com `ok` falso e `texto_gobr=None`; o no do grafo
  transforma isso em `ErroNo`.

## Custo

Medido em 2026-11-25 (turno de texto): cerca de US$ 0,0018 por chamada (`metadados.custo_usd`, `gpt-6-luna`). O CLAUDE.md
registra a media de cerca de US$ 0,0022 por regra na bateria de 10 regras reservadas.

## Limites

Saida ate `MAX_TOKENS_SAIDA` (16 000); teto por execucao de US$ 0,50. Os modelos da geracao 6 so aceitam a temperatura padrao
(1), por isso o no nao envia o parametro. Modelos de raciocinio gastam parte do limite pensando; resposta cortada vem em `erros`.
