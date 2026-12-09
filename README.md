# Analisador de Chamados de Suporte e Indicadores de SLA

Projeto de análise de dados em Python (`pandas` e `matplotlib`) focado em operação de suporte técnico/atendimento, limpeza de dados, cálculo de **TMA (Tempo Médio de Atendimento)**, **taxa de cumprimento de SLA** e geração de relatório gerencial em Excel.

## O que o projeto faz
- Simula uma base de 300 chamados distribuídos por categoria, prioridade, canal e dia da semana.
- Padroniza categorias com inconsistências de capitalização e trata valores ausentes em `tempo_resolucao_min` usando a mediana por categoria.
- Calcula indicadores gerais, por categoria e por prioridade.
- Gera o gráfico comparativo (`dashboard_sla_suporte.png`) e a planilha consolidada em múltiplas abas (`relatorio_indicadores_sla.xlsx`).

## Prévia dos Indicadores
![Dashboard SLA e Suporte](dashboard_sla_suporte.png)
