# 🤖 IA para Previsão de Score de Clientes

Este projeto utiliza **Python** para criar uma **inteligência artificial** capaz de prever o score de clientes de um banco.  
O objetivo é auxiliar na análise de crédito, classificando clientes como **Ruim**, **Ok** ou **Bom**, com base em informações como profissão, mix de crédito e comportamento de pagamento.

---

## 🔹 Funcionalidades

- Importação e análise da base de dados de clientes.  
- Transformação de variáveis categóricas em numéricas com `LabelEncoder`.  
- Treinamento de modelos de IA (Random Forest e KNN) para prever o score.  
- Avaliação da acurácia dos modelos e escolha do melhor.  
- Previsão do score de novos clientes com o modelo treinado.

---

## ⚙️ Passo a passo do projeto

1. **Importar a base de dados** e verificar se é necessário tratar os dados.  
2. **Transformar textos em números** usando `LabelEncoder`.  
3. **Selecionar as colunas** que serão usadas para treinar a IA.  
4. **Criar os modelos de IA** (Random Forest e KNN).  
5. **Treinar os modelos** com os dados de treino.  
6. **Testar os modelos** e escolher o melhor baseado na acurácia.  
7. **Importar a tabela com novos clientes**.  
8. **Prever o score** dos novos clientes usando o melhor modelo treinado.

---

## ⚙️ Pré-requisitos

- Python 3.x  
- Bibliotecas Python:
  - pandas  
  - scikit-learn  
  - numpy

## 🚀 Como executar

- Abra o Jupyter Notebook IA.ipynb.

- Execute cada célula seguindo a ordem dos passos do projeto.

- Analise os resultados das previsões e acurácia dos modelos.

- Utilize o modelo com maior acurácia (Random Forest ou KNN) para prever o score de novos clientes.

## ⚠️ Observações

- É fundamental tratar e codificar corretamente os dados para que o modelo funcione corretamente.

- O desempenho do modelo depende da qualidade e quantidade de dados fornecidos.

- Este projeto é educativo
