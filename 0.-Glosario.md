# Glosario

[[_TOC_]]

## Navegación

| Sección | Enlace |
|---|---|
| Inicio | [Volver a Home](/Home) |
| Descripción del Proyecto | [Ir a Descripción del Proyecto](/Descripción-del-Proyecto) |
| Requisitos | [Ver Backlogs en Azure Boards](https://dev.azure.com/LynxCore/Juez%20Seguro/_backlogs/backlog/Juez%20Seguro%20Team/Stories)  |
| Sprints | [Ver Sprints en Azure Boards](https://dev.azure.com/LynxCore/Juez%20Seguro/_sprints/backlog/Juez%20Seguro%20Team/Juez%20Seguro/Iteration%201) |

---

## Términos generales

| Término | Definición |
|---|---|
| El Juez Seguro | Sistema judicial de alta seguridad orientado a proteger la identidad del juez durante la emisión de fallos, sentencias y resoluciones. |
| Common Criteria | Marco internacional usado para especificar y evaluar requisitos de seguridad en productos de tecnología de la información. |
| TOE | Target of Evaluation. Producto o sistema que se evalúa desde el punto de vista de seguridad. |
| TSF | TOE Security Functionality. Funcionalidades del TOE responsables de aplicar políticas de seguridad. |
| SFR | Security Functional Requirement. Requisito funcional de seguridad. |
| MVP | Producto mínimo viable. Versión inicial funcional del sistema. |

---

## Términos del proyecto

| Término | Definición |
|---|---|
| Juez autorizado | Magistrado validado por el sistema para emitir fallos judiciales. |
| Auditor autorizado | Usuario con permisos para revisar registros de auditoría y trazabilidad del sistema. |
| Administrador | Usuario técnico encargado del mantenimiento y configuración del sistema. |
| Fallo judicial | Documento emitido por un juez con una resolución o decisión legal. |
| Sentencia | Resolución judicial que decide sobre un proceso o causa. |
| Dictamen | Pronunciamiento formal emitido dentro de un proceso judicial. |
| Resolución judicial | Decisión formal emitida por una autoridad judicial. |
| Identidad del juez | Información que permite reconocer individualmente al magistrado emisor. |
| Identidad encapsulada | Representación protegida de la identidad que permite mantener responsabilidad sin revelar datos reales del juez. |
| Ledger inmutable | Registro protegido donde se almacenan eventos de auditoría que no deberían modificarse sin dejar evidencia. |
| Fallo anónimo | Documento judicial cuya validez puede comprobarse sin revelar públicamente qué juez lo emitió. |

---

## Términos de privacidad

| Término | Definición |
|---|---|
| Anonimato | Propiedad que impide revelar la identidad real del usuario que ejecuta una acción. |
| Pseudonimidad | Uso de alias o identificadores alternativos para operar sin revelar la identidad real. |
| Desvinculación | Propiedad que evita relacionar varias acciones con el mismo usuario. |
| Inobservabilidad | Propiedad que impide observar que un usuario específico está usando un servicio. |
| Metadatos | Datos secundarios que pueden revelar información como origen, fecha, dispositivo, usuario o dirección de red. |
| Privacidad | Capacidad de proteger información personal o sensible frente a accesos no autorizados. |

---

## Términos criptográficos

| Término | Definición |
|---|---|
| Criptografía | Conjunto de técnicas matemáticas usadas para proteger información. |
| Firma de Anillo | Técnica criptográfica que permite demostrar que un firmante pertenece a un grupo sin revelar cuál miembro firmó. |
| Firma digital | Mecanismo criptográfico que permite verificar autenticidad e integridad de un documento. |
| Hash | Huella criptográfica usada para verificar si un dato fue alterado. |
| SHA-256 | Algoritmo hash que genera una huella digital de 256 bits. |
| Llave privada | Clave secreta usada para firmar o descifrar información. |
| Llave pública | Clave compartida que permite verificar firmas o cifrar datos. |
| Par de claves | Conjunto formado por una llave pública y una llave privada. |
| Zeroing | Técnica para sobrescribir y eliminar información sensible de memoria. |
| Entropía | Nivel de aleatoriedad usado para generar claves o valores criptográficos seguros. |
| Aleatoriedad fuerte | Generación de valores impredecibles usados en operaciones de seguridad. |

---

## Términos de seguridad

| Término | Definición |
|---|---|
| Confidencialidad | Protección para que la información solo sea accesible por usuarios autorizados. |
| Integridad | Garantía de que la información no ha sido modificada sin autorización. |
| Disponibilidad | Capacidad del sistema para estar operativo cuando se necesita. |
| Autenticación | Proceso para verificar la identidad de un usuario. |
| Autorización | Proceso para determinar qué acciones puede realizar un usuario. |
| No repudio | Capacidad de impedir que una entidad niegue haber originado una acción válida. |
| Control de acceso | Mecanismo que permite o restringe operaciones según permisos. |
| Auditoría | Registro y revisión de eventos relevantes para la seguridad. |
| Canal cifrado | Medio de comunicación protegido contra lectura o alteración no autorizada. |
| Estado seguro | Condición en la que el sistema mantiene protegidos los datos y funciones críticas incluso ante fallos. |
| Fuerza bruta | Ataque que prueba múltiples credenciales hasta encontrar una válida. |
| Suplantación | Acción de hacerse pasar por un usuario autorizado. |
| Man-in-the-Middle | Ataque donde un tercero intercepta o manipula la comunicación entre dos partes. |

---

# Códigos Common Criteria aplicados al proyecto

Esta sección resume los códigos de requisitos funcionales de seguridad usados en **El Juez Seguro**.

---

## Clases Common Criteria utilizadas

| Código de clase | Nombre de la clase | Propósito en el proyecto |
|---|---|---|
| FPR | Privacy / Privacidad | Proteger la identidad del juez emisor. |
| FCS | Cryptographic Support / Soporte criptográfico | Gestionar firmas, claves, hashes y aleatoriedad. |
| FAU | Security Audit / Auditoría de seguridad | Registrar eventos sin romper el anonimato. |
| FCO | Communication / Comunicación | Garantizar prueba de origen y no repudio. |
| FDP | User Data Protection / Protección de datos de usuario | Proteger fallos, borradores, metadatos y datos almacenados. |
| FIA | Identification and Authentication / Identificación y autenticación | Validar usuarios antes de permitir acciones críticas. |
| FMT | Security Management / Gestión de seguridad | Administrar roles, permisos y funciones de seguridad. |
| FPT | Protection of the TSF / Protección del TSF | Proteger las funciones de seguridad del sistema. |

---

## Requisitos de privacidad - FPR

| Código | Nombre | Significado | Aplicación en El Juez Seguro |
|---|---|---|---|
| FPR_ANO.1 | Anonimato | Permite ejecutar una operación sin revelar la identidad del usuario. | El fallo se almacena sin nombre, cédula, correo o identificador directo del juez. |
| FPR_UNL.1 | Desvinculación | Evita relacionar varias operaciones con el mismo usuario. | No debe poder determinarse si dos sentencias fueron emitidas por el mismo juez. |
| FPR_UNO.1 | Inobservabilidad | Impide que terceros observen el uso de un servicio por parte de un usuario. | Un atacante no debe saber cuándo un juez específico está emitiendo un fallo. |
| FPR_PSE.1 | Pseudonimidad | Permite operar con un alias sin revelar la identidad real. | Se usan identificadores criptográficos para validar autoridad sin exponer al juez. |

---

## Requisitos de soporte criptográfico - FCS

| Código | Nombre | Significado | Aplicación en El Juez Seguro |
|---|---|---|---|
| FCS_CKM.1 | Generación de claves criptográficas | Define cómo se generan claves seguras. | El cliente genera localmente el par de llaves del juez. |
| FCS_CKM.4 | Destrucción de claves criptográficas | Define la eliminación segura de claves. | La llave privada se purga de memoria después de generar la firma. |
| FCS_COP.1 | Operaciones criptográficas | Define operaciones como firma, hash o cifrado. | Se usa Firma de Anillo y SHA-256 para validar el fallo. |
| FCS_RBG.1 | Generación de bits aleatorios | Define generación segura de aleatoriedad. | La aleatoriedad protege el anonimato y el enmascaramiento de la sentencia. |

---

## Requisitos de auditoría - FAU

| Código | Nombre | Significado | Aplicación en El Juez Seguro |
|---|---|---|---|
| FAU_GEN.1 | Generación de datos de auditoría | Permite generar registros de eventos auditables. | Cada fallo emitido genera un evento de auditoría. |
| FAU_GEN.2 | Asociación de identidad del usuario | Asocia eventos con una identidad de usuario. | La identidad se mantiene encapsulada o pseudónima para no revelar al juez. |
| FAU_SAR.1 | Revisión de auditoría | Permite que usuarios autorizados revisen registros. | Solo auditores autorizados pueden revisar la información de auditoría. |
| FAU_STG.2 | Almacenamiento protegido de auditoría | Protege los registros contra eliminación o modificación. | Los logs se almacenan de forma protegida e inmutable. |

---

## Requisitos de comunicación - FCO

| Código | Nombre | Significado | Aplicación en El Juez Seguro |
|---|---|---|---|
| FCO_NRO.2 | Prueba de origen con verificación | Permite comprobar el origen de la información. | La Firma de Anillo demuestra que el fallo fue emitido por un juez autorizado. |

---

## Requisitos de protección de datos - FDP

| Código | Nombre | Significado | Aplicación en El Juez Seguro |
|---|---|---|---|
| FDP_DAU.1 | Autenticación de datos básica | Garantiza la validez de los datos. | El backend verifica que el texto del fallo no haya sido alterado. |
| FDP_ACC.1 | Control de acceso básico | Aplica una política de control de acceso. | Solo magistrados y personal acreditado pueden operar funciones judiciales. |
| FDP_ACF.1 | Control de acceso basado en atributos | Aplica permisos según atributos como roles. | Solo el rol de juez autorizado puede emitir fallos. |
| FDP_IFC.1 | Control de flujo de información básico | Controla los flujos de información. | Se bloquean fugas de metadatos que puedan identificar al juez. |
| FDP_IFF.1 | Atributos de seguridad simples | Controla flujos según atributos de seguridad. | Se eliminan identificadores de red o dispositivo para evitar rastreo. |
| FDP_SDC.1 | Confidencialidad de datos almacenados | Protege datos almacenados en memoria o base de datos. | Fallos, borradores y resoluciones se mantienen cifrados en reposo. |
| FDP_SDI.1 | Monitorización de integridad de datos almacenados | Detecta errores o alteraciones en datos almacenados. | El sistema verifica que ningún fallo haya sido modificado después de emitirse. |

---

## Requisitos de identificación y autenticación - FIA

| Código | Nombre | Significado | Aplicación en El Juez Seguro |
|---|---|---|---|
| FIA_AFL.1 | Manejo de fallos de autenticación | Controla intentos fallidos de autenticación. | El sistema bloquea ataques de fuerza bruta contra cuentas de jueces. |
| FIA_UAU.1 | Momento de autenticación | Exige autenticación antes de ciertas acciones. | El juez debe identificarse antes de interactuar con procesos protegidos. |
| FIA_UAU.2 | Autenticación antes de cualquier acción | Exige autenticación antes de ejecutar acciones controladas. | No se permite redactar o publicar fallos sin autenticación válida. |
| FIA_UAU.3 | Autenticación infalsificable | Previene autenticación falsificada o copiada. | Se rechazan credenciales o firmas robadas para evitar suplantación. |

---

## Requisitos de gestión de seguridad - FMT

| Código | Nombre | Significado | Aplicación en El Juez Seguro |
|---|---|---|---|
| FMT_MOF.1 | Gestión del comportamiento de funciones de seguridad | Limita quién puede modificar funciones de seguridad. | Solo roles autorizados pueden administrar funciones críticas. |
| FMT_MTD.1 | Gestión de datos del TSF | Restringe acceso a datos internos de seguridad. | Las configuraciones de seguridad quedan protegidas frente a usuarios no autorizados. |
| FMT_SMR.1 | Roles de seguridad | Define y mantiene roles de seguridad. | Se separan funciones de juez, auditor y administrador. |

---

## Requisitos de protección del TSF - FPT

| Código | Nombre | Significado | Aplicación en El Juez Seguro |
|---|---|---|---|
| FPT_FLS.1 | Fallo con preservación del estado seguro | Mantiene el sistema en estado seguro ante fallos. | Si el sistema cae, se protegen la identidad del juez y sus claves. |
| FPT_ITC.1 | Confidencialidad entre TSF durante transmisión | Protege datos transmitidos entre productos de confianza. | El dictamen viaja por canales cifrados. |
| FPT_ITI.1 | Detección de modificación entre TSF | Detecta alteraciones durante la transmisión. | El backend verifica que el fallo no haya sido alterado en tránsito. |
| FPT_STM.1 | Marcas de tiempo confiables | Proporciona sellos de tiempo seguros. | Cada sentencia tiene una fecha y hora confiable de emisión. |

---

## Resumen de códigos aplicados

| Clase | Códigos utilizados |
|---|---|
| FPR | FPR_ANO.1, FPR_UNL.1, FPR_UNO.1, FPR_PSE.1 |
| FCS | FCS_CKM.1, FCS_CKM.4, FCS_COP.1, FCS_RBG.1 |
| FAU | FAU_GEN.1, FAU_GEN.2, FAU_SAR.1, FAU_STG.2 |
| FCO | FCO_NRO.2 |
| FDP | FDP_DAU.1, FDP_ACC.1, FDP_ACF.1, FDP_IFC.1, FDP_IFF.1, FDP_SDC.1, FDP_SDI.1 |
| FIA | FIA_AFL.1, FIA_UAU.1, FIA_UAU.2, FIA_UAU.3 |
| FMT | FMT_MOF.1, FMT_MTD.1, FMT_SMR.1 |
| FPT | FPT_FLS.1, FPT_ITC.1, FPT_ITI.1, FPT_STM.1 |

---

## Enlaces relacionados

[Volver a Home](/Home)  
[Ir a Descripción del Proyecto](/Descripción-del-Proyecto)  
[Ver Backlogs en Azure Boards](https://dev.azure.com/LynxCore/Juez%20Seguro/_backlogs/backlog/Juez%20Seguro%20Team/Stories)   
[Ver Sprints en Azure Boards](https://dev.azure.com/LynxCore/Juez%20Seguro/_sprints/backlog/Juez%20Seguro%20Team/Juez%20Seguro/Iteration%201)