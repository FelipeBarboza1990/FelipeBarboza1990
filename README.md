# Felipe Barboza

### Software Developer · Data Analytics · AI Solutions

🌐 **[felipebarboza1990.github.io](https://felipebarboza1990.github.io)** · [LinkedIn](https://www.linkedin.com/in/felipe-barboza) · [felipebarboza01@gmail.com](mailto:felipebarboza01@gmail.com)

**PT** · Desenvolvedor Python com foco em **back-end, dados e soluções com IA**. Construo sistemas completos,
da modelagem do banco à API, ao painel e ao deploy, sempre com testes e documentação.
Formado em Análise e Desenvolvimento de Sistemas (Estácio, 2026) · Nova Iguaçu, RJ.

Antes da tecnologia, trabalhei de 2011 a 2017 no controle operacional de obras e produção (apontador e balanceiro), e desde 2020
administro a TS3 Smart, minha empresa de hospedagem de servidores de comunicação. Por isso começo
sempre pelo problema do negócio: quem usa, o que decide e como medir se funcionou.

**EN** · Python developer focused on **back-end, data and AI-powered solutions**. I build complete systems,
from database modeling to API, dashboard and deployment, with automated tests and documentation.
Technologist degree in Systems Analysis and Development (Estácio, 2026), based in Rio de Janeiro, Brazil.
I worked in construction operations control from 2011 to 2017, and I have run my own hosting business since 2020.

---

## ⭐ Projetos em destaque · Featured projects

### [AI Customer Service](https://github.com/FelipeBarboza1990/ai-customer-service)
Atendimento ao cliente com **classificação automática de chamados** (scikit-learn, 77,8% no holdout),
**assistente de IA** (Gemini, com mascaramento de dados pessoais e modo offline), **SLA**, histórico
completo e **dashboard** de indicadores. 50 testes em SQLite e PostgreSQL, CI, Docker.
**[Demo online](https://ai-customer-service-o7vn.onrender.com)** (usuário `camila`, senha `demo1234`).

*Customer support desk with ML ticket triage, a GenAI assistant for agents, SLA tracking and KPI dashboard.*

`FastAPI` `PostgreSQL` `SQLAlchemy` `scikit-learn` `Gemini API` `JWT` `Docker` `GitHub Actions`

### [BI Intelligence](https://github.com/FelipeBarboza1990/bi-intelligence)
BI comercial de uma distribuidora fictícia do RJ: pipeline em Python, modelo estrela em PostgreSQL
(11 views com CTEs e window functions) e relatório **Power BI** de 5 páginas com **51 medidas DAX** (YoY, YTD,
margem, churn, meta, curva ABC), conferidas contra SQL (25 de 25 batendo). Projeto Power BI versionado em
texto (PBIP: TMDL e PBIR), gerado por Python e validado no CI; 180 testes de qualidade de dados.
**[Ver o painel](https://felipebarboza1990.github.io/bi-intelligence/)** (capturas, PDF e o .pbix no repositório).

*Commercial BI: Python pipeline, PostgreSQL star schema and a Power BI report as code, with DAX cross-checked against SQL.*

`Power BI` `DAX` `SQL` `PostgreSQL` `Python` `pandas` `PBIP`

### [Smart Stock](https://github.com/FelipeBarboza1990/smart-stock)
Gestão de estoque full stack com **reposição inteligente**: saldo derivado de um livro de movimentos com custo médio,
bloqueio de estoque negativo com lock de linha no PostgreSQL (testado com 8 requisições simultâneas), pedidos de
compra com recebimento parcial, curva ABC, alertas e previsão de demanda escolhida por backtest de 5 modelos
(WAPE de 18,1% contra 21,4% do baseline). 74 testes, CI, Docker; front-end no GitHub Pages e API no Render.
**[Demo online](https://felipebarboza1990.github.io/smart-stock/)** (usuário `operador` ou `admin`, senha `demo1234`).

*Full-stack inventory system with a movement ledger, concurrency-safe stock, demand forecasting and auto-generated purchase orders.*

`React` `TypeScript` `Vite` `FastAPI` `PostgreSQL` `SQLAlchemy` `Docker` `GitHub Actions`

### [NeuroThay](https://github.com/FelipeBarboza1990/neurothay)
Plataforma SaaS para clínicas multidisciplinares acompanharem crianças neurodivergentes: plano
terapêutico versionado, registro de sessões, evolução, agenda com checagem de conflito, portal dos pais,
login em duas etapas e isolamento entre clínicas com **Row-Level Security** no PostgreSQL.
[Protótipo navegável](https://felipebarboza1990.github.io/neurothay/).

*Multi-tenant SaaS for therapy clinics, with versioned care plans, scheduling, progress tracking and RLS.*

`FastAPI` `PostgreSQL RLS` `Next.js` `TypeScript` `OpenAPI` `LGPD`

### [API de Gestão de Clientes](https://github.com/FelipeBarboza1990/api-gestao-clientes)
Back-office de uma hospedagem: CRUD, login JWT e endpoint de MRR, churn e inadimplência.
47 testes, 97% de cobertura.

*REST API with JWT auth and SaaS business metrics (MRR, churn, delinquency).*

`FastAPI` `SQLAlchemy` `PostgreSQL` `pytest`

### [Previsão da Carga de Energia](https://github.com/FelipeBarboza1990/previsao-carga-energia)
Previsão de 30 dias da carga do Sudeste/Centro-Oeste com dados do ONS: SARIMAX com MAPE de 3,9%
contra 4,9% do baseline em 12 janelas de backtest.

*30-day electricity load forecast; SARIMAX beats the baseline in walk-forward backtesting.*

`statsmodels` `scikit-learn` `time series`

---

## 🛠️ Stack

| Área | Ferramentas |
|---|---|
| Back-end e APIs | Python, FastAPI, SQLAlchemy, Alembic, Pydantic, APIs REST, JWT |
| Banco de dados | PostgreSQL, SQLite, DuckDB, SQL (window functions, modelagem estrela) |
| Dados e BI | Pandas, dbt, Power BI, Excel/openpyxl, Streamlit |
| Machine learning e IA | scikit-learn, statsmodels, NLP com TF-IDF, Google Gemini API |
| Front-end | JavaScript, HTML/CSS, React, Next.js, TypeScript |
| Qualidade e entrega | pytest, Ruff, Git, GitHub Actions (CI), Docker, Render, GitHub Pages |

Nível declarado: Python e Pandas intermediário; SQL e Power BI em evolução. As demais ferramentas
foram usadas nos projetos listados aqui, cada um com código, testes e documentação públicos.

---

## 📂 Outros projetos · More projects

**Dados e SQL**
[Painel de Segurança Pública do RJ](https://github.com/FelipeBarboza1990/painel-seguranca-rj) ·
[Análise de E-commerce com SQL](https://github.com/FelipeBarboza1990/analise-ecommerce-sql) ·
[Preços de Combustíveis no RJ](https://github.com/FelipeBarboza1990/precos-combustiveis-rj) ·
[Acidentes nas Rodovias Federais do RJ](https://github.com/FelipeBarboza1990/acidentes-rodovias-rj) ·
[Cota Parlamentar dos Deputados do RJ](https://github.com/FelipeBarboza1990/cota-parlamentar-rj) ·
[Mapa do Ideb no RJ](https://github.com/FelipeBarboza1990/mapa-ideb-rj)

**Engenharia de dados e automação**
[Monitor de Indicadores Econômicos (API do BCB)](https://github.com/FelipeBarboza1990/monitor-indicadores-bcb) ·
[Monitor de Vagas de Dados](https://github.com/FelipeBarboza1990/monitor-vagas-dados) ·
[Inflação (IPCA) com dbt](https://github.com/FelipeBarboza1990/inflacao-ipca-dbt) ·
[Monitor de Dengue da Baixada](https://github.com/FelipeBarboza1990/monitor-dengue-baixada) ·
[Relatório de Produção de Obra](https://github.com/FelipeBarboza1990/relatorio-producao-obra) ·
[Relatório de Desemprego em Excel](https://github.com/FelipeBarboza1990/relatorio-desemprego-excel)

**Machine learning**
[Classificador de Chamados de Suporte](https://github.com/FelipeBarboza1990/classificador-chamados-suporte)

**Front-end**
[Site para servidor de Lineage 2 (projeto pessoal)](https://github.com/FelipeBarboza1990/l2smorly-site)

Todos os projetos em Python têm testes automatizados rodando no GitHub Actions.

---

## 📊 GitHub

<p>
  <img height="180" src="profile-summary-card-output/default/3-stats.svg" alt="Estatísticas do GitHub de Felipe Barboza">
  <img height="180" src="profile-summary-card-output/default/1-repos-per-language.svg" alt="Linguagens por repositório">
</p>

<sub>Cartões gerados diariamente por GitHub Actions neste repositório.</sub>

## 📫 Contato · Contact

[Portfólio](https://felipebarboza1990.github.io) · [LinkedIn](https://www.linkedin.com/in/felipe-barboza) · [felipebarboza01@gmail.com](mailto:felipebarboza01@gmail.com)

Aberto a vagas de **Desenvolvedor Python Júnior, Desenvolvedor de Software Júnior, Desenvolvedor de APIs,
Analista de Sistemas Júnior, Analista de Dados Júnior e Analista de BI Júnior**, híbrido no Rio de Janeiro
ou remoto. · *Open to junior software, Python, API, data and BI roles (hybrid in Rio de Janeiro or remote).*
