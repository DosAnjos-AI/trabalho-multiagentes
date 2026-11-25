# script60_recuperacao

## Papel

Dada a descricao normalizada, devolve os exemplos `.gobr` mais proximos (por significado e por regras do manual em comum) e o
recorte do manual que a regra exige. So le o BigQuery: nao escreve em disco nem na nuvem. No grafo e o no `recuperacao`
(tool, sem modelo de linguagem de geracao; paga so o embedding da consulta).

## Entrada

`recuperar(texto, regras_consulta, ctx, *, excluir_ids=frozenset(), vetor_consulta=None)`

- `texto`: a descricao normalizada (estado: `descricao_normalizada`).
- `regras_consulta`: as `regras_extraidas` do no 50 (estado: `regras_consulta`).
- `ctx`: o `Contexto`, criado uma vez por `construir_contexto(config)`.
- `excluir_ids`: tira candidatos da busca (leave-one-out do corpus nos testes).
- `vetor_consulta`: reaproveita um embedding ja pago; `None` gera o embedding (cobrado).

## Saida

Uma `Recuperacao`: `exemplos` (ate 4: `exemplo_id`, `explicacao_normalizada`, `regras_extraidas`, `sem_chave`, `gobr`),
`secoes_manual` (so o recorte), `apoio` (os tres arquivos `conceitos`, `invariantes` e `mapa`, sempre), `registro` (por que cada
exemplo entrou), `caminhos_recorte`, `empate_jaccard`, `tokens_embedding`, `custo_usd`. No grafo vira o campo `recuperacao`
(dict) e soma `custo_usd` em `custo_turno`.

### Como escolhe

1. Ramo denso: os `N1_DENSO` exemplos de maior cosseno com a consulta.
2. Ramo Jaccard: os `N2_JACCARD` de maior sobreposicao entre `regras_extraidas` (empate decidido pelo cosseno).
3. Uniao sem duplicata. O recorte do manual e a uniao das `regras_extraidas` da consulta e dos exemplos escolhidos. O manual
   inteiro nunca sai.

### Onde a busca acontece

Os exemplos NAO sao baixados: nenhum vetor de 3072 posicoes chega a memoria da aplicacao, salvo o da propria consulta. Em cada
turno o no faz duas consultas ao BigQuery, com vetor e chaves como parametro (nunca no texto da consulta):

1. `_pontuar`: para cada exemplo com `status_revisao = STATUS_BUSCA` (e fora de `excluir_ids`) devolve so `exemplo_id`,
   `cosseno` e `jaccard`. Cosseno = `1 - COSINE_DISTANCE(embedding, @vetor)` (funcao nativa do BigQuery). Jaccard = chaves em
   comum / uniao das chaves, sobre conjuntos, com dois conjuntos vazios valendo 0. A ordenacao, o corte, o desempate e a uniao
   ficam no Python, sobre essas duas colunas.
2. `_ler_exemplos`: le so os exemplos escolhidos (ate 4), sem `embedding`.

Na partida o BigQuery apenas conta as linhas aprovadas e as de vetor com tamanho errado (nada e baixado) e le os tres arquivos de
apoio. As secoes do manual sao lidas sob demanda: em cada turno o no pede so as do recorte que ainda nao leu (uma consulta no
maximo, nenhuma se todas ja estao em memoria) e guarda em memoria do processo; nada vai a disco. Equivalencia com a versao
anterior (corpus em memoria e numpy) medida em cinco entradas: mesmos exemplos, mesma ordem, diferenca de cosseno abaixo de 4e-15.

## Configuracao

`TABELA_EXEMPLOS`, `STATUS_BUSCA` (`aprovado`), `N1_DENSO` (2), `N2_JACCARD` (2), `MODELO_EMBEDDING`
(`gemini-embedding-2`), `MODELOS_EMBEDDING` (preco, hipotese), `DIMENSOES` (3072), `LOCALIZACAO_EMBEDDING` (`us`),
`ENDERECO_EMBEDDING`, `PREFIXO_EMBEDDING`, `TETO_GASTO_NO60_USD` (US$ 0,10). Tambem usa `PROJETO_GCP`, `DATASET`,
`TABELA_MANUAL` e `CARACTERES_POR_TOKEN_PESSIMISTA`. Prefixo, modelo, dimensao e endereco do embedding vem so do `config.py`; o
texto embutido e o prefixo mais a descricao, sem corte de espaco, igual ao no 90. Mudar prefixo ou modelo invalida os vetores ja
gravados.

## Servicos externos

BigQuery (tabelas `exemplos` e `manual`, so leitura) e Vertex AI `embedContent` (modelo de embedding do Google), ambos com a
credencial ADC (`google.auth.default`, escopo `cloud-platform`). Sem chave de API; na nuvem, a conta de servico
(`bigquery.jobUser`, `aiplatform.user`, leitura no dataset).

## Prompt

Nenhum. Le o corpus (`exemplos`, so linhas `aprovado`) e o manual; ate 2026-11-25 o corpus tem 193 linhas aprovadas e 9
`pendente` (estas ficam fora da busca).

## Erros

- `ErroConfig`: texto da consulta vazio.
- `ErroContexto`: arquivos de apoio ausentes ou duplicados; nenhuma linha aprovada; vetor com tamanho diferente de `DIMENSOES`;
  exemplos escolhidos nao lidos; embedding da consulta com dimensao errada.
- `ErroManual`: secao citada que nao existe no manual (nomeia a secao); o no nunca segue com secao ausente.
- `ErroTeto`: projecao do embedding acima de `TETO_GASTO_NO60_USD`.
- `RuntimeError`: `embedContent` com HTTP de erro (ate 5 tentativas, `TENTATIVAS_API`).

## Custo

Medido em 2026-11-25 (um turno): cerca de US$ 0,0000056 por chamada (so o embedding da consulta); as consultas do BigQuery nao
entram na conta do `Medidor`. Latencia de 5,6 a 7,5 s por turno nas duas medicoes do dia, por causa das duas consultas.

## Limites

Ate 4 exemplos por turno (`N1_DENSO` + `N2_JACCARD`). Sem indice vetorial: cada turno varre o corpus no BigQuery, e os bytes
processados por consulta crescem com o corpus.
