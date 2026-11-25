# script90_persistencia

## Papel

Grava na tabela `exemplos` (BigQuery) a regra que a pessoa aprovou no chat. E a unica operacao de escrita do projeto no
BigQuery: um `INSERT` por parametro de consulta, uma linha por aprovacao. A linha entra como `pendente`: so vira exemplo de
recuperacao depois da revisao do Mestre. No grafo e o no `persistencia`, alcancado direto do `START` quando `aprovacao` vem
preenchida.

## Entrada

`gravar_regra(id_sessao_turno, entrada, explicacao, regras, sem_chave, gobr, meta_normalizado, meta_geracao, ctx)`. No grafo,
`persistir_regra` le do estado `id_sessao`, `historico` (turno da ultima geracao e as entradas da pessoa), `descricao_normalizada`,
`regras_consulta`, `sem_chave`, `gobr_atual`, `metadados_normalizado` e `metadados_geracao`.

## Saida

Uma `Gravacao`: `exemplo_id`, `gravada` (falso se a linha ja existia), `custo_usd` (so o embedding) e `tokens_embedding`. No
grafo devolve `exemplo_gravado`, `aprovacao` esvaziada (para a proxima conversa nao regravar) e `custo_turno`.

### O que entra na linha

| Coluna | Valor |
|---|---|
| `origem`, `status_revisao` | `ORIGEM_GRAVACAO` (`usuario`) e `STATUS_GRAVACAO` (`pendente`), de `config.py` |
| `exemplo_id`, `regra_id`, `id_sessao_turno` | `usuario:<conversa>-turnoN`, `<conversa>-turnoN`, `<conversa>-turnoN` (N = turno da ultima geracao) |
| `entrada` | a descricao da pessoa mais os pedidos de mudanca ate esta regra |
| `explicacao_normalizada`, `regras_extraidas`, `sem_chave` | saida do no 50 |
| `gobr`, `hash_gobr` | arquivo aprovado e SHA-256 do texto, sem corte de espaco |
| `embedding`, `embedding_modelo`, `hash_texto_embedding` | vetor cru de `PREFIXO_EMBEDDING` + descricao (mesmo caminho do corpus) e SHA-256 desse texto |
| `metadados_normalizado`, `metadados_geracao` | o que os nos 50 e 80 devolveram na execucao |

Regra de metadado: so valor real da execucao. `metadados_geracao.fornecedor` e `.temperatura` ficam NULL (o no 80 nao devolve
esses dois valores) e `metadados_normalizado.id_explicacao` fica NULL para origem `usuario` (so o corpus tem arquivo de
explicacao). Nada e preenchido com valor plausivel.

## Configuracao

`TABELA_GRAVACAO` (igual a `TABELA_EXEMPLOS`), `ORIGEM_GRAVACAO`, `STATUS_GRAVACAO`, `TETO_GASTO_NO90_USD` (US$ 0,10). Embedding:
`PREFIXO_EMBEDDING`, `MODELO_EMBEDDING`, `MODELOS_EMBEDDING`, `DIMENSOES`, `ENDERECO_EMBEDDING`, `LOCALIZACAO_EMBEDDING`, as mesmas
chaves do no 60; o texto embutido e o prefixo mais a descricao, sem corte de espaco. Mudar prefixo ou modelo invalida os vetores
ja gravados. Tambem usa `PROJETO_GCP`, `DATASET` e `CARACTERES_POR_TOKEN_PESSIMISTA`.

## Servicos externos

BigQuery (conferencia do `exemplo_id` e `INSERT`) e Vertex AI `embedContent`, ambos com a credencial ADC. Na nuvem, a conta de
servico tem leitura e escrita so no dataset `govendas_gobr`.

## Prompt

Nenhum.

## Erros

- `ErroConfig`: `id_sessao_turno`, `entrada`, `explicacao` ou `gobr` vazio.
- `ErroTeto`: projecao do embedding acima de `TETO_GASTO_NO90_USD`.
- `ErroGravacao`: embedding com dimensao errada ou `INSERT` que nao afetou exatamente 1 linha.
- `KeyError`: metadado ausente nos dicts dos nos 50 e 80. `RuntimeError`: `embedContent` com HTTP de erro (ate 5 tentativas).
- Falha do BigQuery sobe com a mensagem dele; o `INSERT` e um comando so, entao nada fica gravado pela metade.

## Custo

So o embedding da descricao, da mesma ordem do embedding do no 60 (US$ 0,0000056 medido em 2026-11-25 para uma consulta). O custo
do no 90 nao foi medido nesta sessao, porque aprovar grava no BigQuery e esta rodada nao autorizava escrita.

## Limites

Aprovar o mesmo turno duas vezes nao grava duas linhas: o `exemplo_id` e conferido antes, sem chamar o embedding. Nenhum `UPDATE`
nem `DELETE`: as 193 linhas do corpus sao congeladas. A recuperacao filtra `status_revisao = 'aprovado'` (`STATUS_BUSCA`).
