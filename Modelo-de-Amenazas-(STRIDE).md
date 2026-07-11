**Asignatura:** Desarrollo de Software Seguro · EPN · 2026-A · Equipo Lynx Core

Modelo de amenazas de la plataforma **web** con análisis **STRIDE** por componente, enfocado en
la inclusión de los componentes de seguridad. El modelo de amenaza de partida es *zero-trust*:
se asume red pública hostil, administradores de base de datos comprometidos y servidores en
la nube vulnerados.

> **Herramienta:** el DFD y la generación de amenazas se elaboran en **Microsoft Threat Modeling
> Tool** (archivo `.tm7`). Este documento define el DFD con sus **fronteras de confianza** y el
> análisis STRIDE ya resuelto con los controles reales. El DFD visual de apoyo está en
> [`dfd-amenazas.puml`](dfd-amenazas.puml) (render con PlantUML; ver instrucciones en
> [modelo-c4.md](modelo-c4.md)).

---

## 1. Diagrama de flujo de datos y fronteras de confianza

Ver el diagrama en [`dfd-amenazas.puml`](dfd-amenazas.puml). Elementos:

- **Entidades externas:** Juez, Secretario/Auditor/Admin y Ciudadano (todos por navegador);
  Microsoft Entra ID (OIDC).
- **Procesos:** P1 Consola web (SPA, **firma en el navegador**), P2 Portal público, P3 API
  Gateway, P4 Validador, P5 Persistencia, P6 Auditoría.
- **Almacenes:** D1 BD Padrón (identidad), D2 BD Fallos (anónima), D3 BD Auditoría, D4 NATS.

**Fronteras de confianza (donde cambia el nivel de confianza):**
1. **TB1 · Internet → Borde TLS** (todo lo externo es hostil; única entrada por Caddy).
2. **TB2 · Navegador del usuario → Backend** (el backend no confía en el cliente; la clave de
   firma del juez vive solo en la memoria de la pestaña y nunca cruza al backend).
3. **TB3 · Backend → Zonas de datos** (cada base es una frontera; un DBA de una zona no accede a
   otra).
4. **TB4 · Proveedor de identidad externo** (Entra ID) → sistema.

---

## 2. Análisis STRIDE por componente

### 2.1 Borde TLS (Caddy)
| Amenaza (STRIDE) | Riesgo | Mitigación implementada |
|---|---|---|
| **S**poofing | Sitio falso / MITM | TLS con certificado Let's Encrypt; HSTS fuerza HTTPS |
| **T**ampering | Alterar tráfico | TLS protege integridad en tránsito |
| **I**nfo. disclosure | Fingerprinting del servidor | Se oculta la versión (`-Server`); CSP y cabeceras de aislamiento |
| **D**oS | Saturación | Única entrada controlada; servicios internos no expuestos |

### 2.2 Gateway (identificación, sesión, RBAC)
| Amenaza | Riesgo | Mitigación |
|---|---|---|
| **S**poofing | Suplantar a un usuario | OIDC + PKCE; sesión HMAC firmada; login clásico deshabilitable |
| **T**ampering | Manipular el token/rol | El **rol NO viaja en el token**; se resuelve server-side; firma HMAC |
| **R**epudiation | Negar una acción | Cada acción se audita con sujeto y marca temporal |
| **I**nfo. disclosure | Enumerar cuentas | Denegación genérica; depuración de metadatos de red |
| **D**oS | Fuerza bruta | Bloqueo por intentos (lockout) |
| **E**levation | Escalar privilegios | Autorización por rol en cada request; separación de funciones |

### 2.3 Validador (firma de grupo)
| Amenaza | Riesgo | Mitigación |
|---|---|---|
| **S**poofing | Fallo de firmante ilegítimo | Verificación de firma Ed25519 contra la clave del tribunal |
| **T**ampering | Alterar el documento firmado | La firma cubre el contenido; cualquier cambio la invalida |
| **R**epudiation | Emisor niega el fallo | Firma criptográfica no repudiable |
| **E**levation | Firmante suspendido emite | Rechazo de firmantes suspendidos (revocación) |
| Anti-replay | Reenviar un fallo viejo | UUIDv7 + ventana de 10 min + nonce de un solo uso |

### 2.4 Persistencia (ledger de fallos)
| Amenaza | Riesgo | Mitigación |
|---|---|---|
| **T**ampering | Alterar un fallo almacenado | Ledger encadenado por hash; verificación periódica de integridad |
| **R**epudiation | Borrar un fallo | Zona de datos aislada; detección de alteración por la cadena |
| **I**nfo. disclosure | Identidad del juez en la base | La base de fallos es **anónima**: no tiene columna capaz de contener identidad |

### 2.5 ms-Auditoría (registro aislado)
| Amenaza | Riesgo | Mitigación |
|---|---|---|
| **T**ampering | Modificar/borrar eventos | Triggers append-only: la base rechaza UPDATE/DELETE |
| **I**nfo. disclosure | Revelar identidades | Referencia pseudónima; identidad cifrada hacia clave de umbral (k-de-n) |
| **R**epudiation | Negar un evento | Registro inmutable con sello temporal |

### 2.6 Zonas de datos (PostgreSQL ×3)
| Amenaza | Riesgo | Mitigación |
|---|---|---|
| **I**nfo. disclosure | DBA comprometido correlaciona datos | Tres bases físicamente aisladas, sin credenciales compartidas |
| **E**levation | La app crea/borra estructuras | Usuario de app con **solo DML** (sin DDL); mínimo privilegio |
| **T**ampering | Inyección SQL | Consultas 100% parametrizadas |

### 2.7 Firma en el navegador (consola del juez)
| Amenaza | Riesgo | Mitigación |
|---|---|---|
| **S**poofing | Robo de la clave de firma | La clave del tribunal vive **solo en memoria de la pestaña**; el servidor nunca la conoce ni la almacena; se descarta al cerrar/recargar |
| **I**nfo. disclosure | Metadatos delatan al juez | **Saneamiento de metadatos en el navegador** antes de firmar, con verificación que **falla cerrado** (si queda algún dato identificatorio, no firma) |
| **T**ampering | Alterar la sentencia tras firmar | La firma Ed25519 cubre el documento; cualquier cambio la invalida en el validador |

### 2.8 Superficies web (consolas y portal)
| Amenaza | Riesgo | Mitigación |
|---|---|---|
| **T**ampering | XSS por interpolación | UI con `textContent` (sin `innerHTML`) + CSP estricta |
| **I**nfo. disclosure | Identidad del ponente a secretaría | La respuesta no revela al juez asignado (jueces sin rostro) |
| **E**levation | Acceso a datos de otro rol | Misma origin (sin CORS); autorización server-side |

---

## 3. Riesgos residuales conocidos (honestidad)
- **Cifrado extremo a extremo del contenido del documento**: el módulo existe pero el
  documento se publica en claro; la confidencialidad recae hoy en TLS (tránsito) y el
  cifrado en reposo.
- **Estado efímero del gateway**: nonces, lockout y estado OIDC viven en memoria; un
  reinicio los restablece (en producción migrarían a un almacén con expiración).
- **Firma de clave única (emisión web)**: sin el protocolo de umbral completo en el
  navegador, la emisión web firma con una sola clave del tribunal, no con el umbral k-de-n.
- **Infraestructura de CI**: el agente de integración corre en el equipo del desarrollador
  y forma parte de la frontera de confianza.
