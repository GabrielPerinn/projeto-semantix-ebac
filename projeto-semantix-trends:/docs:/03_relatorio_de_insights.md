# Relatório de Insights

Este relatório resume os principais achados a partir da análise de
termos em alta no Google Trends (dataset público do BigQuery) e sua
distribuição por regiões (DMA). A ideia aqui não é "provar uma verdade
absoluta", e sim transformar sinais de interesse público em informações
mais organizadas, fáceis de visualizar e úteis para tomada de decisão.

------------------------------------------------------------------------

## Principais insights (3 a 7 pontos)

### 1) Os dados analisados representam um recorte específico (tempo + rank)

A base usada foi filtrada para trabalhar com um recorte pequeno e
controlado (ex.: `rank <= 10` e um limite de linhas). Isso foi
importante para manter o projeto simples e reproduzível, mas significa
que os resultados mostram tendências daquele recorte e não um panorama
completo de longo prazo.

### 2) Nem todo termo "em alta" se comporta igual entre regiões

Mesmo dentro do mesmo período, foi possível observar que os termos não
aparecem com a mesma força em todas as regiões (DMA). Isso reforça que o
interesse público é altamente regionalizado: um termo pode "bombar" em
alguns mercados e ter relevância bem menor em outros.

### 3) Algumas regiões tendem a concentrar mais aparições

Ao agrupar por `dma_name` e contar `aparicoes`, algumas regiões se
destacam com volume maior. Na prática, isso indica mercados onde aquele
tipo de assunto/termo tem mais visibilidade naquele recorte.

### 4) O filtro por termo no dashboard facilita comparação direta

Ao permitir selecionar um termo específico no dashboard (controle no
Looker Studio), a leitura ficou muito mais clara: dá para comparar
rapidamente como o interesse por um termo muda de uma região para outra,
sem precisar ler tabelas grandes.

### 5) Transformar dados brutos em tabela agregada melhora muito a visualização

Criar uma tabela derivada (agregada) no BigQuery com `dma_name`, `term`
e `aparicoes` foi um passo essencial para conectar no Looker Studio e
gerar um gráfico empilhado compreensível. Sem isso, o dashboard ficaria
confuso ou pesado.

### 6) O projeto já entrega valor com análise descritiva + dashboard

Mesmo sem um modelo preditivo complexo, a combinação de (1) coleta via
SQL + (2) agregação + (3) dashboard interativo já resolve um problema
real: entender rapidamente "o que está em alta" e "onde está em alta".

------------------------------------------------------------------------

## Por que isso é relevante (o que significa na prática)

Esse tipo de análise é útil porque transforma um indicador de interesse
(tendências de busca) em um mapa de comportamento regional. Para
marketing e conteúdo, isso pode ajudar em decisões do tipo:

-   em quais regiões faz mais sentido investir mídia ou impulsionamento;
-   quais mercados têm mais aderência a determinados assuntos;
-   como adaptar pauta/conteúdo por região;
-   quais tendências merecem mais atenção no curto prazo.

------------------------------------------------------------------------

## Sugestões de ação (baseadas nos dados)

1.  **Campanhas regionalizadas:** usar o ranking de regiões por termo
    para segmentar campanhas e evitar "tiro no escuro".\
2.  **Planejamento de conteúdo:** priorizar temas que aparecem com mais
    força e consistência no recorte analisado.\
3.  **Monitoramento contínuo:** repetir o processo semanalmente (ou
    mensalmente) para acompanhar mudanças rápidas de interesse.\
4.  **Expansão do projeto:** aumentar o período (ex.: últimas 52
    semanas) e comparar tendências ao longo do tempo, criando uma visão
    temporal mais robusta.

------------------------------------------------------------------------

## Limitações e próximos passos

-   O recorte atual é limitado (por design, para manter o projeto
    simples). Para análises mais robustas, o ideal é aumentar a janela
    temporal e trabalhar com mais linhas.\
-   Em uma versão 2.0, dá para incluir análise temporal
    (crescimento/queda por semana) e até modelagem leve (ex.:
    clusterização de termos por similaridade, quando fizer sentido).

Mesmo com essas limitações, o projeto já cumpre bem o objetivo de
organizar dados públicos e entregar uma visualização clara e útil.
