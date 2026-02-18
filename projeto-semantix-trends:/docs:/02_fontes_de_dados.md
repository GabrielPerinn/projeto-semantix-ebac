# Fontes de Dados

## Fonte principal: Google Trends (BigQuery Public Dataset)

A principal fonte de dados utilizada neste projeto foi o conjunto
público **Google Trends**, disponibilizado pelo Google através do
BigQuery Public Datasets.

Esse dataset reúne informações sobre termos que estão em alta nas buscas
do Google, organizados por período de tempo e região geográfica (DMA --
Designated Market Area).

O conjunto de dados utilizado neste projeto foi:

`bigquery-public-data.google_trends.top_terms`

------------------------------------------------------------------------

## O que o dataset contém

A tabela utilizada possui, entre outras, as seguintes informações:

-   **week**: semana de referência das buscas\
-   **term**: termo pesquisado\
-   **rank**: posição do termo entre os mais buscados\
-   **dma_name**: nome da região (área de mercado)\
-   **dma_id**: identificador da região

Esses dados representam tendências reais de busca e são atualizados
periodicamente pelo Google.

------------------------------------------------------------------------

## Tipo de dados

Os dados utilizados são **estruturados** e organizados em formato
tabular, contendo:

-   Variáveis categóricas (termo, região)
-   Variáveis temporais (semana)
-   Variáveis numéricas (ranking e contagem agregada)

Esse formato permite fácil manipulação via SQL e integração com
ferramentas de análise e visualização.

------------------------------------------------------------------------

## Como os dados foram acessados

O acesso aos dados foi realizado diretamente pelo **Google BigQuery**,
utilizando consultas SQL.

Etapas realizadas:

1.  Criação de um projeto no Google Cloud.
2.  Ativação da BigQuery API.
3.  Acesso ao projeto público `bigquery-public-data`.
4.  Execução de consultas SQL para filtrar e agregar os dados.
5.  Criação de tabelas derivadas dentro do dataset do projeto para uso
    em análises e visualizações.

Esse processo garantiu que todo o fluxo fosse realizado utilizando dados
públicos, sem uso de informações confidenciais.

------------------------------------------------------------------------

## Por que essa fonte foi escolhida

O Google Trends foi escolhido por ser:

-   Uma fonte pública e confiável
-   Atualizada frequentemente
-   Relevante para análise de comportamento e tendências
-   Adequada para projetos de análise de dados e visualização

A utilização desse dataset permite demonstrar um fluxo completo de
análise de dados, desde a coleta até a construção de um dashboard
interativo.
