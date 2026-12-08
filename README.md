# DataFlow Analytics — Sales ETL & Data Quality

[![CI](https://github.com/dudxzz-25/dataflow-analytics/actions/workflows/ci.yml/badge.svg)](https://github.com/dudxzz-25/dataflow-analytics/actions/workflows/ci.yml)

A reproducible sales data pipeline that converts raw CSV files into clean, structured data for SQL analytics.

**Business use case:** reduce manual preparation of recurring sales reports and establish a consistent data foundation for dashboards.

## What is implemented

- Customer, product, order and order-item ingestion.
- Data cleaning, deduplication, numeric and date normalization, referential checks.
- SQLite schema with constraints and indexes, plus analytical SQL queries.
- Automated unit tests for transformation and loading.

**Stack:** Python, Pandas, SQLite, SQL, unittest.

## Run locally

```bash
pip install -r requirements.txt
python scripts/generate_data.py
python src/etl.py
python -m unittest discover -s tests -v
```

The generated database is `data/processed/dataflow.db`. Explore it using [analytics.sql](sql/analytics.sql).

**Scope:** demonstration data and local batch processing. Validate reconciliation and use staging before adapting to live business data.

[Leia a documentação em português](#português-brasil)

---

## Português (Brasil)

# DataFlow Analytics

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-ETL-3776AB?logo=python&logoColor=white">
  <img alt="Pandas" src="https://img.shields.io/badge/Pandas-Data-150458?logo=pandas&logoColor=white">
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-SQL-003B57?logo=sqlite&logoColor=white">
  <a href="https://github.com/dudxzz-25/dataflow-analytics/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/dudxzz-25/dataflow-analytics/actions/workflows/ci.yml/badge.svg"></a>
</p>


[![CI](https://github.com/dudxzz-25/dataflow-analytics/actions/workflows/ci.yml/badge.svg)](https://github.com/dudxzz-25/dataflow-analytics/actions/workflows/ci.yml)

Pipeline ETL de vendas construído com **Python, Pandas e SQL**. O projeto simula uma pequena operação comercial, trata dados brutos, aplica validações de qualidade, carrega um banco SQLite e disponibiliza consultas analíticas para exploração.

## 🎯 Objetivo

Demonstrar um fluxo de dados reproduzível:

```text
CSV bruto → validação e limpeza → transformação → SQLite → consultas analíticas
```

## 🛠️ Stack

**Python · Pandas · SQLite · SQL · unittest**

## ✅ O que o projeto demonstra

- limpeza de dados ausentes e duplicados;
- normalização de datas e valores monetários;
- validação de chaves e integridade referencial;
- criação de schema relacional e índices;
- carga transacional em banco SQL;
- geração de métricas de faturamento, ticket médio, clientes e produtos;
- testes automatizados do fluxo de transformação e carga.

## 📂 Estrutura

```text
dataflow-analytics/
├── data/
│   ├── raw/
│   └── processed/
├── scripts/
│   └── generate_data.py
├── sql/
│   └── analytics.sql
├── src/
│   └── etl.py
├── tests/
│   └── test_etl.py
├── requirements.txt
└── README.md
```

## ▶️ Como executar

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python scripts/generate_data.py
python src/etl.py
```

O banco é criado em `data/processed/dataflow.db` e os CSVs tratados ficam em `data/processed/`.

### Consultas analíticas

```bash
sqlite3 data/processed/dataflow.db < sql/analytics.sql
```

### Testes

```bash
python -m unittest discover -s tests -v
```

## 🧠 Decisões técnicas

- chaves inválidas são filtradas antes da carga para preservar integridade referencial;
- itens repetidos dentro do mesmo pedido são agregados antes da persistência;
- o pipeline gera saídas intermediárias em CSV para facilitar auditoria e inspeção;
- os dados do projeto são sintéticos e voltados exclusivamente a estudo e portfólio.

---

Desenvolvido por **Eduardo de Toledo Dias**.

[Portfólio](https://dudxzz-25.github.io/portfolio-web/) · [GitHub](https://github.com/dudxzz-25) · [LinkedIn](https://www.linkedin.com/in/eduardo-de-toledo-dias-880b9834b/)

## Segurança, qualidade e limitações operacionais

Na carga de itens repetidos, o preço unitário é ponderado pela quantidade para preservar o valor total das linhas, em vez de usar média simples. O SQLite é uma base de demonstração; a carga recria tabelas. Antes de usar dados reais, trabalhe em staging e reconcilie contagens, chaves e valores.
