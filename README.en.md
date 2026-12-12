<p align="center">
  <img src="docs/logo.svg" width="76" alt="" />
</p>

<h1 align="center">ETL with Python</h1>

<p align="center">Turn sample CSV records into personalized messages using synthetic data.</p>

<p align="center">
  <a href="docs/GUIA.md">Technical guide (PT)</a> ·
  <a href="README.md">Português</a>
</p>

<p align="center">
  <a href="https://github.com/odevfigueiredo/etl-ia-generativa-python/actions/workflows/ci.yml"><img src="https://github.com/odevfigueiredo/etl-ia-generativa-python/actions/workflows/ci.yml/badge.svg?branch=main" alt="Latest check result" /></a>
</p>

## Data flow

- The extraction step reads the file and checks each record’s structure.
- The transformation step builds prompts and simulates language model responses locally.
- Results are saved in a second CSV file. The demo requires no API keys.
