# 🚢 Offshore Logistics AI - Northwind Project 2026

![Status](https://img.shields.io/badge/Status-Finalizado-brightgreen)
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Framework](https://img.shields.io/badge/Interface-Streamlit-FF4B4B)

Este projeto utiliza a base de dados **Northwind Traders** para simular um ambiente de logística offshore, aplicando técnicas modernas de Ciência de Dados e Inteligência Artificial para otimizar o planejamento de fretes e identificar gargalos operacionais.

## 🎯 Objetivos do Projeto
* **Análise Exploratória (EDA):** Identificar padrões de custo e tempo de entrega em rotas internacionais.
* **Previsão de Custos:** Implementar um modelo de Machine Learning para estimar valores de frete com base no destino e sazonalidade.
* **Interface Decisória:** Disponibilizar um Data App para gestores realizarem simulações "What-If".

## 🛠️ Tecnologias Utilizadas
* **[Polars](https://pola.rs/):** Processamento de dados de alta performance (Rust-based).
* **[XGBoost](https://xgboost.readthedocs.io/):** Algoritmo de Gradient Boosting para regressão preditiva.
* **[Plotly](https://plotly.com/):** Gráficos dinâmicos e interativos.
* **[Streamlit](https://streamlit.io/):** Interface web para visualização de dados.

## 📊 Principais Insights
1. **Padrão de Pareto:** 20% das rotas de exportação representam 78% do custo logístico total.
2. **Eficiência de Navio:** A transportadora ID 3 apresenta a maior variabilidade de prazos, sugerindo riscos em cargas críticas.
3. **Sazonalidade:** Identificamos um aumento médio de 15% nos custos de frete durante os meses de inverno (simulando janelas climáticas offshore).



## 🚀 Como Executar
1. Clone o repositório:
   ```bash
   git clone [https://github.com/seu-usuario/offshore-logistics-ai.git](https://github.com/seu-usuario/offshore-logistics-ai.git)
