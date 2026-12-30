# Autorizações de Residência e Investimentos (CGIL/OBMigra)

Relatório reprodutível em R Markdown, feito para a disciplina **Computação em Estatística 1**. Gera em HTML as Tabelas 8.1 a 8.8: autorizações de residência e valores investidos (em R$) pelas Resoluções Normativas nº 13 e nº 36.

## Sobre os dados e as Resoluções Normativas

Os microdados são registros públicos da **CGIL** (Coordenação-Geral de Imigração Laboral, ligada ao Ministério da Justiça) disponibilizados em parceria com o **OBMigra** (Observatório das Migrações Internacionais). Cada linha da base representa um processo de solicitação de autorização de residência laboral ou de investimento no Brasil, contendo informações como país de origem, estado (UF), data, andamento e valor do investimento.

- **RN nº 13/2017:** concede autorização de residência a estrangeiros que realizam **investimento de pessoa física em pessoa jurídica** no Brasil (por exemplo, investimento em uma empresa brasileira).
- **RN nº 36/2018:** concede autorização de residência vinculada a **investimento imobiliário** no Brasil (aquisição de imóveis no país).

## Como executar

1. Baixe o repositório (**Code → Download ZIP**) e extraia a pasta.
2. Abra `relatorio_investimentos_cgil.Rmd` no RStudio e clique em **Knit**. Os pacotes que faltarem são instalados automaticamente.

Para outro período, altere `ano_referencia` e `trimestre_referencia` no primeiro bloco. São necessários os dados do ano escolhido e do anterior; se faltar algum mês, o relatório para e informa qual. A quantidade de países e UFs listados é definida por `top_n`.

Para usar uma base nova, coloque o `.csv` na mesma pasta, com as mesmas colunas. Todos os `.csv` da pasta são lidos, então não deixe cópias repetidas.

## Arquivos

| Arquivo | Conteúdo |
| :--- | :--- |
| `relatorio_investimentos_cgil.Rmd` | Código do relatório |
| `relatorio_investimentos_cgil.html` | Relatório pronto (baixe e abra no navegador) |
| `CGIL_CNIg_AAAA.csv` | Microdados, um por ano |

## Tabelas

| Conteúdo | RN 13 | RN 36 |
| :--- | :---: | :---: |
| Autorizações por país | 8.1 | 8.5 |
| Autorizações por UF | 8.2 | 8.6 |
| Investimento por país (em R$) | 8.3 | 8.7 |
| Investimento por UF (em R$) | 8.4 | 8.8 |

- **Tabelas 8.1 e 8.5 (Autorizações por país):** mostram quantas autorizações de residência foram deferidas para cada país de origem, nos dois tipos de investimento.
- **Tabelas 8.2 e 8.6 (Autorizações por UF):** mostram quantas autorizações foram destinadas a cada estado brasileiro.
- **Tabelas 8.3 e 8.7 (Investimento por país):** somam o valor total (em R$) investido por cidadãos de cada país em cada trimestre.
- **Tabelas 8.4 e 8.8 (Investimento por UF):** somam o valor total (em R$) recebido por cada estado brasileiro.

**Para que servem:** essas tabelas ajudam a acompanhar a evolução trimestral do capital estrangeiro no Brasil, comparar o desempenho de um ano em relação ao anterior, identificar os principais países investidores e os estados que mais atraem investimentos empresariais (RN 13) ou imobiliários (RN 36), subsidiando análises econômicas e políticas públicas.

## Critérios

- Exclui `Modalidade = CNIg` (processos excepcionais ou recursos julgados pelo **Conselho Nacional de Imigração**), mantendo apenas os registros do fluxo regular da CGIL com `Andamento = DEFERIDO`.
- A resolução é a citada no início do amparo legal. Assim, renovações pela RN 30/2018 não entram, e alterações de prazo da RN 36 entram.
- Cada tabela mostra os 10 maiores países ou UFs do período (somando os dois anos) e agrupa o restante em **Outros**.
- `"Grã-Bretanha"`, `"Inglaterra"` e `"Reino Unido"` são somados em **Reino Unido**.
- Registros sem valor de investimento contam como autorização, mas não somam valor.

## Fonte

 
Microdados da CGIL/OBMigra, no [Portal de Imigração do Ministério da Justiça](https://www.gov.br/mj/pt-br/assuntos/seus-direitos/migracoes/portal-de-imigracao-laboral/obmigra-1/microdados).

## Autoria

Alice Firmino
