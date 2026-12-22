# Empaquetado de aplicaciones de IA con FastAPI, Pydantic y Docker

## Estructura recomendada de proyecto IA

```text
app-ia/
├── pyproject.toml
├── src/app_ia/
│   ├── model.py        # Carga y predicción desacoplada
│   ├── schemas.py      # Contratos JSON validados con Pydantic
│   └── api.py          # Endpoints FastAPI (/health, /predict)
├── tests/test_api.py
└── Dockerfile
```

## Endpoint mínimo tipado con FastAPI

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI(title="Servicio IA 5073")

class Entrada(BaseModel):
    texto: str = Field(min_length=3, max_length=2000)

@app.post("/predict")
def predict(payload: Entrada) -> dict:
    return {"categoria": "SOPORTE", "confianza": 0.92}
```

[&larr; Volver a Manuales prácticos](index.md)
