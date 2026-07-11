**Asignatura:** Desarrollo de Software Seguro · Escuela Politécnica Nacional · 2026-A
**Equipo:** Lynx Core
**Versión:** 2.0 (plataforma 100 % web)

---

## 1. Resumen ejecutivo

**El Juez Seguro** es un sistema judicial *cloud-native* de arquitectura **zero-trust** que
permite emitir fallos judiciales **anónimos pero legalmente auditables**, todo desde el
**navegador**. El problema que resuelve: proteger la identidad del juez emisor (contra
represalias, presiones o corrupción) sin renunciar a la trazabilidad legal — la identidad nunca
se almacena junto al fallo y solo podría revelarse mediante un proceso de autoridades
independientes.

El modelo de amenaza asume el peor escenario: red pública hostil, administradores de base de
datos (DBA) comprometidos y servidores en la nube vulnerados. Ninguna pieza individual del
sistema es de confianza.

Las garantías del producto **entregado**:

- **Legitimidad verificable.** Cada fallo lleva una firma **Ed25519** que cualquiera puede
  verificar contra la clave pública del tribunal: prueba que lo emitió una autoridad legítima.
- **Anonimato por diseño.** La base de fallos no tiene ninguna columna capaz de contener la
  identidad del juez; los metadatos se depuran antes de firmar; la auditoría usa referencias
  pseudónimas.
- **Firma de umbral (k-de-n) — objetivo de diseño.** El esquema de **firma de grupo con
  criptografía de umbral (FROST/Ed25519)** es el corazón conceptual del proyecto y existe como
  librería. En la plataforma **web**, la firma se realiza hoy con una **clave única** del
  tribunal; ejecutar el protocolo de umbral íntegramente en el navegador es **trabajo futuro**
  documentado (§9). Esto se declara abiertamente: es una decisión de alcance, no una omisión.

## 2. Objetivos de seguridad

| Objetivo | Cómo se logra |
|---|---|
| **Anonimato del emisor** | La firma de grupo demuestra pertenencia al tribunal sin identificar al individuo; la base de fallos no tiene ninguna columna capaz de contener identidad. |
| **Auditabilidad reversible** | La identidad viaja cifrada hacia una clave de umbral; solo k-de-n auditores colaborando pueden revelarla. |
| **Integridad e inmutabilidad** | Ledger encadenado por hash + triggers append-only + verificación periódica de integridad. |
| **Confidencialidad en tránsito y reposo** | mTLS en la comunicación interna; cifrado en reposo de datos sensibles (mensajería del despacho con AES-256) y aislamiento físico de las bases. |
| **Separación de funciones** | Roles disjuntos (juez, secretario, auditor, administrador); ningún rol acumula poderes de otro. |
| **Gobernanza** | Las operaciones que degradan la seguridad exigen aprobación multifirma. |

## 3. Arquitectura general

El sistema es **100 % web**: **consolas por rol** y **portal público** que corren en el
navegador, y un **backend de microservicios** (desplegado en la nube, NO confiable) tras un
**borde TLS**. La firma de la sentencia ocurre en el **navegador del juez**.

El detalle de contenedores y componentes de seguridad está en el **Modelo C4**, con los diagramas en C4-PlantUML (`c4-1-contexto.puml`,
`c4-2-contenedores.puml`, `c4-3-componentes-gateway.puml`).

### 3.1 Flujo de emisión de un fallo (extremo a extremo, todo web)

1. El juez, en su **consola web**, revisa el expediente y redacta la sentencia. Antes de firmar,
   el navegador **sanea metadatos** (autor, dispositivo, IP, sesión, ubicación) — con verificación
   que **falla cerrado**: si tras sanear aún quedan datos identificatorios, no se firma.
2. La firma se produce **en el navegador** (Ed25519, `@noble/ed25519`); la clave del tribunal
   vive **solo en memoria de la pestaña** (nunca se persiste). Se arma el *SobreFallo* con el
   documento y la firma.
3. El **gateway** autentica la sesión, aplica RBAC (rol resuelto del Padrón), depura metadatos
   de red y encola el fallo en NATS JetStream (mTLS). Al emitir, la causa pasa a **resuelto**.
4. El **validador** verifica la firma (Ed25519) y la integridad del contenido contra la clave
   pública del tribunal; si es legítimo, lo reenvía. Rechaza firmantes suspendidos.
5. La **persistencia** lo escribe como nuevo bloque del **ledger encadenado por hash**, sin
   ninguna identidad del emisor.
6. En paralelo, la **auditoría** genera un registro aislado (segunda base de datos) con una
   referencia pseudónima, para trazabilidad sin exponer al juez.
7. El **portal público** lista el fallo y **verifica la firma en el navegador** del ciudadano
   contra la clave pública del tribunal: una firma válida prueba la legitimidad **sin revelar
   quién** la emitió.

