# Modelagem Preditiva de Espectros ATR-FTIR — Predição Quantitativa de Concentração

Modelos de regressão para prever a concentração de duas soluções distintas a partir de seus espectros ATR-FTIR, substituindo métodos analíticos convencionais por uma abordagem mais rápida, de menor custo e não destrutiva.

---

## Resultados

| Dataset | Melhor Modelo | Pré-processamento | RMSECV | RMSEP | R² |
|---|---|---|---|---|---|
| PROP_C | Ridge | SNV + 1ª Derivada | 0,6037 | 0,5381 | **0,8517** |
| PROP_G | SVR | SNV | 19,9108 | 16,5118 | **0,7673** |

---

## Estrutura

```
ftir-modelagem/
├── FTIR_Modelagem_JulianaBurato.ipynb
├── Relatorio_FTIR_JulianaBurato.pdf
└── README.md
```

---

## Etapas do Projeto

### 1. Análise Exploratória (EDA)

- Identificação de distribuição assimétrica nas concentrações-alvo — maioria das amostras com valores baixos e cauda longa
- Transformação logarítmica das concentrações antes do treino para equilibrar a distribuição e melhorar o desempenho dos modelos
- Cálculo da correlação de Pearson entre cada variável espectral e a concentração-alvo, confirmando relação linear distribuída ao longo do espectro (correlação máxima absoluta de 0,2489 para PROP_C e 0,2951 para PROP_G)

### 2. Descrição dos Dados

Dois conjuntos de espectros ATR-FTIR com concentrações conhecidas. Cada amostra é representada por um espectro médio de 3 leituras consecutivas, cobrindo a faixa de 650 a 3.999 cm⁻¹ com resolução de 2 cm⁻¹ — resultando em 1.798 variáveis por amostra.

| Característica | PROP_C | PROP_G |
|---|---|---|
| Número de amostras | 2.685 | 2.495 |
| Faixa de concentração | 0,21 – 14,38 | 34 – 445 |

### 3. Pré-processamento dos Espectros

Dois métodos avaliados para corrigir variações instrumentais de intensidade:

| Método | Descrição |
|---|---|
| SNV | Normaliza cada espectro pela sua própria média e desvio padrão, eliminando diferenças de escala entre amostras |
| SNV + 1ª Derivada Savitzky-Golay | Aplica derivada matemática após o SNV para remover variações de linha de base e realçar diferenças entre amostras |

Ambos os pré-processamentos foram testados com todos os modelos.

### 4. Modelos Avaliados

Quatro modelos de regressão comparados, com baseline ingênua como referência mínima de desempenho:

| Modelo | Descrição |
|---|---|
| PLS | Padrão em análise química. Combina variáveis espectrais em componentes que maximizam a relação com a concentração. Ideal para dados com muitas variáveis correlacionadas |
| Ridge | Regressão linear com penalização para evitar overfitting. Robusto em alta dimensionalidade |
| SVR | Captura relações não-lineares entre espectro e concentração. Aplicado com PCA (50 componentes) para viabilidade computacional |
| LightGBM | Modelo baseado em árvores de decisão combinadas sequencialmente. Incluído para comparação com abordagens modernas de ML |

#### Divisão e Validação

- Divisão 80/20 treino/teste
- Validação cruzada K-Fold com 10 folds dentro do conjunto de treino

### 5. Avaliação

#### PROP_C — todos os modelos ordenados por RMSEP

| Modelo | Pré-processamento | RMSECV | RMSEP | R² (CV) | R² (Teste) |
|---|---|---|---|---|---|
| **Ridge** | **SNV + 1ª Derivada** | **0,6037** | **0,5381** | **0,6618** | **0,8517** |
| Ridge | SNV | 0,5780 | 0,5678 | 0,6900 | 0,8349 |
| PLS (n=30) | SNV | 0,5855 | 0,6302 | 0,6818 | 0,7966 |
| PLS (n=15) | SNV + 1ª Derivada | 0,6135 | 0,6710 | 0,6507 | 0,7694 |
| SVR (PCA 50) | SNV + 1ª Derivada | 0,7169 | 0,7955 | 0,5231 | 0,6759 |
| LightGBM (PCA 50) | SNV | 0,6947 | 0,8533 | 0,5522 | 0,6271 |
| SVR (PCA 50) | SNV | 0,7104 | 0,9311 | 0,5317 | 0,5561 |
| LightGBM (PCA 50) | SNV + 1ª Derivada | 0,7309 | 0,9313 | 0,5042 | 0,5559 |

#### PROP_G — todos os modelos ordenados por RMSEP

| Modelo | Pré-processamento | RMSECV | RMSEP | R² (CV) | R² (Teste) |
|---|---|---|---|---|---|
| **SVR (PCA 50)** | **SNV** | **19,9108** | **16,5118** | **0,6992** | **0,7673** |
| LightGBM (PCA 50) | SNV | 19,7036 | 17,0376 | 0,6804 | 0,7523 |
| PLS (n=30) | SNV + 1ª Derivada | 17,9898 | 17,4672 | 0,7163 | 0,7396 |
| Ridge | SNV | 17,7744 | 17,9082 | 0,7225 | 0,7263 |
| SVR (PCA 50) | SNV + 1ª Derivada | 22,2179 | 18,3142 | 0,6306 | 0,7138 |
| PLS (n=30) | SNV | 19,2993 | 18,7765 | 0,6991 | 0,6991 |
| LightGBM (PCA 50) | SNV + 1ª Derivada | 21,7672 | 19,3162 | 0,6434 | 0,6816 |
| Ridge | SNV + 1ª Derivada | 17,2114 | 19,4758 | 0,7294 | 0,6763 |

#### Comparação com a Baseline Ingênua

| Dataset | Baseline | RMSEP | Redução de Erro |
|---|---|---|---|
| PROP_C | Média (1,3987) | 0,5381 | **62%** |
| PROP_G | Média (34,2527) | 16,5118 | **52%** |

Todos os modelos treinados superaram amplamente a baseline, confirmando que o aprendizado foi efetivo e que os modelos capturam padrões reais nos dados espectrais.

#### Análise de Resíduos

- **PROP_C (Ridge):** resíduos com média ≈ 0,008 e sem padrão sistemático ao longo da faixa de concentração — modelo bem calibrado e sem viés relevante
- **PROP_G (SVR):** resíduos com média ≈ 0,058, com dispersão crescente acima de 200 — esperado dado que amostras com concentrações muito altas têm menor representatividade no dataset

---

## Tecnologias

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![LightGBM](https://img.shields.io/badge/LightGBM-9ACD32?style=flat&logo=lightgbm&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)

---

*Juliana Burato — 2026*
