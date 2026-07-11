**Asignatura:** Desarrollo de Software Seguro · EPN · 2026-A · Equipo Lynx Core

Este documento explica la refactorización de la aplicación web anterior (monolítica) hacia
una arquitectura de microservicios, la tecnología usada y por qué la separación **refuerza
la seguridad** además de la escalabilidad.

---

## 1. Arquitectura monolítica (punto de partida)

![comparativo-1-monolito.png](/.attachments/comparativo-1-monolito-55d7c71b-6e48-4e72-a0ec-8d59f22295db.png)

**Características:** un único despliegue, una sola base de datos compartida, toda la lógica
en el mismo proceso.

**Limitaciones para este dominio (críticas en seguridad):**
- Una **única base de datos** mezcla identidades del juez, fallos anónimos y auditoría: un
  DBA comprometido lo ve todo y puede **correlacionar** identidad ↔ fallo (rompe el anonimato).
- Un fallo en cualquier módulo compromete **todo** el proceso (radio de impacto total).
- No hay **frontera de confianza** interna: la superficie pública y la lógica sensible
  comparten espacio de memoria.
- Difícil aplicar **mínimo privilegio** por función.

---

## 2. Arquitectura de microservicios (implementada)

![comparativo-2-microservicios.png](/.attachments/comparativo-2-microservicios-885658e4-fac5-4853-ae0b-c1e4cf32c6c4.png)

**Servicios (cada uno con responsabilidad única):**
| Servicio | Responsabilidad | Tecnología |
|---|---|---|
| Gateway | Identificación, sesión, RBAC, OIDC | Go |
| Validador | Verificación de firma de grupo e integridad | Go |
| Persistencia | Ledger de fallos encadenado | Go + PostgreSQL |
| ms-Auditoría | Registro aislado e inmutable | Go + PostgreSQL |
| Portal / Consolas | Superficies web | TypeScript + nginx |
| Borde | TLS y enrutamiento | Caddy |

**Comunicación:** asíncrona por **NATS JetStream con mTLS** entre servicios; el borde
enruta por prefijo hacia el gateway, la persistencia (consulta pública) y las superficies web.

---

## 3. Refactorización de la base de datos (*database per service*)

La única base del monolito se separó en **tres instancias PostgreSQL físicamente aisladas**,
sin usuarios ni contraseñas compartidos:

| Zona | Contiene | Por qué separada |
|---|---|---|
| **Padrón** | Cuentas, roles, expedientes (identidad del juez) | Zona de identidad; nunca toca los fallos |
| **Fallos** | Ledger de sentencias **anónimas** | No tiene ninguna columna capaz de contener identidad |
| **Auditoría** | Eventos con pseudónimo e identidad cifrada | Aislada; la revelación exige quórum k-de-n |

**Resultado de seguridad:** un DBA que comprometa una zona **no puede correlacionar** con las
otras. El anonimato del juez deja de depender de la buena fe del operador y pasa a ser una
propiedad **estructural**.

---

## 4. Patrones de microservicios aplicados

| Patrón | Dónde | Para qué |
|---|---|---|
| **API Gateway** | `cmd/gateway` + borde Caddy | Punto único de entrada; centraliza autenticación, RBAC y depuración de metadatos |
| **Database per Service** | 3 PostgreSQL aisladas | Aislamiento de datos y mínimo privilegio por zona |
| **Mensajería asíncrona (pub/sub)** | NATS JetStream | Desacople entre servicios; reentrega durable si un consumidor está caído |
| **Circuit-breaking implícito / fallar cerrado** | Todos los servicios | Ante error o duda, se deniega por defecto (no se degrada la seguridad) |

*(La reentrega durable de JetStream se comprobó en vivo: un fallo emitido antes de aplicar
las migraciones quedó retenido y se persistió solo cuando las tablas existieron.)*

---

## 5. Cuadro comparativo

| Criterio | Monolito | Microservicios (implementado) |
|---|---|---|
| Aislamiento de datos | Una base compartida | 3 bases aisladas (identidad/fallos/auditoría) |
| Radio de impacto de un fallo | Total | Acotado a un servicio |
| Fronteras de confianza internas | No | Sí (borde, backend, zonas de datos) |
| Mínimo privilegio por función | Difícil | Por servicio y por usuario de BD |
| Escalado | Todo o nada | Por servicio |
| Despliegue / CD | Un artefacto | Contenedores independientes, CD con aprobación |
| Anonimato del juez | Depende del operador | Propiedad estructural (separación física) |

**Conclusión:** para este dominio la arquitectura de microservicios no es solo una decisión
de escalabilidad, sino un **control de seguridad de primer orden**: convierte el anonimato y
el aislamiento en propiedades de la arquitectura, no en promesas de configuración.
