---
hide:
  - navigation
---

# UD3 · Convergencia tecnológica, conectividad segura y decisiones estratégicas

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA3](../../guia/resultados-aprendizaje/ra3.md)** (*Evalúa las mejoras en los negocios integrando convergencia tecnológica.*, **25 %** del módulo) cubriendo `CE3a`–`CE3e`.

---

## 1. Convergencia tecnológica y sistemas de conexión

La **convergencia tecnológica** unifica procesos, servicios, datos y dominios antes separados (por ejemplo, planta industrial **OT**, sistemas corporativos **IT**, nube, IoT e Inteligencia Artificial). Esta integración elimina silos, reduce duplicidades y permite que un evento detectado en un extremo del negocio active respuestas coordinadas en el resto.

Los principales **sistemas de conexión tecnológica** se seleccionan según latencia, volumen y acoplamiento:

| Tecnología | Patrón | Uso ideal | Riesgos / Cuidados |
| :--- | :--- | :--- | :--- |
| **APIs REST / GraphQL** | Síncrono petición-respuesta | Integración ERP, CRM y servicios web | Acoplamiento temporal; requiere timeouts y retries |
| **MQTT** | Pub/Sub ligero | Sensores IoT/IIoT y redes limitadas | Exige TLS, autenticación por certificado y ACL por tópico |
| **Apache Kafka / NATS** | Bus de eventos distribuido | Streaming masivo, auditoría y desacoplamiento | Requiere gobierno de esquemas (*Schema Registry*) |
| **OPC-UA** | Estándar industrial OT | Maquinaria y PLCs | Segmentar con DMZ industrial antes de exponer a IT |

<iframe class="anatomy-embed" src="../../assets/ud03/convergencia-tecnologica-capas.html" loading="lazy"></iframe>

## 2. Seguridad y toma de decisiones estratégicas

Una convergencia bien diseñada **incrementa la seguridad** al centralizar identidades, trazabilidad y detección inteligente de anomalías bajo principios **Zero Trust** (segmentación IT/OT, mTLS y mínimo privilegio). Sobre esa base confiable, la dirección evoluciona de informes descriptivos tardíos a analítica **predictiva y prescriptiva**, simulando escenarios *what-if* con datos reales actualizados.

<iframe class="anatomy-embed" src="../../assets/ud03/decision-estrategica-conectada.html" loading="lazy"></iframe>

---

## Actividades y recursos de la unidad

- **Boletín práctico:** [Boletín UD3](../../ejercicios/ud03.md)
  - [Ejercicio 1 · Diseño de arquitectura de convergencia tecnológica IT/OT + IA](../../ejercicios/ud03.md#ex1-arquitectura-convergencia-segura) (`CE3a`, `CE3b`, `CE3c`, `CE3d`)
  - [Ejercicio 2 · Prototipo de apoyo a decisiones estratégicas conectadas (what-if)](../../ejercicios/ud03.md#ex2-simulador-decision-estrategica) (`CE3a`, `CE3e`)
- **Manual complementario:** [Integración de eventos (MQTT / Webhooks) y automatización de negocio](../../recursos/manuales/convergencia-mqtt-api-automatizacion.md)
- **Vídeo recomendado:** [UD3 · Convergencia tecnológica, conectividad segura y decisiones estratégicas](../../recursos/videos.md#ud03-video)
