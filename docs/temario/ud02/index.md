---
hide:
  - navigation
---

# UD2 · Desarrollo de aplicaciones de IA sobre plataformas y entornos de modelado

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA2](../../guia/resultados-aprendizaje/ra2.md)** (*Desarrolla aplicaciones de Inteligencia artificial utilizando entornos de modelado.*, **25 %** del módulo) cubriendo `CE2a`–`CE2e`.

---

## 1. Plataformas de IA y entornos de modelado

El desarrollo profesional de aplicaciones de IA se apoya en **plataformas** (servicios cloud gestionados como Vertex AI, Azure AI o AWS SageMaker, ecosistemas abiertos como Hugging Face/Ray o despliegue *on-premise* con Docker/ONNX/vLLM) y **entornos de modelado** que combinan exploración interactiva (Jupyter), control de versiones (Git), seguimiento de experimentos (`MLflow`) y empaquetado reproducible.

<iframe class="anatomy-embed" src="../../assets/ud02/plataformas-entornos-ia.html" loading="lazy"></iframe>

## 2. Definición, implementación y evaluación de aplicaciones de IA

Construir una aplicación de IA abarca mucho más que llamar a `.fit()`:

1. **Definición del modelo y contrato:** entradas, salidas, latencia máxima, umbral de abstención y versión.
2. **Implementación desacoplada:** entrenamiento reproducible, artefacto versionado y servicio de inferencia (`FastAPI` + `Pydantic` + contenedor).
3. **Evaluación integral:** métricas estadísticas en test, *golden set* de casos límite, latencia p95 y verificación de robustez ante entradas malformadas.

<iframe class="anatomy-embed" src="../../assets/ud02/arquitectura-app-ia.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD2](../../ejercicios/ud02.md)
  - [Ejercicio 1 · Evaluación de plataformas de IA y diseño del entorno de modelado](../../ejercicios/ud02.md#ex1-evaluacion-plataformas-entorno) (`CE2a`, `CE2b`, `CE2c`)
  - [Ejercicio 2 · Implementación y evaluación end-to-end de una aplicación IA con FastAPI](../../ejercicios/ud02.md#ex2-implementacion-api-ia-evaluacion) (`CE2c`, `CE2d`, `CE2e`)
- **Manual complementario:** [Empaquetado de aplicaciones de IA con FastAPI, Pydantic y Docker](../../recursos/manuales/servicio-ia-fastapi-docker.md)
- **Vídeo recomendado:** [UD2 · Desarrollo de aplicaciones de IA sobre plataformas y entornos de modelado](../../recursos/videos.md#ud02-video)
