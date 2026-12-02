# Brasileirão em Dados — 22 temporadas da Série A no MongoDB

Mini-projeto de Tópicos Avançados de Banco de Dados (IFPE Campus Palmares).

## O que a aplicação faz

A aplicação responde **o que decide um jogo e quem domina o Campeonato Brasileiro**, a partir das 8.785 partidas da Série A de 2003 a 2024 guardadas no MongoDB. O dataset tem quatro arquivos: partidas, estatísticas de cada clube no jogo, gols e cartões. Gols, cartões e técnicos existem de 2014 a 2024; posse de bola e chutes, de 2014 a 2023.

São quatro scripts Python em sequência. O primeiro cria as coleções com validação. O segundo junta os quatro arquivos num documento por partida. O terceiro responde 10 perguntas com aggregation pipelines, e o quarto mede o efeito de um índice. Cada resposta vira um JSON em `resultados/`, e todas foram conferidas com um cálculo independente em pandas.

Fonte dos dados: [Brasileirão Dataset, de Adão Duque](https://github.com/adaoduque/Brasileirao_Dataset).

## Estrutura

```
atividade-futebol/
├── data/                       os 4 CSVs do dataset (partidas, estatísticas, gols, cartões)
├── resultados/                 relatório de carga + uma resposta JSON por pergunta
└── scripts/
    ├── config.py               conexão, caminhos, nomes dos arquivos e mapa estado -> região
    ├── 01_criar_colecoes.py    coleções com validação $jsonSchema
    ├── 02_etl_carga.py         ETL: limpa, junta estatísticas, gols e cartões na partida, carrega + índices
    ├── 03_questoes.py          as 10 perguntas (aggregation pipelines)
    └── 04_indices.py           experimento: índice multikey com explain()
```

## Como rodar (Windows)

Pré-requisitos: **MongoDB 5.2 ou mais recente** em `localhost:27017` (o `$sortArray` exige 5.2+; testado no 8.0 e no 9.0) e Python 3.10+.

```powershell
cd atividade-futebol
py -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt

cd scripts
py 01_criar_colecoes.py
py 02_etl_carga.py         # poucos segundos
py 03_questoes.py
py 04_indices.py
```

O banco usado é `brasileirao`, separado do `cinema` do exemplo do professor. Para usar outro, defina `MONGO_URI` e `MONGO_DB`.

## Onde o MongoDB entra

| Script | O que acontece no MongoDB | Recursos usados |
| --- | --- | --- |
| `01_criar_colecoes.py` | Cria `partidas` e `clubes` com regras que barram documentos fora do formato, e `classificacao` com um índice único | `create_collection` com `$jsonSchema`, índice único `{temporada, clube}` |
| `02_etl_carga.py` | Grava 45 clubes e 8.785 partidas, cada uma com estatísticas, gols e cartões dentro, e cria os índices | `insert_many`, documentos aninhados, índices em `temporada`, `mandante.clube` e `visitante.clube` |
| `03_questoes.py` | Responde as 10 perguntas e grava a tabela de cada temporada numa coleção nova | `$group`, `$bucket`, `$facet`, `$setWindowFields` com `$rank`, `$merge`, `$lookup`, `$filter`, `$sortArray`, `$switch` |
| `04_indices.py` | Roda a mesma busca com três planos de execução e compara o trabalho de cada um | índice multikey dentro da lista de gols, `hint()`, `explain("executionStats")` |

A pergunta 2 não só lê: com `$merge`, ela grava as 450 linhas de classificação (um clube numa temporada) na coleção `classificacao`, que a pergunta 9 consulta depois.

## Modelo de documentos

Cada partida é **um documento** que já traz as estatísticas de cada clube, os gols e os cartões. O dataset espalha isso em quatro arquivos ligados pelo ID da partida, e o ETL junta tudo. Exemplo real, resumido, de Fortaleza 2 x 1 Atlético-MG em 2023:

```json
{
  "_id": 8138, "temporada": 2023, "rodada": 12,
  "data": "2023-06-24T18:30:00", "arena": "Arena Castelão",
  "mandante":  { "clube": "Fortaleza", "gols": 2, "tecnico": "J. Vojvoda", "formacao": "3-5-2",
                 "estatisticas": { "posse_de_bola": 41, "chutes": 9, "chutes_no_alvo": 3, "escanteios": 3 } },
  "visitante": { "clube": "Atletico-MG", "gols": 1, "tecnico": "L. Scolari", "formacao": "4-3-3",
                 "estatisticas": { "posse_de_bola": 59, "chutes": 18, "chutes_no_alvo": 4, "escanteios": 8 } },
  "resultado": "mandante", "vencedor": "Fortaleza",
  "gols": [
    { "clube": "Fortaleza",   "atleta": "Tomás Pochettino", "minuto": 54, "acrescimo": 0, "tipo": "Normal" },
    { "clube": "Fortaleza",   "atleta": "Tinga",            "minuto": 62, "acrescimo": 0, "tipo": "Normal" },
    { "clube": "Atletico-MG", "atleta": "Alan Kardec",      "minuto": 87, "acrescimo": 0, "tipo": "Normal" }
  ],
  "cartoes": [
    { "clube": "Atletico-MG", "cor": "Vermelho", "atleta": "Renzo Saravia", "minuto": 89, "acrescimo": 0 }
  ],
  "problemas_qualidade": []
}
```

| Coleção | Documentos | Conteúdo |
| --- | --- | --- |
| `partidas` | 8.785 | placar, técnicos, formações, **estatísticas, gols e cartões embutidos** |
| `clubes` | 45 | estado e região de cada clube, ligados por `$lookup` |
| `classificacao` | 450 | tabela de cada temporada, gravada pela pergunta 2 com `$merge` |

- **Embutir gols, cartões e estatísticas:** só existem dentro de um jogo e são sempre lidos junto com ele. O recorde é 11 gols numa partida, então o documento não cresce sem limite.
- **Referenciar os clubes:** estado e região são do clube, não do jogo. A partida guarda só o nome, e a região entra por `$lookup` quando a pergunta precisa.
- **Gravar a classificação:** a tabela é um resultado calculado. Gravada com `$merge`, outras consultas a usam sem refazer a conta.
- **Validar com `$jsonSchema`:** a coleção exige temporada entre 2003 e 2024, placar inteiro não negativo e resultado "mandante", "visitante" ou "empate". O script testa a regra com uma partida de placar −1, que é recusada.

**O que o ETL corrigiu**, registrado em `resultados/relatorio_carga.json`:

- A temporada de 2020 terminou em fevereiro de 2021, então a temporada sai da sequência de rodadas, não do ano da data; 112 partidas foram jogadas no ano seguinte.
- Estatísticas todas zeradas (de 2003 a 2014 e em 2024) viraram `null`, porque zero ali quer dizer "sem dados". A palavra "None" escrita no lugar de números também virou `null`.
- Minutos como "90+3" viraram minuto 90 e acréscimo 3.
- O Gabigol aparece como "Gabriel Barbosa Almeida" em 2022 e foi unificado; com isso ele soma 112 gols em vez de 101.
- Uma partida de 2005 tem a coluna "vencedor" em branco com placar de 0 x 1; o placar prevaleceu.

Gols contra: no dataset, `clube` é o time que recebeu o gol no placar, e `atleta` é quem marcou contra o próprio time. Por isso a lista de artilheiros deixa os gols contra de fora.

## As 10 perguntas de negócio

Cada pergunta é uma **aggregation pipeline** que roda dentro do MongoDB: o Python só monta os estágios e recebe a resposta pronta. Aproveitamento é a parte dos pontos disputados que o clube ganhou (3 por jogo).

| # | Pergunta | Como o MongoDB responde | Resposta |
| --- | --- | --- | --- |
| 1 | Jogar em casa ainda é vantagem? | `$group` por temporada, com a média de uma condição (`$avg` + `$cond`) | O mandante venceu 50,7% dos jogos de 2003 a 2019 e 45,0% em 2020, sem torcida; de 2020 a 2024, 45,8% |
| 2 | Classificação e campeões de cada temporada | cada jogo vira duas linhas (`$unwind`), `$group` por clube, `$setWindowFields` com `$rank` e `$merge` na coleção `classificacao` | 450 linhas de tabela; Corinthians e Palmeiras têm 4 títulos cada; o Cruzeiro de 2003 fez 100 pontos |
| 3 | Maiores artilheiros (2014–2024) | `$unwind` nos gols, `$group` em duas etapas, `$sortArray` para os clubes | Gabigol: 112 gols (25 de pênalti), 71 pelo Flamengo e 41 pelo Santos |
| 4 | Em que minutos saem os gols? (2014–2024) | `$bucket` por faixa de 15 minutos | 23,5% saem do minuto 76 ao fim; 1.025 dos 9.861 gols saíram nos acréscimos |
| 5 | Maiores goleadas (2003–2024) | `$abs` da diferença, `$sort` e `$limit` | Só três jogos terminaram com 7 gols de diferença, todos em 2003 e 2004; o primeiro foi Goiás 7 x 0 Juventude, em abril de 2003 |
| 6 | Quem leva mais cartões por jogo? (2014–2024, 100 jogos ou mais) | `$filter` separa os cartões de cada clube dentro da partida | Coritiba: 2,88 por jogo; o Corinthians é o mais disciplinado, com 2,17 |
| 7 | Técnicos com melhor aproveitamento (2014–2024, 100 jogos ou mais) | mesma visão "um clube por linha" da pergunta 2, `$group` por técnico | Abel Ferreira: 61,2% em 152 jogos; Felipão vem em seguida, com 59,3% |
| 8 | Ter mais posse de bola ganha jogo? | `$switch` decide se quem teve mais posse venceu; `$facet` compara posse e chutes no alvo | Não: quem tem mais posse vence 32,4% e perde 40,7%; quem chuta mais no alvo vence 54,1% |
| 9 | Como o Nordeste se sai na Série A? | `$lookup` da `classificacao` em `clubes` | Nenhum título e 38,9% de aproveitamento; a melhor campanha é o 4º lugar do Fortaleza; o Sport, de Pernambuco, jogou 11 temporadas |
| 10 | Quem abre o placar vence? Quem mais vira? (2014–2024) | `$sortArray` ordena os gols embutidos por minuto e `$first` pega o primeiro | Quem marca primeiro vence 70,1% e perde só 10,1%; o Atlético-MG lidera as viradas, com 34 |

## Índices e desempenho

Com um índice **dentro da lista de gols**, a busca lê 91 partidas em vez de 8.785 e deixa de ordenar em memória. O `04_indices.py` procura os "jogos em que Gabriel Barbosa marcou, do mais recente ao mais antigo", forçando três planos com `hint()`. Depois mede cada um com `explain("executionStats")`.

| Plano | Etapas do plano | Documentos lidos | Entradas de índice lidas | Multikey |
| --- | --- | --- | --- | --- |
| Sem índice | SORT > COLLSCAN | 8.785 | 0 | — |
| Índice `{gols.atleta}` | SORT > FETCH > IXSCAN | 91 | 91 | sim |
| Índice `{gols.atleta, data: -1}` | FETCH > IXSCAN | 91 | 91 | sim |

O nome do jogador fica dentro de um array, então o MongoDB cria um índice **multikey**: uma entrada para cada atleta que marcou na partida. Com a data como segundo campo, o índice já entrega os jogos na ordem pedida e o SORT some do plano. Sem `hint()`, o próprio otimizador escolhe esse terceiro índice.

## O que os dados mostraram

No Brasileirão, quem decide o jogo é quem finaliza e marca primeiro, não quem fica com a bola. E desde 2020 jogar em casa vale menos.

- **O fator casa encolheu:** o mandante vencia 50,7% dos jogos de 2003 a 2019. Em 2020, sem torcida, caiu para 45,0% e não voltou: 45,8% de 2020 a 2024.
- **Posse não ganha jogo:** quem tem mais posse de bola vence 32,4% e perde 40,7%. Quem chuta mais no alvo vence 54,1%.
- **Abrir o placar quase decide:** quem marca primeiro vence 70,1% dos jogos e perde só 10,1%.
- **O fim do jogo concentra os gols:** 23,5% saem do minuto 76 em diante, e 1.025 gols (10,4%) saíram nos acréscimos.
- **Títulos no Sudeste:** os 22 campeões de 2003 a 2024 são do Sudeste. O Nordeste tem 38,9% de aproveitamento e nenhum título. De Pernambuco, o Sport jogou 11 temporadas (melhor posição: 6º), o Náutico 5 e o Santa Cruz 2.
- **Menos gols:** a média caiu de 2,89 gols por jogo em 2003 para 2,44 em 2024.

**Limites do dataset**

- A tabela é calculada pelos resultados em campo, então punições do tribunal não entram. Em 2013, a Portuguesa perdeu pontos no STJD e caiu no lugar do Fluminense, que aqui aparece em 17º, na zona de rebaixamento.
- Os nomes de jogadores e técnicos vêm como no dataset. Só o Gabigol foi unificado; outras grafias diferentes da mesma pessoa podem ter passado.
- Posse e chutes só existem em 3.410 partidas, de 2014 a 2023.
- Os números mostram associações, não causas: um time que sai na frente, por exemplo, costuma recuar e ceder a posse.
