# 📊 Análise Estatística de Produtos de Supermercado

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-0.13-teal)
![Plotly](https://img.shields.io/badge/Plotly-5.x-3F4F75?logo=plotly&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)

---

## 📌 Sobre o Projeto

Análise estatística exploratória aplicada a um dataset de produtos de um supermercado chileno.  
O objetivo é extrair insights sobre preços, descontos e comportamento por categoria, utilizando métricas descritivas e visualizações.

Este projeto é parte do **Módulo 13 – Fundamentos da Descoberta de Dados** do curso de Ciência de Dados da EBAC.

---

## 🎯 Objetivos

- Calcular média e mediana de preços por categoria e identificar discrepâncias
- Analisar o desvio padrão por categoria para detectar variabilidade
- Identificar e visualizar outliers via boxplot
- Comparar a média de descontos entre categorias com gráficos de barras
- Construir um mapa de calor interativo cruzando categoria e marca

---

## 📂 Estrutura do Repositório

```
supermarket-eda/
├── Profissao Cientista de Dados M13 Projeto.ipynb   # Notebook principal
├── MODULO7_PROJETOFINAL_BASE_SUPERMERCADO.csv       # Dataset
└── README.md
```

---

## 🔍 Dataset

| Campo          | Descrição                                   |
|----------------|---------------------------------------------|
| `Title`        | Nome do produto                             |
| `Marca`        | Marca do produto                            |
| `Preco_Normal` | Preço sem desconto                          |
| `Preco_Desconto` | Preço com desconto aplicado               |
| `Preco_Anterior` | Preço anterior ao desconto atual          |
| `Desconto`     | Total de desconto aplicado                  |
| `Categoria`    | Categoria do produto (Beleza, Lácteos, etc.)|

> Produtos sem desconto possuem valor `0` nas colunas de desconto.

---

## 📈 Principais Análises

### 1. Média vs Mediana por Categoria
Categorias onde a média supera a mediana indicam assimetria positiva — presença de produtos de alto valor puxando a média para cima.

### 2. Desvio Padrão
A categoria **Lácteos** apresentou o maior desvio padrão, indicando grande variação de preço dentro da categoria.

### 3. Boxplot de Outliers
O boxplot de Lácteos revelou outliers significativos — alguns produtos com preços muito acima do intervalo típico (acima de 2.500–5.000), sugerindo produtos premium que distorcem a análise.

### 4. Mapa de Calor Interativo
Cruzamento de Categoria × Marca com média de desconto, construído com Plotly Express para análise interativa.

---

## 🛠️ Tecnologias Utilizadas

| Biblioteca   | Uso                                     |
|--------------|-----------------------------------------|
| `pandas`     | Manipulação e agregação de dados        |
| `numpy`      | Cálculos estatísticos                   |
| `matplotlib` | Gráficos base                           |
| `seaborn`    | Boxplots e gráficos de barras           |
| `plotly`     | Mapa de calor interativo                |

---

## ▶️ Como Executar

```bash
# Clone o repositório
git clone https://github.com/Alnit4k/supermarket-eda.git
cd supermarket-eda

# Instale as dependências
pip install pandas numpy matplotlib seaborn plotly

# Abra o notebook
jupyter notebook
```

---

## 👤 Autor

**Misael** — Estudante de Ciência de Dados pela EBAC  
[GitHub](https://github.com/Alnit4k)
