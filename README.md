<div align="center">

# Renato Leone

### Analista de Dados e BI · IA aplicada a dados

**Do dado bruto à decisão:** SQL, dashboards e agentes de IA que tornam a informação confiável.

[Site](https://www.renatoleone.com.br) · [LinkedIn](https://www.linkedin.com/in/rrleone) · [Currículo (PDF)](https://drive.google.com/file/d/1W8XVD_HOJzfzwnhf5cVOLK6sy-A33mQ4/view?usp=sharing) · [E-mail](mailto:rleone@renatoleone.com.br) · [English version](#english)

</div>

---

## Sobre mim

Analista de Dados e BI com mais de 25 anos de carreira entre docência técnica (SENAI-SP) e gestão de contas, clientes e projetos. Pós-graduado em Ciência de Dados e Inteligência Artificial. Construo projetos de ponta a ponta com SQL, Python, PostgreSQL e Power BI, além de agentes de IA voltados à qualidade dos dados e à análise em linguagem natural.

- 🎯 Busco oportunidades como **Analista de Dados ou BI**, e estou aberto a **Engenharia de Dados, Data Quality e IA aplicada**
- 🤖 Em foco agora: **agentes de IA** para qualidade de dados e Text-to-SQL, com remediação assistida (human-in-the-loop)
- 💬 Converse comigo sobre: qualidade de dados, Power BI, Text-to-SQL e IA aplicada a dados e BI

---

## Tecnologias

<div align="center">

<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square" alt="SQL"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL"/>
<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI"/>
<img src="https://img.shields.io/badge/DAX-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="DAX"/>
<img src="https://img.shields.io/badge/Power%20Query-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power Query"/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy"/>
<img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy"/>
<img src="https://img.shields.io/badge/SQLGlot-34495E?style=flat-square" alt="SQLGlot"/>
<img src="https://img.shields.io/badge/Groq%20LLM-F55036?style=flat-square" alt="Groq LLM"/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit"/>
<img src="https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="Pytest"/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git"/>

</div>

---

## O que eu faço

| Área | Entrega |
|---|---|
| **Analytics & BI** | Consultas SQL, KPIs, análise exploratória, dashboards em Power BI (DAX e Power Query) |
| **Preparação de dados** | Modelagem, ETL, integração, limpeza e padronização |
| **Qualidade de dados** | Profiling, validações, tratamento de inconsistências, auditoria e remediação assistida |
| **IA aplicada a dados** | Agentes de IA para qualidade de dados, Text-to-SQL e geração de relatórios |

---

## IA aplicada a dados

> Projetos autorais e proprietários: apresento finalidades e capacidades, sem código-fonte, regras internas, prompts ou algoritmos.
>
> Os projetos utilizam dados públicos ou fictícios, adotados para fins de demonstração. Os números apresentados refletem essas bases e não representam resultados de nenhuma empresa em que atuei.

### 🛡️ DQA · Data Quality Agent V2 (Agente de Qualidade de Dados)
**Avalia a qualidade das bases e propõe correções com aprovação humana.**

Identifica e trata problemas de qualidade antes que cheguem às análises e aos processos de negócio.

- **Ingestão** de CSV, XLSX, XLS e Parquet
- **Data profiling** de distribuições e padrões
- **Validação multidimensional:** completude, unicidade, validade, consistência e integridade referencial
- **Remediação assistida** com aprovação humana
- **Rastreabilidade:** histórico de execuções e evidências para auditoria
- **Validação:** 351 testes automatizados aprovados; homologação com 10 tabelas e 104.550 registros analisados

🖼️ [Galeria de imagens](https://github.com/rrleone/rrleone/tree/main/docs/images/data-quality-agent) · ▶️ [Apresentação (filme)](https://drive.google.com/file/d/1VX3RV425HV8tng-hXs8PsNT8Y8GWpET3/view?usp=drive_link) · 🧩 [Versão pública V1 (código aberto)](https://github.com/rrleone/Agente_IA_DataQuality_Groq)

### 💬 DIA · Data Intelligence Agent (Agente de Inteligência de Dados)
**Transforma perguntas em linguagem natural em consultas SQL validadas.**

Reduz a barreira técnica para explorar dados e devolve respostas claras para o negócio.

- **Text-to-SQL** com validação antes da execução
- **Fontes:** PostgreSQL ou CSV externo, com avaliação de estrutura e qualidade
- **Resultados** em tabelas, indicadores, gráficos e síntese de insights, com resposta em até 4 s
- **Relatórios** em PDF e JSON, com histórico das análises
- **Interface** em Streamlit

🖼️ [Galeria de imagens](https://github.com/rrleone/rrleone/tree/main/docs/images/data-intelligence-agent) · ▶️ [Apresentação (filme)](https://drive.google.com/file/d/1SQ-MrLiSQcp9OO2W-V3G-Ce9NzNF4Wf4/view?usp=drive_link)

### 🔗 Como se complementam

```mermaid
flowchart LR
    A[Fontes de dados] --> B[Preparação e ETL]
    B --> C[DQA<br/>avalia, diagnostica, remedia]
    C --> D[Dados confiáveis]
    D --> E[DIA<br/>perguntas, SQL, insights]
    E --> F[Decisão]
```

---

## Projetos de BI e Analytics

Projetos de ponta a ponta, da preparação dos dados aos dashboards.

> Os projetos utilizam dados públicos ou fictícios, adotados para fins de demonstração. Os números apresentados refletem essas bases e não representam resultados de nenhuma empresa em que atuei.

| Área | Projeto | Foco | Links |
|---|---|---|---|
| 🛒 E-commerce | **Olist E-commerce Analytics** | Vendas, logística, avaliações e clientes recorrentes (SQL, PostgreSQL, Power BI) | [Galeria](https://www.renatoleone.com.br/olist-ecommerce-analytics-galeria-do-projeto) · [Repositório](https://github.com/rrleone/Olist_Ecommerce_Analytics) |
| 📉 Clientes | **Customer Churn Analytics** | Churn e segmentação de clientes; regressão logística com ROC-AUC de 0,84 (Python, Power BI) | [Repositório](https://github.com/rrleone/Customer_Churn_Analytics) |
| 🧺 Varejo | **Market Basket Analysis** | Regras de associação (Apriori), recompra e cross-selling (Python) | [Galeria](https://www.renatoleone.com.br/market-basket-analysis-galeria) · [Repositório](https://github.com/rrleone/Market_Basket_Analysis) |
| 💰 Finanças | **FinVERTEX Analytics** | Receitas, despesas, contas a pagar e receber, fluxo de caixa e orçado vs. realizado | [Galeria](https://www.renatoleone.com.br/finvertex-analytics-galeria) · [Repositório](https://github.com/rrleone/FinVERTEX_Analytics) |
| 👥 RH | **People Analytics RH** | Indicadores de RH e planejamento da força de trabalho | [Galeria](https://www.renatoleone.com.br/people-analytics-rh-galeria-do-projeto) · [Repositório](https://github.com/rrleone/People_Analytics_RH) |

### Outros projetos no GitHub

| Área | Projeto | Foco | Links |
|---|---|---|---|
| 🛍️ E-commerce | **NexoCommerce Analytics** | Vendas por canal, categoria e produto, pedidos e entregas, com ETL e validação em Python e quarentena de registros (Python, Power BI, DAX) | [Repositório](https://github.com/rrleone/NexoCommerce_Analytics) |
| 📊 Comercial | **PrimeCommerce BI** | Faturamento por canal, categoria, vendedor e cliente, com tratamento de qualidade no Power Query (Power BI, DAX) | [Repositório](https://github.com/rrleone/PrimeCommerce_BI) |

👉 Galerias dos projetos em **[renatoleone.com.br/projetos](https://www.renatoleone.com.br/projetos)**.

---

## Contato

- 🌐 [renatoleone.com.br](https://www.renatoleone.com.br)
- 💼 [LinkedIn](https://www.linkedin.com/in/rrleone)
- 📄 [Currículo (PDF)](https://drive.google.com/file/d/1W8XVD_HOJzfzwnhf5cVOLK6sy-A33mQ4/view?usp=sharing)
- ✉️ [rleone@renatoleone.com.br](mailto:rleone@renatoleone.com.br)

---

<a id="english"></a>
## 🇬🇧 English

**Data & BI Analyst · AI applied to data** · São Paulo, Brazil

From raw data to decisions: SQL, dashboards and AI agents that make information reliable. 25+ years of experience across technical teaching and account and project management; postgraduate degree in Data Science and AI.

- **DQA · Data Quality Agent V2:** profiling, multidimensional validation, human-approved remediation and audit trail (351 automated tests).
- **DIA · Data Intelligence Agent:** natural language to validated SQL, with charts, insights and reports.
- **BI & Analytics:** Olist E-commerce, Customer Churn, Market Basket, FinVERTEX and People Analytics, plus NexoCommerce and PrimeCommerce on GitHub.

Both AI agents are proprietary, so the source code is not public. All projects use public or fictitious data for demonstration purposes; the figures shown reflect those datasets and do not represent results from any company I have worked for.

Get in touch: [LinkedIn](https://www.linkedin.com/in/rrleone) · [Website](https://www.renatoleone.com.br) · [Email](mailto:rleone@renatoleone.com.br)
