# PNAD COVID Data Pipeline 🧬

[![Python](https://img.shields.io/badge/Python-3.10-blue)](https://www.python.org/)
[![AWS S3](https://img.shields.io/badge/AWS-S3-orange)](https://aws.amazon.com/s3/)
[![Parquet](https://img.shields.io/badge/Format-Parquet-lightgrey)](https://parquet.apache.org/)
[![Power BI](https://img.shields.io/badge/BI-Power%20BI-yellow)](https://powerbi.microsoft.com/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

---

## 🧩 Descrição

Este projeto implementa uma **arquitetura de dados em camadas** (Bronze, Silver e Gold) para a curadoria e análise dos microdados da **PNAD COVID 2020**. O pipeline de dados realiza extração, transformação e carregamento (ETL), gerando conjuntos de dados prontos para análise e visualização em ferramentas de BI.

---

## 🎯 Objetivo

- Estruturar um pipeline de dados **escalável e reprodutível**;
- **Transformar** e **padronizar** os microdados brutos da PNAD COVID;
- **Gerar datasets analíticos** limpos e prontos para visualizações;
- Demonstrar boas práticas de **Engenharia de Dados** (Lakehouse).

---

## 📐 Arquitetura de Dados (Lakehouse)

- **Bronze (CSV)** — dados brutos exatamente como recebidos das fontes originais (PNAD COVID: **Julho, Agosto e Setembro/2020**). Camada imutável e histórica;
- **Silver (Parquet)** — dados limpos, transformados e padronizados; formato colunar otimizado, **fonte de verdade** para consumo analítico;
- **Gold (CSV)** — dados agregados e modelados (dimensões e fatos) prontos para **BI** (ex.: Power BI).

**Armazenamento (exemplo real de estrutura no S3):**
- `s3://tech-challenge-pnad-covid/pnad_covid/bronze/2020/`
- `s3://tech-challenge-pnad-covid/pnad_covid/silver/2020/`
- `s3://tech-challenge-pnad-covid/pnad_covid/gold/2020/`

---

## 🧰 Pipeline ETL – Curadoria

1. **Extração (Extract)**
   - Leitura dos CSVs brutos (Julho, Agosto, Setembro/2020);
   - Seleção de colunas de interesse para otimizar memória e processamento.

2. **Transformação (Transform)**
   - **Seleção e Renomeação de Variáveis**: códigos como `A002`, `B0011` passam a nomes legíveis (ex.: `idade`, `teve_febre`);
   - **Mapeamento e Limpeza**: transformação de códigos (ex.: `1` → "Homem", `2` → "Mulher"), padronização de UF, escolaridade, sintomas etc.;
   - **Consolidação**: união dos meses em um único DataFrame, garantindo consistência de esquema (criação de colunas ausentes com nulos);
   - **Silver/Parquet**: gravação do dataset curado em `PNAD_COVID_curado.parquet`.

3. **Carregamento (Load)**
   - Publicação dos artefatos em S3 por camada (Bronze/Silver/Gold).

4. **Camada Gold – Datasets Analíticos (CSV)**
   - **Dimensões**:
     - `gold_escolaridade.csv`: total por nível de escolaridade × status do teste de COVID;
     - `gold_sexo.csv`: total por sexo × status do teste de COVID;
     - `gold_municipio.csv`: total por capital × status do teste de COVID.
   - **Sintomas**:
     - `gold_sintomas_geral.csv`: consolidado (Sim/Não/Não sabe) × status do teste;
     - `gold_sintoma_*.csv`: tabelas individuais por sintoma (ex.: `febre`, `tosse` etc.).

---

## 🗂️ Estrutura Sugerida do Repositório

```
├── bronze/
│   └── 2020/                # CSVs originais (raw)
├── silver/
│   └── 2020/                # Dataset curado (Parquet)
├── gold/
│   └── 2020/                # Datasets analíticos (CSV)
├── notebooks/
│   └── Curar_Dados.ipynb    # Orquestra a curadoria end-to-end
├── scripts/
│   ├── extract.py
│   ├── transform.py
│   └── load.py
├── README.md
└── requirements.txt
```

> **Observação**: O notebook `Curar_Dados.ipynb` é responsável por orquestrar todas as etapas (Extract → Transform → Load).

---

## ▶️ Como Executar (Exemplo)

1. **Clonar o repositório**:
   ```bash
   git clone https://github.com/gustmacena/pnad-covid-data-pipeline.git
   cd pnad-covid-data-pipeline
   ```

2. **Criar ambiente e instalar dependências**:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate   # Windows
   pip install -r requirements.txt
   ```

3. **Executar a curadoria** (via notebook ou scripts):
   - Notebook: abrir `notebooks/Curar_Dados.ipynb` e executar todas as células;
   - Scripts:
     ```bash
     python scripts/extract.py
     python scripts/transform.py
     python scripts/load.py
     ```

4. **Verificar artefatos gerados** nas pastas `bronze/`, `silver/` e `gold/` (ou nos caminhos S3 correspondentes).

---

## 📊 Possibilidades de Análise (exemplos)

- Total de pessoas por **sexo**, **escolaridade** e **capital/interior** × status do teste de COVID;
- Consolidação de **sintomas** (Sim/Não/Não sabe) por estratos;
- Consumo direto em **Power BI** (import ou DirectQuery via S3/Athena).

---

## 📦 Requisitos (exemplo)

- Python 3.10+
- Pandas, PyArrow/fastparquet
- (Opcional) Boto3 para integração S3
- Jupyter (se executar via notebook)

> Instale via `pip install -r requirements.txt`

---

## 🧑‍💻 Autoria & Contato

Desenvolvido por **Gustavo Macena**  
[LinkedIn](https://www.linkedin.com/in/gustavo-macena/)

---

## 📄 Licença

Este projeto está sob a licença **MIT** — consulte o arquivo [LICENSE](LICENSE) para mais detalhes.
