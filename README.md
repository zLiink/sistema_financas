# 📈 Projeto de Finanças em Python

Projeto desenvolvido em **Python** para análise de investimentos, construção de carteira, comparação com benchmarks, análise de risco e indicadores técnicos utilizando dados do mercado financeiro em tempo real.

## 🚀 Funcionalidades

- 📊 Coleta de cotações de ativos financeiros
- 💰 Construção de carteira de investimentos
- 📈 Comparação de performance com benchmarks
- 📉 Cálculo de rentabilidade
- 🔥 Análise de correlação e risco
- 📌 Indicadores técnicos (Médias Móveis)
- 🕯️ Visualização com gráfico candlestick
- 🎨 Gráficos interativos com Plotly

---

## 🛠️ Tecnologias Utilizadas

- **Python**
- **Pandas**
- **NumPy**
- **Plotly**
- **yFinance**
- **Jupyter Notebook**

---

## 📦 Instalação

Clone o repositório:

```bash
git clone https://github.com/seu-usuario/nome-do-repositorio.git
```

Entre na pasta:

```bash
cd nome-do-repositorio
```

Instale as dependências:

```bash
pip install yfinance pandas numpy plotly nbformat
```

---

## 📁 Estrutura do Projeto

```txt
📦 projeto-financas
 ┣ 📜 projeto_financas.ipynb
 ┣ 📜 README.md
 ┗ 📜 requirements.txt (opcional)
```

---

## 📊 Parte 1 — Construção da Carteira

O projeto busca cotações históricas de ativos utilizando a biblioteca **yFinance**.

### Ativos utilizados:

- ITUB4.SA (Itaú)
- PETR4.SA (Petrobras)
- VALE3.SA (Vale)
- IVVB11.SA (ETF do S&P500)

Também são utilizados benchmarks para comparação:

- **IBOVESPA** (`^BVSP`)
- **S&P500** (`^GSPC`)
- **Dólar** (`BRL=X`)
- **Ouro** (`GC=F`)

A carteira é montada considerando um valor investido em cada ativo.

---

## 📈 Parte 2 — Rentabilidade e Benchmarks

O sistema calcula a rentabilidade da carteira e compara com:

- 📌 IBOVESPA
- 🇺🇸 S&P500 convertido para Real
- 💵 Dólar
- 🥇 Ouro convertido para Real

Além disso, gera gráficos interativos para visualização da performance.

---

## ⚠️ Parte 3 — Análise de Risco

É realizada uma análise de risco através de:

- Correlação entre ativos
- Retornos logarítmicos diários
- Heatmap de correlação

Isso ajuda a entender o comportamento dos ativos dentro da carteira e seu nível de diversificação.

---

## 📉 Parte 4 — Análise Técnica

O projeto também realiza análise técnica de ações com:

### Indicadores:

- Média Móvel de **50 dias**
- Média Móvel de **200 dias**

### Visualizações:

- 🕯️ Gráfico **Candlestick**
- 📈 Tendência de preço
- Cruzamento de médias móveis

---

## 📷 Exemplo de Resultado

O projeto gera visualizações como:

- Gráficos de evolução da carteira
- Heatmap de correlação
- Candlestick com médias móveis
- Comparação de benchmarks

---

## 🎯 Objetivo do Projeto

Este projeto foi criado com fins de **aprendizado em análise financeira com Python**, explorando conceitos de:

- Mercado financeiro
- Data Science
- Visualização de dados
- Gestão de risco
- Análise quantitativa

---

## 👨‍💻 Autor

Desenvolvido por **Guilherme Link**

📌 Projeto para estudos de **Python aplicado a Finanças**.
