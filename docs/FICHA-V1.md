# Consulta de tarifas — Ficha técnica V1

**V1 completada y aceptada dentro del alcance documentado, con limitaciones conocidas.**
Aceptación definitiva: **19/11/2026**, sobre la revisión publicada `061485d`.
Proyecto de demostración con proveedor HTTP, catálogo y datos simulados; sin
clientes, tráfico de producción ni métricas de impacto empresarial atribuidas.

## Problema y funcionalidad

Permitir que un perfil comercial consulte una tarifa externa y conserve el resultado
original para su consulta posterior. Implementa selección de producto/cantidad,
validación estricta, guardado de una instantánea privada, detalle e histórico propio,
caducidad estimada y recuperación tras errores. El histórico funciona sin proveedor.
No incluye pedidos, pagos, impuestos, reservas ni sincronización automática de precios.

## Arquitectura y tecnologías

```mermaid
flowchart LR
    L[LWC y SLDS] --> C[Controlador y DTO Apex]
    C --> S[Servicio con USER_MODE]
    S --> H[Cliente Apex]
    H --> N[Named Credential]
    N --> P[HTTPS y proveedor simulado Fastify]
    P --> H
    H --> S
    S --> D[Instantánea privada Salesforce]
    D --> C
```

Node.js 24, TypeScript y Fastify 5; contrato OpenAPI 3.1 y validación Ajv en tests.
Apex, Product2, ConsultaTarifa__c, trigger de integridad, Custom Permission y tres
Permission Sets. LWC con DTO de nivel superior y SLDS. Pruebas Node, HttpCalloutMock
y Jest. Herramientas/versiones comprobadas por verificación en [ENVIRONMENT](ENVIRONMENT.md).

## Decisiones técnicas

| Decisión | Motivo y alternativa descartada en este alcance |
| --- | --- |
| Precio calculado en el proveedor, céntimos enteros y cadenas decimales | Evita depender de precios o cálculos aportados por el navegador; sin Price Books ni lógica comercial adicional |
| Named/External Credential y principal restringido | Separa configuración protegida de Apex/LWC; sin claves incrustadas ni llamada directa del navegador |
| USER_MODE, filtro de propietario y contexto privado de inserción | Combina permisos reales con creación controlada; Create por sí solo no permite persistir datos arbitrarios |
| Instantánea inmutable con copias de nombre/código/importes | Conserva el resultado histórico; no representa una tarifa siempre actualizada |
| Hora Salesforce y avance monotónico para la vista | Evita usar el reloj de calendario del equipo; indica incertidumbre en lugar de prometer precisión absoluta |
| Instrumentación por entrada HTTP, separada de hooks/respuestas | Distingue callouts de recepciones; no añade deduplicación ni disimula el diagnóstico externo |

## Pruebas y demostración

- Revisión de robustez: 40/40 Apex, 30/30 Jest y 43/43 proveedor; ocho componentes desplegados
  incrementalmente. Cifras históricas, no una ejecución nueva en la revisión estática.
- Recorrido comercial de demostración con perfil mínimo, guardado, detalle ajeno
  denegado, fallos seguros y lectura sin proveedor en revisiones de interfaz y robustez.
- Diagnóstico de transporte: 14 operaciones, seis callouts y 18 entradas HTTP; dos recepciones ante
  429/503 por callout Apex, con una en controles Node; tres pruebas locales afectadas.
- Cinco instantáneas conservadas al final del diagnóstico de transporte. No son métricas de adopción ni carga.

[Matriz y evidencias concretas](ACEPTACION-V1.md) · [evidencia de robustez](evidencias-robustez.json)
· [evidencia de transporte](evidencias-diagnostico-transporte.json) · [captura limitada del histórico sin proveedor](evidencias/robustez/detalle-sin-proveedor.png).

## Reproducción y límites

[Instalación y reproducción](INSTALACION.md), [guía de uso](USO.md) y
[conexión protegida](CONEXION.md). Instalación incremental demostrada; limpia
documentada y revisada estáticamente, sin ejecución desde cero.

No se garantiza entrega física única ni idempotencia entre acciones independientes.
La causa interna de las repeticiones externas sigue sin identificar. UI de escritorio,
histórico acotado, DateTime persistido en segundos y vigencia visual estimada.
Los controles de integridad no impiden a un administrador cambiar el código.

La [aceptación definitiva](ACEPTACION-V1.md) establece la garantía de ausencia de
reintentos programados en la aplicación y acepta la limitación externa de transporte.
También acepta el despliegue incremental comprobado y la instalación limpia
documentada y revisada estáticamente, sin ejecución. Estas limitaciones no son
tareas obligatorias pendientes de V1. El cierre no añadió pruebas ni despliegues;
su registro documental está publicado en `436cb8052847ef4ee68be7aaffa59a7c3957bddc`.
