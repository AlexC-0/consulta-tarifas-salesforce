# Conexión con el proveedor — configuración verificada y repetición

La verificación de persistencia añade guardado real e histórico sin callouts; véase [PERSISTENCIA](PERSISTENCIA.md). La verificación de catálogo conserva las tres tarifas 200 y el 404; la verificación de conexión conserva 200 → 401 → 200.
Resultados en [STATUS](STATUS.md); evidencia en [evidencias-conexion.json](evidencias-conexion.json).
Proveedor y túnel quedaron cerrados. No crear otro Playground ni regenerar la clave.

## Destino y herramientas

Durante la verificación original se contrastó la identidad del Playground
P05 Consulta Tarifas mediante Organization y la tarjeta de Trailhead, y se comprobó
la API 68.0 usando el alias `p05-tarifas-dev`. Son comprobaciones históricas; no
acreditan la autenticación actual ni el destino al que apunta hoy ese alias.

Para una operación futura autorizada se utilizará la única org Developer compartida.
Antes de escribir se verificará su identidad y la versión API, siguiendo las
[condiciones previas de instalación](INSTALACION.md#condiciones-previas).
El alias por sí solo no acredita identidad. No usar destinos implícitos ni
sf org display. Conservar los datos, credenciales y permisos existentes.

El proyecto actual ya contiene sfdx-project.json y cls-meta.xml con 68.0.
prepare-project.ps1 es histórico y prepara solo las dos clases iniciales; no es un
instalador de V1 ni debe ejecutarse sobre este checkout. El procedimiento completo
está en [INSTALACION](INSTALACION.md). El despliegue incremental está verificado;
la instalación limpia está documentada y revisada estáticamente, pero no ejecutada.
Su descripción no autoriza crear una segunda org ni reinicializar la compartida.

## Proveedor y secreto

Desde proveedor/:

```powershell
npm.cmd ci --ignore-scripts
npm.cmd start
```

Usa el .env ya existente. El proceso solo escucha en 127.0.0.1:3055.
GET /health devuelve estado mínimo; tarifas exige X-API-Key y X-Request-Id.
No se sirven carpetas. Sin secreto válido, el arranque falla.

Para una instalación nueva sin .env, usar scripts/create-local-secret.ps1.
No sobrescribe ni imprime el valor. Ejecutarlo manualmente y mantener el secreto
fuera de código, argumentos y registros. No cambiar credenciales ajenas.

## Reloj

La revisión de robustez admite como máximo 1000 ms de emisión futura y rechaza toda caducidad,
sin modificar relojes ni configuración NTP. En la verificación de conexión se diagnosticaron 2,08 s de adelanto y se ejecutó,
con autorización expresa y elevación de Windows, una resincronización puntual.
Ese ajuste es evidencia histórica, no un paso operativo actual. No alterar fechas
del proveedor normal para superar pruebas. [Contrato temporal](CLIENTE_APEX.md).

## Túnel temporal

Antes de abrir un túnel público, presentar servicio, puerto, duración y finalidad
y obtener confirmación expresa. Las demostraciones anteriores ya están cerradas.

Desde la raíz del repositorio, con proveedor activo:

```powershell
.\.local\cloudflared.exe --no-autoupdate tunnel --url http://127.0.0.1:3055
```

cloudflared portable 2026.11.1 está preparado en .local, con checksum verificado.
No instalar servicios globales. Exponer solo ese puerto durante la comprobación;
tarifas tiene API key y /health es público. Cerrar al terminar.
La URL HTTPS cambia al iniciar otro Quick Tunnel; no versionarla.
No añadir autenticación por correo, incompatible con el callout no interactivo.

## Metadata reproducible sin secretos

Configuración de integración conservada y etiquetas publicables:

| Elemento | Valor |
| --- | --- |
| External Credential | **Proveedor de tarifas externo** (`P05_Proveedor_Externo`); Custom |
| Principal | P05_Compartido; NamedPrincipal; secuencia 1 |
| Parámetro protegido | ApiKey; encrypted=true |
| Cabecera | X-API-Key = {!$Credential.P05_Proveedor_Externo.ApiKey}; secuencia 1 |
| Named Credential | **Proveedor de tarifas** (`P05_Proveedor`); SecuredEndpoint; callouts habilitados |
| Opciones | Merge fields en cabecera activado; Authorization automática desactivada |
| Permission Set | **Conexión con el proveedor de tarifas** (`P05_Conexion_Proveedor`); principal, clase P05ConsultaTarifa y lectura UserExternalCredential |

External Credential y Permission Set están en force-app.
Named Credential es una plantilla sin endpoint temporal, dentro de templates/.
prepare-connection.ps1 genera un paquete Metadata API de tres componentes sin
secreto bajo .local/connection-metadata. No sobrescribe un staging existente.
Antes de repetir, retirar o archivar únicamente ese directorio temporal generado,
conservando .env y los originales. Nunca borrar .local completo.

Para una primera instalación, seguir el orden de [INSTALACION](INSTALACION.md):
solo cliente independiente y su test, paquete de conexión, conjunto completo V1,
secreto manual, permisos y datos. No desplegar todas las clases antes del esquema.
El siguiente fragmento muestra únicamente la preparación del paquete de conexión,
una vez desplegado el cliente, desde salesforce/:

```powershell
.\scripts\prepare-connection.ps1 -Endpoint https://conexion-ficticia.trycloudflare.com
sf.cmd project deploy start --metadata-dir ..\.local\connection-metadata --target-org p05-tarifas-dev --wait 10
```

Comprobar el resultado satisfactorio de cada paso antes de continuar. La URL del
ejemplo es un marcador: sustituirla por la real. No desplegarlo literalmente.
Para una repetición con credenciales ya configuradas, actualizar solo la URL de
P05_Proveedor mediante Setup y conservar principal, clave y permisos.
No recrearlos por rutina ni asignar permisos a usuarios ajenos a la demostración.
Si una operación continúa asíncronamente, consultar su resultado final con destino
explícito; ejecutar un comando no acredita éxito.

## Parámetro protegido

El valor de ApiKey está configurado. No debe recuperarse ni imprimirse para verificarlo.
Su funcionamiento se comprueba con la llamada real.

Para una instalación nueva, introducirlo manualmente en el principal mediante
Setup. Como referencia histórica, el recurso oficial empleado para credenciales es:
POST /services/data/v68.0/named-credentials/credential, con protocolo Custom,
principal P05_Compartido, tipo NamedPrincipal y credentials.ApiKey.encrypted=true.
PUT sobre el mismo recurso permite sustituir/restaurar el valor.
La vía técnica descrita utiliza stdin desde .env, nunca un argumento, código Apex
o metadata. No es una instrucción para automatizar su
introducción en una nueva instalación.
No conservar cuerpos de respuesta ni logs de depuración completos.

## Demostración real

Desde salesforce/, con proveedor y túnel activos y URL actualizada:

```powershell
sf.cmd apex run --file scripts/consulta-demo.apex --target-org p05-tarifas-dev
```

Esperado: HTTP 200, PROD-001, cantidad 3, EUR, 19.90, 59.70, UUID y 24 horas.
Guardar únicamente los campos que emite el script y correlacionar requestId con
el log mínimo del proveedor. No copiar la salida completa de depuración.

En la verificación de conexión la prueba negativa sustituyó temporalmente el parámetro protegido y lo
restauró. No repetir ese procedimiento en la revisión de robustez: la clave persistente se conserva.
El banco aislado rechaza deliberadamente con 401 después de la autenticación normal,
sin reemplazar secretos. La autenticación incorrecta real se comprueba por HTTP local
con una clave efímera independiente. Véase [ROBUSTEZ-VERIFICADA](ROBUSTEZ-VERIFICADA.md).

Estas llamadas se ejecutan fuera de Test. Los 16 métodos del cliente de la verificación de catálogo
fueron ampliados a 18 en la revisión de robustez; los mocks no prueban red o permisos ordinarios.
La demostración de conexión se realizó como
System Administrator; no se atribuye a un comercial.

Detener los procesos propios de proveedor y túnel, verificar puerto libre y
registrar resultados saneados. No modificar procesos o configuraciones ajenos.

## Repetición del catálogo

Con la organización existente, la clave conservada y un túnel autorizado activo,
actualizar únicamente la URL de P05_Proveedor. No recrear External Credential,
principal, parámetro protegido o permisos. En la verificación de catálogo se materializó la plantilla
Named Credential bajo .local y se desplegó un paquete de un solo componente:
únicamente cambió su URL. No versionar el endpoint temporal.

Desde salesforce/:

```powershell
sf.cmd apex run --file scripts/consulta-catalogo.apex --target-org p05-tarifas-dev
```

Esperado: PROD-001 × 3 = 59.70, PROD-002 × 2 = 251.00, PROD-003 × 7 = 6.93 EUR;
PROD-999 × 1 produce PRODUCT_NOT_FOUND y HTTP 404 en el proveedor.
El script comprueba importes, rechazo del desconocido y cero DML; emite únicamente
campos de tarifa o categoría/requestId, sin cuerpo externo. Correlacionar los cuatro
UUID con los logs mínimos y conservar solo esa evidencia saneada.
La prueba de clave incorrecta de la verificación de conexión no se repite por rutina si no cambia
la autenticación ni hay indicios de fallo. Cerrar los procesos propios al terminar.
## Estado tras la verificación de persistencia

Conexión y clave existentes reutilizadas. Se actualizó solo la URL temporal para
la demostración autorizada; proveedor y túnel cerrados después. La instantánea
P05-000000 permanece legible sin esos procesos. No volver a crear conexión o
secretos para leerla. La siguiente exposición temporal requiere autorización aplicable.

Los scripts antiguos consulta-demo.apex y consulta-catalogo.apex consultan sin
guardar. Para el servicio de persistencia, usar las transacciones separadas de
[PERSISTENCIA](PERSISTENCIA.md). Los resultados actuales están en
[evidencias-persistencia.json](evidencias-persistencia.json).
## Estado tras la verificación de interfaz

Demostración comercial real mediante LWC; la demo administrativa no se presentó
como prueba del comercial. Solo cambió el endpoint temporal; clave conservada.
El conjunto de conexión añade lectura UserExternalCredential, necesaria en el perfil
mínimo para usar el principal asignado; sin edición ni administración de credenciales.
[Seguridad](SEGURIDAD.md). P05-000001 guardada y correlacionada. Proveedor/túnel
detenidos; histórico/detalle comerciales comprobados tras recarga y tras un fallo
de consulta externa. Sincronización puntual con autorización expresa de la verificación de interfaz.
No reabrir túnel para leer histórico ni recrear credenciales. [Evidencia](evidencias-interfaz.json).
