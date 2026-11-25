# script50_normalizacao

## Papel

Normaliza o texto de um turno: limpa a fala da pessoa sem mudar o conteudo e indica quais arquivos do manual a regra exige
(`regras_extraidas`), separando o que o manual nao cobre (`sem_chave`). A mesma funcao serve ao corpus (origem `sintetico`) e a
fala de um usuario (origem `usuario`); so muda quem chama. No grafo corre nos nos `normalizacao` e `normalizacao_pedido`.

## Entrada

`normalizar_turno(texto, origem, tipo_entrada, id_sessao_turno, ctx, *, id_explicacao=None)`

- `texto`: o texto do turno. No grafo: `descricao_usuario` (`normalizacao`) ou `descricao_normalizada` mais
  `Pedido de mudanca: <pedido_mudanca>` (`normalizacao_pedido`).
- `origem` e `tipo_entrada`: valores aceitos em `config.py` (`ORIGENS`, `TIPOS_ENTRADA`). No grafo: `usuario` e o `tipo_entrada`
  devolvido pelo no 30.
- `id_sessao_turno`: obrigatorio para `usuario` (`<id_sessao>-turnoN`), `None` para `sintetico`.
- `id_explicacao`: obrigatorio para `sintetico`, `None` para `usuario`.
- `ctx`: o `Contexto`, criado uma vez por `construir_contexto(config)`.

## Saida

Um `Resultado`: `ok`, `texto_normalizado`, `regras_extraidas` (`{"regras_extraidas": [caminhos do manual], "sem_chave":
[textos]}`), `metadados` (campos de `CAMPOS_METADADOS`, escritos pelo no, nunca pelo modelo), `erros` e `resposta_crua`. A
resposta crua vai sempre, inclusive quando a validacao falha, porque a chamada e paga. No grafo vira `descricao_normalizada`,
`regras_consulta`, `sem_chave`, `metadados_normalizado` e `custo_turno`.

## Configuracao

Secao do no 50 do `config.py`: `MODELO` (`gpt-6.1-terra`), `MODELOS` (precos), `TEMPERATURA` (so metadado: o modelo so aceita
1), `MAX_TOKENS_SAIDA` (16 000), `TETO_GASTO_USD` (US$ 0,10 por chamada), `TIPOS_ENTRADA`, `ORIGENS`, `SECOES_OBRIGATORIAS`,
`PREFIXO_SEM_CHAVE`, `CAMPO_REGRAS`, `CAMPO_SEM_CHAVE`, `CAMPOS_METADADOS`, `CARACTERES_POR_TOKEN_PESSIMISTA`,
`VERSAO_NORMALIZADOR` (`v4`), `VARIAVEL_CHAVE`; mais `PROJETO_GCP`, `DATASET`, `TABELA_PROMPTS` e `TABELA_MANUAL`.

## Servicos externos

OpenAI (`chat.completions`), chave da variavel `CHAVE_OPENAI` (terminal: `.env` pelo `config.py`; nuvem: Secret Manager).
BigQuery (leitura na partida, credencial ADC): tabela `prompts` e coluna `caminho` da tabela `manual`.

## Prompt

Tabela `prompts`, linha unica ativa por `tipo`. Ativos (consulta de 2026-11-25): `normalizador` = `prompt_normalizador_v3.md`;
`auxiliar_manual` = `regras_para_normalizador_v2.md` (lista as chaves validas e entra na mensagem do usuario). Zero ou mais de
uma linha ativa, ou hash gravado diferente do hash do texto, interrompe. Versoes anteriores estao gravadas e inativas.

## Erros

- `ErroConfig`: variavel da chave ausente; `tipo_entrada` ou `origem` fora dos aceitos.
- `ErroEntrada`: combinacao de `origem` com `id_explicacao`/`id_sessao_turno` errada; texto vazio.
- `ErroContexto`: linhas ativas de prompt diferentes de 1, hash que nao confere, tabela `manual` vazia ou auxiliar sem chaves.
- `ErroTeto`: projecao de custo acima de `TETO_GASTO_USD`.
- Falha de conteudo da resposta nao levanta: vem em `Resultado.erros` com `ok` falso (resposta cortada, cabecalhos fora do
  formato, chave inexistente no auxiliar, repeticao, `sem_chave` sem descricao, caminho que nao existe no manual). O no do grafo
  transforma isso em `ErroNo`.

## Custo

Medido em 2026-11-25 (turno de texto): cerca de US$ 0,0108 por chamada (`metadados.custo_usd`), o maior item do turno.

## Limites

Saida ate `MAX_TOKENS_SAIDA` (16 000 tokens); projecao de custo por chamada ate `TETO_GASTO_USD` (US$ 0,10), com
`CARACTERES_POR_TOKEN_PESSIMISTA` = 3,0. Nao escreve em disco nem no BigQuery; quem persiste e o no 90.
