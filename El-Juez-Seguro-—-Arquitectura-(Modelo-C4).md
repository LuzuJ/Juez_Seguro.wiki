> **Alcance de esta versión:** el aplicativo es íntegramente web. El antiguo cliente de escritorio (Tauri) queda fuera del producto entregado. Como consecuencia, la firma de la sentencia se realiza en el navegador del juez con una clave única del tribunal; la firma de **umbral k-de-n** se documenta como **trabajo futuro**.

---

## Nivel 1 — Contexto del sistema

Quién usa el sistema y con qué sistemas externos habla.

```mermaid
C4Context
  title El Juez Seguro — Contexto (C4-L1)

  %% 1. Declarar el núcleo primero para centrar el peso del grafo
  System(js, "El Juez Seguro", "Plataforma judicial web zero-trust: sentencias anónimas pero auditables + ledger inmutable")
  System_Ext(idp, "Microsoft Entra ID", "Identidad institucional (OIDC / OAuth 2.0)")

  %% 2. Declarar actores ordenados por su carga y dominio
  Person(juez, "Juez", "Revisa causas, redacta y FIRMA la sentencia")
  Person(secretario, "Secretario", "Ingresa causas y las asigna a un juez por sorteo")
  Person(admin, "Administrador", "Provisiona cuentas, asigna roles y da de baja")

  Person_Ext(auditor, "Auditor", "Consulta el registro de eventos (referencias pseudónimas)")
  Person_Ext(publico, "Ciudadano", "Consulta y verifica las sentencias publicadas")

  %% 3. Trazar relaciones de manera distribuida
  Rel(juez, js, "Firma y emite sentencias", "HTTPS")
  Rel(secretario, js, "Ingresa y sortea causas", "HTTPS")
  Rel(admin, js, "Administra cuentas y roles", "HTTPS")
  
  Rel(js, idp, "Autentica usuarios internos", "OIDC + PKCE")

  Rel(auditor, js, "Consulta auditoría", "HTTPS")
  Rel(publico, js, "Consulta y verifica fallos", "HTTPS")
```
![image.png](/.attachments/image-21b9f421-2032-4df6-8632-e6f346e9e46e.png)

---

## Nivel 2 — Contenedores

Las piezas desplegables y cómo se comunican. Todo tras el **borde TLS (Caddy)**, única entrada
pública. Los datos viven en **tres PostgreSQL físicamente aisladas** (identidad, fallos,
auditoría), y el tránsito interno usa **NATS JetStream con mTLS**.

```mermaid
C4Container
    title El Juez Seguro — Contenedores (C4-L2)

    Person(usuario, "Juez / Secretario / Auditor / Admin")
    Person(publico, "Ciudadano")
    System_Ext(idp, "Microsoft Entra ID", "OIDC")

    Container_Boundary(nav, "Navegador del usuario (semi-confiable)") {
        Container(spa, "Consola web (SPA)", "TypeScript · Vite", "Consolas por rol. En la del JUEZ: firma Ed25519 con @noble/ed25519 y saneamiento SEC-27; la clave del tribunal vive solo en memoria de la pestaña")
    }

    System_Boundary(nube, "Backend en Azure (no confiable)") {
        Container(caddy, "Borde TLS", "Caddy 2", "HTTPS Let's Encrypt · HSTS · CSP · única entrada pública · enruta por prefijo")
        Container(consola, "Servidor consola", "nginx", "Sirve la SPA por rol bajo /app")
        Container(portal, "Portal público", "nginx · TS", "Consulta de fallos + verificación Ed25519 en el navegador")
        Container(gateway, "API Gateway", "Go", "OIDC · sesión HMAC · RBAC · scrubbing de red · gobernanza · mensajería cifrada · métricas")
        Container(validador, "MS Validador", "Go", "Verifica la firma (Ed25519) y la integridad · rechaza firmantes suspendidos")
        Container(persistencia, "MS Persistencia", "Go", "Ledger encadenado por hash (append-only) · verificación periódica de integridad")
        Container(auditoria, "MS Auditoría", "Go", "Registro aislado con referencia pseudónima · inmutable por triggers")
        ContainerQueue(nats, "NATS JetStream", "NATS", "Bus asíncrono durable · mTLS")
        ContainerDb(pgp, "BD Padrón", "PostgreSQL 18", "Cuentas, roles, expedientes, mensajes cifrados, auditoría consultable")
        ContainerDb(pgf, "BD Fallos", "PostgreSQL 18", "Ledger inmutable y anónimo")
        ContainerDb(pga, "BD Auditoría", "PostgreSQL 18", "Eventos aislados · triggers anti-UPDATE/DELETE")
    }

    System_Boundary(obs, "Observabilidad (red interna aislada)") {
        Container(prom, "Prometheus", "Prometheus", "Recolecta métricas del gateway y del host")
        Container(loki, "Loki + Promtail", "Grafana Loki", "Agrega los logs de todos los contenedores")
        Container(grafana, "Grafana", "Grafana", "Dashboards y logs · login propio · servido bajo /grafana")
    }

    Rel(usuario, caddy, "Usa las consolas", "HTTPS")
    Rel(publico, caddy, "Consulta fallos", "HTTPS")
    Rel(spa, caddy, "POST /api/fallos (sobre firmado)", "HTTPS")
    Rel(caddy, consola, "/app/*")
    Rel(caddy, portal, "/*")
    Rel(caddy, gateway, "/api/*")
    Rel(caddy, persistencia, "/consulta/*")
    Rel(caddy, grafana, "/grafana")
    Rel(gateway, idp, "Valida el login", "OIDC + PKCE")

    Rel(gateway, pgp, "Cuentas/roles/expedientes/mensajes/auditoría", "TLS")
    Rel(gateway, nats, "Publica fallos.entrada", "mTLS")
    Rel(nats, validador, "Consume fallos.entrada", "mTLS")
    Rel(validador, nats, "Publica fallos.validados", "mTLS")
    Rel(nats, persistencia, "Consume fallos.validados", "mTLS")
    Rel(nats, auditoria, "Consume (consumidor propio)", "mTLS")
    Rel(persistencia, pgf, "Inserta bloque del ledger", "TLS")
    Rel(auditoria, pga, "Inserta evento", "TLS")
    Rel(portal, persistencia, "Lee fallos publicados", "HTTPS")

    Rel(prom, gateway, "Raspa /metrics :2112", "HTTP interno")
    Rel(grafana, prom, "Consulta métricas")
    Rel(grafana, loki, "Consulta logs")
```

