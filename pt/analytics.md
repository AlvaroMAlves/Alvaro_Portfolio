---
layout: default
title: Cases de análise de dados
lang: pt-BR
permalink: /pt/analytics/
---

## Cases de análise de dados

Cases práticos de BI com dados públicos, cada um respondendo a uma pergunta de negócio de ponta a ponta: arquivos brutos, modelo de dados, métricas, dashboard e regras de acesso. Todo case tem um repositório com o passo a passo completo.

---

Case
{: .eyebrow}

## Qualidade da educação por município (Apache Superset)

[**Ver o repositório →**](https://github.com/AlvaroMAlves/superset-case) · [**Abrir no GitHub Codespaces →**](https://codespaces.new/AlvaroMAlves/superset-case)

**A pergunta:** como a qualidade da educação básica (Ideb) evolui nos 5.571 municípios brasileiros, e como o mesmo dashboard pode atender tanto a visão nacional quanto um gestor estadual que só deve ver os seus estados?

- **Dados:** duas fontes públicas com formatos diferentes, ligadas pelo código de município de 7 dígitos: as planilhas do Ideb do INEP (2005–2023, um bloco de colunas por ano, notas de rodapé, `-` para valor ausente) e a API de localidades do IBGE. Cerca de 274 mil linhas depois da transformação, com as chaves conferidas antes da carga.
- **Camada semântica:** um dataset virtual com métricas certificadas ("Ideb médio", "% que atingiu a meta"), para que todo gráfico use a mesma regra, e não uma fórmula própria.
- **Dashboard:** indicador principal, evolução por etapa, mapa, ranking por estado e tabela de municípios, com filtros nativos e filtro cruzado entre gráficos.
- **Segurança por linha (RLS):** uma regra única para todos os gestores estaduais, lendo o usuário logado e uma tabela de acessos. Dar acesso a um gestor novo é uma linha na tabela. O papel só alcança o dataset (privilégio mínimo), então a regra não pode ser contornada pelo SQL Lab.
- **Desempenho:** resultados em cache no Redis por um dia, já que o Ideb é divulgado a cada dois anos. A chave de cache inclui a cláusula de RLS de cada usuário.
- **Ressalva honesta:** o "Ideb médio" é uma média simples entre municípios e redes de ensino, sem ponderar por matrículas. Serve para comparar, mas não substitui o número oficial do estado.

![Visão nacional (admin)](../../Images/superset_dashboard_admin.png)

O mesmo dashboard visto por um gestor regional. A regra de RLS o restringe aos estados do Sudeste, inclusive as opções dos filtros, sem nenhum filtro aplicado:

![Visão do gestor regional](../../Images/superset_dashboard_regional.png)

**Como foi feito:** eu desenhei e construí à mão, no Superset, o dataset, as métricas, os gráficos, o dashboard, os filtros e as regras de acesso. A infraestrutura em Docker, o script de carga dos dados e o script de provisionamento que recria tudo na inicialização foram escritos com apoio de IA. Uma conta gratuita do GitHub basta para testar no Codespaces: ele sobe o ambiente com o dashboard e os usuários de teste prontos.

**Ferramentas:** Apache Superset · PostgreSQL · Redis · Python (pandas) · Docker · SQL
{: .meta}

---

[← Voltar à página principal](../)
