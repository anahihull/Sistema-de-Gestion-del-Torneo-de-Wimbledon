# 🎾 Entrega: Diseño Arquitectónico con Diagramas C4
## Sistema de Gestión del Torneo de Wimbledon

---

## 📌 Información del Grupo

| Campo | Detalle |
|---|---|
| **Integrante 1** | Ana Barraza |
| **Integrante 2** | Betsy Arceo |
| **Integrante 3** | Anahí Hull |
| **Fecha de entrega** | 03 de marzo, 2026 |
| **Curso** | Arquitectura de Software |

---

# PARTE II — ACTIVIDADES DE DISEÑO ARQUITECTÓNICO

---

## Tarea 1 — Actores y Requisitos del Sistema `/ 15 pts`

### 1.1 Actores Humanos

> Liste cada actor humano del sistema, su rol y el tipo de interacción que tiene con el SGTW.

| Actor                              | Rol en el sistema                                                                          | Tipo de interacción        |
| ---------------------------------- | ------------------------------------------------------------------------------------------ | -------------------------- |
| Director del Torneo (Janet Gibson) | Administra el torneo, crea los draws, asigna canchas y horarios                            | Escritura / administración |
| Árbitro de silla                   | Registra resultados de partidos usando dispositivos MatchMate                              | Escritura                  |
| Voluntarios                        | Ayudan al director verificando presencia de jugadores y consultando el draw                | Lectura / actualización    |
| Público / Fans                     | Consulta resultados del torneo a través del sitio web                                      | Lectura                    |
| Prensa (Sarah Lim)                 | Consume feed de resultados automatizado; requiere alertas push y acceso al cuadro completo | Lectura / notificación     |



### 1.2 Sistemas Externos

> Liste cada sistema externo que se integra con el SGTW.

| Sistema externo        | Descripción                                                          | Tipo de interacción  |
| ---------------------- | -------------------------------------------------------------------- | -------------------- |
| MatchMate HUB          | Recibe resultados desde dispositivos de árbitros y los envía vía WebSocket | Escritura hacia SGTW |
| Sitio Web de Wimbledon | Muestra resultados del torneo a los fans y a la prensa               | Lectura              |
| Plataformas de prensa  | Consumen resultados en formato RSS/JSON y reciben alertas push       | Lectura / notificación |


### 1.3 Clasificación de Actores

> Indique cuáles son primary actors (inician acciones) y cuáles son supporting actors (responden).

**Primary Actors:**
- Director del torneo
- Árbitro de silla
- Voluntarios

**Supporting Actors:**

- Público

### 1.4 Requisitos Funcionales

> Liste al menos 8 requisitos funcionales derivados de las entrevistas.

| ID    | Requisito                                      |
| ----- | ---------------------------------------------- |
| RF-01 | Crear y administrar los draws del torneo       |
| RF-02 | Registrar resultados de partidos               |
| RF-03 | Actualizar automáticamente el estado del draw  |
| RF-04 | Asignar canchas y horarios a partidos          |
| RF-05 | Registrar walkovers o abandonos                |
| RF-06 | Mostrar resultados en tiempo real              |
| RF-07 | Publicar resultados a través de una API        |
| RF-08 | Enviar notificaciones de cambios de resultados |

### 1.5 Requisitos de Calidad (No Funcionales)

> Liste al menos 4 requisitos de calidad derivados de las entrevistas.

| ID     | Requisito                                         | Atributo       |
| ------ | ------------------------------------------------- | -------------- |
| RNF-01 | Soportar hasta 50,000 usuarios concurrentes       | Escalabilidad  |
| RNF-02 | Resultados disponibles en menos de 10 minutos     | Performance    |
| RNF-03 | Control de acceso para modificación de resultados | Seguridad      |
| RNF-04 | Alta disponibilidad durante el torneo             | Disponibilidad |

---

## Tarea 2 — Diagrama C1: Contexto del Sistema `/ 20 pts`

### 2.1 Diagrama de Contexto

