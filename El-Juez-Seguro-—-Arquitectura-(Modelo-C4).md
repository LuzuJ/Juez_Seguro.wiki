> **Alcance de esta versión:** el aplicativo es íntegramente web. El antiguo cliente de escritorio (Tauri) queda fuera del producto entregado. Como consecuencia, la firma de la sentencia se realiza en el navegador del juez con una clave única del tribunal; la firma de **umbral k-de-n** se documenta como **trabajo futuro**.

---

## Nivel 1 — Contexto del sistema

Quién usa el sistema y con qué sistemas externos habla.

![image.png](/.attachments/image-c5877e15-7436-4719-a9fd-0bf774b847eb.png)

---

## Nivel 2 — Contenedores

Las piezas desplegables y cómo se comunican. Todo tras el **borde TLS (Caddy)**, única entrada
pública. Los datos viven en **tres PostgreSQL físicamente aisladas** (identidad, fallos,
auditoría), y el tránsito interno usa **NATS JetStream con mTLS**.

![c4-2-diagrama-contenedores.png](/.attachments/c4-2-diagrama-contenedores-bcda512d-5604-4474-8f9b-9c34cc87483d.png)

---

## Nivel 3 — Componentes del API Gateway (frontera de seguridad)

El gateway es la **única puerta a la lógica**: concentra autenticación, autorización y depuración.
Cada componente corresponde a un paquete real de `internal/` o `cmd/gateway`.

![c4-3-diagrama-componentes.png](/.attachments/c4-3-diagrama-componentes-7abff865-b1ba-4c2e-8a2d-28480aea4468.png)

---

## 4. Componentes de seguridad por contenedor

| Contenedor | Componentes de seguridad | SEC |
|---|---|---|
| **Consola web (navegador)** | Firma Ed25519 en memoria de la pestaña (clave única) · saneamiento de metadatos SEC-27 en TS (fallar cerrado) · `textContent` (anti-XSS) · sesión en `sessionStorage`, nunca `localStorage` | 27 (parcial 13/16) |
| **Borde TLS (Caddy)** | HTTPS Let's Encrypt · HSTS · CSP estricta (scripts solo del propio origen) · X-Frame-Options / nosniff / Referrer-Policy · oculta versión del servidor | 28 |
| **API Gateway** | Denegación anti-enumeración · sesión HMAC con caducidad · lockout por intentos · RBAC (rol server-side) · scrubbing de red · OIDC+PKCE · gobernanza multifirma · mensajería cifrada · auditoría consultable persistente | 01, 02, 04, 05, 20, 26, 30 |
| **MS Validador** | Verificación Ed25519 (RFC 8032, stdlib) · integridad SHA-256 · ventana anti-replay de 10 min · rechazo de firmantes suspendidos | 06, 07, 10, 16, 17 |
| **MS Persistencia** | Ledger encadenado por hash · anonimato estructural (sin identidad del emisor) · sello temporal UUIDv7 inmutable · verificación periódica de integridad | 12, 22, 23, 24 |
| **MS Auditoría** | Registro físicamente aislado · referencia pseudónima verificable · identidad cifrada hacia clave de umbral de auditoría | 18, 19 |
| **PostgreSQL ×3** | Aislamiento físico (bases y credenciales separadas) · TLS con certificado de cliente · **mínimo privilegio** (usuario de app sin DDL) · triggers anti-UPDATE/DELETE · cifrado en reposo | 21, 25 |
| **Observabilidad** | Red interna aislada sin puertos públicos · Grafana con login propio · métricas en puerto no enrutado por el borde | — |

---

## 5. Notas de estado y límites conocidos

- **Firma de umbral (SEC-15) — LÍMITE CONOCIDO.** El producto web firma la sentencia con una
  **clave única** del tribunal (Ed25519 estándar, verificable por el validador sin cambios). El
  protocolo de **umbral k-de-n (FROST + DKG)** —que reparte la clave entre varios jueces— existe
  como lógica criptográfica (`frost-ed25519`) pero **no se ejecuta en el navegador**; llevarlo al
  cliente web es **trabajo futuro**. Esto se declara abiertamente: es una decisión de alcance, no
  una omisión silenciosa.
- **mTLS.** Efectivo en la red interna (NATS y PostgreSQL con certificados). En el borde público,
  Caddy termina TLS estándar (HTTPS).
- **Cifrado del documento (SEC-25 a nivel de contenido).** El documento de la sentencia viaja
  firmado e íntegro, pero **no cifrado extremo a extremo**; la confidencialidad la aportan TLS
  (tránsito) y el cifrado en reposo de la base. Mejora futura.
- **Estado en memoria del gateway.** Los nonces de sesión y el bloqueo por intentos viven en
  memoria y se reinician con el gateway; en producción se trasladarían a un almacén con expiración.
- **Notarización externa (Trillian / OpenTimestamps).** Contemplada en el diseño original, no
  implementada; trabajo futuro.