## 4. Componentes

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Consola web por rol | Vite · TypeScript · nginx | Superficies de admin/secretaría/juez/auditor tras login OIDC. En la del juez: **firma Ed25519 y saneamiento de metadatos en el navegador** |
| Portal público | Vite · TypeScript · nginx | Consulta y verificación Ed25519 en el navegador |
| Gateway | Go | Identificación, sesión HMAC, RBAC, scrubbing de red, OIDC, gobernanza |
| Validador | Go | Verificación de firma de grupo, integridad, rechazo de suspendidos |
| Persistencia | Go · PostgreSQL | Ledger de fallos encadenado, verificación periódica de integridad |
| Auditoría | Go · PostgreSQL | Registro aislado, pseudónimos, material de revelación k-de-n |
| Padrón | PostgreSQL | Cuentas, roles y expedientes persistentes (zona de identidad) |
| Borde | Caddy | TLS público (Let's Encrypt), enrutamiento por prefijo |
| Mensajería | NATS JetStream | Transporte asíncrono con mTLS entre microservicios |

**Aislamiento de datos:** tres instancias PostgreSQL físicamente separadas —**Fallos**
(anónima), **Auditoría** (aislada) y **Padrón** (identidad)— sin usuarios ni contraseñas
compartidos. Un DBA que comprometa una zona no puede correlacionar con las otras.

## 5. Decisiones de diseño relevantes

- **Verificación Ed25519, no pairings.** Una firma agregada FROST(Ed25519) es una firma
  Ed25519 estándar (RFC 8032), verificable con `crypto/ed25519` de la biblioteca estándar de
  Go (auditada, tiempo constante). Se evita implementar criptografía a mano.
- **El rol no viaja en el token de sesión.** El token solo lleva el sujeto, un nonce y una
  firma HMAC. El rol se resuelve en el servidor, contra el Padrón, en cada petición: es
  imposible inyectar o escalar el rol desde el cliente.
- **Autenticación ≠ autorización.** El login OIDC (Microsoft Entra ID) confirma la identidad,
  pero el acceso exige además estar registrado en el Padrón con un rol; un usuario
  institucional cualquiera es autenticado pero denegado.
- **Fallar cerrado.** Ante un error de base de datos o una verificación indeterminada, el
  sistema deniega por defecto.

## 6. Stack tecnológico

- **Frontend (web):** TypeScript + Vite, servido por nginx. Firma en el navegador con
  `@noble/ed25519`; saneamiento de metadatos portado a TypeScript.
- **Backend:** Go 1.26.5 (stdlib `crypto/ed25519`), `pgx` (PostgreSQL), `nats.go`,
  `go-oidc` + `oauth2` (OIDC/PKCE), `prometheus/client_golang` (métricas).
- **Datos:** PostgreSQL 18 ×3 (aisladas, TLS con certificado de cliente, triggers append-only,
  usuario de aplicación con mínimo privilegio).
- **Mensajería/borde:** NATS JetStream (mTLS), Caddy (TLS Let's Encrypt, HSTS, CSP).
- **Observabilidad:** Prometheus + Grafana + Loki/Promtail (red interna, sin exposición pública).
- **DevOps:** Azure DevOps (CI: Gitleaks, GoSec, cargo-audit, tsc; CD con aprobación manual y
  Variable Group), Docker (imágenes distroless, no-root), despliegue en VM de Azure.

> **Nota sobre el cliente de escritorio.** El repositorio conserva un cliente Tauri/Rust
> (`cliente-magistrado/`) que fue la implementación de referencia original de alta seguridad
> (firma FROST local, outbox cifrado, purga de memoria). **No forma parte del producto web
> entregado**; se mantiene como evidencia histórica y base para el trabajo futuro de firma de
> umbral en el navegador.

## 7. Seguridad de la aplicación (CI/CD)

El pipeline de integración continua ejecuta en cada cambio:

- **Gitleaks** — detección de secretos filtrados.
- **GoSec** — análisis estático de seguridad del código Go (SAST).
- **cargo-audit** — vulnerabilidades conocidas en dependencias Rust.
- **tsc** — compilación estricta de TypeScript.
- **go test / cargo test** — pruebas unitarias y de integración.

## 8. Capacidades adicionales de la plataforma web

Sobre el flujo base se implementaron además:

- **Emisión de la sentencia en el navegador (firma web).** El juez firma la sentencia desde
  la consola web con la clave del tribunal; el documento se sanea (metadatos) y se remite. Al
  emitir, la causa pasa a estado *resuelto* (cierre del ciclo causa↔sentencia). Se verificó la
  interoperabilidad de la firma navegador→backend.
- **Mensajería del despacho.** Hilo de comunicación por causa entre secretaría y el juez
  ponente, con remitentes por función (no por nombre) y mensajes **cifrados en reposo**
  (AES-256-GCM). No rompe el anonimato del juez.
- **Baja de cuentas con re-sorteo.** El administrador puede retirar una cuenta; las causas
  pendientes de un juez dado de baja se re-sortean, con ancla anti-bloqueo del último
  administrador.
- **Auditoría consultable persistente.** El registro que consulta el auditor se persiste y
  sobrevive a los reinicios.
- **Observabilidad.** Métricas de aplicación por endpoint (Prometheus), tableros (Grafana) y
  logs centralizados de los microservicios (Loki), en una red interna sin exposición pública.

## 9. Estado y límites conocidos (honestidad técnica)

- Los **30 requisitos SEC** están implementados y probados (ver
  [trazabilidad-sec-common-criteria.md](trazabilidad-sec-common-criteria.md)).
- La **firma de umbral (SEC-15)** está implementada y validada con vectores reales Rust→Go. La
  emisión web firma hoy con una **clave única** del tribunal (no con el umbral k-de-n en el
  navegador): límite documentado.
- El **cifrado extremo a extremo del documento** (SEC-25 a nivel de contenido) existe como
  módulo pero aún no está cableado en el flujo vivo; el documento se publica en claro y la
  confidencialidad recae hoy en el cifrado en reposo y el mTLS de transporte.
- El **estado efímero del gateway** (nonces, lockout, estado OIDC) vive en memoria y se
  restablece al reiniciar.
- La **notarización externa** (Trillian / OpenTimestamps) está planeada, no implementada.

## 10. Despliegue

El sistema se despliega con `docker compose` (todas las imágenes se construyen desde el
repositorio). El borde Caddy obtiene automáticamente el certificado TLS de Let's Encrypt para
el dominio público y es la **única entrada** desde Internet; las bases de datos y la mensajería
nunca se exponen. La guía paso a paso está en [../EJECUCION.md](../EJECUCION.md).
