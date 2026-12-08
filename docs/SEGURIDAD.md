# Seguridad e integridad — revisiones de persistencia, interfaz y robustez

## Permisos

Perfil base usado en pruebas: Minimum Access - Salesforce, sin rol ni permisos amplios.
Tres conjuntos separan las responsabilidades:

| Permission Set | Concesiones |
| --- | --- |
| P05_Datos_Tarifas | Leer Product2/código; crear y leer ConsultaTarifa__c y sus campos; sin editar ni borrar objetos, View All o Modify All |
| P05_Consultar_Tarifas | Custom Permission P05_Consultar_Tarifas, servicio/controlador, aplicación Tarifas de proveedor y pestaña Consulta de tarifas y LightningExperienceUser |
| P05_Conexion_Proveedor | Cliente HTTP, principal externo P05_Compartido y lectura UserExternalCredential |

La creación exige FLS de escritura de campos, pero no permiso de edición del objeto.
Así se permite insert USER_MODE y se niega update/delete ordinario. El trigger
cierra la posibilidad de insertar valores arbitrarios con ese permiso de creación.

P05TarifasServicio es with sharing. Comprueba permiso funcional, CRUD y FLS antes
del callout. Consulta Product2 con WITH USER_MODE; escribe con insert as user
y usa queryWithBinds con AccessLevel.USER_MODE para el histórico.
No hay escrituras SYSTEM_MODE en el servicio.

El detalle y la lista filtran además OwnerId=usuario actual, incluso para el
administrador que use este servicio. La lista admite 1–100 registros y ordena
por CreatedDate DESC, Id DESC. No hay callouts en esas operaciones.
El acceso administrativo directo a los datos queda fuera de esa restricción de servicio.

Referencia: [operaciones de datos en modo usuario](https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-classes-enforce-usermode.html).
El modo se expresa explícitamente para no depender del comportamiento predeterminado
de una versión de API.

## Control de creación e inmutabilidad

P05ConsultaTarifaIntegridad se ejecuta before insert/update/delete y after undelete.
La clase de servicio conserva un candidato privado, sin setter ni TestVisible,
creado exclusivamente a partir del producto leído y la respuesta HTTP validada.

Justo antes del insert, el servicio copia ese candidato al contexto privado.
El trigger consume el contexto una sola vez y exige una sola fila, el propietario
actual y coincidencia de todos los campos de instantánea. El servicio limpia
siempre el contexto en finally. No hay interruptor público, token aceptado del
consumidor ni excepción Test.isRunningTest.

Una inserción directa, edición, borrado o recuperación no dispone de ese contexto
y recibe P05_INTEGRITY. La entrada pública del trigger únicamente comprueba y
rechaza; llamarla fuera del trigger también falla. No concede autorización.

La autorización funcional y el control de integridad son distintos.
Un usuario con Create sigue sin poder insertar arbitrariamente por UI/API.
El trigger también rechaza update/delete en SYSTEM_MODE con la configuración
actual. La eliminación del producto puede limpiar el lookup por SetNull, pero
no altera los valores históricos copiados.

No es un archivo de auditoría inviolable: un administrador con capacidad para
cambiar código/configuración puede desactivar o sustituir estos controles.
Automatizaciones futuras sobre el objeto deben respetar el mecanismo; esta verificación
no añade Flows ni triggers adicionales que modifiquen instantáneas.

## Fallos y datos externos

El consumidor solo proporciona Id de Product2 y cantidad Decimal.
Nombre y código salen de Salesforce, propietario del contexto ejecutor,
fecha de recepción del reloj de Salesforce e importes de la respuesta validada.
No se aceptan secretos, URL, precio, propietario o respuesta externa como argumentos.

El cliente conserva categorías y requestId para errores HTTP, timeout y respuesta
inválida. Ninguno crea instantáneas. Un fallo de inserción o relectura provoca
rollback y SAVE_FAILED, sin devolver ID ni detalles internos de DML.

## Pruebas y límites

Los usuarios y Permission Sets parciales de las suites y sus datos se crean solo en tests y
se revierten al terminarlos. System.runAs se combina con USER_MODE y comprobaciones
explícitas de permisos; no se usa como sustituto de CRUD/FLS.

