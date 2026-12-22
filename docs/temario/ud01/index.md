---
hide:
  - navigation
---

# UD1 · Lenguajes de programación y lenguajes de marcado para Inteligencia Artificial

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA1](../../guia/resultados-aprendizaje/ra1.md)** (*Caracteriza lenguajes de programación valorando su idoneidad en el desarrollo de Inteligencia Artificial.*, **25 %** del módulo) cubriendo `CE1a`–`CE1f`.

---

## 1. Estructura de un programa y criterios de selección de lenguajes

Todo programa informático mantenible se organiza en módulos cohesivos con entrada/salida bien definida, estructuras de datos, control de flujo, gestión de errores y pruebas automatizadas. Evaluar qué **lenguaje de programación** conviene a una aplicación general o de Inteligencia Artificial requiere ponderar:

- **Ecosistema científico y soporte hardware:** disponibilidad de librerías (`NumPy`, `scikit-learn`, `PyTorch`, `ONNX Runtime`) y aceleración SIMD/GPU.
- **Rendimiento y entorno de ejecución:** necesidades de latencia en tiempo real (*edge/embebido* con **C++/Rust** frente a servicios analíticos y prototipado rápido en **Python**, **R** o **Julia**).
- **Mantenibilidad, tipado y portabilidad** dentro del equipo.

<iframe class="anatomy-embed" src="../../assets/ud01/lenguajes-para-ia.html" loading="lazy"></iframe>

## 2. Lenguajes de marcado y serialización en IA

Los **lenguajes de marcado** (`XML`, `HTML`, `PMML`) y formatos estructurados (`JSON`, `YAML`) desempeñan un papel central en IA: etiquetan corpus lingüísticos, describen configuraciones de experimentos, validan contratos de APIs (`JSON Schema`/`OpenAPI`) y permiten intercambiar metadatos y modelos entre lenguajes heterogéneos.

<iframe class="anatomy-embed" src="../../assets/ud01/arquitectura-modular-programa.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD1](../../ejercicios/ud01.md)
  - [Ejercicio 1 · Evaluación y selección de lenguajes para tres escenarios de IA](../../ejercicios/ud01.md#ex1-matriz-lenguajes-ia) (`CE1a`, `CE1b`, `CE1c`, `CE1d`, `CE1e`)
  - [Ejercicio 2 · Diseño y procesamiento de etiquetas de marcado para un corpus IA](../../ejercicios/ud01.md#ex2-marcado-xml-json-validacion) (`CE1a`, `CE1f`)
- **Manual complementario:** [Empaquetado de aplicaciones de IA con FastAPI, Pydantic y Docker](../../recursos/manuales/servicio-ia-fastapi-docker.md)
- **Vídeo recomendado:** [UD1 · Lenguajes de programación y lenguajes de marcado para Inteligencia Artificial](../../recursos/videos.md#ud01-video)
