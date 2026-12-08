# Consulta de tarifas de proveedor desde Salesforce

**V1 completada y aceptada dentro del alcance documentado, con limitaciones conocidas.**
Cierre definitivo registrado el **19/11/2026** sobre la revisión final publicada.
Un comercial selecciona producto y cantidad, consulta el proveedor y guarda una
instantánea privada. El histórico funciona sin proveedor. Limitación aceptada:
el recorrido externo de Apex presenta dos recepciones ante 429/503. La comparación
con HTTP local y HTTPS acota el tramo, sin identificar su componente interno.

Revisión final publicada: `061485df3455dab9296950a7bdf5df33630ab069`.
Diagnóstico de transporte publicado: `756e931dbb2e78f4d3bdf64c762738f71344e976`.
Implementación funcional: `3f6a4dcd9aa08ce3884a78ef9dc252cf684ede16`.
Registro de cierre publicado: `436cb8052847ef4ee68be7aaffa59a7c3957bddc`.
La aceptación del 19/11/2026 y sus evidencias históricas se conservan.
Proveedor, catálogo y datos de demostración simulados; no es un servicio en producción.

## Acceso y componentes

Iniciador de aplicaciones → **Tarifas de proveedor** → **Consulta de tarifas**.
Perfil mínimo y tres conjuntos: **Datos de tarifas**, **Consultar tarifas** y
**Conexión con el proveedor de tarifas**. [Guía de uso](docs/USO.md).

- Proveedor Node.js/TypeScript/Fastify, autenticado, catálogo ficticio e importes en céntimos.
- Cliente Apex: contrato estricto, correlación y timeout de diez segundos, sin reintentos programados en la aplicación.
- Servicio e integridad: autorización, USER_MODE, instantáneas privadas e inmutables.
- Controlador y DTO: operaciones comerciales y referencia temporal de Salesforce.
- LWC con SLDS: validación, confirmación, detalle, vigencia estimada e histórico propio.
- Banco de fallos aislado y desactivado en el arranque normal; sin controles comerciales.

| Producto | Precio EUR |
| --- | --- |
| PROD-001 | 19.90 |
| PROD-002 | 125.50 |
| PROD-003 | 0.99 |

La fuente de precios es [el proveedor](proveedor/src/app.ts). Product2 no almacena
precios. PROD-999 es un fixture negativo excluido del selector comercial.

## Robustez temporal y verificación

Emisión futura admitida hasta **1000 ms**, duración exacta de **24 horas** y
**ninguna tolerancia de caducidad**. Marca de recepción capturada una vez al retornar Http.send y nueva
comprobación de vigencia al guardar. No se cambian relojes ni fechas recibidas.

El LWC usa hora de Salesforce y tiempo monotónico; actualiza la referencia al
reanudar la vista. La latencia puede dejar la vigencia pendiente de verificar.
No hay sondeo al proveedor ni renovación de instantáneas.

Resultados históricos de `3f6a4dc`: despliegue incremental de ocho componentes y **40/40 Apex**. **30/30 Jest**,
**43/43 pruebas del proveedor**, incluida matriz HTTP local real, y TypeScript correcto.
Resultados externos, conservación de datos, restauración y límites en [STATUS](docs/STATUS.md).
Instalación incremental comprobada; [instalación limpia documentada](docs/INSTALACION.md)
y revisada estáticamente, sin ejecución desde cero. Este alcance está aceptado para V1.

Diagnóstico histórico de transporte (`756e931`): TypeScript correcto y **3/3 pruebas afectadas**. Matriz A/B/C de 14
operaciones: una entrada por caso local y HTTPS; dos por callout Apex ante 429/503,
confirmadas una vez por estado. Sin cambio de código desplegable ni nuevo recorrido
comercial. Se acepta la ausencia de reintentos programados en la aplicación, sin
garantizar entrega física única ni idempotencia entre acciones separadas. Estas
limitaciones no constituyen tareas obligatorias pendientes de V1.

## Documentación

[Estado](docs/STATUS.md) · [matriz de aceptación](docs/ACEPTACION-V1.md) · [ficha técnica](docs/FICHA-V1.md).
[Instalación y reproducción](docs/INSTALACION.md) · [uso](docs/USO.md) · [diagnóstico de transporte](docs/DIAGNOSTICO-TRANSPORTE.md) · [revisión de robustez](docs/ROBUSTEZ-VERIFICADA.md).
[Modelo](docs/MODELO.md) · [seguridad](docs/SEGURIDAD.md) · [persistencia](docs/PERSISTENCIA.md).
[Cliente HTTP](docs/CLIENTE_APEX.md) · [OpenAPI](docs/openapi.json) · [conexión](docs/CONEXION.md).
[Alcance](docs/PROJECT_BRIEF.md) · [entorno](docs/ENVIRONMENT.md).
Históricos: [estado de diagnóstico de transporte](docs/ESTADO-DIAGNOSTICO.md), [estado de la revisión de robustez](docs/ESTADO-ROBUSTEZ.md), [verificación de interfaz](docs/INTERFAZ-VERIFICADA.md), [verificación de persistencia](docs/PERSISTENCIA-VERIFICADA.md), [verificación de catálogo](docs/CATALOGO-VERIFICADO.md), [verificación de conexión](docs/CONEXION-VERIFICADA.md).

Organización y clave ya existen. Leer el histórico solo requiere Salesforce.
Cada nueva consulta satisfactoria crea otra instantánea; no repetirla como lectura.
