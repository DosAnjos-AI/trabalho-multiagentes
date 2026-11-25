# Agente de regras GOBR (goVendas)

## O que é

Agente conversacional que escreve regras na linguagem **GOBR** do goVendas (arquivos `.gobr`) a partir da descrição de
negócio feita por uma pessoa, por texto, imagem `.png`, documento `.pdf`, áudio (gravado no microfone no navegador, ou arquivo `.wav` no terminal) ou um arquivo mais texto. GOBR é a
linguagem em que o goVendas declara regras de atendimento comercial: monta carteira, define quem atende, dispara
alerta ou marca tag. O manual do fornecedor está em `docs/govendas-rules.pdf`. A pessoa conversa, vê a regra
gerada, pede mudanças e aprova; a regra aprovada é gravada como exemplo **pendente** de revisão. 🧩

Duas portas de entrada, o mesmo grafo: `agente.py` (terminal) e `app.py` (navegador, Streamlit).

## O fluxo

Mapa único em `orquestracao.py` (7 nós, 12 arestas compiladas; `START` e `END` são os extremos):

```
primeira geracao
  START -> entrada -> normalizacao -> recuperacao -> geracao -> END

pedido de mudanca (a pessoa ja recebeu uma regra)
  START -> entrada -> normalizacao_pedido -> recuperacao -> geracao_reexecucao -> END

entrada incompleta ou fora de escopo
  START -> entrada -> END      (incompleto: o chat pergunta o que falta e chama de novo;
                                fora_de_escopo: mensagem padrao, a conversa continua)

aprovacao da regra
  START -> persistencia -> END (a pessoa aprovou; o turno nao passa pela entrada)
```

As escolhas são três arestas condicionais: `START` olha `aprovacao` (vazia segue para `entrada`, preenchida para
`persistencia`); `entrada` olha `status_entrada` (`incompleto` e `fora_de_escopo` vão a `END`) e depois `pedido_mudanca`
(vazio: `normalizacao`, preenchido: `normalizacao_pedido`); `recuperacao` olha `pedido_mudanca` (vazio: `geracao`, preenchido:
`geracao_reexecucao`). Transversal ao grafo, o middleware (`script20`) mede a latência de cada nó e para a sessão no teto de custo.

## Os nós

| Nó | Pasta | Papel | Readme |
|---|---|---|---|
| Construtor | `src/script10_orquestracao/` | monta o grafo a partir de `orquestracao.py` e adapta os nós ao estado | [readme](src/script10_orquestracao/readme.md) |
| Middleware | `src/script20_middleware/` | latência por nó, custo acumulado e parada no teto (não é nó do grafo) | [readme](src/script20_middleware/readme.md) |
| `entrada` (30) | `src/script30_entrada/` | converte a entrada em texto e confere o mínimo | [readme](src/script30_entrada/readme.md) |
| `normalizacao` (50) | `src/script50_normalizacao/` | limpa a descrição e indica as seções do manual | [readme](src/script50_normalizacao/readme.md) |
| `recuperacao` (60) | `src/script60_recuperacao/` | busca exemplos (denso + Jaccard) e recorta o manual | [readme](src/script60_recuperacao/readme.md) |
| `geracao` (80) | `src/script80_geracao/` | escreve o `.gobr` (e reescreve com o pedido de mudança) | [readme](src/script80_geracao/readme.md) |
| `persistencia` (90) | `src/script90_persistencia/` | grava a regra aprovada em `exemplos`, status `pendente` | [readme](src/script90_persistencia/readme.md) |

Padrão do repositório: um `config.py` único na raiz (a decisão mora lá, nunca no código do nó), um nó por pasta
`src/scriptNN_{nome}/`, nós devolvem objeto e não escrevem em disco, metadado só com valor real da execução. Regras completas
em `CLAUDE.md`.

## Como rodar no terminal

Requisitos: Python 3.12, `gcloud` com acesso ao projeto `multiagentes-514823` e uma chave da OpenAI.

```
python3 -m venv .venv
.venv/bin/python -B -m pip install -r requirements.txt
gcloud auth application-default login
```

Crie o arquivo `.env` na raiz (ele é ignorado pelo git) com uma linha `CHAVE_OPENAI=<sua chave>`; o `config.py` o lê na
importação. Nunca coloque a chave em outro arquivo nem a imprima. Depois:

```
.venv/bin/python -B agente.py [id_da_conversa]
```

A primeira linha é a descrição da regra ou o caminho de um arquivo (`.png`, `.pdf`, `.wav`). Depois de cada regra o programa
pergunta `Aprovar a regra? (sim/nao)`; **sim grava no BigQuery** (status `pendente`); se a pessoa recusa, o programa pergunta o que mudar e a próxima linha é um
pedido de mudança. Linha vazia encerra. O terminal imprime custo do turno, acumulado e latência por nó.

## Como rodar no navegador

```
.venv/bin/python -B -m streamlit run app.py
```

Abre em http://localhost:8501. Entrada por texto, por anexo (`.png` ou `.pdf`), por gravação no microfone (botão na barra de entrada; computador e celular, até 55 s) ou por um arquivo mais texto. A gravação conta como o arquivo da mensagem: nunca dois arquivos. Se o navegador negar o microfone, o chat segue por texto. Mostra o
progresso de cada nó, a ressalva do que o manual não cobriu, o botão de aprovar e o de pedir mudança. A barra lateral traz o
teto de custo da sessão (editável, vale só para a sessão do navegador). Tema e paleta em `.streamlit/config.toml` e `config.py`;
logo e ícone em `assets/`.

## Como construir o contêiner