> Inserte aquí su diagrama C1. Puede pegar una imagen exportada desde draw.io, Structurizr u otra herramienta.
> Formatos aceptados: PNG, JPG o SVG embebido.

![C1](C1.png)

### 2.2 Descripción de Relaciones

> Describa brevemente cada relación representada en el diagrama (actor/sistema → SGTW o SGTW → actor/sistema).

| Origen        | Destino       | Protocolo | Propósito                                        |
| ------------- | ------------- | --------- | ------------------------------------------------ |
| Público       | Website       | HTTPS     | Consultar resultados del torneo                  |
| Prensa        | Website       | HTTPS     | Consumir feed de resultados y alertas push       |
| Website       | SGTW          | REST API  | Obtener datos del torneo en tiempo real          |
| Director      | SGTW          | HTTPS     | Administrar draws, canchas y horarios            |
| Voluntarios   | SGTW          | HTTPS     | Consultar y actualizar el draw, confirmar presencia |
| Árbitro       | MatchMate     | WiFi      | Registrar resultados desde dispositivo MatchMate |
| MatchMate HUB | SGTW          | WebSocket | Enviar eventos de partido en tiempo real         |


### 2.3 Leyenda del Diagrama

> Describa los elementos visuales usados en su diagrama (colores, formas, íconos).

| Elemento visual | Representa |
|---|---|
| 🟦 Caja azul (sistema) | Sistemas de software internos: SGTW |
| 🔲 Caja gris (sistema externo) | Sistema externo fuera del control de Wimbledon: MatchMate HUB y Sitio Web Wimbledon |
| 👤 Forma de persona | Actor humano (usuario del sistema) |
| ➡️ Flecha con etiqueta | Relación o interacción entre elementos, la etiqueta indica el tipo de comunicación (REST API, WebSocket, Admin UI, etc.) |

---

## Tarea 3 — Diagrama C2: Contenedores del Sistema `/ 25 pts`

### 3.1 Diagrama de Contenedores

> Inserte aquí su diagrama C2.

![C2](C2.png)

### 3.2 Descripción de Contenedores

> Describa cada contenedor propuesto en su diagrama.

| Contenedor              | Tecnología           | Responsabilidad                                                  |
| ----------------------- | -------------------- | ---------------------------------------------------------------- |
| Admin UI                | React                | Interfaz interna para Director y Voluntarios; gestión de draws, canchas y horarios |
| API Gateway             | Node.js / NGINX      | Punto de entrada único; autenticación, enrutamiento y control de acceso |
| Tournament Service      | Spring Boot / Django | Lógica de negocio: crear draws, asignar canchas, gestionar walkovers |
| Score Ingestion Service | Node.js async        | Recibe y procesa eventos de MatchMate vía WebSocket              |
| Notification Service    | Node.js + Socket.io  | Envía actualizaciones en tiempo real al Sitio Web                |
| Tournament DB           | MySQL                | Almacena draws, partidos, jugadores y asignaciones de cancha     |
| Redis Cache             | Redis                | Estado de partidos en curso; soporta 50,000 lecturas simultáneas |


### 3.3 Descripción de Relaciones entre Contenedores

> Describa las relaciones entre contenedores mostradas en el diagrama.

| Origen | Destino | Protocolo | Datos que fluyen |
|---|---|---|---|
| Sitio Web Wimbledon | API Gateway | REST API | Solicitudes de datos del torneo (partidos, draws, resultados) |
| Admin UI | API Gateway | REST API | Operaciones de gestión: administración del torneo y actualizaciones del draw |
| MatchMate HUB | Score Ingestion Service | WebSocket / JSON | Eventos de score en tiempo real |
| API Gateway | Tournament Service | HTTP interno | Operaciones de negocio: consultas y actualizaciones de draws, partidos y jugadores |
| API Gateway | Score Ingestion Service | HTTP interno | Ingesta de resultados recibidos desde el exterior |
| Tournament Service | Tournament DB | MySQL | Lectura y escritura de datos del torneo (draws, partidos, jugadores) |
| Tournament Service | Redis Cache | Redis Protocol | Lectura y escritura de datos de alta frecuencia |
| Score Ingestion Service | Tournament DB | MySQL | Lectura y escritura de resultados de partidos |
| Score Ingestion Service | Notification Service | HTTP interno | Eventos de score para distribuir a sistemas externos |
| Notification Service | Sitio Web Wimbledon | HTTP / Push | Notificaciones de resultados y actualizaciones en tiempo real |