Los fixtures históricos se generan llamando al propio servicio en trabajos
Queueable exclusivos de test, en transacciones separadas. El servicio de producción
es síncrono. El mock verifica que el servicio no añade DML antes del callout;
el contador base puede incluir operaciones del fixture y System.runAs.

Se comprueban falta de permiso funcional, objeto Product2 inaccesible, ausencia
de permisos de datos y ausencia de FLS de creación de Total__c, antes del HTTP.
También propietario/autoría, acceso propio/ajeno, escritura directa,
update/delete, contexto privado tras un fallo, histórico caducado y orden estable.

Para provocar una FK inválida, un mock elimina un producto de prueba sin
instantáneas mediante el usuario que lo creó. No se añade ninguna puerta de
prueba al servicio ni se altera la integridad. Otra prueba espera brevemente
la caducidad real de una tarifa próxima a vencer; no cambia reloj o campos.

La verificación de persistencia acreditó la llamada real como administrador; su evidencia se conserva en
[PERSISTENCIA-VERIFICADA](PERSISTENCIA-VERIFICADA.md). Verificación de interfaz incorpora la cuenta comercial persistente autorizada;
el resultado de su recorrido interactivo y restauración consta en [STATUS](STATUS.md).

## Adaptador y presentación de la verificación de interfaz

P05TarifasControlador es with sharing y conserva las comprobaciones del servicio.
Sus cinco métodos Aura, incluida la lectura horaria de la revisión de robustez, son imperativos y
no cacheables. El guardado acepta solo
productId y quantity. P05ProductoOpcion y P05TarifaVista son DTO de nivel superior
con propiedades AuraEnabled; no se expone la clase interna Detalle ni un SObject.
Productos: autorización funcional, CRUD/FLS, WITH USER_MODE, activos/código válido,
orden nombre/Id, máximo 200 candidatos y exclusión del fixture negativo PROD-999.
Histórico: 50 propias; detalle ajeno rechazado por el servicio.

Los errores conocidos se traducen mediante una lista de categorías admitidas.
Solo se extrae requestId con formato UUID; no se devuelven stacks ni mensajes DML.
Errores desconocidos invitan a revisar el histórico antes de repetir el guardado.
No hay bucles de reintento en la aplicación, modificaciones de precios en JavaScript ni llamada
directa del navegador al proveedor. El control privado de integridad no cambia.

Los permisos específicos ausentes del perfil mínimo fueron comprobados en la organización:
LightningExperienceUser permite entrar en Lightning, y lectura UserExternalCredential
permite usar el secreto protegido con el principal expresamente asignado. No se
conceden Create/Edit/Delete de ese objeto ni permisos de administración.
Referencias oficiales: [acceso a Lightning](https://help.salesforce.com/s/articleView?id=sf.lex_enable_users.htm&language=en_US&type=5) y
[credenciales de usuario y acceso al secreto](https://developer.salesforce.com/docs/platform/named-credentials/references/named-credentials-reference/nc-glossary.html).

## Robustez temporal

La tolerancia de 1000 ms afecta exclusivamente a emisión; no concede gracia a
tarifas caducadas. El servicio comprueba caducidad antes del DML y el trigger sobre
el candidato original antes de insertar. USER_MODE, permisos y contexto privado
de un solo uso permanecen. No hay setters ni excepciones de integridad para tests.

El DTO incluye serverNow y obtenerHora permite actualizar solo la referencia de
Salesforce con el permiso funcional existente. No admite fecha ni identidad del
consumidor y no accede al proveedor. La estimación del LWC nunca autoriza guardados.

El banco de fallos vive en scripts de prueba; el servidor normal no lo importa.
Se activa por comando explícito, escucha en loopback y lee el escenario desde un
archivo local. No tiene rutas de administración. Los fallos inducidos se aplican
después de autenticación y validación normales. No sustituye la clave persistente.
La sonda administrativa compara todos los campos históricos antes y después de
cada rechazo. Los resultados de red se distinguen de HttpCalloutMock y Jest.

La restauración de Login As puede realizarse con el campo
enableAdminLoginAsAnyUser de [SecuritySettings](https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-securitysettings.html),
mediante el destino del proyecto ya autenticado. Comparar metadata antes/después y cambiar
solo ese valor. No iniciar automáticamente una nueva sesión si el cierre comercial
termina también la sesión administrativa del navegador.
