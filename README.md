# lakehouse_taxis
Pipeline medalhão de corridas de táxis em Nova York no Databricks.

## Databricks Asset Bundles

O bundle define o job `lakehouse_taxis_pipeline`, que executa os notebooks na
ordem Extract → Bronze → Silver → Gold usando compute serverless. O parâmetro
`ano` é compartilhado pelas etapas e tem valor padrão `2019`.

### Pré-requisitos

- Databricks CLI instalado.
- Acesso a um workspace Databricks com serverless compute e Unity Catalog
  habilitados.
- Permissões para criar e executar jobs e para criar os objetos no catálogo
  `taxis`.

Autentique-se no workspace:

```shell
databricks auth login --host https://<workspace-url> --profile dev
```

Valide e faça o deploy no alvo `dev`:

```shell
databricks bundle validate -t dev -p dev
databricks bundle deploy -t dev -p dev
```

Execute o job:

```shell
databricks bundle run -t dev -p dev taxis_pipeline
```

Para processar outro ano, passe o parâmetro `ano` ao executar o job:

```shell
databricks bundle run -t dev -p dev taxis_pipeline --params ano=2020
```

O estado local do bundle fica em `.databricks/` e não deve ser versionado.
