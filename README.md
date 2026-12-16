# Laboratório Encontro 06 - MLflow e Prefect

Laboratório da disciplina Orquestração de Workflows (PUC Minas). Classificação do dataset Wine do scikit-learn
com tracking, Model Registry, validação de dados, autolog, MLflow Projects e serving no MLflow, e o treino
orquestrado por um flow do Prefect com quality gate.

O relatório com as evidências da execução está em [relatorio.pdf](relatorio.pdf). As capturas de tela ficam
em `evidencias/`.

## Arquivos

| Arquivo | Passo |
|---|---|
| `pipeline_ml.py` | 3 - treina 3 modelos com tracking (run pai e runs filhos) |
| `registrar_modelo.py` | 5 - registra o melhor modelo com o alias @champion |
| `validar_dados.py` | 6 - validação de dados com Pandera |
| `autolog_demo.py` | 7 - autolog |
| `MLproject`, `python_env.yaml` | 8 - MLflow Projects |
| `exemplo.json` | 9 - vinho de teste para a API |
| `flow_treino.py` | 10 - flow do Prefect que valida, treina em paralelo e promove |

## Como executar

```bash
python3 -m venv .venv
echo 'export PREFECT_HOME="$VIRTUAL_ENV/../prefect_home"' >> .venv/bin/activate
source .venv/bin/activate
pip install -r requirements.txt

# Terminal 1
mlflow server --host 127.0.0.1 --port 5000 --backend-store-uri sqlite:///mlflow.db

# Terminal 2
python pipeline_ml.py
python registrar_modelo.py
python validar_dados.py
python autolog_demo.py
export MLFLOW_TRACKING_URI=http://127.0.0.1:5000
mlflow run . -P n_estimators=200 -P max_depth=8 --experiment-name wine-classification --env-manager local

# Terminal 3 (API do modelo; depois Ctrl+C)
export MLFLOW_TRACKING_URI=http://127.0.0.1:5000
mlflow models serve -m "models:/wine-classifier@champion" --port 5001 --env-manager local
# no Terminal 2:
curl -X POST http://127.0.0.1:5001/invocations -H "Content-Type: application/json" -d @exemplo.json

# Terminal 3 (Prefect)
prefect config set PREFECT_API_URL=http://127.0.0.1:4200/api
prefect server start

# Terminal 2
python flow_treino.py
python flow_treino.py --limiar 1.01
```

Interfaces: MLflow em http://127.0.0.1:5000 e Prefect em http://127.0.0.1:4200.

## Resultado

| Etapa | Resultado |
|---|---|
| Treino (Passo 3) | LogisticRegression 1.000, RandomForest 1.000, GradientBoosting 0.944 |
| Registro (Passo 5) | `wine-classifier` versão 1 com @champion |
| Pandera (Passo 6) | dados corretos aceitos; `alcohol = 99` rejeitado |
| API (Passo 9) | `{"predictions": [0]}` |
| Flow com limiar 0.95 | aprovado; versão 2 virou @champion |
| Flow com limiar 1.01 | reprovado; nenhuma versão nova |

Executado com Python 3.13, MLflow 3.18.1 e Prefect 3.7.6.
