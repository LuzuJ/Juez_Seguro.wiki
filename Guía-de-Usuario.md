Guía práctica para usar el sistema según tu rol. Todas las superficies web se abren desde el
mismo dominio institucional y el sistema te lleva automáticamente a la consola que te
corresponde según tu rol.

---

## 1. Ingreso al sistema

1. Abre en tu navegador la dirección de la plataforma, por ejemplo:
   `https://juez-seguro-lynx.eastus.cloudapp.azure.com/`
2. Para entrar a tu consola de trabajo, ve a **/app/** o pulsa **Ingresar con cuenta
   institucional**.
3. Se te redirige a **Microsoft** (inicio de sesión institucional). Ingresa con tu correo
   `@epn.edu.ec` y tu contraseña (y el segundo factor si tu cuenta lo pide).
4. Al volver, el sistema reconoce tu rol y te muestra tu consola.

> **Importante:** iniciar sesión en Microsoft **no** basta para usar el sistema. Tu cuenta
> además debe estar **registrada en el Padrón** con un rol asignado. Si no lo está, verás un
> mensaje genérico de acceso denegado — pide al administrador que te provisione.

**Cerrar sesión:** botón **Salir** en la barra superior.

## 2. Roles y qué puede hacer cada uno

| Rol | Puede | No puede |
|---|---|---|
| **Administrador** | Provisionar cuentas y asignar roles; gobernanza multifirma | Juzgar, auditar, gestionar causas |
| **Secretario** | Crear causas y asignarlas por sorteo | Juzgar, auditar, administrar |
| **Juez** | Ver sus causas asignadas, revisar el expediente, dictar sentencia | Crear causas, autoasignarse, auditar |
| **Auditor** | Consultar el registro de eventos (referencias pseudónimas) | Emitir fallos, gestionar causas o cuentas |

La **separación de funciones** es estricta: ningún rol acumula poderes de otro.

## 3. Consola del Administrador

Sirve para dar de alta usuarios y asignarles su rol.

1. En **Provisionar cuenta y asignar rol**, escribe el **correo institucional** de la persona.
2. Elige el **rol** (juez, secretario, auditor, administrador).
3. Si es **juez**, elige su **nivel de habilitación** (Público, Reservado o Secreto): determina
   qué causas puede recibir por sorteo y consultar.
4. Pulsa **Provisionar cuenta**. La operación queda **auditada**.

> La cuenta también debe existir en el directorio institucional (Entra ID): aquí se le asigna su
> **función** dentro del sistema; el directorio es donde la persona **inicia sesión**. Sin ambas
> mitades, el acceso se deniega.

**Dar de baja una cuenta.** En **Dar de baja una cuenta**, escribe el correo y confirma. Si es un
juez con causas **pendientes**, estas se **re-sortean** automáticamente entre los jueces
habilitados que queden; si alguna no tuviera reemplazo, la baja se rechaza (provisiona antes otro
juez del nivel). No puedes darte de baja a ti mismo.

> Los cambios de rol y las bajas quedan registrados. Las operaciones que degradan la seguridad
> del sistema (desactivar anonimato, cifrado o inmutabilidad) **no** las puede hacer un
> administrador en solitario: requieren **aprobación multifirma** de varios responsables.

## 4. Consola de Secretaría

Sirve para registrar una causa penal y asignarla a un juez.

1. Completa **número de causa**, **procesado**, **fiscalía**, **hechos** y **nivel de reserva**.
2. Pulsa **Crear y sortear juez**.
3. El sistema **sortea criptográficamente** al juez entre los habilitados para ese nivel. El
   secretario **no elige** al juez — así se preserva la imparcialidad.

Si no hay jueces habilitados para el nivel elegido, el sistema lo indica.

## 5. Consola del Juez (Despacho)

1. Verás la **bandeja** con tus **causas asignadas**.
2. Pulsa **Revisar** en una causa para abrir el **expediente**: delito, fiscalía, procesado,
   defensa, ofendido, acusación, hechos y pruebas.
3. Pulsa **Dictar y firmar sentencia**. Se abre el compositor:
   - **Clave de firma:** pega tu **clave privada del tribunal** (desde tu gestor de
     contraseñas) y pulsa **Cargar clave**. La clave vive **solo en esta ventana** y se descarta
     al cerrarla o recargar; por eso se pide en cada sesión.
   - **Compón la sentencia:** veredicto (culpable/absuelto), considerandos, normas aplicadas y la
     pena (o el motivo de absolución).
   - Pulsa **Firmar y emitir**. El navegador **depura los datos identificatorios** del texto
     antes de firmar (si quedara alguno, no deja firmar) y remite la sentencia. La causa pasa a
     **resuelta**.

> Solo ves las causas que te fueron asignadas y para las que tienes nivel suficiente (SEC-06).
> Tu firma prueba que la sentencia proviene de una autoridad legítima del tribunal, **sin
> exponer tu identidad** al público ni a las partes.

## 5.1 Mensajería del despacho

Secretaría y el despacho de una causa pueden comunicarse por un **hilo por causa**:

- En la consola de **secretaría**, abre la causa y su hilo; en la del **juez**, el hilo aparece
  bajo el expediente.
- Los mensajes se identifican por **función** (“Secretaría” / “Despacho”), **nunca por nombre**:
  la secretaría no sabe qué juez lleva la causa.
- Los mensajes se guardan **cifrados** (AES-256). El hilo se actualiza cada pocos segundos.

## 6. Consola del Auditor

1. En **Consulta de auditoría**, filtra por **tipo de evento**, **desde** y **hasta**.
2. Pulsa **Consultar registro**. Verás la tabla de eventos con su **referencia pseudónima**.
3. La **identidad real** detrás de un pseudónimo **no** se muestra aquí ni en ninguna consulta.
   Por diseño, su revelación exigiría el **proceso de umbral de auditores (k-de-n)** — que ningún
   auditor individual puede ejecutar en solitario.

## 7. Portal público de consulta

Cualquier persona, sin iniciar sesión, puede verificar un fallo:

1. Abre la raíz del dominio (por ejemplo `https://juez-seguro-lynx.eastus.cloudapp.azure.com/`).
2. Busca por **número de causa o folio**.
3. Abre el detalle: verás el documento, la marca de tiempo y el resultado de la **verificación
   de la firma** — que se calcula **en tu propio navegador** contra la clave pública del
   tribunal. Una firma válida prueba que el fallo fue emitido por un miembro legítimo del
   tribunal, **sin revelar quién**.

## 8. Preguntas frecuentes

**Inicié sesión en Microsoft pero me deniega el acceso.**
Tu cuenta no está en el Padrón, o no tiene rol. Pide al administrador que te provisione.

**La primera vez la app pidió "aprobación del administrador".**
Es una política del tenant institucional: la app debe ser aprobada una vez por el área de TI.
Una vez aprobada, el ingreso es directo para todos.

**¿Puede el administrador leer los fallos o saber qué juez los firmó?**
No. La base de fallos es anónima por diseño y está aislada del Padrón de identidades. La
identidad del juez nunca se almacena junto al fallo.

**¿Dónde queda mi clave de firma?**
Solo en la memoria de la pestaña del navegador mientras dura la sesión; se descarta al cerrar o
recargar. El sistema **nunca** la almacena ni la conoce. Guárdala en tu gestor de contraseñas.

**Olvidé mi contraseña / no puedo ingresar.**
La contraseña la gestiona el directorio institucional (Microsoft), no esta plataforma. Usa el
enlace de la pantalla de acceso o contacta al administrador para que la restablezca.