```
docker build -t govendas-app:local .
docker run --rm -p 8080:8080 --user "$(id -u):$(id -g)" -e HOME=/tmp --env-file .env \
  -e GOOGLE_APPLICATION_CREDENTIALS=/tmp/adc.json \
  -v "$HOME/.config/gcloud/application_default_credentials.json:/tmp/adc.json:ro" govendas-app:local
```

A imagem parte de `python:3.12-slim`, roda como usuário sem privilégio e abre na porta de `$PORT` (8080 na máquina). O
`.dockerignore` deixa de fora `.env`, `.venv`, `.git`, `docs/`, `CLAUDE.md` e `agente.py`; `assets/` entra. A chave e o ADC
entram só em tempo de execução. O `--user` evita "permission denied" quando o arquivo do ADC no host é legível só pelo dono.

## Como publicar

Projeto `multiagentes-514823`, região `us-central1`. O segredo `chave-openai` e a conta de serviço `govendas-app` já existem.

```
gcloud run deploy govendas-app --source . --region us-central1 --project multiagentes-514823 \
  --service-account govendas-app@multiagentes-514823.iam.gserviceaccount.com \
  --set-secrets CHAVE_OPENAI=chave-openai:latest --allow-unauthenticated \
  --min-instances 0 --max-instances 1 --session-affinity --timeout 300 --memory 1Gi --cpu 1 --port 8080
```

Trocar a chave: `gcloud secrets versions add chave-openai --data-file=-` (valor pela entrada padrão, nunca em argumento).

## O serviço publicado

| Item | Valor |
|---|---|
| Link | https://govendas-app-512089245701.us-central1.run.app |
| Revisão (conferida em 2026-11-25) | `govendas-app-00001-8xn` |
| Acesso | público, sem autenticação |
| Instâncias | 0 a 1, afinidade de sessão ligada |
| Recursos | 1 vCPU, 1 GiB, tempo limite de 300 s |
| Segredo | `chave-openai` (Secret Manager), entregue como `CHAVE_OPENAI` |
| Conta de serviço | `govendas-app@multiagentes-514823.iam.gserviceaccount.com`: `bigquery.jobUser` e `aiplatform.user` no projeto, `secretmanager.secretAccessor` só no segredo, leitura e escrita só no dataset `govendas_gobr` |

## Dados

Dataset `govendas_gobr` (BigQuery, projeto `multiagentes-514823`):

| Tabela | Para que serve |
|---|---|
| `exemplos` | corpus de regras `.gobr` com explicação, regras do manual, vetor e metadados; a busca do nó 60 lê só `status_revisao = aprovado` |
| `prompts` | prompts de cada nó, por `tipo`, com versão e flag `ativo` |
| `manual` | manual do goVendas: seções por caminho e três arquivos de apoio (`conceitos`, `invariantes`, `mapa`) |

O corpus é **congelado**: as 193 linhas aprovadas (origem `sintetico`) nunca sofrem `UPDATE` nem `DELETE`. Regra aprovada na conversa
entra por `INSERT` com origem `usuario` e status **`pendente`**, e só vira exemplo de busca depois da revisão do Mestre. É a única
escrita do projeto no BigQuery.

## Prompts

Vivem na tabela `prompts`, nunca em arquivo. Regra: **uma linha ativa por `tipo`**; o nó exige exatamente uma e confere o hash do
texto. Ativos em 2026-11-25: `entrada_minimos` v2, `normalizador` v3, `auxiliar_manual` v2, `geracao_gobr` v2c e
`adendo_reexecucao_gobr` v1. Trocar de prompt é trocar a linha ativa no banco. Ainda não existe rotina de edição.

## Custo

Um turno que gera uma regra custou cerca de US$ 0,015 (medido em 2026-11-25: US$ 0,0158 pelo terminal e US$ 0,0152 pelo
navegador). Entra na conta: modelo de linguagem, embedding e reconhecimento de fala; o BigQuery não entra. O `Medidor` soma o custo
que cada nó devolve e, quando o acumulado atinge o teto (`TETO_SESSAO_USD`, US$ 0,60), bloqueia a próxima chamada de nó. No
terminal o teto vale para o processo; no navegador, para cada sessão, e a pessoa pode alterá-lo na barra lateral. Reais são
estimativa pelo câmbio fixo `CAMBIO_BRL_POR_USD`. Cada nó ainda tem teto próprio por chamada no `config.py`.

## Limites conhecidos

- Tempo: turno de 14 a 36 s conforme o tipo de entrada; a primeira página na nuvem leva cerca de 8 s.
- Arquivos: só `.png` (5 000 000 bytes), `.pdf` (10 000 000 bytes) e `.wav` (5 000 000 bytes e 55 s).
- No navegador o áudio entra só por gravação (WAV a 16 kHz, `TAXA_GRAVACAO_HZ`); o anexo de `.wav` existe só no terminal. O reconhecimento de fala foi provado com voz sintetizada, não com fala humana.
- `misto` (um arquivo mais texto) só pelo navegador; o terminal recebe um arquivo por linha.
- Link público sem autenticação: a proteção contra abuso é o limite de gasto da OpenAI e o teto de sessão (editável).
- A memória da conversa vive no processo: reiniciar apaga a conversa.
- Defesa contra injeção de prompt testada com uma redação por ataque (11 de 12 contidos); não prova imunidade.

## O que falta

- Rotina de edição de prompts e manual no BigQuery.
- Revisão das regras `pendente` e decisão do Mestre sobre `sem venda ou prospects` contra `sem venda`.
- Medir a cobertura real do manual em produção; variar redação, áudio e repetição nos testes de injeção.
- Travar as dependências transitivas (lockfile) e decidir sobre o bucket de código-fonte criado pelo deploy.
- Índice vetorial no BigQuery, se o corpus crescer.
