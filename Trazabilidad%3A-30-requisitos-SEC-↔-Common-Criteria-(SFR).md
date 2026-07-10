Mapeo de cada requisito de seguridad del proyecto (**SEC-nn**) con su **componente funcional de
seguridad (SFR)** de Common Criteria (ISO/IEC 15408, Parte 2), su responsable, dónde está
implementado y su estado.

**Leyenda de familias SFR:** FIA (identificación/autenticación), FDP (protección de datos de
usuario), FCS (soporte criptográfico), FPR (privacidad), FAU (auditoría), FPT (protección del
TSF), FMT (gestión de seguridad), FTP (canales de confianza), FTA (acceso a la TOE), FCO
(no repudio), FRU (utilización de recursos).

| SEC | Requisito (resumen) | SFR Common Criteria | Responsable | Implementación (código) | Estado |
|---|---|---|---|---|---|
| 01 | Cargar solo funciones del rol; bloquear funciones ajenas | FMT_SMR.1, FDP_ACC.1 | Carlos | `internal/acceso/roles.go` | ✅ |
| 02 | Identificación; denegar sin revelar si la cuenta existe | FIA_UID.2, FIA_ATD.1 | Carlos | `internal/identidad`, gateway `/identificacion` | ✅ |
| 03 | Impedir acción sin autenticar; re-autenticar al expirar | FTA_SSL.3, FIA_UAU.1 | Emilio | `cliente-magistrado` (gating por sesión) | ✅ |
| 04 | Rechazar token/firma de sesión alterado o reutilizado | FIA_UAU.6, FCS_COP.1 | Carlos | `internal/sesion/token.go` (HMAC + nonce) | ✅ |
| 05 | Bloqueo temporal tras 5 intentos + alerta + mensaje genérico | FIA_AFL.1 | Carlos | `internal/acceso` (ControlIntentos) | ✅ |
| 06 | Denegar expediente restringido; permitir por nivel | FDP_ACC.1, FDP_ACF.1 | Joel | `internal/expedientes`, gateway `/expediente` | ✅ |
| 07 | Auditor no emite; firmante suspendido rechazado en backend | FMT_MSA.3, FIA_UAU.2 | Joel | `internal/suspension`, validador | ✅ |
| 08 | Generar par de claves local; privada nunca al backend | FCS_CKM.1 | Emilio | `crates/seguridad` (generación local) | ✅ |
| 09 | Aleatoriedad CSPRNG (OsRng); cancelar si entropía insuficiente | FCS_RNG.1 | Emilio | `crates/seguridad` (entropía verificada) | ✅ |
| 10 | Verificar firma de grupo contra la clave del tribunal | FCS_COP.1, FDP_DAU.1 | Joel | `internal/crypto` (VerificadorEd25519), validador | ✅ |
| 11 | Purgar clave privada de memoria tras firmar | FCS_CKM.4, FDP_RIP.1 | Emilio | `crates/seguridad` (`zeroize`) | ✅ |
| 12 | Base de fallos sin identificador del emisor | FPR_ANO.1 | Jonathan | `internal/persistencia`, migración `0001_fallos` | ✅ |
| 13 | Inenlazabilidad: no correlacionar firmas del mismo juez | FPR_UNL.1 | Joel | Firma de grupo FROST (aleatorización) | ✅ |
| 14 | Jitter: ocultar el momento exacto de emisión | FPR_UNO.1 | Emilio | `crates/seguridad/jitter.rs` | ✅ |
| 15 | Revelación solo con quórum k-de-n de autoridades | FPR_ANO.2, FCS_COP.1 | Joel | `crates/seguridad/{dkg,firma_umbral,desanonimizacion}` | ✅ (librería) |
| 16 | Verificación pública de origen legítimo sin comprometer al juez | FCO_NRO.1, FDP_DAU.2 | Joel | Portal (verificación Ed25519 en navegador) | ✅ |
| 17 | Rechazar el fallo si el contenido fue alterado | FDP_UIT.1 | Joel | `internal/crypto` (integridad SHA-256), validador | ✅ |
| 18 | Registro de auditoría aislado (fecha, hash, resultado) | FAU_GEN.1 | Jonathan | `cmd/ms-auditoria`, migración `0003_auditoria` | ✅ |
| 19 | Referencia pseudónima verificable; sin revelación individual | FPR_PSE.1 | Jonathan | `internal/domain` (PseudonimoVerificable), `0005` | ✅ |
| 20 | Consulta de logs restringida al rol auditor, con filtros | FAU_SAR.1, FAU_SAR.2 | Carlos | `internal/auditoria`, gateway `/auditoria` | ✅ |
| 21 | Rechazar UPDATE/DELETE de logs por triggers + alerta | FAU_STG.4 | Jonathan | migración `0004_auditoria_inmutable` (triggers) | ✅ |
| 22 | Verificación periódica de integridad; marcar comprometido | FPT_TST.1, FAU_STG.1 | Jonathan | `internal/persistencia/integridad.go`, `/integridad` | ✅ |
| 23 | Marca de tiempo inmutable (independiente del reloj del servidor) | FPT_STM.1 | Jonathan | `internal/persistencia/sello.go` (UUIDv7) | ✅ |
| 24 | Encadenamiento por hash; alterar un registro rompe la cadena | FAU_STG.2, FDP_SDI.2 | Jonathan | `internal/persistencia/ledger.go`, `0002_ledger` | ✅ |
| 25 | Cifrado en reposo frente a un DBA superusuario | FDP_SDC.1, FCS_COP.1 | Jonathan | Outbox SQLCipher (cliente); pgcrypto disponible | ◑ parcial |
| 26 | Depurar metadatos de red gateway→microservicios | FDP_IFF.1, FPR_ANO.1 | Carlos | `internal/transito/depuracion.go` | ✅ |
| 27 | Eliminar metadatos de autor/dispositivo/IP/sesión/ubicación | FPR_ANO.1, FDP_RIP.1 | Emilio | `crates/seguridad/saneamiento.rs` | ✅ |
| 28 | mTLS obligatorio en todas las conexiones del broker | FTP_ITC.1 | Carlos | `internal/mensajeria` (NATS mTLS), certificados | ✅ |
| 29 | Outbox cifrado (SQLCipher); retransmisión sin re-firmar | FRU_FLT.1, FDP_SDI.1 | Emilio | `crates/outbox-sqlcipher`, `src-tauri` | ✅ |
| 30 | Multifirma para desactivar anonimato/cifrado/inmutabilidad | FMT_MOF.1 | Jonathan | `internal/gobernanza`, gateway `/gobernanza/cambio-critico` | ✅ |

**Estado:** ✅ implementado y probado · ◑ implementado parcialmente.

## Notas sobre el estado parcial

- **SEC-25 (cifrado en reposo):** el **outbox del cliente** sí cifra en reposo con SQLCipher
  (probado: el documento no aparece en claro, la clave incorrecta no abre, persiste entre
  reinicios). El cifrado en reposo de las bases del servidor cuenta con la extensión `pgcrypto`
  disponible y el aislamiento de instancias, pero el cifrado transparente de datos (TDE) a
  nivel de disco depende de la plataforma de despliegue; se documenta como control de
  infraestructura.

## Resumen por responsable

| Responsable | Dominio | SEC | Estado |
|---|---|---|---|
| Emilio | Cliente seguro (Tauri/Rust) | 03, 08, 09, 11, 14, 27, 29 | ✅ Completo |
| Carlos | Tránsito, gateway, NATS | 01, 02, 04, 05, 20, 26, 28 | ✅ Completo |
| Joel | Core criptográfico y validación | 06, 07, 10, 13, 15, 16, 17 | ✅ Completo |
| Jonathan | Persistencia e inmutabilidad | 12, 18, 19, 21, 22, 23, 24, 25, 30 | ✅ Completo |
