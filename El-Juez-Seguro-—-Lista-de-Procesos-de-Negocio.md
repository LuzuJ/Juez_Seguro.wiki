**Asignatura:** Desarrollo de Software Seguro · EPN · 2026-A · Equipo Lynx Core

Este documento enumera los procesos de negocio que soporta la aplicación, con su
actor, su objetivo y los controles de seguridad que intervienen. Cada proceso está
implementado y verificado en el sistema.

---

## PN-01 · Acceso institucional (autenticación)
- **Actor:** Cualquier usuario del sistema (juez, secretario, auditor, administrador).
- **Objetivo:** Iniciar sesión con la identidad institucional.
- **Flujo:** El usuario entra por el proveedor de identidad (OpenID Connect / Microsoft Entra ID) con Authorization Code + PKCE. Tras autenticarse, el gateway comprueba que el dominio esté permitido y que la cuenta exista en el Padrón con un rol asignado, si pasa, emite una credencial de sesión firmada (HMAC) y redirige a la consola del rol.
- **Regla de negocio clave:** *autenticación ≠ autorización*. Un usuario institucional válido pero no inscrito en el Padrón es autenticado por el IdP pero denegado por el sistema.

## PN-02 · Provisión de cuentas y asignación de rol
- **Actor:** Administrador.
- **Objetivo:** Dar de alta una cuenta en el Padrón judicial y asignarle una función.
- **Flujo:** El administrador registra el correo institucional y elige uno de los cuatro roles (juez, secretario, auditor, administrador). Si es juez, fija además su nivel de habilitación (público / reservado / secreto). El alta y el cambio de rol quedan auditados.
- **Regla de negocio clave:** Los cuatro roles son fijos, ninguna cuenta acumula dos roles.

## PN-03 · Baja de cuentas
- **Actor:** Administrador.
- **Objetivo:** Retirar una cuenta del sistema.
- **Flujo:** Se elimina la cuenta del Padrón y su rol. Si era juez, sus causas pendientes se re-sortean entre los jueces habilitados que quedan, si alguna no tiene reemplazo, la baja se rechaza. Las causas ya resueltas conservan su registro histórico.
- **Regla de negocio clave:** Un administrador no puede darse de baja a sí mismo.

## PN-04 · Ingreso y sorteo de una causa penal
- **Actor:** Secretario.
- **Objetivo:** Registrar una causa y asignarle juez.
- **Flujo:** El secretario ingresa la ficha de la causa (número único, delito, partes, acusación, hechos, elementos de convicción, nivel de reserva). El sistema sortea imparcialmente al juez ponente entre los habilitados para ese nivel.
- **Regla de negocio clave:** El secretario no elige al juez y no conoce su
  identidad, el resultado del sorteo no revela quién fue asignado.

## PN-05 · Revisión y emisión de la sentencia
- **Actor:** Juez (ponente sorteado).
- **Objetivo:** Resolver la causa con una sentencia firmada.
- **Flujo:** El juez ve en su despacho solo las causas que le fueron asignadas y cuyo nivel su habilitación autoriza. Revisa el expediente, redacta la sentencia, el sistema depura automáticamente los metadatos (autor, dispositivo, IP, sesión, ubicación) antes de firmar con la clave del tribunal y remite el fallo. Al emitir, la causa pasa a estado resuelto.
- **Regla de negocio clave:** la sentencia publicada nunca referencia la identidad del juez; la firma demuestra pertenencia al tribunal sin identificar al individuo.

## PN-06 · Mensajería del despacho
- **Actor:** Secretario ↔ Juez ponente.
- **Objetivo:** Comunicar novedades procesales de una causa.
- **Flujo:** Existe un hilo de mensajes por causa. La secretaría escribe "al despacho" de la causa; el juez asignado responde. Los mensajes se guardan cifrados y los remitentes se identifican por función ("Secretaría" / "Despacho"), nunca por nombre.
- **Regla de negocio clave:** La comunicación no rompe el anonimato del juez, su identidad no viaja en el hilo (solo queda en la traza de auditoría).

## PN-07 · Consulta del registro de auditoría
- **Actor:** Auditor.
- **Objetivo:** Revisar los eventos de seguridad y del ciclo de las causas.
- **Flujo:** El auditor consulta el registro con filtros (fecha, tipo de evento, estado). Los eventos muestran una referencia protegida en lugar del nombre. La revelación de la identidad real solo es posible con la aprobación conjunta del cuerpo de auditores.
- **Regla de negocio clave:** Solo el rol auditor puede consultar; cualquier otro rol se deniega.

## PN-08 · Consulta pública y verificación de fallos
- **Actor:** Ciudadano (sin autenticación).
- **Objetivo:** Consultar los fallos publicados y comprobar su autenticidad.
- **Flujo:** El portal público lista los fallos y verifica la firma en el navegador contra la clave pública del tribunal, además de la integridad de la cadena.
- **Regla de negocio clave:** La verificación es independiente del servidor (el ciudadano no confía en el backend, comprueba la firma él mismo).

## PN-09 · Gobernanza de cambios críticos (multifirma)
- **Actor:** Responsables de gobernanza.
- **Objetivo:** Autorizar operaciones que degradarían la seguridad (desactivar el anonimato, el cifrado o la inmutabilidad).
- **Flujo:** Estas operaciones exigen la aprobación conjunta de varios responsables (m-de-n). Ninguna persona, ni un administrador, puede ejecutarlas en solitario.
- **Regla de negocio clave:** El sistema registra la aprobación, la ceremonia de firma es presencial.

---

## Resumen de actores y sus procesos

| Actor | Procesos que ejecuta |
|---|---|
| Administrador | PN-02, PN-03, PN-09 |
| Secretario | PN-04, PN-06 |
| Juez | PN-05, PN-06 |
| Auditor | PN-07, PN-09 |
| Ciudadano | PN-08 |
| Todos los internos | PN-01 |
