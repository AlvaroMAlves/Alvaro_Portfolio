---
layout: default
title: Cases de análise de dados
lang: pt-BR
permalink: /pt/analytics/
---

## Cases de dados

Três trabalhos, do dashboard à plataforma. Os dois primeiros usam dados públicos ou fictícios e têm repositório com o passo a passo. O terceiro é trabalho profissional, por isso não tem código público.

---

Case
{: .eyebrow}

## Qualidade da educação por município (Apache Superset)
{: #superset}

[**Ver o repositório →**](https://github.com/AlvaroMAlves/superset-case) · [**Abrir no GitHub Codespaces →**](https://codespaces.new/AlvaroMAlves/superset-case)

**A pergunta:** como a qualidade da educação básica (Ideb) evolui nos 5.571 municípios brasileiros, e como o mesmo dashboard pode atender tanto a visão nacional quanto um gestor estadual que só deve ver os seus estados?

- **Dados:** duas fontes públicas com formatos diferentes, ligadas pelo código de município de 7 dígitos: as planilhas do Ideb do INEP (2005–2023, um bloco de colunas por ano, notas de rodapé, `-` para valor ausente) e a API de localidades do IBGE. Cerca de 274 mil linhas depois da transformação, com as chaves conferidas antes da carga.
- **Camada semântica:** um dataset virtual com métricas certificadas ("Ideb médio", "% que atingiu a meta"), para que todo gráfico use a mesma regra, e não uma fórmula própria.
- **Dashboard:** indicador principal, evolução por etapa, mapa, ranking por estado e tabela de municípios, com filtros nativos e filtro cruzado entre gráficos.
- **Segurança por linha (RLS):** uma regra única para todos os gestores estaduais, lendo o usuário logado e uma tabela de acessos. Dar acesso a um gestor novo é uma linha na tabela. O papel só alcança o dataset (privilégio mínimo), então a regra não pode ser contornada pelo SQL Lab.
- **Desempenho:** resultados em cache no Redis por um dia, já que o Ideb é divulgado a cada dois anos. A chave de cache inclui a cláusula de RLS de cada usuário.
- **Ressalva honesta:** o "Ideb médio" é uma média simples entre municípios e redes de ensino, sem ponderar por matrículas. Serve para comparar, mas não substitui o número oficial do estado.

![Demonstração: o admin vê o Brasil inteiro e filtra o Nordeste; o gestor do Sudeste, no mesmo painel, só vê os seus estados](../../Images/demo_ideb.gif)

O mesmo dashboard visto por um gestor regional. A regra de RLS o restringe aos estados do Sudeste, sem nenhum filtro aplicado, e a média passa de 4,77 para 4,93:

![Visão do gestor regional](../../Images/superset_regional_charts.png)

**Como foi feito:** eu desenhei e construí à mão, no Superset, o dataset, as métricas, os gráficos, o dashboard, os filtros e as regras de acesso. A infraestrutura em Docker, o script de carga dos dados e o script de provisionamento que recria tudo na inicialização foram escritos com apoio de IA. Uma conta gratuita do GitHub basta para testar no Codespaces: ele sobe o ambiente com o dashboard e os usuários de teste prontos.

**Ferramentas:** Apache Superset · PostgreSQL · Redis · Python (pandas) · Docker · SQL
{: .meta}

---

Case
{: .eyebrow}

## Lakehouse governado no Databricks
{: #lakehouse}

[**Ver o repositório →**](https://github.com/AlvaroMAlves/lakehouse-governado)

Um lakehouse em camadas (Bronze, Silver, Gold) para uma fintech brasileira fictícia, com governança desde o início, e não só no final.

- **Ingestão e qualidade:** carga incremental com Auto Loader; registros ruins vão para uma tabela de quarentena com o motivo da rejeição, em vez de sumirem em silêncio.
- **Privacidade desde o projeto (LGPD):** dados pessoais são classificados com tags e as máscaras são aplicadas *a partir das tags*, então uma coluna nova marcada já nasce protegida. A camada Gold não tem dado pessoal.
- **Privilégio mínimo:** seis grupos, segurança por linha por produto e objetos pertencentes a grupos, não a pessoas.
- **Prova, não confiança:** linhagem e auditoria vindas das tabelas de sistema do Unity Catalog alimentam um painel de governança: 100% das colunas documentadas, 100% dos dados pessoais mascarados, 0 colunas pessoais cruas na Gold.

![Painel de governança](../../Images/lakehouse_dashboard.png)

---

Trabalho profissional
{: .eyebrow}

## Uma plataforma de sistemas internos em que as áreas constroem e a TI governa
{: #platform}

Numa indústria, as áreas de negócio queriam construir seus próprios sistemas internos com apoio de IA. O risco é evidente: sistemas rápidos que ninguém revisa, protege ou consegue manter. Criei uma plataforma em Azure que permitiu dizer "sim" com segurança.

![Como a plataforma funciona: as áreas constroem, cada mudança passa por revisão e verificações de segurança antes da produção, sobre uma base comum](../../Images/diagrama_plataforma_pt.svg)

- **Um caminho padrão para cada sistema:** template comum (front-end estático, API serverless em Python, Azure SQL), com login corporativo pelo Microsoft Entra ID e verificações de segurança embutidas.
- **Governança sem travar as equipes:** entrega só por Pull Request revisado e pipelines automáticos, sem acesso direto à produção, classificação de dados, papéis de acesso e migrações de banco versionadas e conferidas antes de cada gravação.
- **Acesso sem gargalo:** autorização por uma tabela de acessos mantida pela TI, de modo que incluir um usuário nunca dependia do analista de dados.
- **Meu papel:** projetei e operei a plataforma, orientei as equipes e aprovei os Pull Requests. As áreas construíram seus sistemas nela. Eu mesmo construí um de ponta a ponta, um painel comercial que substituiu uma ferramenta de BI licenciada, com as regras de negócio reconstruídas, documentadas e corrigidas.

O princípio por trás: as equipes constroem, e a plataforma governa.

---

[← Voltar à página principal](../)
