# ClearBank — Análise Financeira com Python

Projeto desenvolvido como desafio final do módulo **Análise de Dados e Inteligência de Negócios com IA** da Pós-Graduação em IA e Automação da RocketSeat.

## Descrição

Notebook Python que lê e valida um arquivo CSV de transações bancárias, agrupa os dados por mês, calcula métricas financeiras, sinaliza movimentações suspeitas e exporta o resultado em JSON.

## Como executar

1. Abra o arquivo `desafioFinal.ipynb` no [Google Colab](https://colab.research.google.com) ou Jupyter Notebook
2. Faça o upload do arquivo `transacoes.csv` na raiz do ambiente
3. Execute todas as células em ordem (do início ao fim)

## O que o notebook gera

- Relatório formatado no terminal com métricas mensais (crédito, débito, saldo, média, maior e menor valor)
- Identificação de transações suspeitas (acima de R$ 10.000,00)
- Arquivo `relatorio.json` com o resumo completo da análise
- Arquivo `grafico.png` com o gráfico de saldo mensal (crédito − débito)
<img width="700" alt="Gráfico de Saldo Mensal ClearBank" src="https://github.com/user-attachments/assets/2e518b92-eed7-4396-aac7-fa6120fce904" />

## Requisitos

- Python 3.10 ou superior
- Bibliotecas: `csv`, `json`, `datetime` (nativas), `pandas` e `matplotlib` (opcionais)

Para instalar as opcionais:
```pip install pandas matplotlib```
