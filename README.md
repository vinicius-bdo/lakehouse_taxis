# lakehouse_taxis

## Resumo

Pipeline medalhão desenvolvido no Databricks para processar dados de corridas
de táxis em Nova York. O projeto usa Unity Catalog, notebooks, Auto Loader,
MERGE idempotente e Databricks Asset Bundles.

Fluxo:

```text
CSV → Landing → Bronze → Silver → Gold
```

## Índice

- [Fonte dos dados](#fonte-dos-dados)
- [Pergunta de negócio](#pergunta-de-negócio)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Arquitetura](#arquitetura)
- [Contrato da Silver](#contrato-da-silver)
- [Idempotência](#idempotência)
- [Databricks Asset Bundles](#databricks-asset-bundles)
- [Como executar o projeto](#como-executar-o-projeto)
- [Licença e uso dos dados](#licença-e-uso-dos-dados)
- [Segurança](#segurança)

## Fonte dos dados

Fonte:

```text
https://www.timestored.com/data/sample/taxis.csv
```

A página da Timestored descreve o arquivo como **NYC Taxi Trip record data**
e informa que os conjuntos são usados para testar o QStudio, um editor SQL
gratuito.

O arquivo contém dados de corridas de 2019, incluindo:

- horário de embarque e desembarque;
- quantidade de passageiros;
- distância;
- tarifa, gorjeta e pedágios;
- valor total;
- cor do táxi;
- forma de pagamento;
- zona e distrito de embarque;
- zona e distrito de desembarque.

## Pergunta de negócio

O projeto responde:

1. Onde os motoristas ganham mais e quantas viagens realizam?
2. Qual dia da semana gera maior faturamento?
3. Quais horários e distritos concentram maior movimento?

## Estrutura do repositório

```text
lakehouse_taxis/
├── databricks.yml
├── README.md
├── .gitignore
├── resources/
│   └── lakehouse_taxis.yml
└── src/
    ├── 01_extract.ipynb
    ├── 02_bronze.ipynb
    ├── 03_silver.ipynb
    └── 04_gold.ipynb
```

- `databricks.yml`: configuração principal do bundle e alvo `dev`.
- `resources/lakehouse_taxis.yml`: definição do job e das dependências.
- `src/`: notebooks das camadas Extract, Bronze, Silver e Gold.
- `README.md`: documentação do projeto.
- `.gitignore`: arquivos locais que não devem ser versionados.

## Arquitetura

### Extract

O notebook `01_extract.ipynb`:

- lê o CSV público;
- seleciona o ano informado pelo widget `ano`;
- grava os registros em arquivos Parquet;
- organiza os arquivos por ano;
- confirma a quantidade da origem, da fatia e da landing.

Estrutura da landing:

```text
/Volumes/taxis/bronze/landing/corridas/ano=2019/
```

### Bronze

O notebook `02_bronze.ipynb`:

- lê os arquivos da landing com Auto Loader;
- adiciona `ingested_at`;
- adiciona `source_file`;
- grava em `taxis.bronze.corridas_raw`.

Widgets:

- `ano`
- `pickup_borough`

### Silver

O notebook `03_silver.ipynb`:

- lê `taxis.bronze.corridas_raw`;
- converte datas para `TIMESTAMP`;
- aplica regras de Data Quality;
- cria uma chave determinística;
- usa `ingested_at` como versão;
- executa `MERGE` idempotente;
- grava em `taxis.silver.corridas`.

### Gold

O notebook `04_gold.ipynb` cria:

- `taxis.gold.faturamento_por_localidade`;
- `taxis.gold.lucro_por_dia_semana`;
- `taxis.gold.movimento_horario_origem`.

As tabelas são recriadas com `CREATE OR REPLACE TABLE`.

## Contrato da Silver

### Grão

Uma linha representa uma corrida única identificada por `chave_corrida`.

```text
Grão: uma linha por chave_corrida
```

### Chave

A chave é um hash SHA-256 criado com:

- data e hora de embarque;
- data e hora de desembarque;
- quantidade de passageiros;
- distância;
- tarifa;
- gorjeta;
- pedágios;
- valor total;
- cor do táxi;
- forma de pagamento;
- zonas e distritos de origem e destino.

### Versão

A versão do registro é `ingested_at`, adicionada na camada Bronze.

A condição do MERGE é:

```sql
source.versao > target.versao
```

### Escopo

O processamento considera:

- ano informado pelo widget `ano`;
- distrito informado pelo widget `distrito_embarque`, quando preenchido.

Quando o distrito está vazio, todos os distritos são processados.

O notebook registra:

- quantidade recebida;
- quantidade incluída no escopo;
- quantidade excluída do escopo.

### Data Quality

As três regras são:

1. Quantidade de passageiros maior que zero.
2. Data de embarque não nula.
3. Valor total maior que zero.

Os registros que violam essas regras são excluídos da Silver.

A auditoria da tabela mostra a quantidade de violações para cada regra.

## Idempotência

A Silver usa `foreachBatch` e `MERGE INTO`.

Comportamento:

- chave nova: `INSERT`;
- chave existente com versão maior: `UPDATE`;
- chave existente com versão igual ou menor: nenhuma alteração.

O segundo MERGE deve alterar zero linhas:

```text
num_affected_rows: 0
num_updated_rows: 0
num_deleted_rows: 0
num_inserted_rows: 0
```

## Databricks Asset Bundles

O bundle está definido em:

```text
databricks.yml
resources/lakehouse_taxis.yml
```

O job `lakehouse_taxis_pipeline` executa:

```text
extract → bronze → silver → gold
```

As tarefas possuem `depends_on`, e o parâmetro `ano` tem valor padrão `2019`.

### Job no Databricks

```mermaid
flowchart LR
    A[extract<br/>01_extract.ipynb] --> B[bronze<br/>02_bronze.ipynb]
    B --> C[silver<br/>03_silver.ipynb]
    C --> D[gold<br/>04_gold.ipynb]
```

## Como executar o projeto

### Pré-requisitos

- Databricks CLI instalada;
- acesso a um workspace Databricks;
- serverless compute habilitado;
- Unity Catalog habilitado;
- permissões para criar catálogo, schemas, volumes, tabelas e jobs.

### 1. Clonar o repositório

```powershell
git clone https://github.com/vinicius-bdo/lakehouse_taxis.git
cd lakehouse_taxis
```

### 2. Autenticar

```powershell
databricks auth login --host https://<workspace-url> --profile dev
```

### 3. Validar o bundle

```powershell
databricks bundle validate -t dev -p dev
```

### 4. Publicar o bundle

```powershell
databricks bundle deploy -t dev -p dev
```

### 5. Executar o pipeline

```powershell
databricks bundle run -t dev -p dev taxis_pipeline
```

### 6. Executar outro ano -- caso esteja disponível na fonte.

```powershell
databricks bundle run -t dev -p dev taxis_pipeline --params ano=2020
```

## Licença e uso dos dados

A página da Timestored não apresenta uma licença explícita para o arquivo
`taxis.csv`.

Portanto, o arquivo deve ser tratado como dado de exemplo para demonstração,
teste e aprendizado. Antes de utilizar os dados em produção ou comercialmente,
confirme a autorização e os termos diretamente com o proprietário da fonte.

## Segurança

A fonte atual é um CSV público e não usa chave de API.

Se uma API com chave for utilizada no futuro:

- armazenar a chave no Databricks Secrets;
- acessar com `dbutils.secrets.get(...)`;
- não colocar a chave no notebook, bundle ou Git;
- revogar qualquer chave que tenha sido commitada.
