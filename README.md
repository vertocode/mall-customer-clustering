# Trabalho de Validacao de Clusters - Segmentacao de Clientes

**Disciplina**: Validação de modelos de clusterização [25E4_3]
**Aluno**: Everton Vanoni Fernandes
**Instituicao**: INFNET

---

## Descricao do Projeto

Este projeto aplica e valida tecnicas de clusterizacao em dados de clientes de um shopping center (Mall Customer Segmentation Data), utilizando os algoritmos K-Means e DBSCAN, com o objetivo de identificar grupos de clientes para segmentacao de mercado.

---

## Estrutura do Projeto

```
mall-customer-clustering/
├── README.md                          # Este arquivo
├── requirements.txt                   # Dependencias do projeto com versoes
├── trabalho_validacao_cluster.ipynb   # Notebook principal com toda a analise
├── dataset/
│   └── Mall_Customers.csv             # Base de dados utilizada
└── screenshots/
    └── screenshot_ambiente.png        # Prova do ambiente rodando localmente
```

---

## Mapeamento dos Criterios de Avaliacao (AC)

### 1. Mensurar a qualidade de modelos de clusterizacao

| Criterio | Localizacao no Notebook | Status |
|----------|------------------------|--------|
| Escolha do numero de clusters usando indice de silhueta | **Parte 5, Secao 5.1.2** - Celulas que calculam silhueta para k=2 a 10 e escolhem k=5 | ✅ |
| Duas medidas adicionais de validacao | **Parte 7, Secoes 7.1 e 7.4** - Calinski-Harabasz e Davies-Bouldin | ✅ |
| Comparacao dos resultados dos dois modelos | **Parte 7, Secoes 7.2 e 7.3** - Tabela comparativa e analise detalhada | ✅ |
| Validade da silhueta para DBSCAN | **Parte 7, Secao 7.5** - Discussao completa sobre limitacoes | ✅ |

### 2. Aplicar medidas de validacao usando bibliotecas em Python

| Criterio | Localizacao | Status |
|----------|-------------|--------|
| Versao atualizada de Python | **Parte 1, Secao 1.1** - Verificacao da versao do Python (3.9+) | ✅ |
| Ambiente virtual de desenvolvimento | Pasta `venv/` na raiz do projeto | ✅ |
| Arquivo de requerimentos | `requirements.txt` com todas as dependencias versionadas | ✅ |
| Prova do ambiente rodando localmente | `screenshots/screenshot_ambiente.png` | ✅ |
| Repositorio publico Git | https://github.com/vertocode/mall-customer-clustering | ✅ |

### 3. Criar medidas de similaridades para tarefa de clusterizacao

| Criterio | Localizacao no Notebook | Status |
|----------|------------------------|--------|
| Passos para correlacao cruzada | **Parte 8, Secao 8.2** - 5 passos detalhados para estabelecer correlacao cruzada | ✅ |
| Algoritmo de clusterizacao justificado | **Parte 8, Secao 8.3** - Clusterizacao Hierarquica Aglomerativa com 5 justificativas | ✅ |
| Caso de uso para a solucao | **Parte 8, Secao 8.4** - Monitoramento de Sensores Industriais | ✅ |
| Segunda estrategia de similaridade | **Parte 8, Secao 8.5** - Dynamic Time Warping (DTW) com implementacao | ✅ |

### 4. Realizar modelos de clusterizacao avancados

| Criterio | Localizacao no Notebook | Status |
|----------|------------------------|--------|
| Escolha da base de interesse | **Parte 2, Secao 2.1** - Mall Customer Segmentation Data (Kaggle) | ✅ |
| Justificativa da escolha | **Parte 2, Secao 2.2** - 4 criterios: relevancia, adequacao, tamanho, interpretabilidade | ✅ |
| Faixa dinamica das dimensoes | **Parte 3** - Histogramas, boxplots, tabela com min/max/amplitude/media/desvio | ✅ |
| Pre-processamento adequado | **Parte 4** - Selecao de variaveis, StandardScaler, analise de outliers (IQR) | ✅ |
| Modelo K-Means | **Parte 5** - Implementacao completa com metodo do cotovelo e silhueta | ✅ |
| Numero otimo de clusters | **Parte 5, Secao 5.1** e **Parte 7, Secao 7.2** - k=5 justificado com 4 criterios | ✅ |
| Modelo DBSCAN | **Parte 6** - Grid search de eps e min_samples, k-distance graph | ✅ |

---

## Como Executar

### 1. Clonar o Repositorio

```bash
git clone https://github.com/vertocode/mall-customer-clustering.git
cd mall-customer-clustering
```

### 2. Criar e Ativar Ambiente Virtual

```bash
# Criar ambiente virtual
python -m venv venv

# Ativar ambiente virtual
# No macOS/Linux:
source venv/bin/activate

# No Windows:
venv\Scripts\activate
```

### 3. Instalar Dependencias

```bash
pip install -r requirements.txt
```

### 4. Executar o Notebook

```bash
jupyter notebook trabalho_validacao_cluster.ipynb
```

---

## Dependencias

Todas as dependencias estao listadas em `requirements.txt`:

- Python 3.9+
- NumPy 1.24.3
- Pandas 2.0.3
- Scikit-learn 1.3.0
- SciPy 1.11.1
- Matplotlib 3.7.2
- Seaborn 0.12.2
- Jupyter Notebook 6.5.4

---

## Dataset

| Atributo | Valor |
|----------|-------|
| **Nome** | Mall Customer Segmentation Data |
| **Fonte** | [Kaggle](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python) |
| **Registros** | 200 clientes |
| **Variaveis** | CustomerID, Gender, Age, Annual Income (k$), Spending Score (1-100) |

---

## Resultados Principais

| Modelo | Silhueta | Calinski-Harabasz | Davies-Bouldin | Clusters |
|--------|----------|-------------------|----------------|----------|
| K-Means (k=5) | 0.5536 | 164.53 | 0.6887 | 5 |
| DBSCAN | Variavel | Variavel | Variavel | Variavel |

**Conclusao**: O K-Means com 5 clusters apresentou melhor desempenho para este dataset, identificando segmentos claros e interpretaveis de clientes.

---

## Prova do Ambiente

Screenshot do ambiente rodando localmente:

![Ambiente de Desenvolvimento](./screenshots/screenshot_ambiente.png)

---

## Autor

Everton Vanoni Fernandes

---

## Licenca

Este projeto foi desenvolvido para fins academicos na instituicao INFNET.
