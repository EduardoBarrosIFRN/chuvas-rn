# Chuvas RN

Projeto de análise de dados de precipitação pluviométrica em municípios do Rio Grande do Norte, desenvolvido na disciplina de **Versionamento de Código** (IFRN).

## Estrutura do projeto

- `analise.py` — Script em Python que calcula a média de precipitação (`precipitacao_mm`) por município.
- `dados/chuvas_rn.csv` — Base de dados com registros de chuvas por município e data.
- `.gitignore` — Arquivos e pastas locais ignorados no versionamento (`.venv`, `.env`, `__pycache__/`, `modelos`).

## Pré-requisitos

- Python 3.10+
- `pandas`

## Como executar

1. Clone o repositório:
   ```bash
   git clone git@github.com:EduardoBarrosIFRN/chuvas-rn.git
   cd chuvas-rn
   ```

2. Crie e ative o ambiente virtual:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. Instale o `pandas` e execute a análise:
   ```powershell
   pip install pandas
   python analise.py
   ```

## Dados

O arquivo `dados/chuvas_rn.csv` contém registros de precipitação (em milímetros) para municípios do RN (Pau dos Ferros, Natal, Mossoró, Caicó e Currais Novos).

## Autor

**Eduardo Barros** — IFRN
