# 🌐 Challenge Telecom - Análise de Churn (Evasão de Clientes)

<p align="center">
  <img src="https://img.shields.io/badge/Status-Concluído-brightgreen" alt="Status Concluído">
  <img src="https://img.shields.io/badge/Python-3.x-blue" alt="Python Version">
  <img src="https://img.shields.io/badge/Pandas-Manipulação-orange" alt="Pandas">
</p>

## 📋 Descrição do Projeto
Este projeto contém a resolução do desafio de análise de dados de uma empresa de Telecomunicações. O objetivo principal foi aplicar o processo de **ETL** para transformar dados brutos (JSON) em insights estratégicos sobre a taxa de **Churn**, identificando por que os clientes estão cancelando seus serviços e fornecendo embasamento para estratégias de retenção e melhoria de serviços.

---

## ✨ Funcionalidades e Análises
- **Processamento de Dados Aninhados:** Achatamento de arquivos JSON para extração de informações de contas.
- **Tratamento de Dados:** Conversão de tipos e limpeza de inconsistências financeiras.
- **Análise de Churn:** Visualização da proporção de clientes que permaneceram vs. os que saíram.
- **Estudo de Variáveis Categóricas:** Identificação de padrões por tipo de contrato, método de pagamento e gênero.
- **Métricas Numéricas:** Análise de distribuição (Boxplots) de gastos mensais e tempo de permanência.

---

## 🛠️ Tecnologias Utilizadas

- **Python:** Linguagem principal para análise e lógica de dados.
- **Pandas:** Para manipulação de DataFrames e normalização de dados complexos.
- **Matplotlib & Seaborn:** Para a criação de painéis gráficos e visualizações estatísticas.
- **Google Colab:** Ambiente utilizado para o desenvolvimento do notebook.

---
## 📂 Estrutura do Repositório

- `TelecomX_BR_LARA.ipynb`: Notebook Jupyter contendo o código-fonte, tratamentos e visualizações.
- `TelecomX_dicionario.md`: Arquivo contendo a descrição detalhada de cada variável utilizada no dataset.

## 🚀 Como Executar

O projeto foi construído para ser executado no ambiente Google Colab. Para reproduzir a análise:

1. Faça o download do arquivo `TelecomX_BR_LARA.ipynb`.
2. Acesse o [Google Colab](https://colab.research.google.com/) e faça o upload do notebook.
3. O notebook está configurado para importar os dados via API/GitHub; caso mude a fonte, ajuste a célula de importação.
4. Execute todas as células para visualizar os resultados e gráficos.

## 💡 Insight Principal da Decisão

Com base na análise exploratória, foi identificado que a empresa perde **26.6%** de sua base. O **perfil crítico** de cancelamento concentra-se em clientes novos (até 10 meses), com **contratos mensais**, usuários de **fibra óptica** e que pagam via **cheque eletrônico**. A recomendação estratégica foca na migração desses clientes para planos anuais e métodos de pagamento automáticos.

---
> 🔜 **Aviso:** O projeto continua! Para ver a aplicação de Inteligência Artificial e a criação dos modelos preditivos, acesse o repositório do **[Telecom X - Parte 2 ](https://github.com/laragardenia/challenge-telecomX-pt2-LG)**.
---


## 👩‍💻 Autora

Desenvolvido por **Lara Gardenia Alves Rodrigues**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lara-gardenia/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/laragardenia)
