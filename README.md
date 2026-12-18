# tse-eleicoes

[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Tests](https://github.com/olegantonov/tse-eleicoes/actions/workflows/tests.yml/badge.svg)](https://github.com/olegantonov/tse-eleicoes/actions/workflows/tests.yml)

**English:** [see below](#english).

Skill para agentes de código compatíveis com SKILL.md e cliente Python assíncrono que consulta as APIs públicas do Tribunal Superior Eleitoral (TSE), para quem pesquisa, apura ou acompanha eleições, candidaturas e prestação de contas sem montar cada requisição à mão.

![Fluxo em quatro colunas: quem pergunta, a skill e o pacote tse-eleicoes, as rotas oficiais do TSE e o que volta](docs/fluxo.svg)

## Para quem é

- **Pesquisa:** conjuntos de dados oficiais de candidatos, resultados e eleitorado no Portal de Dados Abertos, com o link de cada arquivo.
- **Jornalismo:** candidatos de um município por cargo, bens declarados e prestação de contas de campanha.
- **Assessoria:** cargos em disputa num município, eleições suplementares por estado e candidatos de um partido.
- **Consulta cidadã:** eleições ordinárias, anos eleitorais e candidatos eleitos de um município.

## Dados e fonte

O pacote usa duas fontes públicas do TSE, sem cadastro nem chave. O código chama 11 rotas.

| Fonte | Base | Uso |
| --- | --- | --- |
| [DivulgaCandContas](https://divulgacandcontas.tse.jus.br/divulga/) | `https://divulgacandcontas.tse.jus.br/divulga/rest/v1` | eleições, candidaturas e prestação de contas |
| [Portal de Dados Abertos (CKAN)](https://dadosabertos.tse.jus.br/) | `https://dadosabertos.tse.jus.br/api/3/action` | catálogo de conjuntos de dados e arquivos para download |

| Tema | Rotas |
| --- | --- |
| Eleições | `/eleicao/ordinarias`, `/eleicao/anos-eleitorais`, `/eleicao/listar/municipios/{eleicao_id}/{municipio_cod}/cargos`, `/eleicao/estados/{ano}/ano`, `/eleicao/suplementares/{ano}/{uf}` |
| Candidaturas | `/candidatura/listar/{ano}/{municipio_cod}/{eleicao_id}/{cargo_cod}/candidatos`, `/candidatura/buscar/{ano}/{municipio_cod}/{eleicao_id}/candidato/{candidato_id}` |
| Prestação de contas | `/prestador/consulta/{eleicao_id}/{ano}/{municipio_cod}/{cargo_cod}/90/90/{candidato_id}` |
| Dados abertos | `/package_list`, `/package_search`, `/package_show` |

Bens, foto e redes sociais saem da resposta de `/candidatura/buscar`. A busca por nome, o filtro de eleitos e o filtro por partido trabalham no próprio cliente sobre a lista de `/candidatura/listar`. A pasta [`references/`](references/) descreve as duas APIs, com exemplos de resposta e códigos de municípios.

## Estado atual

- Versão 1.0.0, conforme `pyproject.toml` e `SKILL.md`. O repositório ainda não tem tag.
- Python 3.11 ou mais novo. A única dependência de execução é `httpx`.
- O cliente tenta cada requisição até 3 vezes em timeout, erro de conexão ou HTTP 5xx, com espera crescente. HTTP 404 levanta `TSENotFoundError` na hora. Outros erros 4xx levantam `TSEAPIError` sem nova tentativa.
- O workflow [`tests.yml`](.github/workflows/tests.yml) roda `pytest tests/` em Python 3.11 e 3.12 a cada push e pull request na branch `main`. Os 36 testes usam respostas simuladas e não chamam a rede.
- Limite observado: em 18/12/2026, chamadas de teste ao DivulgaCandContas receberam HTTP 403, e o Portal de Dados Abertos respondeu normalmente. Os exemplos do DivulgaCandContas neste README seguem o código e os testes, mas não rodaram nessa data.
- `get_url_download_candidatos(ano)` e `get_url_download_resultados(ano)` devolvem o primeiro arquivo `.zip` cujo endereço contém o ano. Confira o nome do arquivo antes de baixar: ele pode não ser o arquivo principal do conjunto.

## Instalação

### Como skill

Clone o repositório na pasta de skills do seu agente. O agente lê `SKILL.md`, consulta `references/` e importa `tse_client.py`.

```bash
git clone https://github.com/olegantonov/tse-eleicoes.git
```

### Como pacote Python

```bash
git clone https://github.com/olegantonov/tse-eleicoes.git
cd tse-eleicoes
pip install -r requirements.txt        # httpx
pip install -r requirements-dev.txt    # httpx, pytest, ruff, mypy e black
```

## Exemplo

```python
import asyncio

from tse_client import TSEClient


async def main():
    client = TSEClient()
    try:
        dataset = await client.get_dataset("candidatos-2024")
        print(dataset["title"])
        for recurso in dataset["resources"][:3]:
            print("-", recurso["name"])
    finally:
        await client.close()


asyncio.run(main())
```

Saída real em 18/12/2026:

```text
Candidatos - 2024
- Candidatos
- Candidatos - Informações complementares
- Bens de candidatos
```

## Métodos do cliente

Todos os métodos de `TSEClient` são assíncronos. `get_tse_client()` devolve uma instância única do cliente, e `close_tse_client()` fecha essa instância.

### Eleições

| Método | O que devolve |
| --- | --- |
| `get_eleicoes_ordinarias()` | eleições ordinárias |
| `get_anos_eleitorais()` | anos com eleição |
| `get_cargos_municipio(eleicao_id, municipio_cod)` | cargos em disputa no município |
| `get_eleicoes_suplementares_estados(ano)` | estados com eleição suplementar no ano |
| `get_eleicoes_suplementares(ano, uf)` | eleições suplementares de um estado |

### Candidaturas

| Método | O que devolve |
| --- | --- |
| `get_candidatos(ano, municipio_cod, eleicao_id, cargo_cod)` | candidatos de um cargo no município |
| `get_candidato(ano, municipio_cod, eleicao_id, candidato_id)` | detalhe de um candidato |
| `buscar_candidato_por_nome(nome, ano, municipio_cod, eleicao_id, cargo_cod)` | candidatos cujo nome contém o termo |
| `get_bens_candidato(ano, municipio_cod, eleicao_id, candidato_id)` | bens declarados |
| `get_foto_candidato_url(ano, municipio_cod, eleicao_id, candidato_id)` | endereço da foto oficial |
| `get_redes_sociais_candidato(ano, municipio_cod, eleicao_id, candidato_id)` | sites e redes sociais declarados |
| `get_candidatos_eleitos(ano, municipio_cod, eleicao_id, cargo_cod)` | só os eleitos |
| `get_candidatos_por_partido(sigla_partido, ano, municipio_cod, eleicao_id, cargo_cod)` | só os de um partido |

### Prestação de contas

| Método | O que devolve |
| --- | --- |
| `get_prestacao_contas(eleicao_id, ano, municipio_cod, cargo_cod, candidato_id)` | prestação de contas da campanha |
| `get_ranking_doadores(eleicao_id, ano, municipio_cod, cargo_cod, candidato_id)` | doadores do maior para o menor valor |

### Dados abertos (CKAN)

| Método | O que devolve |
| --- | --- |
| `get_datasets()` | nomes de todos os conjuntos de dados |
| `buscar_datasets(termo)` | até 20 conjuntos que casam com o termo |
| `get_dataset(slug)` | metadados e arquivos de um conjunto |
| `get_datasets_candidatos()` | conjuntos sobre candidatos |
| `get_datasets_resultados()` | conjuntos sobre resultados |
| `get_datasets_eleitorado()` | conjuntos sobre eleitorado |
| `get_url_download_candidatos(ano)` | endereço de um ZIP de candidatos do ano |
| `get_url_download_resultados(ano)` | endereço de um ZIP de resultados do ano |

### Constantes e funções auxiliares

| Símbolo | O que é |
| --- | --- |
| `ELEICOES_ORDINARIAS` | dicionário `{ano: eleicao_id}`, com o ano em texto (`"2024"`) |
| `CARGOS` | dicionário `{codigo: nome}` dos cargos |
| `nome_cargo(codigo)` | nome do cargo, ou `"Cargo desconhecido"` |
| `nome_eleicao(eleicao_id)` | ano da eleição, ou `"Eleição {id}"` quando o ID não está na tabela |

## Códigos

IDs de eleições ordinárias em `ELEICOES_ORDINARIAS`:

| Ano | ID da eleição | Tipo |
| --- | --- | --- |
| 2024 | `2045202024` | Municipais |
| 2022 | `2040602022` | Gerais |
| 2020 | `2030402020` | Municipais |
| 2018 | `2022802018` | Gerais |
| 2016 | `2` | Municipais |
| 2014 | `680` | Gerais |

Códigos de cargos em `CARGOS`:

| Código | Cargo |
| --- | --- |
| 3 | Governador |
| 4 | Vice-Governador |
| 5 | Senador |
| 6 | Deputado Federal |
| 7 | Deputado Estadual |
| 9 | 1º Suplente |
| 10 | 2º Suplente |
| 11 | Prefeito |
| 12 | Vice-Prefeito |
| 13 | Vereador |

Códigos TSE de municípios de exemplo estão em [`references/divulgacandcontas-api.md`](references/divulgacandcontas-api.md).

## Erros e logs

```python
from tse_client import (
    TSEAPIError,         # base de todos os erros
    TSEConnectionError,  # falha de conexão
    TSETimeoutError,     # tempo esgotado
    TSENotFoundError,    # HTTP 404
    TSEValidationError,  # definida no módulo, ainda sem uso no cliente
)

try:
    anos = await client.get_anos_eleitorais()
except TSETimeoutError:
    print("A API demorou para responder")
except TSENotFoundError:
    print("Recurso não encontrado")
except TSEAPIError as erro:
    print(f"Erro na API: {erro}")
```

O módulo registra avisos no logger `tse_client`. Para ver os detalhes:

```python
import logging

logging.basicConfig(level=logging.DEBUG, format="%(asctime)s - %(name)s - %(levelname)s - %(message)s")
```

## Testes

```bash
pip install -r requirements-dev.txt
pytest tests/ -v                                  # sem rede, respostas simuladas
pytest tests/ --cov=tse_client --cov-report=html  # cobertura
```

## Mais exemplos

O script [`scripts/example_usage.py`](scripts/example_usage.py) roda em sequência anos eleitorais, constantes, candidatos de um município e conjuntos de dados.

### Candidatos a prefeito de um município

```python
from tse_client import ELEICOES_ORDINARIAS, TSEClient

client = TSEClient()
try:
    candidatos = await client.get_candidatos(
        ano=2024,
        municipio_cod="71072",                   # código TSE de São Paulo/SP
        eleicao_id=ELEICOES_ORDINARIAS["2024"],
        cargo_cod="11",                          # Prefeito
    )
    for candidato in candidatos:
        print(candidato.get("nomeUrna"), "-", candidato.get("siglaPartido"))
finally:
    await client.close()
```

### Bens e doadores de um candidato

Use o campo `id` de um item devolvido por `get_candidatos()`.

```python
eleicao_id = ELEICOES_ORDINARIAS["2024"]
candidato_id = "ID_DO_CANDIDATO"

bens = await client.get_bens_candidato(2024, "71072", eleicao_id, candidato_id)
print(f"{len(bens)} bens declarados")

ranking = await client.get_ranking_doadores(eleicao_id, 2024, "71072", "11", candidato_id)
for doador in ranking[:5]:
    print(doador.get("nome"), doador.get("valor"))
```

### Arquivo de candidatos para download em massa

```python
url = await client.get_url_download_candidatos(2024)
print(url)  # confira o nome do arquivo antes de baixar
```

## Links

- [DivulgaCandContas](https://divulgacandcontas.tse.jus.br/divulga/)
- [Portal de Dados Abertos do TSE](https://dadosabertos.tse.jus.br/)
- [Documentação da API do CKAN](https://docs.ckan.org/en/2.10/api/)
- [Tribunal Superior Eleitoral](https://www.tse.jus.br/)
- [SKILL.md](SKILL.md), instruções para o agente
- [references/](references/), rotas, exemplos de resposta e códigos das duas APIs

## Licença e autoria

Licença MIT. Autor: Daniel Marques ([@olegantonov](https://github.com/olegantonov)).

## English

`tse-eleicoes` is a skill for coding agents that read `SKILL.md`, plus an async Python client for the public APIs of Brazil's Superior Electoral Court (Tribunal Superior Eleitoral, TSE). It is for people who research, report on or follow elections, candidacies and campaign finance and do not want to build each request by hand.

### Who it is for

- **Research:** official datasets on candidates, results and the electorate from the Open Data Portal, with a link to each file.
- **Journalism:** a municipality's candidates by office, declared assets and campaign finance reports.
- **Advisory work:** offices contested in a municipality, supplementary elections by state and a party's candidates.
- **Citizens:** regular elections, election years and the elected candidates of a municipality.

### Data source

The package uses two public TSE sources, with no sign-up or key, and calls 11 routes:

- [DivulgaCandContas](https://divulgacandcontas.tse.jus.br/divulga/) at `https://divulgacandcontas.tse.jus.br/divulga/rest/v1`, for elections, candidacies and campaign finance.
- [Open Data Portal (CKAN)](https://dadosabertos.tse.jus.br/) at `https://dadosabertos.tse.jus.br/api/3/action`, for the dataset catalog and download files.

Routes are listed by topic in [Dados e fonte](#dados-e-fonte); every client method is listed in [Métodos do cliente](#métodos-do-cliente); election IDs and office codes are in [Códigos](#códigos). Name search and the elected and party filters run in the client over the list from `/candidatura/listar`. The [`references/`](references/) folder documents both APIs, with sample responses and municipality codes.

### Installation

**As a skill:** clone the repository into your agent's skills folder. The agent reads `SKILL.md`, checks `references/` and imports `tse_client.py`.

```bash
git clone https://github.com/olegantonov/tse-eleicoes.git
```

**As a Python package:** requires Python 3.11 or newer. The only runtime dependency is `httpx`.

```bash
git clone https://github.com/olegantonov/tse-eleicoes.git
cd tse-eleicoes
pip install -r requirements.txt        # httpx
pip install -r requirements-dev.txt    # httpx, pytest, ruff, mypy e black
```

### Quick start

```python
import asyncio

from tse_client import TSEClient


async def main():
    client = TSEClient()
    try:
        dataset = await client.get_dataset("candidatos-2024")
        print(dataset["title"])
        for recurso in dataset["resources"][:3]:
            print("-", recurso["name"])
    finally:
        await client.close()


asyncio.run(main())
```

Actual output on 2026-12-18:

```text
Candidatos - 2024
- Candidatos
- Candidatos - Informações complementares
- Bens de candidatos
```

The [`scripts/example_usage.py`](scripts/example_usage.py) script runs, in sequence, election years, constants, a municipality's candidates and datasets. More examples are in [Mais exemplos](#mais-exemplos).

### Status and limits

- Version 1.0.0, per `pyproject.toml` and `SKILL.md`. The repository has no tag yet.
- The client retries each request up to 3 times on timeout, connection error or HTTP 5xx, waiting longer each time. HTTP 404 raises `TSENotFoundError` right away. Other 4xx errors raise `TSEAPIError` without a retry.
- On 2026-12-18, test calls to DivulgaCandContas got HTTP 403, while the Open Data Portal responded normally. The DivulgaCandContas examples in this README follow the code and the tests, but were not run on that date.
- `get_url_download_candidatos(ano)` and `get_url_download_resultados(ano)` return the first `.zip` file whose address contains the year. Check the file name before downloading: it may not be the main file of the dataset.
- All client errors derive from `TSEAPIError`. See [Erros e logs](#erros-e-logs).
- The [`tests.yml`](.github/workflows/tests.yml) workflow runs `pytest tests/` on Python 3.11 and 3.12 on every push and pull request to `main`. The 36 tests use mocked responses and make no network calls.

### License

MIT License. Author: Daniel Marques ([@olegantonov](https://github.com/olegantonov)).