---

## Nivel 3 — Componentes del API Gateway (frontera de seguridad)

El gateway es la **única puerta a la lógica**: concentra autenticación, autorización y depuración.
Cada componente corresponde a un paquete real de `internal/` o `cmd/gateway`.

```mermaid
C4Component
    title API Gateway — Componentes (C4-L3)

    Container_Boundary(gw, "API Gateway (Go)") {
        Component(oidc, "Login OIDC", "internal/oidc", "Authorization Code + PKCE · valida el ID token (JWKS, emisor, audiencia, nonce) · exige selector de cuenta")
        Component(ident, "Identificación", "internal/identidad", "¿está en el Padrón? · denegación uniforme anti-enumeración")
        Component(dominios, "Allowlist de dominios", "cmd/gateway", "Solo correos institucionales (SEC-02)")
        Component(sesion, "Sesión", "internal/sesion", "Credencial HMAC firmada, con caducidad (SEC-04)")
        Component(lockout, "Control de intentos", "internal/acceso", "Bloqueo temporal tras fallos (SEC-05)")
        Component(rbac, "RBAC", "internal/acceso", "Autorización por rol · funciones disjuntas · el rol se resuelve del Padrón en cada petición")
        Component(scrub, "Depuración de red", "internal/transito", "Elimina IP de origen y huellas del navegador (SEC-26)")
        Component(msg, "Mensajería del despacho", "cmd/gateway", "Hilo por causa · remitente por función · cifrado AES-256 en reposo")
        Component(aud, "Auditoría consultable", "internal/auditoria", "Persistente en el Padrón · consulta filtrada solo para el rol auditor (SEC-20)")
        Component(gob, "Gobernanza", "internal/gobernanza", "Multifirma m-de-n de cambios críticos (SEC-30)")
        Component(met, "Métricas", "cmd/gateway", "Prometheus en puerto interno :2112, no enrutado por Caddy")
    }

    ContainerDb(pgp, "BD Padrón", "PostgreSQL")
    System_Ext(idp, "Entra ID", "OIDC")
    ContainerQueue(nats, "NATS", "mTLS")

    Rel(oidc, idp, "Descubre y valida", "OIDC")
    Rel(oidc, ident, "Correo verificado")
    Rel(ident, pgp, "¿Registrado?")
    Rel(rbac, pgp, "Rol vigente del sujeto")
    Rel(sesion, rbac, "Sujeto autenticado")
    Rel(aud, pgp, "Persiste / consulta eventos")
    Rel(msg, pgp, "Guarda / lee hilos cifrados")
    Rel(gob, nats, "Cambio autorizado")
```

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
