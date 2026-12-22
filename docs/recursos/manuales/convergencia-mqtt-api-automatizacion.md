# Integración de eventos (MQTT / Webhooks) y automatización de negocio

## Patrón de convergencia IT/OT mediante mensajería

```yaml
# Contrato declarativo YAML para regla de automatización inteligente
workflow: mantenimiento_predictivo_linea2
trigger:
  protocol: mqtt
  topic: "fabrica/linea2/sensores/vibracion"
inference:
  endpoint: "http://ia-service:8000/predict"
  threshold: 0.80
actions:
  - notify_webhook: "https://erp.local/api/ordenes-mantenimiento"
  - audit_log: "siem-eventos"
```

## Principios de seguridad en la integración

- Cifrado TLS mutuo (mTLS) o tokens de corta vida entre bus de eventos, servicio IA y ERP/MES.
- Validación de esquema (JSON Schema / OpenAPI) y control de idempotencia ante reintentos.

[&larr; Volver a Manuales prácticos](index.md)
