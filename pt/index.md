---
layout: default
title: Alvaro Martins Alves
lang: pt-BR
permalink: /pt/
---

## Sobre mim

Profissional de dados que atua em todo o caminho do dado: **business intelligence, engenharia de dados e governança**. No dia a dia construo dashboards e modelos de dados, escrevo SQL e cuido para que os números usados pelas pessoas sejam documentados, confiáveis e protegidos.

Cheguei a dados depois de dez anos lecionando Matemática e Física, e tenho MBA em Data Science & Analytics (USP/ESALQ). Estatística e machine learning fazem parte da caixa de ferramentas, não do trabalho principal.

100% remoto, no Brasil. Inglês: TOEFL iBT 93.

**Aberto a oportunidades remotas como analista de dados e BI no Brasil.**

[**Baixar meu currículo (PDF) →**](../assets/cv/Alvaro_Martins_Alves_Curriculo_PT.pdf){:target="_blank" rel="noopener"}

<div class="cards">
  <a class="card" href="analytics/">
    <span class="card-media"><img src="../Images/card_mapa_ideb.png" alt="Mapa do Brasil colorido pelo Ideb de cada estado"></span>
    <span class="card-title">Qualidade da educação por município</span>
    <span class="card-stack">Superset · PostgreSQL · Python</span>
  </a>
  <a class="card" href="#lakehouse">
    <span class="card-media"><img src="../Images/card_lakehouse.png" alt="Inadimplência por produto, do painel do lakehouse"></span>
    <span class="card-title">Lakehouse governado</span>
    <span class="card-stack">Databricks · Unity Catalog · PySpark</span>
  </a>
  <a class="card" href="#platform">
    <span class="card-media"><img src="../Images/card_plataforma.svg" alt="Sistemas das áreas sobre uma plataforma comum e governada"></span>
    <span class="card-title">Plataforma de sistemas internos</span>
    <span class="card-stack">Azure · FastAPI · Entra ID</span>
  </a>
</div>

- SQL
- Python
- PySpark
- Databricks
- Unity Catalog
- Azure
- SQL Server
- Apache NiFi
- Power BI
- Superset
- Metabase
- Git
{: .tools}

---

Case de BI em destaque
{: .eyebrow}

## Qualidade da educação por município (Apache Superset)

