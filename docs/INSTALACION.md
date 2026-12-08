# Instalación y reproducción de V1

Procedimiento revisado estáticamente el 19/11/2026 sobre diagnóstico de transporte publicado en
`756e931`. **No ejecutado en la revisión estática; no acredita instalación limpia.** La instalación
incremental existente sí tiene evidencia de revisiones de persistencia, interfaz y robustez. Decisión de alcance en
[ACEPTACION-V1](ACEPTACION-V1.md#instalacion).

## Condiciones previas

- Usar exclusivamente el destino del proyecto autorizado. Creación, identificación inicial,
  login e introducción del secreto son manuales; esta guía no autoriza otra organización.
- En la organización actual, conservar las cinco instantáneas, la cuenta comercial,
  productos, credenciales y permisos. No aplicar una reinstalación como reinicialización.
- Herramientas existentes según [ENVIRONMENT](ENVIRONMENT.md): Node 24.13.0,
  npm 11.6.2 y Salesforce CLI 2.158.7; API 68.0. Lockfiles en ambas carpetas.
  No actualizar herramientas globales para seguir la guía.
- El procedimiento limpio presupone una organización vacía autorizada en un alcance posterior,
  con licencia Salesforce y perfil **Minimum Access - Salesforce** disponible con ese
  nombre: las suites de servicio/controlador lo consultan literalmente. No se prueba
  compatibilidad universal con otras ediciones, licencias o perfiles traducidos.
- Desde `salesforce/`, comprobar identidad sin mostrar autenticaciones:

```powershell
sf.cmd data query --query "SELECT Name,OrganizationType,IsSandbox FROM Organization" --target-org p05-tarifas-dev
sf.cmd api request rest /services/data/ --target-org p05-tarifas-dev
```

Contrastar los datos con el destino identificado manualmente y confirmar API 68.0 antes
de escribir. El alias no acredita por sí solo identidad. No usar destino implícito,
salidas de autenticación ni URLs reutilizables de acceso.

## Dependencias y proveedor

Desde la raíz del repositorio, preparar únicamente dependencias locales:

```powershell
Push-Location proveedor
npm.cmd ci --ignore-scripts
Pop-Location
Push-Location salesforce
npm.cmd ci --ignore-scripts
Pop-Location
```

Comprobar el código de salida de cada comando antes de continuar. El proyecto DX
y metadata ya están versionados con API 68.0; **no ejecutar prepare-project.ps1**
en este checkout. Es una herramienta histórica que no sobrescribe archivos y solo
preparaba dos clases iniciales, no una instalación V1 completa.

En la organización actual reutilizar `proveedor/.env`. Solo para una primera configuración
sin ese archivo, ejecutar manualmente desde `proveedor/`:

```powershell
.\scripts\create-local-secret.ps1
```

El script no sobrescribe ni imprime la clave. No copiarla a argumentos, commits,
capturas o logs. El parámetro protegido se introducirá manualmente en Salesforce;
`.env.example` es un formato vacío, no una credencial utilizable.

Pruebas locales reproducibles, desde la raíz (no ejecutadas en la revisión estática):

```powershell
Push-Location proveedor
npm.cmd run check
Pop-Location
Push-Location salesforce
npm.cmd run test:unit
Pop-Location
```

`check` incluye TypeScript y las 45 pruebas actuales: contrato, inyección, HTTP
loopback y diagnóstico de recepciones. Las 43 pruebas del proveedor, 40 Apex y
30 Jest de `3f6a4dc` son resultados históricos. La comprobación local del
08/12/2026 ejecutó 45/45 del proveedor y 30/30 Jest; véase [STATUS](STATUS.md).

Para la demostración autorizada, desde `proveedor/` ejecutar `npm.cmd start` en una
terminal dedicada: solo `127.0.0.1:3055`, API key obligatoria y sin banco de fallos.
Preparar el túnel según [CONEXION](CONEXION.md), con autorización nueva de servicio,
puerto, duración y finalidad. El binario portable y la URL temporal son locales y
no forman parte del checkout; no asumir que `.local/cloudflared.exe` existe en
otra máquina. Su preparación/verificación manual queda fuera de esta revisión.

## Orden para una primera instalación completa

No desplegar todas las clases antes de los objetos. No reproducir los manifiestos
históricos persistencia/interfaz/robustez como una cadena limpia sobre las fuentes actuales:
los permisos y clases evolucionaron y ahora contienen referencias a la interfaz.

Desde `salesforce/`, únicamente en una instalación limpia autorizada:

**1. Cliente independiente y su prueba**, sin dependencias de los objetos de tarifas:

```powershell
sf.cmd project deploy start --source-dir force-app/main/default/classes/P05ConsultaTarifa.cls --source-dir force-app/main/default/classes/P05ConsultaTarifaTest.cls --target-org p05-tarifas-dev --test-level RunSpecifiedTests --tests P05ConsultaTarifaTest --wait 10
```

**2. Paquete de conexión sin secreto.** External Credential y su principal son
dependencia de P05_Conexion_Proveedor; ese Permission Set referencia al cliente
del paso 1. La Named Credential incorpora el endpoint HTTPS autorizado:

```powershell
$tarifasEndpoint = Read-Host 'Endpoint HTTPS temporal autorizado del proveedor'
.\scripts\prepare-connection.ps1 -Endpoint $tarifasEndpoint
sf.cmd project deploy start --metadata-dir ..\.local/connection-metadata --target-org p05-tarifas-dev --wait 10
```

El script solo admite HTTPS de Quick Tunnel y genera tres componentes en `.local`.
Si el directorio ya existe, detenerse y revisar su procedencia; no borrar `.local`
ni sobrescribir credenciales. En una instalación existente actualizar solo el endpoint.

**3. Conjunto completo de fuentes V1**, con esquema, servicio, trigger, pruebas,
DTO, interfaz, aplicación/pestaña, permisos y definición de External Credential:

```powershell
sf.cmd project deploy start --manifest manifest/v1.xml --target-org p05-tarifas-dev --test-level RunSpecifiedTests --tests P05ConsultaTarifaTest --tests P05TarifasServicioTest --tests P05TarifasControladorTest --wait 10
```

[v1.xml](../salesforce/manifest/v1.xml) enumera todos los componentes de `force-app`.
CustomObject ConsultaTarifa__c incluye sus 14 campos; Product2 aporta campo y regla.
El Permission Set funcional necesita controlador, aplicación, pestaña y permiso
personalizado; se despliegan juntos. Las suites necesitan los tres Permission Sets.
La definición de conexión también figura aquí para conservar un inventario completo;
la Named Credential dinámica procede del paso 2 y el secreto no está en metadata.
Introducir el secreto después de estos despliegues, no antes de recrear definiciones.

Tras **cada** despliegue exigir resultado final satisfactorio. Si sigue en curso,
consultar el identificador devuelto, sin volver a enviar el despliegue:

```powershell
$tarifasDeployId = Read-Host 'Identificador del despliegue pendiente de tarifas'
sf.cmd project deploy report --job-id $tarifasDeployId --target-org p05-tarifas-dev --wait 10
```

Estos comandos son un procedimiento revisado, no resultados de despliegue de la revisión estática.
`.forceignore` excluye dependencias y Jest del paquete; no eliminar los tests Apex.

**4. Configuración manual y permisos mínimos.** Introducir ApiKey protegida en
P05_Compartido mediante Setup, siguiendo [CONEXION](CONEXION.md). Asignar por Setup
los tres conjuntos de permisos a la cuenta comercial autorizada, con perfil mínimo y sin
rol. Ver [SEGURIDAD](SEGURIDAD.md). No asignar al administrador y presentar eso
como prueba comercial. El administrador de diagnóstico necesita también el permiso
funcional y de conexión para las sondas que invoquen el servicio.

**5. Catálogo ficticio**, en transacción administrativa independiente del callout:

```powershell
sf.cmd apex run --file scripts/cargar-productos.apex --target-org p05-tarifas-dev
```

Reutiliza coincidencias válidas y se detiene ante incompatibilidades. No cambia
precios en Product2. `cargar-producto-negativo.apex` es opcional para la sonda 404;
PROD-999 no debe aparecer en el selector. No cargarlo como cuarto producto comercial.

## Instalación incremental existente

La verificación de robustez desplegó ocho componentes sobre la interfaz ya
instalada. Su comando y precondición constan en [USO](USO.md). El diagnóstico de
transporte y la revisión estática posterior no desplegaron la aplicación.

Las etiquetas del mantenimiento editorial están preparadas en los metadatos
locales, sin despliegue. Su presentación en Salesforce requiere un despliegue
posterior autorizado de los componentes afectados; no está incluida en la
comprobación local ni en el manifiesto histórico de robustez.

## Demostración funcional y lectura sin proveedor

Con proveedor/túnel autorizados, endpoint actual y clave configurada:

1. Sonda administrativa opcional, desde `salesforce/`:
   `sf.cmd apex run --file scripts/consulta-demo.apex --target-org p05-tarifas-dev`.
   Esperado: PROD-001 × 3, EUR, 19.90/59.70, UUID y duración exacta de 24 h; sin DML.
   Conservar solo el JSON emitido y correlación, no la salida completa de depuración.
2. En la sesión comercial autorizada abrir Tarifas de proveedor → Consulta de tarifas.
   Seguir [USO](USO.md): cantidad inválida sin envío, consulta válida, confirmación,
   detalle e histórico propio. Cada éxito crea una instantánea que se conserva.
   Login As, si se requiere, necesita autorización propia; no es requisito de la
   aplicación ni está autorizado por esta guía.
3. Cerrar solo procesos propios, restaurar el endpoint inicial si se sustituyó y
   comprobar puerto 3055 libre. Recargar, actualizar histórico y abrir el detalle
   desde la sesión comercial. Deben seguir disponibles; no pulsar guardar como lectura.
4. Comprobación administrativa complementaria: desde `salesforce/`,
   `sf.cmd apex run --file scripts/lectura-historico.apex --target-org p05-tarifas-dev`.
   Necesita una instantánea del propio ejecutor; no lee la del comercial. La sonda
   exige cero callouts. `consulta-guardar.apex` crea otra fila y no sustituye esta lectura.

No alterar relojes para una demostración. Los errores temporales se investigan
sin desplazar fechas ni relajar validaciones. La matriz completa de fallos ya está
en las evidencias de la revisión de robustez; el diagnóstico de transporte se conserva y no se repite en la revisión estática.
