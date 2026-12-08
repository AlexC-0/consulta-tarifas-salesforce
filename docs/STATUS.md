# Estado — cierre definitivo V1, 19/11/2026

**V1 completada y aceptada dentro del alcance documentado, con limitaciones conocidas.**
Aceptación definitiva registrada el **19/11/2026**: alcance funcional y evidencias
revisadas, ausencia de reintentos programados en la aplicación con limitación de
transporte, y despliegue incremental comprobado con instalación limpia sin ejecutar.
Estas limitaciones no constituyen tareas obligatorias pendientes de V1.

## Bases publicadas

- Revisión final publicada: **061485df3455dab9296950a7bdf5df33630ab069**.
- Diagnóstico de transporte publicado: **756e931dbb2e78f4d3bdf64c762738f71344e976**.
- Implementación funcional: **3f6a4dcd9aa08ce3884a78ef9dc252cf684ede16**.
- Registro del cierre publicado: **436cb8052847ef4ee68be7aaffa59a7c3957bddc**.

El registro del cierre no añadió pruebas ni despliegues a las evidencias históricas.
Las comprobaciones del mantenimiento editorial se registran por separado.

## Documentación de V1 aceptada

| Documento | Contenido |
| --- | --- |
| [ACEPTACION-V1](ACEPTACION-V1.md) | Matriz requisito→implementación→evidencia y aceptación definitiva con límites |
| [INSTALACION](INSTALACION.md) | Preparación local, secreto manual, orden de metadata, permisos y demostración |
| [FICHA-V1](FICHA-V1.md) | Problema, arquitectura, decisiones, pruebas y límites del proyecto simulado |
| [v1.xml](../salesforce/manifest/v1.xml) | Inventario completo de fuentes Salesforce, revisado sin desplegar |
| [Evidencia de revisión](evidencias-revision-estatica.json) | Comprobaciones estáticas históricas de la revisión estática, anteriores a la aceptación |

En la revisión estática se corrigió el orden documental heredado de desplegar todas las clases antes del
esquema. El procedimiento limpio separa cliente independiente, conexión y conjunto
completo V1, e introduce manualmente el secreto después. También se corrigieron la
precondición de la verificación de interfaz para el despliegue incremental de la revisión de robustez, el número de métodos
Aura (cinco) y las referencias históricas de pruebas y conexión.
En aquella revisión estática no se identificó un defecto funcional nuevo.

## Evidencias históricas conservadas

| Verificación | Alcance y resultados de aquella ejecución |
| --- | --- |
| Conexión | Callout administrativo real 200→401→200 y restauración de clave |
| Catálogo | Tres productos/404 reales; 16 Apex, 42 proveedor |
| Persistencia | 25 componentes incrementales, 29 Apex; P05-000000 e histórico sin proveedor |
| Interfaz | Nueve componentes, 36 Apex, 21 Jest; recorrido comercial, aislamiento y P05-000001 |
| Robustez | Ocho componentes, 40 Apex, 30 Jest, 43 proveedor; fallos reales, recuperación y P05-000002–000004 |
| Transporte | Tres pruebas afectadas y TypeScript; 14 operaciones, seis callouts y 18 entradas; sin DML |

Las cifras no se suman ni se presentan como pruebas nuevas del cierre. Mocks, Jest,
inyección, HTTP local, callout administrativo y recorrido comercial se distinguen
en la [matriz final](ACEPTACION-V1.md). El proveedor y los datos son simulados.

El [diagnóstico de transporte](DIAGNOSTICO-TRANSPORTE.md), su
[estado histórico](ESTADO-DIAGNOSTICO.md), el
[estado de robustez](ESTADO-ROBUSTEZ.md) y la
[revisión estática](REVISION-ESTATICA.md) conservan sus resultados y conclusiones
anteriores a la aceptación. Los campos históricos `workingChangesPublished=false`
y de aceptación con valor `false` describen aquel momento, no el estado vigente.
Los siete JSON históricos y las tres capturas mantienen sus bytes originales;
sus rutas internas reflejan la estructura del repositorio en las revisiones citadas.

## Transporte aceptado

El diagnóstico de transporte demuestra una invocación y un callout Apex, con dos recepciones distintas ante
429/503; los controles correspondientes con Node tienen una. No se identifica el
componente externo causante ni se demuestra reintento propio. Las sondas conservan
las cinco instantáneas. No se repite el diagnóstico ni se añade deduplicación.

