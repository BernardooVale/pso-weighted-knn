# TP2 - Computação Natural: Ajuste de k-NN com Pesos via PSO

[🇺🇸 English Version](#english-version)

Implementação completa do trabalho prático de **Otimização por Enxame de Partículas (PSO)** aplicada ao ajuste de pesos de atributos e do número de vizinhos $k$ de um classificador **k-NN ponderado**, conforme o roteiro em [`guia.md`](guia.md).

## Estrutura do Projeto

- [`tp2_pso_knn.ipynb`](tp2_pso_knn.ipynb): Notebook principal contendo todas as definições (célula única de imports e funções/classes), verificação contra o `scikit-learn`, comparações obrigatórias, estudo de sensibilidade de parâmetros (incluindo topologia global vs. anel), seleção iterativa pela *fitness* LOO, análise do tamanho da amostra, análise dos pesos/ruído e exportação de resultados.
- [`dados/`](dados): Bases `aurora`, `boreal` e `caatinga` (`*-train.csv` e `*-test.csv`).
- [`requirements.txt`](requirements.txt): Dependências Python necessárias.
- `resultados/` *(criado ao executar)*: Cache em `.pkl` das execuções (permite retomar execuções interrompidas sem recomputar) e tabelas consolidadas (`.csv` e `.md`) para o relatório.
- `figuras/` *(criado ao executar)*: Gráficos em PNG (300 DPI) gerados durante os experimentos.

## Como Configurar e Executar

1. Ative o ambiente virtual e instale as dependências:

```powershell
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

2. Execute o notebook [`tp2_pso_knn.ipynb`](tp2_pso_knn.ipynb) pelo VS Code, JupyterLab ou `nbconvert`:

```powershell
jupyter notebook tp2_pso_knn.ipynb
```

> **Dica:** Os experimentos utilizam paralelismo (`N_JOBS = -1` via `joblib`) e cache automático por chave em `resultados/cache/`. Caso queira forçar a reexecução de tudo do zero, ajuste `FORCE_RECOMPUTE = True` na célula de configuração.

---

<a id="english-version"></a>

# TP2 - Natural Computing: Feature-Weighted k-NN Tuning via PSO

Complete implementation of the **Particle Swarm Optimization (PSO)** assignment applied to feature weighting and tuning the number of neighbors ($k$) of a **weighted k-NN** classifier, following the guidelines in [`guia.md`](guia.md).

## Project Structure

- [`tp2_pso_knn.ipynb`](tp2_pso_knn.ipynb): Main notebook containing all definitions (single cell for imports and functions/classes), verification against `scikit-learn`, mandatory comparisons, parameter sensitivity study (including global vs. ring topology), iterative selection via LOO fitness, sample size analysis, weight/noise analysis, and results export.
- [`dados/`](dados): `aurora`, `boreal`, and `caatinga` datasets (`*-train.csv` and `*-test.csv`).
- [`requirements.txt`](requirements.txt): Required Python dependencies.
- `resultados/` *(created on execution)*: `.pkl` cache of runs (allows resuming interrupted executions without recomputing) and consolidated tables (`.csv` and `.md`) for the report.
- `figuras/` *(created on execution)*: PNG plots (300 DPI) generated during the experiments.

## Setup and Execution

1. Activate the virtual environment and install dependencies:

```powershell
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

2. Run the notebook [`tp2_pso_knn.ipynb`](tp2_pso_knn.ipynb) using VS Code, JupyterLab, or `nbconvert`:

```powershell
jupyter notebook tp2_pso_knn.ipynb
```

> **Tip:** The experiments use parallelism (`N_JOBS = -1` via `joblib`) and automatic key-based caching in `resultados/cache/`. To force a full recomputation from scratch, set `FORCE_RECOMPUTE = True` in the configuration cell.
