# Sistema alerta para Dropouts


## 👥 Autores

Trabalho desenvolvido pelos alunos do Módulo 5 (Período Noturno) de ADS do **IFSP Bragança Paulista**:

* **Paulo Henrique Do Amaral Cavalcante**
* **Gabriel Dias Ribeiro**
* **Lucas Moscofian Gimenez**
* **Matheus de Souza Lopes**

### Orientação

* **Prof. César A. S. Lima, Dr.** (Disciplina: BRACIDA)

---

## 📄 Licença e Fontes

* **Dataset original:** [Student Dropout Analysis and Prediction Dataset (Kaggle)](https://www.kaggle.com/datasets/abdullah0a/student-dropout-analysis-and-prediction-dataset) por Abdullah.
* **Licença do Dataset:** CC0: Public Domain.


---

## 📋 Visão Geral
A evasão escolar é um dos desafios mais complexos do sistema educacional contemporâneo. Este projeto propõe uma abordagem preventiva através de um **Sistema de Alerta Precoce** fundamentado em Ciência de Dados e *Machine Learning*. 

Utilizando o conjunto de dados *Student Dropout Analysis and Prediction*, a solução foi desenhada para monitorar e sinalizar de forma antecipada quais estudantes apresentam um perfil com maior risco de descontinuidade dos estudos, permitindo que a instituição realize intervenções pedagógicas e de acolhimento em tempo útil.

---

## 🔬 Metodologia e Pipeline de Dados
O projeto foi estruturado seguindo as melhores práticas do fluxo de Ciência de Dados, documentado no notebook principal:
1. **Tratamento de Dados (*Data Wrangling*)**: Limpeza, consistência de tipos e preparação das variáveis socioeconómicas e académicas.
2. **Engenharia de Atributos (*Feature Engineering*)**: Seleção e transformação de variáveis com foco rigoroso na prevenção de **Vazamento de Dados (*Data Leakage*)**.
3. **Padronização**: Utilização do `StandardScaler` para normalizar dados numéricos.
4. **Tratamento de Desbalanceamento**: Mitigado com a aplicação de pesos de classe balanceados (`class_weight='balanced'`).
5. **Modelagem**: Implementação de um modelo de **Regressão Logística** otimizado para balancear a precisão e a sensibilidade (*Recall*).

---

## 📈 Resultados do Modelo
O modelo final atingiu um desempenho robusto, priorizando a deteção eficaz do aluno em risco:
* **Acurácia Global**: `88%`
* **Acertos no Teste de Deploy**: `105/110` (95.5% de eficiência controlada)



| Classe / Métrica | Precision (Precisão) | Recall (Sensibilidade) | F1-Score | Support (Suporte) |
| --- | --- | --- | --- | --- |
| **Não Evasão** | 0.97 | 0.89 | 0.93 | 169 |
| **Evasão** | 0.53 | 0.81 | 0.64 | 26 |
|
|
| **Acurácia (Accuracy)** |  |  | **0.88** | **195** |
| **Média Macro (Macro Avg)** | 0.75 | 0.85 | 0.78 | 195 |
| **Média Ponderada (Weighted Avg)** | 0.91 | 0.88 | 0.89 | 195 |


---