**Aceptado el 19/11/2026**: garantizar ausencia de reintentos programados
en la aplicación, conservando la repetición externa como limitación conocida y sin
prometer entrega física única ni idempotencia entre acciones separadas.
Texto completo en [ACEPTACION-V1](ACEPTACION-V1.md).
No se atribuye la causa a Salesforce o Cloudflare por separado.

## Alcance de instalación aceptado

La instalación incremental está comprobada por las verificaciones anteriores. La instalación
limpia dispone ahora de procedimiento y manifiesto revisados estáticamente, pero
**no se ha ejecutado**. No se ejecuta conversión local ni se presenta como sustituto.

El brief original no enumera instalación limpia como criterio aprobado; los estados
posteriores la conservan como limitación. Las [fuentes y conclusión](ACEPTACION-V1.md#instalacion)
delimitan esa lectura. Queda aceptado el alcance incremental demostrado más
documentación limpia revisada estáticamente sin ejecución desde cero.

Las dos delimitaciones y la entrega funcional quedan aceptadas para V1. No son
trabajos obligatorios pendientes de esta versión. Cualquier ampliación requiere
un nuevo encargo; el cierre no inicia otro proyecto ni amplía funcionalidades.

## Conservación y verificación documental

La revisión estática histórica contrastó criterios contra código/tests y claves
de evidencia; referencias de commits y cifras; inventario XML y dependencias del
manifiesto; comandos y archivos
de instalación; formatos, enlaces, diff, codificación y ausencia de secretos o
referencias editoriales incompatibles. Detalle en [evidencias-revision-estatica.json](evidencias-revision-estatica.json).
El registro del cierre comprobó diff, enlaces, coherencia del cierre, referencias
de commits y conservación de limitaciones e históricos, sin repetir pruebas operativas.

No se consulta ni modifica la organización. La última conservación verificada es
la del diagnóstico de transporte: P05-000000 a P05-000004 intactas, endpoint restaurado, procesos cerrados,
3,78 minutos de túnel y Login As no utilizado. Son resultados históricos, no una
lectura nueva de estado remoto por el cierre.

## Mantenimiento editorial — 08/12/2026

Etiquetas publicables: **Tarifas de proveedor** para la aplicación y **Consulta de
tarifas** para pestaña y componente. Permisos y credenciales usan denominaciones
funcionales; los identificadores API, las concesiones y los contratos se conservan.
Los paquetes privados se denominan `proveedor-tarifas` y `consulta-tarifas-salesforce`;
los lockfiles conservan las versiones de todas las dependencias.

Se revisan mensajes de arranque, datos ficticios y selectores de pruebas, títulos
OpenAPI y rutas documentales. No cambia el comportamiento de consulta, guardado,
integridad, permisos, importes ni validación temporal.

Comprobaciones locales con Node 24.13.0 y npm 11.6.2:

- `npm ci --ignore-scripts --offline --no-audit --no-fund` desde cada paquete: correcto.
- `npm run check` en `proveedor/`: TypeScript correcto y **45/45 pruebas**,
  incluidas las tres de contrato, la matriz HTTP loopback y las dos de diagnóstico.
- `npm run test:unit` en `salesforce/`: **30/30 Jest**, incluida la presentación
  de una referencia histórica con formato real.
- Proceso real sin clave: salida 1, sin stdout y nuevo mensaje de diagnóstico
  completo en stderr; no se lee ni modifica el secreto persistente.
- **15 JSON**, **40 XML/plantillas**, tres scripts PowerShell y **195 enlaces
  locales**, incluidas cuatro anclas: correctos. Plantillas de proyecto y conexión
  materializadas en una salida temporal local con valores ficticios y API 68.0;
  rechazo de endpoint inválido y protección de una salida existente comprobados.
- SHA-256 idéntico antes y después en los **siete JSON históricos y tres PNG**.
  Los cuatro manifiestos conservan miembros, versión API y contenido. OpenAPI
  solo cambia título y dos descripciones; los lockfiles solo cambian el nombre raíz.
- `git diff --check`: correcto. Comparación estática de las pruebas Apex:
  solo literales de datos ficticios y sus consumidores; cliente, servicio,
  controlador, trigger y lógica del LWC de producción sin cambios.

No se ejecutan Apex, despliegues ni operaciones contra Salesforce. Queda sin
observar la ejecución de las dos suites Apex con datos ficticios renombrados y la
presentación de las nuevas etiquetas en una organización desplegada. La instalación
limpia y las limitaciones de transporte siguen dentro del alcance aceptado de V1.
