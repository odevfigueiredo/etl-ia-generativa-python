# Explorando IA Generativa em um Pipeline ETL com Python

[![CI](https://github.com/odevfigueiredo/etl-ia-generativa-python/actions/workflows/ci.yml/badge.svg)](https://github.com/odevfigueiredo/etl-ia-generativa-python/actions/workflows/ci.yml)

## 📌 Visão Geral

Este exercício em Python lê um CSV, prepara prompts personalizados, simula as respostas de um modelo de linguagem e grava as mensagens em outro CSV. Todo o fluxo roda localmente com dados sintéticos.

- **Boas práticas de Engenharia de Dados:** modularização do código, validação de dados e tratamento de erros.  
- **Integração com IA generativa:** estruturação de prompts e simulação de respostas, com possibilidade de integração futura a APIs como OpenAI GPT.  
- **Testes automatizados:** garantia de qualidade e confiabilidade do código com `pytest`.  
- **Integração Contínua (CI):** pipeline configurada para rodar testes automaticamente via GitHub Actions.

---

## 🚀 Funcionalidades

- Extração de dados a partir de arquivos CSV estruturados.  
- Validação do schema e integridade dos dados.  
- Transformação com geração de prompts personalizados para IA.  
- Simulação da geração de mensagens personalizadas (facilmente substituível por chamada real a API de IA).  
- Carregamento dos dados processados em arquivo CSV final.  
- Testes unitários para cada etapa do pipeline.  
- Workflow de CI para execução automática dos testes.

---

## 📂 Estrutura do Projeto

```
etl-ia-generativa-python/
├── data/
│   ├── input/                # Arquivos CSV de entrada
│   └── output/               # Resultados do pipeline
├── src/                     # Código-fonte modular
│   ├── extract.py           # Extração de dados
│   ├── transform.py         # Transformação e IA
│   ├── load.py              # Carregamento de dados
│   └── main.py              # Orquestração do pipeline
├── tests/                   # Testes unitários com pytest
│   ├── test_extract.py
│   ├── test_transform.py
│   └── test_load.py
├── .github/
│   └── workflows/
│       └── ci.yml           # Configuração CI GitHub Actions
├── pyproject.toml           # Configuração do projeto e dependências
└── README.md                # Documentação do projeto
```

---

## ⚙️ Requisitos e Instalação

- Python 3.9 ou superior  
- Dependências listadas no `pyproject.toml`

### Instalação rápida

```bash
git clone https://github.com/odevfigueiredo/etl-ia-generativa-python.git
cd etl-ia-generativa-python
pip install -e .[dev]
```

---

## 🏃‍♂️ Como Executar o Pipeline

```bash
python -m src.main
```

O pipeline realizará as etapas de Extração, Transformação (geração de mensagens) e Carregamento dos dados no arquivo `data/output/mensagens_geradas.csv`.

---

## 🧪 Testes Automatizados

Para garantir a qualidade do código, use:

```bash
pytest
```

---

## 🔄 Integração Contínua (CI)

A cada push ou pull request para `main`, o GitHub Actions instala as dependências, executa `pytest` e processa o CSV de demonstração com `python -m src.main`.

## Privacidade e escopo

Use dados sintéticos nos CSVs de demonstração. Uma futura integração com um provedor de IA exige avaliar quais campos podem sair do ambiente local. O `pyproject.toml` declara um classificador MIT. A licença de distribuição ainda precisa de confirmação e de um arquivo correspondente.
