Google Trends Analysis — Projeto de Parceria Semantix

Visão geral
Este projeto tem como objetivo analisar tendências de busca do Google Trends para identificar padrões geográficos de interesse por termos relacionados à cultura pop.
A análise foi construída utilizando BigQuery, Python (Colab), Looker Studio e GitHub, seguindo o fluxo completo de um projeto de dados real: coleta, exploração, modelagem, visualização e documentação.

O dashboard interativo pode ser acessado aqui:
👉 https://lookerstudio.google.com/reporting/d5d3f849-d486-442c-aec5-2a6594ca69a2

🎯 Problema de negócio:
O crescimento da economia digital tornou os dados de busca uma das principais fontes para entender comportamento e interesse do público.
Empresas de mídia, marketing e entretenimento precisam responder perguntas como:
Onde determinados artistas são mais populares?
Existe concentração geográfica de interesse?
Como usar esses dados para decisões estratégicas?
Este projeto busca responder:
“Quais regiões demonstram maior interesse por determinados termos de busca e como esse comportamento pode gerar insights estratégicos?”

📚 Fontes de dados:
Os dados utilizados são públicos e foram obtidos via Google BigQuery, utilizando datasets do Google Trends.
Dataset principal utilizado:
Google Trends — Term appearances by DMA (Designated Market Area)
Variáveis principais:
Coluna	Descrição
dma_name	Região metropolitana
term	Termo pesquisado
aparicoes	Número de ocorrências

🛠️ Tecnologias utilizadas:
Python (Google Colab)
Pandas
Matplotlib
Google BigQuery
Looker Studio
GitHub
O Looker Studio é uma plataforma gratuita de visualização de dados que permite transformar diferentes fontes em relatórios interativos e dashboards fáceis de entender.

🔎 Etapas do projeto:
1️⃣ Coleta de dados
Os dados foram extraídos diretamente do BigQuery utilizando Python no Google Colab.
A query principal utilizada foi:
SELECT *
FROM `ebac-projeto-final-semantix.semantix_trends.viz_dma_term_aparicoes`
Após a coleta, os dados foram exportados para CSV para facilitar o uso no Looker Studio.

2️⃣ Análise exploratória (EDA)
Foram realizadas análises para entender:
Distribuição dos termos
Frequência de ocorrências
Regiões com maior concentração de interesse
Principais análises realizadas:
Contagem por termo
Agrupamento por região
Identificação de padrões geográficos

3️⃣ Modelagem (Análise estatística simples)
Foi construída uma modelagem descritiva baseada em:
Agrupamento por termo
Soma total de aparições
Ranking de popularidade
O objetivo não foi previsão, mas extração de insights acionáveis.

4️⃣ Dashboard interativo (Looker Studio)
Foi criado um dashboard com:
✔️ Gráfico principal de visão geral
✔️ Tabela detalhada por região
✔️ Filtros interativos
O objetivo do dashboard é permitir exploração visual dos dados e facilitar a tomada de decisão.

💡 Principais insights:
O interesse por termos apresenta forte concentração geográfica.
Alguns termos possuem distribuição ampla, enquanto outros são altamente regionais.
Dados de busca podem ser usados como proxy de interesse cultural.
Esses insights podem apoiar decisões de:
Marketing digital
Lançamentos regionais
Planejamento de mídia
Estratégias de conteúdo

▶️ Como reproduzir o projeto:
Abrir o notebook no Google Colab
Autenticar no Google Cloud
Executar a query no BigQuery
Exportar CSV
Conectar o arquivo ao Looker Studio

📁 Estrutura do repositório
/notebook
  projeto_semantix_trends.ipynb

/data
  top_dmas.csv
  top_terms.csv
  viz_dma_term_aparicoes.csv

/docs
  01_problema.md
  02_fontes_de_dados.md
  03_relatorio_de_insights.md

/images
  dashboard.png
👤 Autor
Gabriel Preti Perin
Projeto desenvolvido para o Projeto de Parceria Semantix — EBAC
