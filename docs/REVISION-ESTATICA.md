# Revisión estática final, 19/11/2026

> Registro histórico anterior a la aceptación de V1. Estado vigente en
> [STATUS](STATUS.md). Las denominaciones de navegación corresponden a los
> metadatos actuales; los JSON y capturas conservan la evidencia original.


**Implementación y diagnóstico completados; aceptación final pendiente.**
La entrega consolida alcance, criterios, evidencias, reproducción y límites de V1.
No registra aceptación de las decisiones pendientes ni declara cierre definitivo.

## Base publicada y alcance de esta revisión

- Diagnóstico de transporte publicado: **756e931dbb2e78f4d3bdf64c762738f71344e976**.
- Implementación funcional de la revisión de robustez: **3f6a4dcd9aa08ce3884a78ef9dc252cf684ede16**.
- Código, contrato OpenAPI, dependencias, datos y configuración funcional sin cambios.
  No se ejecutan suites, servicios, despliegues, Login As ni demostraciones externas.

## Entrega revisable

| Documento | Contenido |
| --- | --- |
| [ACEPTACION-V1](ACEPTACION-V1.md) | Matriz requisito→implementación→evidencia, límites y propuestas pendientes |
| [INSTALACION](INSTALACION.md) | Preparación local, secreto manual, orden de metadata, permisos y demostración |
| [FICHA-V1](FICHA-V1.md) | Problema, arquitectura, decisiones, pruebas y límites del proyecto simulado |
| [v1.xml](../salesforce/manifest/v1.xml) | Inventario completo de fuentes Salesforce, revisado sin desplegar |
| [Evidencia de revisión](evidencias-revision-estatica.json) | Comprobaciones estáticas de esta verificación, separadas de ejecuciones anteriores |

Se corrige el orden documental heredado de desplegar todas las clases antes del
esquema. El procedimiento limpio separa cliente independiente, conexión y conjunto
completo V1, e introduce manualmente el secreto después. También se corrigen la
precondición de la verificación de interfaz para el despliegue incremental de la revisión de robustez, el número de métodos
Aura (cinco) y las referencias históricas de pruebas y conexión.
No se identifica un defecto funcional nuevo en la revisión estática.

## Evidencias históricas conservadas

| Verificación | Alcance y resultados de aquella ejecución |
| --- | --- |
| Conexión | Callout administrativo real 200→401→200 y restauración de clave |
| Catálogo | Tres productos/404 reales; 16 Apex, 42 proveedor |
| Persistencia | 25 componentes incrementales, 29 Apex; P05-000000 e histórico sin proveedor |
| Interfaz | Nueve componentes, 36 Apex, 21 Jest; recorrido comercial, aislamiento y P05-000001 |
| Robustez | Ocho componentes, 40 Apex, 30 Jest, 43 proveedor; fallos reales, recuperación y P05-000002–000004 |
| Transporte | Tres pruebas afectadas y TypeScript; 14 operaciones, seis callouts y 18 entradas; sin DML |

Las cifras no se suman ni se presentan como suites nuevas de la revisión estática. Mocks, Jest,
inyección, HTTP local, callout administrativo y recorrido comercial se distinguen
en la [matriz final](ACEPTACION-V1.md). El proveedor y los datos son simulados.

El [diagnóstico de transporte](DIAGNOSTICO-TRANSPORTE.md) y su [JSON](evidencias-diagnostico-transporte.json) conservan sus resultados y conclusiones. El antiguo STATUS se conserva como [ESTADO-DIAGNOSTICO](ESTADO-DIAGNOSTICO.md),
con su fecha y contexto anterior a publicación. El campo histórico `workingChangesPublished=false` describe aquella
verificación y no el estado vigente. El [estado de la revisión de robustez](ESTADO-ROBUSTEZ.md) también permanece como antecedente.

## Transporte y aceptación propuesta

El diagnóstico de transporte demuestra una invocación y un callout Apex, con dos recepciones distintas ante
429/503; los controles correspondientes con Node tienen una. No se identifica el
componente externo causante ni se demuestra reintento propio. Las sondas conservan
las cinco instantáneas. No se repite el diagnóstico ni se añade deduplicación.

Propuesta **pendiente de aceptación**: garantizar ausencia de reintentos programados
en la aplicación, conservando la repetición externa como limitación conocida y sin
prometer entrega física única. Texto completo en [ACEPTACION-V1](ACEPTACION-V1.md).
No se atribuye la causa a Salesforce o Cloudflare por separado.

## Instalación y decisiones pendientes

La instalación incremental está comprobada por las verificaciones anteriores. La instalación
limpia dispone ahora de procedimiento y manifiesto revisados estáticamente, pero
**no se ha ejecutado**. No se ejecuta conversión local ni se presenta como sustituto.

El brief original no enumera instalación limpia como criterio aprobado; los estados
posteriores la conservan como limitación. Las [fuentes y conclusión](ACEPTACION-V1.md#instalacion)
delimitan esa lectura. Se propone aceptar el alcance incremental demostrado más
documentación limpia sin ejecución; esa decisión tampoco está aprobada.

Pendientes concretos: aceptar o rechazar la delimitación del transporte, decidir
el alcance de instalación y resolver la aceptación final de V1. La entrega está
preparada para esa decisión, sin iniciar otro proyecto ni ampliar funcionalidades.

## Conservación y comprobaciones de la revisión estática

Revisión de criterios contra código/tests y claves de evidencia; referencias de
commits y cifras; inventario XML y dependencias del manifiesto; comandos y archivos
de instalación; formatos, enlaces, diff, codificación y ausencia de secretos o
referencias editoriales incompatibles. Detalle en [evidencias-revision-estatica.json](evidencias-revision-estatica.json).

No se consulta ni modifica la organización. La última conservación verificada es
la del diagnóstico de transporte: P05-000000 a P05-000004 intactas, endpoint restaurado, procesos cerrados,
3,78 minutos de túnel y Login As no utilizado. Son resultados históricos, no una
lectura nueva de estado remoto en la revisión estática.