### 3.4 Justificación de la Separación de Contenedores

> Justifique en no más de 3 líneas por qué propone esa separación. Aplique SoC y bajo acoplamiento.

Cada contenedor tiene una única razón de existir (SoC): el Score Ingestion Service solo ingiere eventos de MatchMate, el Tournament Service solo aplica reglas de negocio, y la Admin UI solo gestiona la interacción del usuario interno. El API Gateway actúa como fachada única, evitando que los servicios internos se conozcan entre sí y reduciendo el acoplamiento a una sola interfaz de entrada. Esta separación garantiza que un cambio en la fuente de datos (MatchMate) o en la interfaz pública (Sitio Web) no propague modificaciones hacia el núcleo del sistema.

---

## Tarea 4 — Diagrama C3: Componentes del Tournament Service `/ 25 pts`

### 4.1 Diagrama de Componentes

> Inserte aquí su diagrama C3 del Tournament Service.
![C3](C3.png)

### 4.2 Descripción de Componentes

> Describa cada componente interno del Tournament Service.

| Componente | Patrón aplicado | Responsabilidad | Interfaces que expone / consume |
|---|---|---|---|
| DrawController | REST Controller | Recibe peticiones HTTP del API Gateway y las enruta a los servicios internos correspondientes | Expone endpoints REST `/draws`, `/matches`, `/courts`; consume DrawManagementService |
| DrawManagementService | Service / Use Case | Orquesta la creación y modificación de draws; valida reglas del torneo (brackets, walkovers, asignaciones) | Consume MatchScheduler, WalkoverHandler, DrawRepository, NotificationPublisher |
| MatchScheduler | Service | Asigna canchas y horarios a partidos; resuelve conflictos por lluvia, lesión o retraso | Consume CourtAvailabilityService y DrawRepository |
| WalkoverHandler | Command Handler | Procesa walkovers y bajas de jugadores; actualiza el draw automáticamente y notifica el cambio | Consume DrawRepository y NotificationPublisher |
| DrawRepository | Repository | Abstrae el acceso a MySQL para las entidades Draw, Match y Player | Consume Tournament DB (MySQL) |
| CourtAvailabilityService | Service | Consulta el estado actual de canchas desde Redis y expone disponibilidad en tiempo real | Consume Redis Cache |
| NotificationPublisher | Publisher (Pub-Sub) | Emite eventos al Notification Service cuando un draw o resultado cambia | Publica eventos hacia Notification Service vía mensajería interna |
| AuthorizationFilter | Filter / Middleware | Verifica que solo el Director y voluntarios autorizados puedan ejecutar operaciones de escritura | Intercepta todas las peticiones entrantes al DrawController |

### 4.3 Principios Arquitectónicos Aplicados

> Identifique y explique los 3 principios que aplicó explícitamente en el diagrama.

#### Principio 1: Ley de Demeter

El DrawController únicamente se comunica con DrawManagementService; no accede directamente a DrawRepository ni a ninguna base de datos. De igual forma, DrawManagementService delega en MatchScheduler y WalkoverHandler sin conocer los detalles de cómo cada uno realiza su trabajo. Esto garantiza que ningún componente tenga conocimiento de la estructura interna de sus colaboradores, reduciendo el acoplamiento estructural y limitando el impacto de los cambios a un solo nivel de la cadena.

#### Principio 2: Inversión de Control (IoC)

