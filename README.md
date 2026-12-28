# Olá, eu sou o Felipe Barboza 👋

**Analista de Dados Júnior** · Python · SQL · Power BI · Pandas · Automação com APIs
Formado em Análise e Desenvolvimento de Sistemas (Estácio, 2026) · Nova Iguaçu, RJ

Transformo dados operacionais em informação para decisão. Antes de chegar aos dados, passei mais de 10 anos no controle operacional de obras e produção. Desde 2020 administro a TS3 Smart, minha empresa de hospedagem de servidores de comunicação. Por isso sempre começo pelo problema do negócio.

### 🛠️ Stack

| Área | Ferramentas | Nível |
|---|---|---|
| Dados | Python, Pandas | intermediário |
| Banco de dados | SQL (SQLite, PostgreSQL) | básico, em evolução |
| BI | Power BI, Excel | básico |
| Automação e APIs | requests, APIs REST, FastAPI, GitHub Actions, openpyxl, pytest | usados nos projetos abaixo |
| Engenharia e ML | DuckDB, dbt, scikit-learn, statsmodels, Streamlit | usados nos projetos abaixo |
| Geodados | geopandas, folium | usados nos projetos abaixo |
| Desenvolvimento | Java, Node.js, React Native | base acadêmica |
| Ferramentas | Git, GitHub, Jupyter, VS Code | |

### 📌 Projetos

**Análise de dados e SQL**

- **[Painel de Segurança Pública do RJ](https://github.com/FelipeBarboza1990/painel-seguranca-rj)**: ETL com as estatísticas criminais mensais do ISP-RJ (2014–2026), modelo estrela em SQL e 10 análises, com recorte para Nova Iguaçu e a Baixada Fluminense. `Python` `Pandas` `SQL` `pytest`
- **[Análise de E-commerce com SQL](https://github.com/FelipeBarboza1990/analise-ecommerce-sql)**: 14 perguntas de negócio sobre 96 mil pedidos da Olist, de receita e RFM a atraso de entrega × nota do cliente. `SQL` `DuckDB` `window functions`
- **[Preços de Combustíveis no RJ](https://github.com/FelipeBarboza1990/precos-combustiveis-rj)**: 122 mil coletas da ANP (2024–2026), Baixada × capital, dispersão entre postos e a regra dos 70% do etanol. `Python` `SQL` `SQLite`
- **[Acidentes nas Rodovias Federais do RJ](https://github.com/FelipeBarboza1990/acidentes-rodovias-rj)**: dados da PRF (2021–2026), trechos mais letais, mapa de calor hora × dia e letalidade à noite. `Python` `SQL` `matplotlib`
- **[Cota Parlamentar dos Deputados do RJ](https://github.com/FelipeBarboza1990/cota-parlamentar-rj)**: gastos da CEAP (2024–2026) por categoria, fornecedor e mês, com regras simples que listam pontos para verificar. `Python` `SQL` `Pandas`
- **[Mapa do Ideb no RJ](https://github.com/FelipeBarboza1990/mapa-ideb-rj)**: Ideb do INEP (2005–2025) nos 92 municípios do RJ, Baixada × capital × interior, com [mapa interativo](https://felipebarboza1990.github.io/mapa-ideb-rj/) no GitHub Pages. `Python` `geopandas` `folium`

**Engenharia de dados e automação**

- **[Monitor de Indicadores Econômicos](https://github.com/FelipeBarboza1990/monitor-indicadores-bcb)**: coleta diária de dólar, Selic e IPCA na API do Banco Central, histórico em SQLite, relatório com alerta e automação no GitHub Actions. `Python` `API REST` `SQLite` `GitHub Actions`
- **[Monitor de Vagas de Dados](https://github.com/FelipeBarboza1990/monitor-vagas-dados)**: coleta diária das vagas públicas da Gupy e das habilidades pedidas em cada nível. `Python` `SQLite` `regex` `GitHub Actions`
- **[Inflação (IPCA) com dbt](https://github.com/FelipeBarboza1990/inflacao-ipca-dbt)**: API SIDRA do IBGE → DuckDB → modelos dbt (staging, intermediate, marts) com 22 testes; RM Rio × Brasil. `dbt` `DuckDB` `Python`
- **[Monitor de Dengue da Baixada](https://github.com/FelipeBarboza1990/monitor-dengue-baixada)**: API do InfoDengue (2020–2026) com carga incremental, incidência por 100 mil e painel Streamlit. `Python` `SQL` `Streamlit`
- **[Relatório de Produção de Obra](https://github.com/FelipeBarboza1990/relatorio-producao-obra)**: automatiza o apontamento de produção que eu fazia à mão em obra: validação, KPIs e relatório em Excel (base sintética). `Python` `pandas` `openpyxl`
- **[Relatório de Desemprego em Excel](https://github.com/FelipeBarboza1990/relatorio-desemprego-excel)**: PNAD Contínua (2012–2026) pela API do SIDRA, gerando um Excel com KPIs, ranking das UFs e gráfico nativo, atualizado todo mês pelo GitHub Actions. `Python` `openpyxl` `GitHub Actions`

**Machine learning e back-end**

- **[Classificador de Chamados de Suporte](https://github.com/FelipeBarboza1990/classificador-chamados-suporte)**: triagem de chamados de uma hospedagem de servidores em 6 categorias, comparando 3 modelos (base sintética). `scikit-learn` `NLP` `Streamlit`
- **[API de Gestão de Clientes](https://github.com/FelipeBarboza1990/api-gestao-clientes)**: back-office de hospedagem com CRUD, login JWT e endpoint de MRR, churn e inadimplência; 47 testes, 97% de cobertura. `FastAPI` `SQLAlchemy` `PostgreSQL`
- **[Previsão da Carga de Energia](https://github.com/FelipeBarboza1990/previsao-carga-energia)**: previsão de 30 dias da carga do Sudeste/Centro-Oeste com dados do ONS (2018–2026); SARIMAX com MAPE de 3,9% contra 4,9% do baseline em 12 janelas de backtest. `statsmodels` `scikit-learn` `séries temporais`

### 📫 Contato

[LinkedIn](https://www.linkedin.com/in/felipe-barboza) · [felipebarboza01@gmail.com](mailto:felipebarboza01@gmail.com)
