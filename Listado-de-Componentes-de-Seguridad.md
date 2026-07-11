**Asignatura:** Desarrollo de Software Seguro · EPN · 2026-A · Equipo Lynx Core

Inventario explícito de los controles de seguridad implementados, con la propiedad que protegen y el requisito SEC asociado. La trazabilidad detallada SEC ↔ Common Criteria está en [trazabilidad-sec-common-criteria.md](trazabilidad-sec-common-criteria.md).

---

## 1. Identidad y control de acceso

| Componente | Qué hace | Propiedad | SEC |
|---|---|---|---|
| **Autenticación OIDC** (OAuth 2.0 + PKCE, Entra ID) | Login institucional delegado; la plataforma nunca almacena contraseñas | Autenticación | 02, 04 |
| **Credencial de sesión HMAC** | Token firmado con sujeto + nonce + caducidad; **el rol NO viaja en el token** | Integridad de sesión | 04 |
| **RBAC con 4 roles disjuntos** | Autoriza por función; el rol se resuelve server-side en cada petición | Autorización, separación de funciones | 01 |
| **Allowlist de dominios** | Solo correos institucionales pasan | Control de acceso | 02 |
| **Bloqueo por intentos (lockout)** | Frena fuerza bruta / enumeración | Anti-abuso | 05 |
| **Control de acceso por nivel** | El juez solo ve causas asignadas y de su nivel de reserva | Confidencialidad | 06 |
| **Denegación genérica** | Mismo mensaje para "no existe" y "no autorizado" | Anti-enumeración | 02 |

## 2. Comunicaciones y borde

| Componente | Qué hace | Propiedad | SEC |
|---|---|---|---|
| **Borde TLS (Caddy + Let's Encrypt)** | HTTPS como única entrada pública; certificado automático | Confidencialidad en tránsito | 28 |
| **mTLS interno (NATS JetStream)** | Autenticación mutua entre microservicios | Confidencialidad e integridad interna | 28 |
| **Cabeceras de seguridad** | HSTS, X-Content-Type-Options, X-Frame-Options, Referrer-Policy, **CSP** | Defensa XSS/clickjacking | 08 |
| **Depuración de metadatos de red** | El gateway elimina IP y huellas del navegador antes de procesar | Anonimato | 26 |
| **Segmentación de red** | Bases de datos, mensajería y métricas sin puertos públicos | Reducción de superficie | 28 |

## 3. Criptografía y anonimato

| Componente | Qué hace | Propiedad | SEC |
|---|---|---|---|
| **Verificación de firma de grupo (Ed25519)** | Comprueba que el fallo proviene del tribunal sin identificar al juez | Anonimato + autenticidad | 13, 15, 16 |
| **Firma en el cliente / navegador** | La clave privada firma localmente; nunca sale al backend | No repudio, anonimato | 15 |
| **Cifrado en reposo AES-256-GCM** | Mensajería del despacho y outbox del cliente | Confidencialidad en reposo | 25 |
| **Saneamiento de metadatos del documento** | Elimina autor/dispositivo/IP/sesión/ubicación antes de firmar, falla cerrada si queda residuo | Anonimato | 27 |
| **Referencia pseudónima + desanonimización k-de-n** | La identidad viaja cifrada hacia una clave de umbral; solo un quórum la revela | Auditabilidad reversible | 19, 15 |
| **Anti-replay** | UUIDv7 + ventana de 10 min + nonce de un solo uso | Integridad temporal | 23 |

## 4. Persistencia e inmutabilidad

| Componente | Qué hace | Propiedad | SEC |
|---|---|---|---|
| **Tres zonas PostgreSQL aisladas** | Fallos (anónima), Auditoría (aislada), Padrón (identidad); sin credenciales compartidas | Aislamiento de datos | 12, 18 |
| **Usuario de aplicación de mínimo privilegio** | La app solo hace DML; las tablas las crea el usuario privilegiado (migraciones) | Mínimo privilegio | 18 |
| **Ledger encadenado por hash** | Cada fallo es un bloque enlazado; detecta alteración | Integridad / inmutabilidad | 24 |
| **Auditoría append-only por triggers** | La base rechaza modificar o borrar eventos | Inmutabilidad | 21 |
| **Verificación periódica de integridad** | Comprueba la cadena y alerta ante alteración | Detección de manipulación | 22 |
| **Registro de auditoría persistente** | El historial consultable sobrevive a reinicios | Trazabilidad | 20 |
| **Sello temporal UUIDv7** | Marca de tiempo ordenable e inmutable | No repudio temporal | 23 |

## 5. Gobernanza y resiliencia

| Componente | Qué hace | Propiedad | SEC |
|---|---|---|---|
| **Multifirma de gobernanza (m-de-n)** | Cambios críticos exigen aprobación conjunta | Control de cambios | 30 |
| **Suspensión de firmantes** | El validador rechaza fallos de firmantes suspendidos | Revocación | 07 |
| **Patrón Outbox cifrado (cliente)** | Reintenta sin re-firmar ante red intermitente | Disponibilidad / integridad | 09, 11 |
| **Jitter de transmisión** | Difiere el envío para ocultar el momento de emisión | Anonimato temporal | 14 |
| **Fallar cerrado** | Ante error o duda, se deniega por defecto | Robustez | — |

## 6. Ingeniería y operación segura

| Componente | Qué hace |
|---|---|
| **SAST en CI (GoSec)** | Análisis estático de seguridad del código Go en cada cambio |
| **Detección de secretos (Gitleaks)** | Bloquea credenciales filtradas en el historial |
| **Auditoría de dependencias (cargo-audit)** | Vulnerabilidades conocidas en dependencias |
| **SQL 100% parametrizado** | Inmunidad a inyección SQL (cero concatenación) |
| **UI con `textContent`** | Cero `innerHTML`: sin superficie de XSS por interpolación |
| **Imágenes distroless, no-root** | Contenedores mínimos, sin shell ni usuario privilegiado |
| **CD con aprobación manual** | El despliegue pasa por una compuerta auditable (Environment) |
| **Observabilidad (Prometheus / Grafana / Loki)** | Métricas por endpoint y logs centralizados de los microservicios |