DrawManagementService recibe DrawRepository, CourtAvailabilityService y NotificationPublisher por inyección de dependencias en lugar de instanciarlos directamente. Esto significa que el componente de negocio depende de abstracciones, no de implementaciones concretas. Si en el futuro se cambia MySQL por otra base de datos, o se reemplaza el mecanismo de notificaciones, el DrawManagementService no requiere modificación, solo se inyecta una nueva implementación de la interfaz correspondiente.

#### Principio 3: Separación de Preocupaciones (SoC)

Cada componente tiene una única preocupación claramente delimitada: el MatchScheduler no conoce la lógica de walkovers, el WalkoverHandler no sabe cómo se asignan canchas, y el AuthorizationFilter no contiene lógica de negocio. Esta separación asegura que una modificación en las reglas de scheduling (por ejemplo, agregar canchas cubiertas por lluvia) no afecte la lógica de walkovers ni el sistema de notificaciones, manteniendo el costo del cambio proporcional a su alcance real.

### 4.4 Justificación: Calidad vs. Deuda Técnica

> Explique cómo los principios elegidos evitan el "código sucio" y la deuda técnica a lo largo del tiempo.

La Ley de Demeter evita que los componentes acumulen conocimiento implícito de estructuras ajenas, lo que en sistemas sin este principio produce clases que "saben demasiado" y se vuelven frágiles ante cualquier cambio. Sin ella, modificar el esquema de la base de datos obligaría a rastrear y corregir docenas de referencias dispersas por todo el sistema. La IoC desacopla el código de negocio de sus dependencias concretas, permitiendo sustituir implementaciones sin tocar la lógica central; sin este principio, cada cambio de tecnología (base de datos, mensajería, caché) implicaría refactorizaciones costosas en el núcleo del sistema. Finalmente, SoC garantiza que cada componente evolucione de forma independiente: agregar una nueva regla de torneo no arrastra modificaciones en el scheduler ni en el sistema de notificaciones, manteniendo bajo el costo por línea de código a medida que el sistema crece con nuevas versiones del torneo.

---

## Tarea 5 — Análisis de Valor Arquitectónico `/ 15 pts`

### 5.1 Decisiones que priorizan el Valor de Estructura

> Identifique 3 decisiones de su arquitectura que prioricen la Estructura sobre el Comportamiento y justifique su impacto en la mantenibilidad.

#### Decisión 1: Introducción del API Gateway como punto de entrada único

En lugar de exponer directamente los servicios internos, se introdujo un API Gateway que centraliza autenticación, enrutamiento y control de acceso. Esta decisión no añade funcionalidad visible para el usuario (Comportamiento), pero protege la arquitectura interna de cambios externos: si el Sitio Web o MatchMate cambian su protocolo de comunicación, solo el Gateway requiere ajuste, y los servicios internos permanecen intactos. A largo plazo, esto evita que cada servicio acumule lógica de seguridad y enrutamiento duplicada, una de las principales fuentes de deuda técnica en sistemas distribuidos.

#### Decisión 2: Separación del Score Ingestion Service del Tournament Service

Aunque ambos servicios operan sobre datos de partidos, se decidió mantenerlos separados en lugar de fusionarlos en un único servicio para "ir más rápido". Esta decisión estructural asegura que la alta frecuencia de eventos de MatchMate (hasta un evento por punto jugado) no bloquee ni degrade las operaciones administrativas del Director. Si en el futuro Wimbledon integra una segunda fuente de datos en tiempo real, solo el Score Ingestion Service necesita adaptarse, sin tocar la lógica de draws ni de scheduling.

#### Decisión 3: Uso de Redis Cache para lecturas en tiempo real

En lugar de hacer que el Tournament Service responda directamente las 50,000 consultas simultáneas proyectadas, se introdujo una capa de caché con Redis. Esta decisión no modifica el comportamiento observable del sistema (los usuarios ven los mismos resultados), pero protege la base de datos MySQL de una carga que la degradaría irreversiblemente en picos de tráfico. Estructuralmente, permite escalar la capa de lectura de forma independiente a la capa de escritura, manteniendo el costo de cambio localizado si se requiere cambiar la estrategia de caché en el futuro.

