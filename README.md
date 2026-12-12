<p align="center">
  <img src="docs/logo.svg" width="76" alt="" />
</p>

<h1 align="center">ETL com Python</h1>

<p align="center">Transforme registros de um CSV em mensagens personalizadas com dados fictícios.</p>

<p align="center">
  <a href="docs/GUIA.md">Guia técnico</a> ·
  <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/odevfigueiredo/etl-ia-generativa-python/actions/workflows/ci.yml"><img src="https://github.com/odevfigueiredo/etl-ia-generativa-python/actions/workflows/ci.yml/badge.svg?branch=main" alt="Resultado da validação" /></a>
</p>

## Fluxo de dados

- A extração lê o arquivo e verifica a estrutura dos registros.
- A transformação prepara as instruções e simula localmente as respostas de um modelo de linguagem.
- O resultado vai para um segundo CSV. A demonstração dispensa chaves de API.