[**Ler o case →**](analytics/) · [**Repositório →**](https://github.com/AlvaroMAlves/superset-case)

Um painel com dados públicos do Ideb de 5.571 municípios, com camada semântica de métricas certificadas, uma única regra de segurança por linha (RLS) para todos os gestores estaduais e cache em Redis. Dataset, gráficos, filtros e regras de acesso foram feitos por mim, à mão; o ambiente sobe pronto no GitHub Codespaces.

![Painel do Ideb no Apache Superset](../Images/superset_admin_charts.png)

---

Projeto em destaque
{: .eyebrow}

## Lakehouse governado no Databricks
{: #lakehouse}

[**Ver o repositório →**](https://github.com/AlvaroMAlves/lakehouse-governado)

Um lakehouse em camadas (Bronze, Silver, Gold) para uma fintech brasileira fictícia, com governança desde o início, e não só no final.

- **Ingestão e qualidade:** carga incremental com Auto Loader; registros ruins vão para uma tabela de quarentena com o motivo da rejeição, em vez de sumirem em silêncio.
- **Privacidade desde o projeto (LGPD):** dados pessoais são classificados com tags e as máscaras são aplicadas *a partir das tags*, então uma coluna nova marcada já nasce protegida. A camada Gold não tem dado pessoal.
- **Privilégio mínimo:** seis grupos, segurança por linha por produto e objetos pertencentes a grupos, não a pessoas.
- **Prova, não confiança:** linhagem e auditoria vindas das tabelas de sistema do Unity Catalog alimentam um painel de governança: 100% das colunas documentadas, 100% dos dados pessoais mascarados, 0 colunas pessoais cruas na Gold.

![Painel de governança](../Images/lakehouse_dashboard.png)

---

Trabalho em destaque
{: .eyebrow}

## Uma plataforma de sistemas internos em que as áreas constroem e a TI governa
{: #platform}

Numa indústria, as áreas de negócio queriam construir seus próprios sistemas internos com apoio de IA. O risco é evidente: sistemas rápidos que ninguém revisa, protege ou consegue manter. Criei uma plataforma em Azure que permitiu dizer "sim" com segurança.

![Como a plataforma funciona: as áreas constroem, cada mudança passa por revisão e verificações de segurança antes da produção, sobre uma base comum](../Images/diagrama_plataforma_pt.svg)

- **Um caminho padrão para cada sistema:** template comum (front-end estático, API serverless em Python, Azure SQL), com login corporativo pelo Microsoft Entra ID e verificações de segurança embutidas.
- **Governança sem travar as equipes:** entrega só por Pull Request revisado e pipelines automáticos, sem acesso direto à produção, classificação de dados, papéis de acesso e migrações de banco versionadas e conferidas antes de cada gravação.
- **Acesso sem gargalo:** autorização por uma tabela de acessos mantida pela TI, de modo que incluir um usuário nunca dependia do analista de dados.
- **Meu papel:** projetei e operei a plataforma, orientei as equipes e aprovei os Pull Requests. As áreas construíram seus sistemas nela. Eu mesmo construí um de ponta a ponta, um painel comercial que substituiu uma ferramenta de BI licenciada, com as regras de negócio reconstruídas, documentadas e corrigidas.

O princípio por trás: as equipes constroem, e a plataforma governa.

---

## Experiência

### Analista de Dados e BI · Indústria

Fevereiro de 2026 – dezembro de 2026 · Remoto
{: .meta}

- Operei a plataforma Azure em que as áreas de negócio constroem seus próprios sistemas internos com apoio de IA. As equipes constroem; eu cuido de arquitetura, revisão de código por Pull Request, pipelines, segurança e custo de nuvem.
- Governança para desenvolvimento assistido por IA: template padrão com verificações de segurança, entrega só por Pull Request revisado, sem acesso direto à produção, classificação de dados e papéis de acesso.
- Migração de sistemas legados e planilhas para a plataforma, incluindo um sistema de qualidade com prazo definido, com migrações de banco versionadas e conferidas antes de cada gravação.
- Substituí uma ferramenta de BI licenciada por um painel próprio, reconstruindo e documentando as regras de negócio e corrigindo erros de cálculo no caminho.

### Analista de Dados · Inbrasp (Grupo Caio)

Outubro de 2024 – fevereiro de 2026
{: .meta}

- Convidado pelo meu gestor na Caio Induscar para ser o único analista de dados da Inbrasp, empresa do mesmo grupo, atendendo todas as áreas, da diretoria à produção.
- Construí o data warehouse da empresa em SQL Server, com pipelines de ETL em Apache NiFi a partir do ERP, base dos dashboards em Metabase e Superset e dos aplicativos abaixo. Avaliei também os dashboards que existiam em Power BI e os migrei para Metabase e Superset.
- **RH e Segurança:** a empresa não tinha dados de absenteísmo nem de turnover. Criei os painéis (absenteísmo por mês e por dia, turnover, admissões, demissões, perfil da empresa) que passaram a orientar a diretoria e o sistema que apurava um benefício mensal ligado ao absenteísmo. Na segurança, painéis e um app em Streamlit num tablet na fábrica para registrar ocorrências.
- **Qualidade:** substituí uma planilha central de não conformidades (mais de 100 colunas, linhas duplicadas, várias notas fiscais numa só célula) por um modelo relacional e um app em Streamlit, com análise por empresa, período e custo. Também o controle de validade das certificações de fornecedores, necessário para a ISO.
- **Produção:** o OEE saía de um relatório do ERP extraído à mão toda semana, que levava horas. Passei a ler direto das tabelas, com atualização de uma a duas vezes por dia, cruzando 3 ou 4 fontes (paradas, defeitos, manutenção e custos). Também o painel diário do PCP, ligado ao ERP em tempo real, e o de manutenção (MTBF e MTTR).
- **Diretoria, Compras e Controladoria:** um painel mensal da diretoria com os indicadores de todas as áreas, no lugar de uma planilha montada com dados enviados pelos gestores; compras por item, com e sem impostos, e avaliação de fornecedores por OTIF; custos de materiais e mão de obra no Apache Superset, com consultas recursivas para reproduzir a estrutura de itens do ERP.

### Analista de Dados Júnior e Estagiário · Caio Induscar (Grupo Caio)

Fevereiro de 2023 – outubro de 2024
{: .meta}

- Comecei como estagiário de analytics e fui efetivado como analista júnior após um ano.
- Pipelines de ETL em Apache NiFi e dashboards em Metabase com dados dos sistemas Datasul e Next, com automação de rotinas.
- **PCP, Logística e Produção:** o painel de pendência de estoque, usado diariamente por várias áreas como se fosse um sistema; carros parados no pátio e localização de cada encomenda. Os relatórios do ERP não se cruzavam entre si, então consultei direto as tabelas do banco Progress e estruturei os dados no data warehouse.
- **Marketing:** o painel principal da área e um dashboard de análise de mercado, comparando a empresa com concorrentes por segmento (urbano, rodoviário e exportação).
- **Escritório de projetos:** apoio à comprovação de gastos com inovação para a Lei do Bem, com uma tela do ERP para apontar horas por projeto.
- Modelos padrão de carroceria a partir dos chassis, analisando as encomendas dos últimos 6 meses, para a engenharia e Compras anteciparem a compra de itens assim que o chassi chegava.

---

## Outros projetos

### Detecção de fraude em pagamentos

[**Ver o repositório →**](https://github.com/AlvaroMAlves/payment-fraud-detection-system)

Análise de 3.199 transações de cartão para achar padrões de fraude (ataques de velocidade, valores altos e transações à noite), seguida de uma API antifraude em FastAPI que combina regras de negócio com uma nota de risco, com testes automatizados.

### Trabalhos anteriores: ciência de dados

Projetos dos meus estudos de ciência de dados (2021–2023):

- [**Segmentação de clientes**](https://github.com/AlvaroMAlves/segment_cliente): análise RFM e clusterização K-Means com dados da Google Merchandise Store, partindo de uma extração em SQL.
- [**Manutenção preditiva de máquinas**](https://github.com/AlvaroMAlves/Pred-Maintenance-Machine/blob/main/Predictive_Maintenance_of_Machines.ipynb): regressão logística e random forest para prever falhas.
- [**Winning Space Race**](https://github.com/AlvaroMAlves/Winning-Space-Race): projeto final do curso de Data Science da IBM; coleta de dados, análise exploratória e modelos de classificação do sucesso de lançamentos da SpaceX (em inglês).

---

## Formação

- **MBA em Data Science & Analytics** · Universidade de São Paulo (USP/ESALQ) · 2022 – 2025
- **Licenciatura em Matemática** · Universidade de São Paulo (2007 – 2011), concluída na UNIMES (2016)

---

## Docência e escrita

De 2013 a 2023 lecionei Matemática e Física em escolas de Botucatu (SP), depois de formado professor Waldorf. Gostava de ensinar matemática pela sua história: números complexos pela disputa entre Tartaglia e Cardano, equações por uma balança de dois pratos.

A ideia que levei da sala de aula: separar o que o aluno deve *descobrir* (a relação, o conceito) do que é *inventado* e só precisa de prática (símbolos, algoritmos). Isso ainda guia meu trabalho com dados. A fórmula, o DAX, o SQL podem ser consultados ou gerados; entender o contexto é a parte que fica.

- **Livro:** [*Redescobrindo e coinventando a matemática*](https://www.amazon.com.br/dp/B0C9XPXS57) (2022). Sequências de aulas sobre proporcionalidade e sobre economia e juros para o 6º ano, pensadas para o aluno descobrir os conceitos antes de aprender as regras.
- **Artigo:** [*7 lições que aprendi como professor, úteis no ambiente corporativo*](https://medium.com/@alvaromartinsalves_50832/7-li%C3%A7%C3%B5es-que-aprendi-como-professor-%C3%BAteis-no-ambiente-corporativo-77050ce7e320) (Medium, 2023).