### 5.2 Riesgos de Deuda Técnica

> Identifique 2 puntos de su arquitectura donde existe riesgo de deuda técnica si se cede a la presión de "terminarlo rápido".

#### Riesgo 1:

| Campo | Detalle |
|---|---|
| **Punto de riesgo** | AuthorizationFilter dentro del Tournament Service |
| **Consecuencia en versiones futuras** | Si la lógica de autorización se implementa de forma ad hoc dentro de cada componente (DrawController, WalkoverHandler, etc.) en lugar de centralizarse en el filtro, cada nuevo endpoint requerirá replicar y mantener reglas de acceso duplicadas. Con el tiempo, una regla de seguridad mal propagada podría permitir que un voluntario modifique resultados, comprometiendo la integridad del torneo. |
| **Cómo mitigarlo** | Implementar el AuthorizationFilter como un middleware transversal desde la primera versión, aplicado declarativamente a todos los endpoints de escritura, sin excepciones. |

#### Riesgo 2:

| Campo | Detalle |
|---|---|
| **Punto de riesgo** | Acoplamiento directo entre Score Ingestion Service y Tournament DB |
| **Consecuencia en versiones futuras** | Si el Score Ingestion Service escribe directamente en las mismas tablas que el Tournament Service sin pasar por una interfaz de repositorio compartida, cualquier cambio en el esquema de la base de datos (añadir un campo, renombrar una tabla) romperá ambos servicios simultáneamente, duplicando el esfuerzo de corrección y aumentando el riesgo de errores en producción durante el torneo. |
| **Cómo mitigarlo** | Definir contratos de datos claros entre servicios desde el inicio, usando eventos o una API interna en lugar de acceso directo a las mismas tablas de MySQL. |

### 5.3 Análisis: La Liebre y la Tortuga

> ¿Qué parte de su arquitectura se vería más afectada si se decide "ir rápido y limpiar después"? ¿Por qué?

El Tournament Service sería la parte más afectada por una decisión de "ir rápido". Al ser el núcleo de la lógica de negocio, concentra las reglas más complejas del sistema: creación de draws, asignación de canchas, walkovers, validaciones de torneo y publicación de cambios. Si bajo presión de tiempo se omiten los patrones Repository e IoC y se mezclan responsabilidades dentro de un único componente monolítico, el costo de cada cambio futuro crecerá exponencialmente: agregar un nuevo tipo de draw, modificar las reglas de walkover o integrar una nueva fuente de datos requerirá entender y modificar un bloque de código que hace demasiadas cosas a la vez. Como ilustra la lección de La Liebre y la Tortuga, la velocidad inicial de "no separar componentes" se convierte en lentitud permanente: cada nueva versión del torneo llegará con más errores, más tiempo de desarrollo y mayor riesgo de regresiones, exactamente lo opuesto al objetivo de Min(Recursos Humanos) = Max(Funcionalidad).

### 5.4 Modularidad y Costo de Cambio

> Justifique cómo la separación de contenedores en el C2 refleja el principio de que *"la dificultad del cambio debe ser proporcional al alcance del cambio"*.

La separación de contenedores en el C2 asegura que cada tipo de cambio quede contenido dentro del contenedor que le corresponde. Un cambio en la interfaz visual de la Admin UI (por ejemplo, rediseñar el panel de canchas) solo afecta ese contenedor; no toca el API Gateway, el Tournament Service ni la base de datos. Un cambio en el protocolo de MatchMate solo impacta el Score Ingestion Service. Un cambio en las reglas de negocio del torneo solo modifica el Tournament Service. Sin esta separación, un cambio pequeño en la fuente de datos podría propagarse hasta la interfaz de usuario, y viceversa, haciendo que cambios de bajo alcance real tengan un costo de implementación desproporcionadamente alto. La arquitectura propuesta convierte la modularidad en una garantía de que el esfuerzo de cada modificación refleja fielmente su complejidad intrínseca, no la complejidad accidental acumulada por un diseño sin límites claros.

---

# 📊 Autoevaluación del Grupo

> Complete esta tabla antes de entregar. Sea honesto; no afecta la nota final pero ayuda al profesor a dar retroalimentación más precisa.

| Tarea | Puntaje estimado por el grupo | Aspecto más fuerte | Aspecto a mejorar |
|:---:|:---:|---|---|
| Tarea 1 | 15 / 15 | Identificación completa de actores humanos y sistemas externos con clasificación clara entre primary y supporting actors, y requisitos funcionales y de calidad bien derivados de las entrevistas | La descripción de las plataformas de prensa como sistema externo podría detallarse más en cuanto a su protocolo de integración |
| Tarea 2 | 20 / 20 | Diagrama con todos los actores presentes, flechas etiquetadas con dirección, protocolo y propósito, y notación C4 estándar respetada con colores y leyenda incluida | La relación entre Audience y el Sitio Web podría especificar más explícitamente el protocolo (HTTPS / browser) |
| Tarea 3 | 25 / 25 | Separación clara de contenedores con responsabilidades no redundantes, relaciones etiquetadas con protocolo y datos, y actores del C1 visibles en los bordes del diagrama | La justificación de la separación podría citar explícitamente el patrón de capas (presentación / negocio / datos) para reforzar la conexión teórica |
| Tarea 4 | 25 / 25 | Ocho componentes identificados con responsabilidades claras, tres principios (Ley de Demeter, IoC, SoC) aplicados y señalados explícitamente, y justificación sólida del impacto en deuda técnica | El diagrama podría señalar visualmente con etiquetas o notas cuáles relaciones ilustran cada principio para facilitar su lectura |
| Tarea 5 | 15 / 15 | Análisis profundo de decisiones estructurales con impacto en mantenibilidad, riesgos de deuda técnica concretos y bien justificados, y aplicación clara de la metáfora de La Liebre y la Tortuga al sistema | El análisis de modularidad y costo de cambio podría incluir un ejemplo numérico o concreto del torneo para ilustrar el argumento |
| **Total** | **100 / 100** | | |

---

# 💬 Comentarios Adicionales

> Espacio libre para aclaraciones, supuestos de diseño o decisiones que quieran destacar.

**Supuestos de diseño:**

- Se asume que el Sitio Web de Wimbledon y MatchMate HUB son sistemas externos preexistentes fuera del control del equipo de desarrollo; por lo tanto, no se diseñan sus internos sino únicamente las interfaces de integración con el SGTW.
- Se asume que la base de datos utilizada es MySQL, conforme a la infraestructura actual mencionada por Tom Davies (administrador web) en la entrevista ampliada.
- Se asume que los voluntarios tienen permisos de lectura y actualización del draw (confirmación de presencia de jugadores), pero no pueden modificar resultados ni asignaciones de cancha, según lo indicado por Janet Gibson en la entrevista.
- Se asume que el árbitro de silla no interactúa directamente con el SGTW, sino exclusivamente a través del dispositivo MatchMate, el cual envía los eventos al HUB que luego los reenvía al sistema.

**Decisiones de diseño a destacar:**

- Se optó por unificar a Fans y Prensa en un único actor "Público / Audience" en el C1 y C2 a nivel de diagrama visual, dado que ambos interactúan con el sistema de la misma forma: consumo de resultados a través del Sitio Web, sin acceso directo al SGTW. No obstante, se documentan como actores separados en la Tarea 1 por tener necesidades diferenciadas (alertas push para la prensa).
- Se eligió Redis como capa de caché para soportar las 50,000 lecturas simultáneas proyectadas, desacoplando la carga de lectura de la base de datos MySQL y protegiendo la integridad del sistema en momentos pico del torneo.
- Los diagramas C1, C2 y C3 fueron elaborados en Structurizr DSL para garantizar consistencia en la notación C4 estándar y facilitar la trazabilidad entre niveles.
---

*Arquitectura de Software — Sistema de Gestión del Torneo de Wimbledon*
