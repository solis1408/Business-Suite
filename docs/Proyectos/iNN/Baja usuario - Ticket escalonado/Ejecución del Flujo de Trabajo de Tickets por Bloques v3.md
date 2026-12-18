# Requerimientos Funcionales — Ejecución del Flujo de Trabajo de Tickets por Bloques

| Campo   | Valor                                                  |
|---------|--------------------------------------------------------|
| Versión | 3.0                                                    |
| Fecha   | 2026-12-17                                             |
| Estado  | Definición                                             |
| Módulo  | Innovación & Negocios — Cómputo / Tickets Escalonados  |
| Autor   | Análisis de Negocio                                    |

> Esta versión sustituye a la 2.1. Conserva su modelo de negocio y lo ajusta con la revisión hecha contra el código vigente: corrige contradicciones internas, agrega el tratamiento de los subtickets cancelados (RF-07), fija el candado de cierre del ticket principal y reubica el modo de ejecución sellado en el ticket principal. El detalle está en la sección **Control de cambios respecto de la versión 2.1**, al final del documento.

---

## 1. Propósito del documento

Cuando se asigna equipo de cómputo a un colaborador, el sistema no genera un solo ticket: genera un **flujo de trabajo escalonado**, es decir, una cadena de actividades que se van abriendo unas a otras conforme se atienden, y donde cada actividad que lo requiere produce su propio subticket dirigido al área responsable. Hoy ese encadenamiento funciona **etapa contra etapa**: cada actividad declara de cuál otra depende, y en cuanto esa única actividad se cierra, la siguiente arranca.

Ese comportamiento tiene un límite que el negocio ya está encontrando: **no existe forma de exigir que un grupo completo de actividades termine antes de que empiece el grupo siguiente**. Si tres actividades deben trabajarse en paralelo y la cuarta solo tiene sentido cuando las tres estén listas, hoy la cuarta se abre en cuanto termina aquella de la que se colgó, sin importar que las otras dos sigan pendientes. El resultado es trabajo que arranca sin sus insumos, retrabajo, y actividades que se dan por buenas sobre información incompleta.

Este documento describe los requerimientos necesarios para que el flujo de trabajo pueda operar **por bloques**: tandas de actividades que se abren juntas y donde el siguiente bloque no arranca hasta que **todas** las actividades del bloque en curso hayan concluido.

Dentro de un flujo por bloques hay un bloque que no se comporta como los demás: el **bloque principal**, que es el del propio ticket principal. Ese bloque no hace fila: se abre **junto con el primer bloque de actividades**, en el mismo momento en que nace el ticket. Y no se cierra cuando le toca su turno, sino **al final**: la etapa principal no puede darse por atendida mientras quede un solo bloque de actividades sin concluir. El bloque principal es el paraguas del ticket: el primero que se abre y el último que se cierra.

La ejecución por bloques **no se impone a todos los flujos**. Cada flujo de trabajo decide, desde su propio detalle, si conserva el **modo escalonado** con el que opera hoy o adopta el **modo por bloques**. Esa elección permite adoptar el cambio flujo por flujo, sin reorganizar de golpe procesos que hoy funcionan bien.

El documento contiene siete requerimientos funcionales:

- **RF-01 — Selección del modo de ejecución en el detalle del flujo de trabajo**: agrega al flujo la opción de avanzar por antecesor o por bloques, determina qué datos y validaciones aplican en cada caso y deja el modo sellado en el ticket principal al generarlo. Envuelve a los seis siguientes.
- **RF-02 — Definición de bloques en la configuración del flujo de trabajo**: incorpora el bloque como la unidad que agrupa las etapas y gobierna el avance.
- **RF-03 — Integridad del armado del flujo por bloques**: impide guardar configuraciones que dejarían tickets detenidos.
- **RF-04 — Registro y visualización del bloque en el ticket y en sus subtickets**: lleva el bloque al ticket y a cada subticket y hace visible en qué tanda va el trabajo.
- **RF-05 — Apertura del bloque principal y activación por barrera del siguiente bloque**: el corazón del cambio.
- **RF-06 — Continuidad del flujo ante bloques vacíos**: garantiza que un bloque sin actividades aplicables no detenga el ticket.
- **RF-07 — Cancelación de subtickets y cierre del ticket principal**: define qué pasa con una etapa cuyo subticket se cancela y asegura que el ticket principal no se cierre con el flujo incompleto.

### El modelo en siete reglas

Si alguien solo va a leer una parte de este documento, que sea esta:

1. **Cada etapa pertenece a un bloque numerado, y el bloque es lo único que determina cuándo se abre.** No hay cadena de antecesores.
2. **Al generar el ticket se abren juntos el bloque principal y el bloque 1**, con los subtickets de las etapas que lo requieran.
3. **Un bloque queda cerrado cuando todas sus etapas están en Atendido o Cancelado**; ambos estatus cuentan por igual.
4. **El bloque siguiente se abre completo —con todos sus subtickets— solo cuando el bloque en curso cerró.** Nunca hay dos bloques de actividades abiertos a la vez.
5. **Un bloque que no aplica al caso se salta solo**, en cadena y sin intervención humana.
6. **Si se cancela el subticket de una etapa, la etapa queda Cancelada** y cuenta como concluida para cerrar su bloque.
7. **El bloque principal se cierra al final**: no admite registrar su atención realizada mientras quede un bloque pendiente, y el ticket principal no puede atenderse antes de que eso ocurra.

### Qué cambia respecto de hoy

| Hoy — escalonado por antecesor | Con bloques |
|---|---|
| Cada etapa declara **de cuál etapa** depende | Cada etapa declara **a qué tanda** pertenece |
| Al cerrar una etapa se abren las que colgaban de ella | Al cerrar el bloque completo se abre el siguiente completo |
| La etapa principal se activa al generar el ticket y en ese momento abre las etapas que cuelgan de ella | El bloque principal y el bloque 1 arrancan juntos |
| La atención de la etapa principal no dispara nada ni condiciona a las demás | El bloque principal se atiende al final y su cierre concluye el flujo |
| Una etapa puede descartarse según el resultado de otra (parámetro de activación) | Una etapa se abre siempre que su bloque se abra: no hay descarte por condición |
| Si se cancela un subticket, su etapa se queda Activa | Si se cancela un subticket, su etapa pasa a Cancelado y el bloque puede cerrar |
| Una actividad puede arrancar aunque sus insumos sigan abiertos | Ninguna actividad arranca antes de que su tanda anterior esté completa |

## 2. Alcance del documento

**Incluye:**
- La **opción de configurar el modo de ejecución** en el detalle de cada flujo de trabajo, con las reglas para cambiar de un modo a otro en ambos sentidos y el sellado del modo en el ticket principal al generarlo.
- La incorporación del **bloque** como atributo de cada etapa en la configuración del flujo, y su uso como mecanismo de avance en los flujos por bloques.
- Las **validaciones de armado** que impiden guardar un flujo por bloques con bloques incompletos, mal numerados o con la etapa principal fuera de lugar.
- El traslado del bloque a cada etapa del ticket, el **registro del bloque en cada subticket**, y la **presentación agrupada** del flujo por bloque en el ticket principal, con indicador del bloque en curso.
- La **regla de barrera**: apertura del siguiente bloque únicamente cuando todas las etapas del bloque en curso quedaron en estatus terminal, y apertura simultánea de todas sus etapas con sus subtickets.
- El **bloque principal** como bloque paraguas del ticket: se abre con el bloque 1 y no puede cerrarse hasta que todos los bloques de actividades concluyan.
- El **avance automático** sobre los bloques que quedaron sin etapas aplicables, incluso si son varios consecutivos.
- El retiro del **condicionamiento de una etapa al resultado de otra** en modo por bloques.
- La **cancelación de la etapa** cuando se cancela el subticket que la atiende, en tickets por bloques.
- El **candado de cierre del ticket principal** en tickets por bloques: no puede marcarse Atendido mientras el flujo no haya concluido.
- El tratamiento de los **tickets que ya estaban abiertos** al liberar: continúan con la regla escalonada hasta cerrarse.
- El registro en **bitácora** de la apertura de cada bloque, la activación y cancelación de cada etapa y los cambios de modo.

**No incluye:**
- El contenido funcional de cada etapa —correo, directorio activo, VPN, perfil de seguridad, configuración de red, check list—, que continúa operando como hoy.
- El mecanismo de creación del ticket principal a partir de la asignación de cómputo, la elección del flujo por subrama del activo y el descarte de etapas condicionales no solicitadas.
- La resolución del responsable de cada etapa por unidad de negocio (ver Preguntas abiertas: se detectó una falla previa).
- El flujo escalonado de **baja de personal vía nómina**, que genera todos sus subtickets de una sola vez, sin dependencias entre ellos, y no se configura desde el catálogo de flujos de trabajo.
- La **cancelación del ticket principal** de un flujo por bloques: queda como pregunta abierta y, mientras se decide, conserva su regla vigente.
- Nuevos estatus para las etapas o los tickets.
- La reingeniería de las pantallas de captura de cada tipo de etapa.
- Cambios en la ubicación de la **pestaña de flujo de trabajo**: hoy ya se presenta únicamente en el ticket principal, en ambos modos, y así se conserva.
- El **retiro del modo escalonado**, que se mantiene como opción válida y soportada.
- Cualquier **migración o conversión automática** de la configuración: no se derivan bloques a partir de las cadenas de antecesor. El bloque de cada etapa lo captura el administrador antes de cambiar el flujo de modo.
- Avisos al área responsable o al coordinador cuando un bloque completo no aplica: queda solo en bitácora.
- Cambios en las **notificaciones por correo** de los subtickets.
- Cualquier **facultad para brincar, omitir o forzar** manualmente un bloque o una etapa. Si un ticket queda detenido, la verificación del invariante lo detecta (RF-06) y lo corrige el área de desarrollo.

## 3. Actores y roles

| Actor / Rol | Descripción |
|-------------|-------------|
| Administrador del flujo de trabajo | Persona de Innovación & Negocios que da de alta y mantiene los flujos de trabajo y sus etapas: define el modo, los bloques, el orden y los responsables. |
| Responsable de etapa | Colaborador del departamento al que está dirigida una etapa; captura la información de la actividad desde la pestaña de flujo de trabajo del ticket principal y registra la atención realizada. |
| Coordinador / Jefe de Cómputo | Da seguimiento al avance del flujo, revisa bloques pendientes y detecta desviaciones. |
| Usuario de Cómputo que atiende o cancela tickets | Colaborador que cierra o cancela el ticket principal o un subticket conforme a las reglas vigentes de tickets. |
| Colaborador solicitante | Persona a la que se le asigna el equipo; no interviene en la ejecución. |
| Sistema (motor de flujo) | Mecanismo automático que abre bloques, genera subtickets, cancela la etapa de un subticket cancelado e impide el cierre anticipado del bloque principal y del ticket principal. |
| Equipo de Desarrollo | Implementa el cambio y atiende los tickets que queden detenidos. |

## 4. Entidad a la que aplica

El requerimiento aplica sobre cuatro entidades que ya existen.

La primera es el **flujo de trabajo** (encabezado del catálogo). Sobre ella se agrega el **modo de ejecución** (RF-01). No tiene ciclo de estatus relevante para este documento.

La segunda es la **etapa del flujo en su definición** (detalle del catálogo). Sobre ella se agrega el **bloque** y se ajustan sus validaciones según el modo (RF-02, RF-03).

La tercera, y la que concentra el cambio de comportamiento, es la **etapa del flujo dentro de un ticket**: la copia que se genera al crear el ticket principal y que es la que realmente se atiende. Su **estatus inicial es Espera** —salvo la etapa principal y las etapas del primer bloque con etapas, que se activan de inmediato en la misma operación— y sus **estatus terminales son Atendido**, cuando el responsable registra la atención realizada (SI o NA), **o Cancelado**, cuando se cancela el subticket que la atendía. La etapa principal permanece activa durante todo el flujo y no admite registrar su atención realizada mientras quede algún bloque de actividades sin concluir.

La cuarta es el **ticket**. En el ticket principal se registra el **modo de ejecución** con el que nació. En cada subticket generado por el flujo se registra el **bloque** de la etapa que lo originó. El proceso descrito concluye cuando ninguna etapa del ticket permanece en Espera ni en Activo —lo que exige que la etapa principal se haya atendido al final—; a partir de ese momento el ticket principal puede marcarse Atendido conforme a sus reglas vigentes.

La etapa del ticket es una **copia congelada** de la configuración: se lleva el bloque, el orden, el responsable y el expediente del colaborador tal como estaban al momento del alta. Un cambio posterior en la plantilla no altera los tickets ya generados.

### Visión general del flujo

Los diagramas describen un ticket generado desde un flujo **en modo por bloques**. Un ticket en modo escalonado conserva íntegramente el comportamiento actual.

El primer diagrama muestra el ciclo de vida de una etapa dentro del ticket. Cancelado no es un fracaso: cuenta igual que Atendido para dar por cerrado el bloque.

```mermaid
stateDiagram-v2
    [*] --> Espera: la etapa se genera al crear el ticket
    [*] --> Activo: la etapa es la principal o pertenece al primer bloque con etapas
    Espera --> Activo: se cierra por completo el bloque anterior
    Activo --> Atendido: el responsable registra la Atención Realizada (SI o NA)
    Activo --> Cancelado: se cancela el subticket de la etapa
    Atendido --> [*]
    Cancelado --> [*]
    note right of Activo
        La etapa principal permanece aquí durante todo el flujo:
        no admite registrar su Atención Realizada hasta que
        todos los bloques de actividades hayan concluido
    end note
```

El segundo diagrama muestra la decisión que ejecuta el sistema cada vez que una etapa concluye, ya sea porque se atendió o porque se canceló su subticket. La pregunta central ya no es "¿quién dependía de esta etapa?", sino "¿ya terminó todo el bloque?".

```mermaid
flowchart TD
    A0[La etapa concluye: se registra su Atención Realizada o se cancela su subticket] --> A2{¿Es la etapa principal?}
    A2 -- Sí --> A3{¿Queda algún bloque de actividades sin concluir?}
    A3 -- Sí --> A4[No se permite: la etapa principal se cierra al final]
    A3 -- No --> A5[La etapa principal queda en Atendido: el flujo concluyó]
    A2 -- No --> C{¿Queda alguna etapa del mismo bloque en Espera o Activo?}
    C -- Sí --> D[No se abre nada: el bloque sigue en curso]
    C -- No --> F{¿Existe un bloque posterior con etapas en Espera?}
    F -- No --> G[Se agotaron los bloques: la etapa principal queda disponible para atenderse]
    F -- Sí --> H[Se abren todas las etapas de ese bloque y se generan sus subtickets]
```

El tercer diagrama compara el avance actual con el avance por bloques sobre un ejemplo de cuatro actividades.

```mermaid
flowchart LR
    subgraph HOY["Hoy — encadenamiento etapa contra etapa"]
        direction LR
        A1[Etapa A - Principal] --> B1[Etapa B]
        A1 --> C1[Etapa C]
        B1 --> D1[Etapa D depende solo de B]
        C1 -.-> N1[C puede seguir abierta cuando D ya arrancó]
    end
    subgraph BLOQUES["Propuesta — ejecución por bloques"]
        direction LR
        INI(( Alta del ticket )) --> P2[Bloque principal - Etapa A]
        INI --> B2[Bloque 1 - Etapa B]
        INI --> C2[Bloque 1 - Etapa C]
        B2 --> BAR1(( Barrera ))
        C2 --> BAR1
        BAR1 --> D2[Bloque 2 - Etapa D]
        D2 --> BAR2(( Barrera ))
        BAR2 --> P2
        P2 --> FIN[La etapa principal se atiende al final y el ticket principal puede atenderse]
    end
```

## 5. Índice de requerimientos

> **Navegación rápida:** cada identificador RF en la primera columna es un enlace que lleva directamente al detalle del requerimiento. Hacer clic para ir al RF.

| RF | Título | Sistema | Aplica a |
|----|--------|---------|----------|
| [RF-01](#rf-01) | Selección del modo de ejecución en el detalle del flujo de trabajo | Business Suite | Flujos de Trabajo / Configuración |
| [RF-02](#rf-02) | Definición de bloques en la configuración del flujo de trabajo | Business Suite | Flujos de Trabajo / Configuración |
| [RF-03](#rf-03) | Integridad del armado del flujo por bloques | Business Suite | Flujos de Trabajo / Configuración |
| [RF-04](#rf-04) | Registro y visualización del bloque en el ticket y en sus subtickets | Business Suite | Tickets de Cómputo |
| [RF-05](#rf-05) | Apertura del bloque principal y activación por barrera del siguiente bloque | Business Suite | Tickets de Cómputo |
| [RF-06](#rf-06) | Continuidad del flujo ante bloques vacíos | Business Suite | Tickets de Cómputo |
| [RF-07](#rf-07) | Cancelación de subtickets y cierre del ticket principal | Business Suite | Tickets de Cómputo |

---
---

<a id="rf-01"></a>
# RF-01 — Selección del Modo de Ejecución en el Detalle del Flujo de Trabajo

| Campo        | Valor      |
|--------------|------------|
| Prioridad    | Must       |
| Estado       | Definición |
| Dependencias | Ninguna    |

> **Habilita y condiciona a RF-02 a RF-07:** todos describen el comportamiento de un flujo configurado en modo Por bloques y de los tickets sellados con ese modo.

## Objetivo

Permitir que cada flujo de trabajo decida, desde su propio detalle, si avanza etapa contra etapa —como hoy— o por bloques, para adoptar la ejecución por bloques solo donde se necesita.

## Descripción

El sistema deberá incorporar, en el **detalle del flujo de trabajo**, un campo **Modo de ejecución** con dos valores mutuamente excluyentes:

- **Escalonado por antecesor**: el comportamiento vigente. Cada etapa declara de cuál otra depende y arranca en cuanto esa única etapa concluye.
- **Por bloques**: el comportamiento que describen RF-02 a RF-07.

El modo es **el dato que decide qué reglas aplican**. De él dependen tres cosas: **qué se captura en las etapas** (en bloques el bloque es obligatorio y el antecesor no se captura; en escalonado el antecesor conserva su papel y el bloque no se pide), **qué se valida al guardar** (las validaciones de RF-03 solo corren en flujos por bloques) y **cómo avanza el ticket** (la barrera y el avance en cadena solo aplican a tickets sellados por bloques).

Los **flujos existentes** al liberar quedan en modo escalonado: nadie cambia de comportamiento sin pedirlo. Los **flujos nuevos** se presentan en modo por bloques por omisión y el administrador puede cambiarlo antes de guardar.

El **cambio de modo** de un flujo ya configurado se permite en ambos sentidos y en los dos el criterio es el mismo: **el sistema no deriva nada por su cuenta**, exige que el dato que el modo nuevo necesita ya esté capturado. Hacia bloques exige el bloque de cada etapa activa y que el armado pase RF-03; al aceptarlo advierte que el antecesor y el parámetro de activación dejan de intervenir, señalando las etapas que tengan parámetro de activación configurado. Hacia escalonado exige el antecesor de cada etapa activa distinta de la principal y habilita su captura. En ambos casos el sistema enlista lo que falta completar.

Un cambio de modo **no toca los tickets ya generados**. Al generar un ticket, el modo del flujo se registra **en el ticket principal**, y ese ticket termina de ejecutarse con ese mecanismo. Al confirmar un cambio de modo, el sistema advierte cuántos tickets abiertos terminarán con el modo anterior y permite consultarlos, sin impedir la operación.

### Diagrama del cambio de modo

```mermaid
flowchart TD
    A[El administrador cambia el modo de ejecución del flujo] --> B{¿Hacia qué modo?}
    B -- Hacia Por bloques --> C{¿Todas las etapas activas tienen bloque y el armado es válido?}
    C -- No --> D[Se impide el cambio: se enlistan las etapas sin bloque y los errores de armado]
    C -- Sí --> E[Se advierte que antecesor y parámetro de activación dejan de intervenir y cuántos tickets abiertos terminarán con el modo anterior]
    E --> I[Los tickets nuevos nacen sellados por bloques]
    B -- Hacia Escalonado --> J{¿Todas las etapas activas, salvo la principal, tienen antecesor?}
    J -- No --> K[Se impide el cambio: se enlistan las etapas por completar]
    J -- Sí --> L[Se advierte cuántos tickets abiertos terminarán con el modo anterior; los tickets nuevos nacen sellados etapa contra etapa]
    I --> M[Los tickets ya generados conservan su modo y terminan con él]
    L --> M
```

### Información / atributos

| Campo | Obligatorio | Descripción |
|---|---|---|
| Modo de ejecución del flujo | Sí | Escalonado por antecesor o Por bloques. Por omisión: Por bloques en flujos nuevos; Escalonado en los que existían al liberar. |
| Modo de ejecución del ticket | Sí, en tickets principales generados después de la liberación | Copia del modo del flujo registrada en el ticket principal al generarlo. No cambia durante la vida del ticket. Vacío en tickets previos, que operan como escalonados. |
| Modo en el catálogo | Sí | Visible en el detalle del flujo y como columna y filtro del listado del catálogo. |

### Operaciones

El administrador del flujo de trabajo deberá poder:
- Consultar el modo de cualquier flujo desde su detalle y desde el listado.
- Elegir el modo al registrar un flujo nuevo.
- Cambiar el modo de un flujo existente, sujeto a las reglas de cada dirección.
- Consultar la bitácora de cambios de modo del flujo.

### Diseño UX/UI

El modo se presenta en el encabezado del detalle del flujo como una selección de dos opciones con su descripción a la vista. Al cambiarlo, el sistema pide confirmación explícita y advierte el efecto: exigencia de bloques y pérdida del parámetro de activación en un sentido, exigencia de antecesores en el otro, y en ambos casos cuántos tickets abiertos terminarán con el modo anterior. En la pestaña de flujo de trabajo del ticket principal se indica con qué modo opera ese ticket.

---

## HU-1.1 — Configuración del modo de ejecución de un flujo

Como administrador del flujo de trabajo, quiero elegir desde el detalle de cada flujo si avanza etapa contra etapa o por bloques, para adoptar la ejecución por bloques solo en los procesos que la necesitan y dejar los demás operando como hoy.

### Reglas de negocio

**RN-1.1** Todo flujo de trabajo deberá tener un modo de ejecución declarado, con exactamente uno de dos valores: Escalonado por antecesor o Por bloques.

**RN-1.2** Los flujos que existan al momento de la liberación quedarán en modo Escalonado por antecesor.

**RN-1.3** Un flujo nuevo se presentará en modo Por bloques por omisión, y el administrador podrá cambiarlo antes de guardarlo.

**RN-1.4** En modo Por bloques el bloque es obligatorio y el antecesor no se captura (RN-2.3, RN-2.7); en modo Escalonado el antecesor conserva su comportamiento actual y el bloque no se solicita ni se exige.

**RN-1.5** Las validaciones de armado de RF-03 se ejecutarán únicamente en flujos en modo Por bloques; los flujos en modo Escalonado conservarán las validaciones vigentes.

**RN-1.6** El cambio de Escalonado a Por bloques se impedirá mientras alguna etapa activa, distinta de la principal, esté sin bloque o el armado no cumpla RF-03. El sistema indicará qué etapas requieren bloque y qué debe corregirse. Al aceptarse, advertirá que el antecesor y el parámetro de activación dejan de intervenir, señalando las etapas que tengan parámetro de activación configurado.

**RN-1.7** El cambio de Por bloques a Escalonado se impedirá mientras existan etapas activas sin antecesor, salvo la principal. El sistema indicará qué etapas requieren completarse y habilitará la captura del antecesor.

**RN-1.8** Únicamente el administrador del flujo con permiso de configuración del catálogo de flujos de trabajo podrá cambiar el modo. El cambio no requiere otra autorización.

**RN-1.9** Todo cambio de modo quedará en la bitácora del flujo con fecha, hora, usuario, modo anterior y modo nuevo.

**RN-1.10** El modo podrá cambiarse aunque existan tickets abiertos generados desde ese flujo. Al confirmar, el sistema advertirá cuántos tickets abiertos terminarán con el modo anterior y permitirá consultarlos, sin impedir la operación.

**RN-1.11** El modo se presentará en el detalle del flujo y como columna y criterio de filtrado del listado del catálogo.

### Criterios de Aceptación

**CA-1.1.1 — Flujo nuevo en modo por bloques por omisión**
Dado que el administrador registra un flujo de trabajo nuevo
Cuando consulta el detalle antes de guardarlo
Entonces el sistema presenta el modo Por bloques y solicita el bloque en la captura de cada etapa distinta de la principal.

**CA-1.1.2 — Flujo nuevo en modo escalonado**
Dado que el administrador registra un flujo nuevo y selecciona Escalonado por antecesor
Cuando captura las etapas
Entonces el sistema solicita el antecesor conforme al comportamiento vigente, no pide el bloque y no aplica las validaciones de armado por bloques.

**CA-1.1.3 — El modo es obligatorio**
Dado que el administrador intenta guardar un flujo sin modo de ejecución
Cuando selecciona Guardar
Entonces el sistema impide el guardado e informa que el modo de ejecución es requerido.

**CA-1.1.4 — Los flujos existentes conservan su comportamiento**
Dado un flujo configurado antes de la liberación
Cuando el administrador consulta su detalle después de la liberación
Entonces el sistema lo muestra en modo Escalonado por antecesor y el flujo sigue generando tickets que avanzan etapa contra etapa.

**CA-1.1.5 — Cambio a por bloques con bloques capturados**
Dado un flujo escalonado cuyas etapas activas ya tienen bloque y cuyo armado es válido
Cuando el administrador cambia el modo a Por bloques y confirma
Entonces el sistema acepta el cambio, advierte que el antecesor y el parámetro de activación dejan de intervenir y los tickets nuevos se generan por bloques.

**CA-1.1.6 — Cambio a por bloques con etapas sin bloque**
Dado un flujo escalonado con dos etapas activas sin bloque capturado
Cuando el administrador intenta cambiar el modo a Por bloques
Entonces el sistema impide el cambio y enlista esas dos etapas como pendientes de bloque.

**CA-1.1.7 — Cambio a escalonado sin antecesores**
Dado un flujo por bloques cuyas etapas no tienen antecesor
Cuando el administrador intenta cambiar el modo a Escalonado
Entonces el sistema impide el cambio, indica qué etapas requieren antecesor y habilita su captura.

**CA-1.1.8 — Cambio a escalonado con antecesores completos**
Dado un flujo por bloques en el que todas las etapas activas distintas de la principal tienen antecesor
Cuando el administrador cambia el modo a Escalonado y confirma
Entonces el sistema acepta el cambio, deja de aplicar las validaciones por bloques y los tickets nuevos avanzan etapa contra etapa.

**CA-1.1.9 — Bitácora y restricción del cambio de modo**
Dado que el administrador cambió el modo de un flujo
Cuando el coordinador de Cómputo consulta la bitácora del flujo
Entonces encuentra el registro con fecha, hora, usuario, modo anterior y modo nuevo, y el sistema no le habilita a él la opción de cambiar el modo.

**CA-1.1.10 — Cambio de modo con tickets abiertos**
Dado un flujo con tres tickets abiertos generados a partir de él
Cuando el administrador cambia su modo y confirma
Entonces el sistema acepta el cambio, advierte que esos tres tickets terminarán con el modo anterior, permite consultarlos y los tickets nuevos nacen con el modo nuevo.

**CA-1.1.11 — Modo visible y filtrable en el catálogo**
Dado un catálogo con flujos en ambos modos
Cuando el administrador filtra el listado por Por bloques
Entonces el sistema muestra solo los flujos en ese modo y presenta el modo como columna.

### Casos de prueba

**CP-1.1.1 — Modo por bloques por omisión (camino feliz)**
Verifica: CA-1.1.1 · RN-1.3
Dado que el administrador abre el registro de un flujo nuevo
Cuando revisa el encabezado y agrega una etapa no principal
Entonces el modo aparece en Por bloques y la etapa solicita el bloque.

**CP-1.1.2 — Flujo nuevo escalonado (alternativo)**
Verifica: CA-1.1.2 · RN-1.4
Dado que el administrador registra un flujo nuevo y elige Escalonado por antecesor
Cuando captura una etapa no principal
Entonces el sistema solicita el antecesor, no solicita el bloque y guarda sin exigirlo.

**CP-1.1.3 — Validaciones por bloques no corren en escalonado (validación)**
Verifica: CA-1.1.2 · RN-1.5
Dado un flujo escalonado cuyas etapas no tienen bloque
Cuando el administrador guarda el flujo
Entonces el sistema acepta el guardado sin señalar huecos de numeración ni bloques vacíos.

**CP-1.1.4 — Rechazo por modo vacío (validación)**
Verifica: CA-1.1.3 · RN-1.1
Dado un flujo con el modo sin seleccionar
Cuando el administrador selecciona Guardar
Entonces el sistema impide el guardado e informa que el modo es requerido.

**CP-1.1.5 — Flujos existentes en escalonado (compatibilidad)**
Verifica: CA-1.1.4 · RN-1.2
Dado un flujo configurado antes de la liberación
Cuando el administrador consulta su detalle
Entonces aparece en Escalonado por antecesor, sin bloques asignados y sin cambios en su configuración.

**CP-1.1.6 — Cambio a por bloques aceptado (camino feliz)**
Verifica: CA-1.1.5 · RN-1.6
Dado un flujo escalonado cuyas tres etapas activas tienen bloque 1, 1 y 2 y una principal sin bloque
Cuando el administrador cambia a Por bloques y confirma
Entonces el sistema acepta el cambio y el siguiente ticket generado queda sellado por bloques.

**CP-1.1.7 — Advertencia de etapas con parámetro de activación (alternativo)**
Verifica: CA-1.1.5 · RN-1.6
Dado un flujo escalonado listo para cambiar, con una etapa cuyo parámetro de activación es SI
Cuando el administrador cambia a Por bloques
Entonces la confirmación señala esa etapa como una cuya condición dejará de evaluarse.

**CP-1.1.8 — Rechazo por etapas sin bloque (error)**
Verifica: CA-1.1.6 · RN-1.6
Dado un flujo escalonado con dos etapas activas sin bloque
Cuando el administrador intenta cambiar a Por bloques
Entonces el sistema impide el cambio y enlista las dos etapas.

**CP-1.1.9 — Rechazo por armado inválido al cambiar (validación)**
Verifica: CA-1.1.6 · RN-1.6
Dado un flujo escalonado con etapas en los bloques 1 y 3 y ninguna en el bloque 2
Cuando el administrador intenta cambiar a Por bloques
Entonces el sistema impide el cambio e informa que falta el bloque 2.

**CP-1.1.10 — Rechazo del cambio a escalonado (error)**
Verifica: CA-1.1.7 · RN-1.7
Dado un flujo por bloques con cuatro etapas activas sin antecesor
Cuando el administrador intenta cambiar a Escalonado
Entonces el sistema impide el cambio, enlista las cuatro etapas y habilita la captura de su antecesor.

**CP-1.1.11 — Cambio a escalonado aceptado (camino feliz)**
Verifica: CA-1.1.8 · RN-1.7
Dado un flujo por bloques en el que todas las etapas activas no principales tienen antecesor
Cuando el administrador cambia a Escalonado y confirma
Entonces el sistema acepta el cambio y el siguiente ticket avanza etapa contra etapa.

**CP-1.1.12 — Bitácora del cambio de modo (auditoría)**
Verifica: CA-1.1.9 · RN-1.9
Dado que el administrador cambió el modo de un flujo
Cuando el coordinador consulta la bitácora del flujo
Entonces encuentra fecha, hora, usuario, modo anterior y modo nuevo.

**CP-1.1.13 — Usuario sin permiso no cambia el modo (permisos)**
Verifica: CA-1.1.9 · RN-1.8
Dado un usuario sin permiso de configuración del catálogo de flujos
Cuando abre el detalle de un flujo
Entonces el campo Modo de ejecución aparece en solo lectura.

**CP-1.1.14 — Advertencia de tickets abiertos (camino feliz)**
Verifica: CA-1.1.10 · RN-1.10
Dado un flujo con tres tickets abiertos
Cuando el administrador cambia su modo y confirma
Entonces el sistema advierte los tres tickets, permite consultarlos y acepta el cambio.

**CP-1.1.15 — Cambio sin tickets abiertos (alternativo)**
Verifica: CA-1.1.10 · RN-1.10
Dado un flujo sin tickets abiertos
Cuando el administrador cambia su modo
Entonces el sistema pide confirmación sin mostrar advertencia de tickets abiertos.

**CP-1.1.16 — Filtro por modo en el catálogo (visualización)**
Verifica: CA-1.1.11 · RN-1.11
Dado un catálogo con dos flujos escalonados y uno por bloques
Cuando el administrador filtra por Por bloques
Entonces el listado muestra solo el flujo por bloques y la columna Modo de ejecución.

| CA | Caso(s) de prueba | Escenarios cubiertos |
| --- | --- | --- |
| CA-1.1.1 | CP-1.1.1 | Camino feliz |
| CA-1.1.2 | CP-1.1.2, CP-1.1.3 | Alternativo, Validación |
| CA-1.1.3 | CP-1.1.4 | Validación |
| CA-1.1.4 | CP-1.1.5 | Compatibilidad |
| CA-1.1.5 | CP-1.1.6, CP-1.1.7 | Camino feliz, Advertencia |
| CA-1.1.6 | CP-1.1.8, CP-1.1.9 | Error, Validación |
| CA-1.1.7 | CP-1.1.10 | Error |
| CA-1.1.8 | CP-1.1.11 | Camino feliz |
| CA-1.1.9 | CP-1.1.12, CP-1.1.13 | Auditoría, Permisos |
| CA-1.1.10 | CP-1.1.14, CP-1.1.15 | Camino feliz, Alternativo |
| CA-1.1.11 | CP-1.1.16 | Visualización |

## HU-1.2 — Ejecución del ticket conforme al modo con el que nació

Como coordinador de Cómputo, quiero que cada ticket avance con el modo que tenía su flujo el día en que se generó, para que un cambio de configuración no altere el trabajo que ya está en proceso.

### Reglas de negocio

**RN-1.12** Al generar un ticket principal, el sistema registrará en él el modo de ejecución del flujo, y ese modo gobernará el avance de todas sus etapas hasta el cierre.

**RN-1.13** Un cambio de modo en la plantilla no modificará el modo de ningún ticket ya generado.

**RN-1.14** Los tickets sellados Por bloques avanzarán conforme a RF-05, RF-06 y RF-07. Los tickets sellados Escalonado, o sin modo registrado, avanzarán etapa contra etapa conforme a la regla vigente y no presentarán agrupación ni indicador por bloques.

**RN-1.15** Dentro de un mismo ticket no podrán convivir los dos mecanismos de avance.

**RN-1.16** El modo con el que opera un ticket será visible en la pestaña de flujo de trabajo del ticket principal.

**RN-1.17** Los tickets generados antes de la liberación no tienen modo registrado ni bloques; el sistema los atenderá con la regla escalonada hasta que cierren, sin intervención manual ni migración.

### Criterios de Aceptación

**CA-1.2.1 — El ticket se sella con el modo de su flujo**
Dado un flujo en modo Por bloques
Cuando se genera un ticket a partir de la asignación de equipo de cómputo
Entonces el ticket principal queda registrado en modo Por bloques y su pestaña de flujo presenta las etapas agrupadas con el indicador de avance.

**CA-1.2.2 — Un ticket abierto conserva su modo cuando el flujo cambia**
Dado un ticket abierto generado cuando su flujo era Escalonado
Cuando el flujo se cambia a Por bloques
Entonces el ticket conserva el modo Escalonado y termina de ejecutarse etapa contra etapa.

**CA-1.2.3 — Un ticket escalonado avanza etapa contra etapa**
Dado un ticket Escalonado con tres etapas que dependen de una misma etapa previa y una cuarta que depende solo de la primera de ellas
Cuando el responsable registra la atención realizada de esa primera etapa
Entonces el sistema activa la cuarta etapa de inmediato, sin esperar a las otras dos.

**CA-1.2.4 — Un ticket por bloques avanza por barrera**
Dado un ticket Por bloques cuyo bloque 2 tiene tres etapas activas
Cuando el responsable atiende una de ellas y las otras dos siguen abiertas
Entonces el sistema no activa ninguna etapa del bloque 3.

**CA-1.2.5 — Presentación del ticket escalonado**
Dado un ticket Escalonado
Cuando el responsable consulta la pestaña de flujo del ticket principal
Entonces el sistema presenta las etapas con la organización vigente, indica que opera en modo escalonado y no muestra encabezados de bloque ni indicador de avance.

**CA-1.2.6 — Ticket sin modo registrado**
Dado un ticket generado antes de la liberación
Cuando el responsable registra la atención realizada de una de sus etapas
Entonces el sistema activa las etapas que dependían de ella conforme a la regla escalonada.

### Casos de prueba

**CP-1.2.1 — Sello del modo por bloques (camino feliz)**
Verifica: CA-1.2.1 · RN-1.12
Dado un flujo Por bloques
Cuando se genera un ticket por asignación de cómputo
Entonces el ticket principal queda en modo Por bloques y su pestaña presenta la agrupación y el indicador.

**CP-1.2.2 — Sello del modo escalonado (alternativo)**
Verifica: CA-1.2.1 · RN-1.12
Dado un flujo Escalonado
Cuando se genera un ticket
Entonces el ticket principal queda en modo Escalonado.

**CP-1.2.3 — Congelación del modo (alternativo)**
Verifica: CA-1.2.2 · RN-1.13
Dado un ticket abierto sellado Escalonado
Cuando su flujo se cambia a Por bloques y luego se atiende una etapa del ticket
Entonces la activación ocurre por antecesor.

**CP-1.2.4 — Avance escalonado vigente (camino feliz)**
Verifica: CA-1.2.3 · RN-1.14
Dado un ticket Escalonado con la cadena descrita en CA-1.2.3
Cuando se atiende la primera etapa dependiente
Entonces la cuarta etapa pasa a Activo en la misma operación.

**CP-1.2.5 — Barrera en ticket por bloques (camino feliz)**
Verifica: CA-1.2.4 · RN-1.14
Dado un ticket Por bloques con tres etapas activas en el bloque 2
Cuando se atiende una de ellas
Entonces las etapas del bloque 3 permanecen en Espera.

**CP-1.2.6 — Un ticket no mezcla mecanismos (escenario límite)**
Verifica: CA-1.2.4 · RN-1.15
Dado un ticket sellado Por bloques cuyo flujo se cambió después a Escalonado
Cuando se atiende la última etapa pendiente del bloque en curso
Entonces el sistema aplica la barrera y en ningún momento activa etapas por antecesor.

**CP-1.2.7 — Presentación escalonada (visualización)**
Verifica: CA-1.2.5 · RN-1.16
Dado un ticket Escalonado
Cuando se consulta su pestaña de flujo
Entonces se indica el modo escalonado y no aparecen encabezados de bloque ni indicador.

**CP-1.2.8 — Ticket previo a la liberación (compatibilidad)**
Verifica: CA-1.2.6 · RN-1.17
Dado un ticket sin modo registrado
Cuando se atiende una de sus etapas
Entonces se activan las etapas que dependían de ella y el ticket continúa sin intervención manual.

| CA | Caso(s) de prueba | Escenarios cubiertos |
| --- | --- | --- |
| CA-1.2.1 | CP-1.2.1, CP-1.2.2 | Camino feliz, Alternativo |
| CA-1.2.2 | CP-1.2.3 | Congelación |
| CA-1.2.3 | CP-1.2.4 | Camino feliz |
| CA-1.2.4 | CP-1.2.5, CP-1.2.6 | Camino feliz, Escenario límite |
| CA-1.2.5 | CP-1.2.7 | Visualización |
| CA-1.2.6 | CP-1.2.8 | Compatibilidad |

---

**Regla transversal:**
El modo de ejecución es la puerta de entrada de todo el documento: RF-02 a RF-07 describen exclusivamente el comportamiento de flujos en modo Por bloques y de los tickets sellados con ese modo. Un flujo o ticket escalonado no ejecuta ninguna de esas reglas.

---
---

<a id="rf-02"></a>
# RF-02 — Definición de Bloques en la Configuración del Flujo de Trabajo

| Campo        | Valor      |
|--------------|------------|
| Prioridad    | Must       |
| Estado       | Definición |
| Dependencias | RF-01      |

> **Aplica cuando:** el flujo está en modo **Por bloques**.

## Objetivo

Permitir que el administrador agrupe las etapas en tandas numeradas, de modo que el flujo exprese "estas actividades se trabajan juntas y hasta que todas terminen no empieza la siguiente tanda".

## Descripción

El sistema deberá incorporar, en cada etapa del flujo, un campo **Bloque** que indique a qué tanda pertenece. Es un número entero que empieza en 1; todas las etapas con el mismo número forman una tanda que se abre y trabaja en paralelo.

La **etapa principal queda fuera de esa numeración**: constituye por sí sola el **bloque principal**. No se le captura bloque, no ocupa el número 1 y no desplaza a nadie.

En un flujo por bloques, el bloque **sustituye al antecesor como mecanismo de avance**. Esto simplifica la configuración —el administrador piensa en tandas, no en cadenas— y elimina la posibilidad de dependencias circulares o etapas inalcanzables.

El **Orden** se conserva, pero dentro de un bloque solo determina la presentación; deja de ser único en todo el flujo y pasa a ser único dentro de cada bloque. La regla vigente que fuerza el orden a 1 al desmarcar una etapa como principal deja de aplicar en modo por bloques.

El **Antecesor** y el **Parámetro de activación** no se capturan en flujos por bloques: se conservan de solo lectura como referencia histórica y no intervienen en la activación.

### Información / atributos

| Campo | En modo Por bloques | Descripción |
|---|---|---|
| Bloque | **Requerido**, salvo la etapa principal | Entero ≥ 1. Único dato que determina cuándo se abre la etapa. La principal no lo captura. |
| Orden | Requerido | Posición de la etapa dentro de su bloque. Único dentro del bloque; puede repetirse entre bloques. |
| Clave | Requerido | Conserva efecto funcional: la clave del check list dispara su generación al abrirse la etapa. |
| Nombre | Requerido | Nombre de la actividad. |
| Servicio | Requerido si registra ticket | Tipo de servicio con el que se genera el subticket. |
| Cuenta | Opcional | En etapas no mandatorias determina si la etapa se genera en el ticket. |
| Principal | Uno por flujo | Marca la etapa que constituye el bloque principal. |
| Mandatorio | Requerido | La etapa siempre forma parte del flujo del ticket. |
| Registra ticket | Requerido | Indica si la etapa genera subticket al abrirse su bloque. |
| Departamento | Opcional | Dato de clasificación; no interviene en la activación. |
| Parámetro de activación | **No se captura** | Solo lectura; no interviene. Sigue vigente en modo escalonado. |
| Antecesor | **No se captura** | Solo lectura; no interviene. Sigue vigente y obligatorio en modo escalonado. |
| Estatus | Requerido | Activo o Cancelado dentro del catálogo. |
| Responsables | Al menos uno | Responsables por unidad de negocio. |

En el **listado de etapas** de un flujo por bloques se presentan Bloque (primer criterio de ordenamiento), Orden, Nombre, Cuenta, Principal, Mandatorio y Estatus. El Antecesor no se presenta.

### Operaciones

El administrador del flujo deberá poder:
- Capturar el bloque al registrar una etapa no principal.
- Modificar el bloque de una etapa existente.
- Consultar el flujo con sus etapas agrupadas por bloque.

---

## HU-2.1 — Agrupación de las etapas en bloques

Como administrador del flujo de trabajo, quiero agrupar las etapas de un flujo en bloques numerados, para que el equipo trabaje por tandas completas y ninguna actividad arranque antes de que estén listos los insumos de la tanda anterior.

### Reglas de negocio

**RN-2.1** Las reglas de este requerimiento aplican únicamente a flujos en modo Por bloques.

**RN-2.2** Cada etapa distinta de la principal deberá pertenecer a exactamente un bloque, identificado por un entero mayor o igual a 1.

**RN-2.3** El bloque es obligatorio para toda etapa distinta de la principal.

**RN-2.4** La etapa principal no lleva bloque numerado: el sistema no lo solicitará ni lo aceptará.

**RN-2.5** El Orden determina únicamente la presentación dentro del bloque; todas las etapas del bloque se activan simultáneamente.

**RN-2.6** El Orden deberá ser único dentro de un mismo bloque y podrá repetirse entre bloques distintos.

**RN-2.7** En flujos por bloques, el Antecesor y el Parámetro de activación no se capturan ni intervienen en la activación; se conservan como dato histórico de solo lectura.

### Criterios de Aceptación

**CA-2.1.1 — Captura del bloque en una etapa nueva**
Dado que el administrador registra una etapa en un flujo por bloques
Cuando captura el bloque 2, un orden y los demás datos obligatorios
Entonces el sistema guarda la etapa en el bloque 2 y la presenta agrupada con las demás etapas de ese bloque.

**CA-2.1.2 — El bloque es obligatorio y válido**
Dado que el administrador registra una etapa no principal con el bloque vacío o con valor 0
Cuando intenta guardarla
Entonces el sistema impide el guardado e informa que el bloque es requerido y debe ser un entero mayor o igual a 1.

**CA-2.1.3 — Orden duplicado en el mismo bloque**
Dado que en el bloque 2 existe una etapa con orden 1
Cuando el administrador guarda otra etapa del bloque 2 con orden 1
Entonces el sistema impide el guardado e informa que el orden ya está utilizado en ese bloque.

**CA-2.1.4 — Orden repetido en bloques distintos**
Dado que en el bloque 2 existe una etapa con orden 1
Cuando el administrador guarda una etapa del bloque 3 con orden 1
Entonces el sistema acepta el guardado.

**CA-2.1.5 — El antecesor no se captura en un flujo por bloques**
Dado que el administrador registra una etapa en un flujo por bloques
Cuando revisa los datos disponibles
Entonces no puede capturar antecesor ni parámetro de activación, y el bloque aparece como el dato que determina la apertura.

**CA-2.1.6 — Presentación agrupada de la configuración**
Dado un flujo con su etapa principal, tres etapas en el bloque 1 y dos en el bloque 2
Cuando el administrador consulta el flujo
Entonces el sistema presenta las seis etapas con el bloque principal al inicio, después los bloques en orden ascendente y, dentro de cada uno, por orden.

**CA-2.1.7 — La etapa principal no admite bloque numerado**
Dado que el administrador marca una etapa como principal
Cuando revisa los datos disponibles
Entonces el sistema no le solicita bloque e indica que la etapa constituye el bloque principal.

### Casos de prueba

**CP-2.1.1 — Registro de una etapa con bloque (camino feliz)**
Verifica: CA-2.1.1 · RN-2.2
Dado un flujo por bloques
Cuando el administrador guarda la etapa "Alta de VPN" con bloque 2 y orden 1
Entonces la etapa queda en el bloque 2.

**CP-2.1.2 — Usuario sin permiso no configura etapas (permisos)**
Verifica: CA-2.1.1
Dado un usuario sin permiso de configuración del catálogo de flujos
Cuando abre un flujo
Entonces no puede registrar ni modificar etapas.

**CP-2.1.3 — Rechazo por bloque vacío (validación)**
Verifica: CA-2.1.2 · RN-2.3
Dado una etapa no principal sin bloque
Cuando el administrador intenta guardarla
Entonces el sistema informa que el bloque es requerido.

**CP-2.1.4 — Rechazo por bloque 0 (validación)**
Verifica: CA-2.1.2 · RN-2.2
Dado una etapa con bloque 0
Cuando el administrador intenta guardarla
Entonces el sistema informa que el bloque debe ser mayor o igual a 1.

**CP-2.1.5 — Orden duplicado en el bloque (validación)**
Verifica: CA-2.1.3 · RN-2.6
Dado que "Alta de correo electrónico" está en el bloque 2 con orden 1
Cuando se intenta guardar "Alta en directorio activo" en el bloque 2 con orden 1
Entonces el sistema impide el guardado.

**CP-2.1.6 — Orden repetido entre bloques (alternativo)**
Verifica: CA-2.1.4 · RN-2.6
Dado una etapa del bloque 2 con orden 1
Cuando se guarda una etapa del bloque 3 con orden 1
Entonces el sistema la acepta sin conflicto.

**CP-2.1.7 — Antecesor no capturable en bloques (camino feliz)**
Verifica: CA-2.1.5 · RN-2.7
Dado un flujo por bloques
Cuando el administrador registra una etapa
Entonces Antecesor y Parámetro de activación aparecen en solo lectura.

**CP-2.1.8 — Antecesor capturable en escalonado (alternativo)**
Verifica: CA-2.1.5 · RN-2.1
Dado un flujo escalonado
Cuando el administrador registra una etapa no principal
Entonces el antecesor es capturable y obligatorio, y el bloque no se solicita.

**CP-2.1.9 — Configuración agrupada (visualización)**
Verifica: CA-2.1.6 · RN-2.5
Dado un flujo con principal, tres etapas en el bloque 1 y dos en el bloque 2
Cuando el administrador consulta el listado de etapas
Entonces ve el bloque principal primero, luego bloque 1 y bloque 2, cada uno ordenado por orden, y sin columna Antecesor.

**CP-2.1.10 — Principal sin bloque (validación)**
Verifica: CA-2.1.7 · RN-2.4
Dado que el administrador marca una etapa como principal
Cuando revisa la captura
Entonces el campo Bloque no está disponible para esa etapa.

| CA | Caso(s) de prueba | Escenarios cubiertos |
| --- | --- | --- |
| CA-2.1.1 | CP-2.1.1, CP-2.1.2 | Camino feliz, Permisos |
| CA-2.1.2 | CP-2.1.3, CP-2.1.4 | Validación (obligatoriedad y rango) |
| CA-2.1.3 | CP-2.1.5 | Validación |
| CA-2.1.4 | CP-2.1.6 | Alternativo |
| CA-2.1.5 | CP-2.1.7, CP-2.1.8 | Camino feliz, Alternativo |
| CA-2.1.6 | CP-2.1.9 | Visualización |
| CA-2.1.7 | CP-2.1.10 | Validación |

---

**Regla transversal:**
El bloque capturado en la configuración se copia a cada etapa del ticket al generarlo (RF-04) y gobierna la apertura de las etapas (RF-05). Un cambio de bloque en la configuración solo surte efecto en tickets generados después.

---
---

<a id="rf-03"></a>
# RF-03 — Integridad del Armado del Flujo por Bloques

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Must         |
| Estado       | Definición   |
| Dependencias | RF-01, RF-02 |

> **Aplica cuando:** el flujo está en modo **Por bloques**. Los flujos escalonados conservan las validaciones vigentes.

## Objetivo

Impedir que se guarde un flujo cuyo armado por bloques dejaría tickets detenidos, detectando los errores al capturar y no en producción.

## Descripción

El sistema deberá **validar el armado completo del flujo cada vez que se guarde** un flujo por bloques, y también al intentar cambiar un flujo escalonado a por bloques (RN-1.6). Un flujo por bloques es correcto solo si se puede recorrer de principio a fin sin huecos.

Las validaciones **bloqueantes** impiden guardar porque describen configuraciones que con certeza dejarían un ticket detenido. Las **advertencias** permiten guardar pero informan un riesgo deliberado, como un bloque compuesto solo de etapas condicionales, que RF-06 resuelve en ejecución.

### Validaciones

| Validación | Tipo | Comportamiento esperado |
|---|---|---|
| Numeración de bloques consecutiva desde 1, sin huecos | Bloqueante | Impide guardar e indica qué número falta. |
| Todo bloque declarado tiene al menos una etapa activa | Bloqueante | Impide guardar e indica el bloque vacío. |
| La etapa principal existe y es única | Bloqueante | Impide guardar e indica la inconsistencia. |
| La etapa principal no lleva bloque numerado | Bloqueante | Impide guardar. |
| Ninguna etapa no principal queda sin bloque | Bloqueante | Impide guardar e indica qué etapas. |
| Bloque compuesto exclusivamente por etapas condicionales | Advertencia | Permite guardar e informa que podría quedar sin actividades. |
| Cancelar la única etapa activa de un bloque intermedio | Bloqueante | Impide la cancelación mientras existan bloques posteriores con etapas activas. |

---

## HU-3.1 — Validación del armado del flujo

Como administrador del flujo de trabajo, quiero que el sistema no me permita guardar un flujo con bloques mal armados, para no descubrir el error cuando un ticket ya quedó detenido.

### Reglas de negocio

**RN-3.1** Las validaciones de este requerimiento se ejecutarán al guardar un flujo por bloques y al cambiar un flujo a modo por bloques.

**RN-3.2** La numeración de bloques deberá ser consecutiva a partir de 1, sin huecos.

**RN-3.3** Todo bloque declarado deberá tener al menos una etapa activa.

**RN-3.4** Todo flujo deberá tener una y solo una etapa principal, sin bloque numerado.

**RN-3.5** Ninguna etapa distinta de la principal podrá quedar sin bloque.

**RN-3.6** Un bloque compuesto exclusivamente de etapas condicionales generará una advertencia al guardar, sin impedirlo.

**RN-3.7** No podrá cancelarse en el catálogo la única etapa activa de un bloque cuando existan bloques posteriores con etapas activas.

### Criterios de Aceptación

**CA-3.1.1 — Hueco en la numeración**
Dado un flujo con etapas en los bloques 1, 2 y 4 y ninguna en el 3
Cuando el administrador intenta guardar
Entonces el sistema impide el guardado e informa que falta el bloque 3.

**CA-3.1.2 — Etapa sin bloque**
Dado un flujo con una etapa activa no principal sin bloque
Cuando el administrador intenta guardar
Entonces el sistema impide el guardado e indica qué etapa requiere bloque.

**CA-3.1.3 — Etapa principal con bloque numerado**
Dado que el administrador marca como principal una etapa con bloque 2
Cuando intenta guardar
Entonces el sistema impide el guardado e informa que la principal no puede llevar bloque numerado.

**CA-3.1.4 — Flujo sin etapa principal o con dos**
Dado un flujo sin ninguna etapa principal, o con dos
Cuando el administrador intenta guardar
Entonces el sistema impide el guardado e informa que debe existir exactamente una etapa principal.

**CA-3.1.5 — Advertencia por bloque enteramente condicional**
Dado que el bloque 3 se compone solo de etapas condicionales no mandatorias
Cuando el administrador guarda
Entonces el sistema guarda y advierte que el bloque 3 podría quedar sin actividades en algunos tickets.

**CA-3.1.6 — Cancelación que dejaría un bloque vacío**
Dado que el bloque 2 tiene una sola etapa activa y existe un bloque 3 con etapas activas
Cuando el administrador intenta cancelar esa etapa
Entonces el sistema impide la cancelación.

**CA-3.1.7 — Flujo correctamente armado**
Dado un flujo con principal y etapas activas en los bloques 1, 2 y 3
Cuando el administrador guarda
Entonces el sistema acepta el guardado sin observaciones.

### Casos de prueba

**CP-3.1.1 — Rechazo por hueco (error)**
Verifica: CA-3.1.1 · RN-3.2
Dado un flujo con bloques 1, 2 y 4
Cuando el administrador guarda
Entonces se informa que falta el bloque 3.

**CP-3.1.2 — Rechazo por bloque vacío tras cancelar etapas (validación)**
Verifica: CA-3.1.1 · RN-3.3
Dado un flujo cuyo bloque 2 solo tiene etapas canceladas
Cuando el administrador guarda
Entonces se informa que el bloque 2 no tiene etapas activas.

**CP-3.1.3 — Rechazo por etapa sin bloque (validación)**
Verifica: CA-3.1.2 · RN-3.5
Dado la etapa "Alta de correo" sin bloque y no principal
Cuando el administrador guarda
Entonces se indica que esa etapa requiere bloque.

**CP-3.1.4 — Rechazo por principal con bloque (validación)**
Verifica: CA-3.1.3 · RN-3.4
Dado una etapa principal con bloque 2
Cuando el administrador guarda
Entonces el guardado se impide.

**CP-3.1.5 — Rechazo por flujo sin principal (error)**
Verifica: CA-3.1.4 · RN-3.4
Dado un flujo sin etapa principal
Cuando el administrador guarda
Entonces se informa que debe existir una etapa principal.

**CP-3.1.6 — Rechazo por dos principales (error)**
Verifica: CA-3.1.4 · RN-3.4
Dado un flujo con dos etapas marcadas como principal
Cuando el administrador guarda
Entonces se informa que solo puede existir una.

**CP-3.1.7 — Advertencia por bloque condicional (advertencia)**
Verifica: CA-3.1.5 · RN-3.6
Dado un bloque 3 compuesto solo por "Alta de VPN" y "Perfil de seguridad", ambas condicionales
Cuando el administrador guarda
Entonces el flujo se guarda y se muestra la advertencia.

**CP-3.1.8 — Rechazo de cancelación en bloque intermedio (error)**
Verifica: CA-3.1.6 · RN-3.7
Dado un bloque 2 con una sola etapa activa y un bloque 3 con etapas
Cuando el administrador cancela esa etapa
Entonces la cancelación se impide.

**CP-3.1.9 — Cancelación permitida en el último bloque (alternativo)**
Verifica: CA-3.1.6 · RN-3.7
Dado que el bloque 4 es el último y tiene dos etapas activas
Cuando el administrador cancela una
Entonces la cancelación se acepta.

**CP-3.1.10 — Guardado correcto (camino feliz)**
Verifica: CA-3.1.7 · RN-3.2
Dado un flujo con principal y bloques 1, 2 y 3 con etapas activas
Cuando el administrador guarda
Entonces se guarda sin observaciones.

| CA | Caso(s) de prueba | Escenarios cubiertos |
| --- | --- | --- |
| CA-3.1.1 | CP-3.1.1, CP-3.1.2 | Error, Validación |
| CA-3.1.2 | CP-3.1.3 | Validación |
| CA-3.1.3 | CP-3.1.4 | Validación |
| CA-3.1.4 | CP-3.1.5, CP-3.1.6 | Error |
| CA-3.1.5 | CP-3.1.7 | Advertencia |
| CA-3.1.6 | CP-3.1.8, CP-3.1.9 | Error, Alternativo |
| CA-3.1.7 | CP-3.1.10 | Camino feliz |

---

**Regla transversal:**
Estas validaciones garantizan que el flujo sea recorrible en papel. No sustituyen a RF-06, que resuelve los bloques que quedan vacíos en un ticket concreto, ni a RF-07, que resuelve las etapas cuyo subticket se cancela.

---
---

<a id="rf-04"></a>
# RF-04 — Registro y Visualización del Bloque en el Ticket y en sus Subtickets

| Campo        | Valor        |
|--------------|--------------|
| Prioridad    | Must         |
| Estado       | Definición   |
| Dependencias | RF-01, RF-02 |

> **Aplica cuando:** el ticket se generó desde un flujo en modo **Por bloques**.

## Objetivo

Llevar el bloque configurado hasta el ticket, hacer visible en qué tanda va el trabajo y dejar registrado en cada subticket el bloque del que proviene.

## Descripción

El sistema deberá **copiar el bloque de cada etapa** a la etapa correspondiente del ticket al generarlo, junto con los datos que hoy ya se copian. A partir de ese momento el bloque del ticket gobierna su ejecución, aunque la configuración cambie después.

**Cada subticket generado por el flujo se registra con el bloque** de la etapa que lo originó. El valor se toma al registrar el subticket y no cambia durante su vida. Queda disponible como columna y criterio de filtrado en los listados de tickets.

La **pestaña de flujo de trabajo** se presenta, como hoy, únicamente en el ticket principal, que es donde se capturan las etapas; los subtickets no la presentan porque las etapas pertenecen al ticket principal. Este comportamiento vigente se conserva en ambos modos y no requiere cambio; el subticket muestra su bloque y su vínculo al ticket principal.

En los tickets por bloques, la pestaña del ticket principal se mostrará **agrupada por bloque**, con el bloque principal primero y aparte, el bloque en curso distinguido de los concluidos y pendientes, y un **indicador de avance** del tipo "Bloque 2 de 4", calculado sobre los bloques de actividades que efectivamente tienen etapas en ese ticket.

Las etapas de bloques posteriores permanecen visibles pero no editables. Esto ya se cumple con la regla vigente, que solo permite editar etapas en estatus Activo y del departamento responsable: las etapas de bloques posteriores están en Espera.

### Información / atributos

| Campo | Obligatorio | Descripción |
|---|---|---|
| Bloque de la etapa en el ticket | Sí, en tickets por bloques | Copia del bloque de la plantilla. No cambia. |
| Bloque en curso | Calculado | Número del bloque de actividades con etapas activas. |
| Indicador de avance | Calculado | "Bloque X de N", sobre los bloques con etapas en el ticket. No se presenta en tickets escalonados. |
| Bloque del subticket (grupo escalonado) | Sí, en subtickets del flujo por bloques | Bloque de la etapa que originó el subticket. No cambia. |
| Bloque en los listados | Sí | Columna y filtro en los listados de tickets. |

### Diseño UX/UI

Así se vería la pestaña del ticket principal con tres bloques de actividades, el bloque 1 concluido y el bloque 2 en curso:

```text
┌─ Flujo de trabajo · Modo: Por bloques ───────────── Bloque 2 de 3 ──┐
│                                                                     │
│ ▼ BLOQUE PRINCIPAL · Abierto — se cierra al final                   │
│   Etapa              Responsable   Depto.   Atención   Estatus      │
│   Asignación equipo   Responsable A  CAU       —       Activo       │
│                                     (i) Pendientes: bloques 2 y 3   │
│                                                                     │
│ > BLOQUE 1 · Concluido (3 de 3)                                     │
│   Alta de correo      Responsable B  Redes     SI      Atendido     │
│   Directorio activo   Responsable B  Redes     SI      Atendido     │
│   Perfil seguridad    Responsable C  Segur.    NA      Atendido     │
│                                                                     │
│ ▼ BLOQUE 2 · En curso (2 de 3)                                      │
│   Configuración red   Responsable D  Redes     SI      Atendido     │
│   Recurso compartido  Responsable D  Redes     —       Cancelado    │
│   Alta de VPN         Responsable D  Redes     —       Activo    E  │
│                                                                     │
│ > BLOQUE 3 · En espera                                              │
│   Check list entrega  Responsable E  CAU       —       Espera    L  │
└─────────────────────────────────────────────────────────────────────┘

E = editable      L = solo lectura
```

Elementos que definen la vista:

1. **Indicador de avance** arriba, sin contar el bloque principal.
2. **Bloque principal primero y aparte**, con la leyenda de que se cierra al final y qué bloques siguen pendientes.
3. **Cada grupo indica su estado** y su avance interno (etapas concluidas sobre total).
4. **La atención NA deja la etapa en Atendido**; Cancelado solo aparece cuando se canceló el subticket de la etapa (RF-07).
5. **La columna Antecesor no se presenta**.

---

## HU-4.1 — Visibilidad del avance por bloques

Como responsable de una etapa del flujo, quiero ver el flujo agrupado por bloques y saber cuál está en curso, para entender por qué mi actividad todavía no está disponible.

### Reglas de negocio

**RN-4.1** Cada etapa del ticket conservará el bloque con el que se generó; los cambios posteriores en la plantilla no afectan tickets ya generados.

**RN-4.2** Únicamente las etapas activas —las del bloque en curso y la principal— podrán editarse, y solo por el departamento responsable de la etapa. La etapa principal no admite registrar su atención realizada hasta que todos los bloques concluyan (RN-5.13).

**RN-4.3** El indicador de avance se calculará sobre los bloques de actividades con al menos una etapa en ese ticket y no contará el bloque principal.

**RN-4.4** Solo podrá existir un bloque de actividades en curso a la vez; el bloque principal permanece abierto en paralelo.

**RN-4.5** La pestaña de flujo de trabajo se presentará únicamente en el ticket principal, en ambos modos, conservando el comportamiento vigente.

### Criterios de Aceptación

**CA-4.1.1 — Presentación agrupada**
Dado un ticket por bloques con principal, tres etapas en el bloque 1 y dos en el bloque 2
Cuando el coordinador consulta la pestaña de flujo del ticket principal
Entonces el sistema presenta el bloque principal al inicio y después las etapas agrupadas por bloque en orden ascendente.

**CA-4.1.2 — Indicador del bloque en curso**
Dado un ticket con cuatro bloques, el bloque 1 concluido y el bloque 2 activo
Cuando el responsable consulta la pestaña
Entonces el sistema muestra "Bloque 2 de 4" y distingue el bloque 2.

**CA-4.1.3 — Indicador que excluye bloques sin etapas**
Dado un flujo con cinco bloques y un ticket que no generó etapas del bloque 4
Cuando el responsable consulta el indicador
Entonces el total mostrado es cuatro.

**CA-4.1.4 — Etapa de bloque posterior no editable**
Dado que el bloque 2 está en curso
Cuando el responsable de una etapa del bloque 3 intenta capturarla
Entonces la etapa se presenta en solo lectura y no permite registrar la atención realizada.

**CA-4.1.5 — Un cambio en la plantilla no altera un ticket en curso**
Dado un ticket generado con "Alta de VPN" en el bloque 2
Cuando el administrador mueve esa etapa al bloque 3 en la configuración
Entonces el ticket conserva la etapa en el bloque 2.

**CA-4.1.6 — El subticket no presenta el flujo**
Dado un subticket generado por un ticket por bloques
Cuando el responsable lo abre
Entonces no se presenta la pestaña de flujo y se muestran su bloque y el vínculo al ticket principal.

**CA-4.1.7 — Bloque principal aparte y abierto desde el inicio**
Dado un ticket por bloques recién generado
Cuando el coordinador consulta la pestaña
Entonces el bloque principal y el bloque 1 aparecen abiertos, con el principal señalado como el que se cierra al final.

### Casos de prueba

**CP-4.1.1 — Presentación agrupada (camino feliz)**
Verifica: CA-4.1.1
Dado el ticket descrito en CA-4.1.1
Cuando se consulta la pestaña
Entonces aparecen el bloque principal, el bloque 1 y el bloque 2 en ese orden.

**CP-4.1.2 — Indicador en curso (camino feliz)**
Verifica: CA-4.1.2 · RN-4.4
Dado un ticket con el bloque 2 activo de cuatro
Cuando se consulta la pestaña
Entonces se muestra "Bloque 2 de 4".

**CP-4.1.3 — Indicador excluye bloque sin etapas (alternativo)**
Verifica: CA-4.1.3 · RN-4.3
Dado un ticket sin etapas del bloque 4 de un flujo con cinco
Cuando se consulta el indicador
Entonces el total es cuatro.

**CP-4.1.4 — Etapa en Espera en solo lectura (permisos)**
Verifica: CA-4.1.4 · RN-4.2
Dado que el bloque 2 está en curso
Cuando el responsable de una etapa del bloque 3 abre la etapa
Entonces la ve en solo lectura.

**CP-4.1.5 — Etapa activa de otro departamento en solo lectura (permisos)**
Verifica: CA-4.1.4 · RN-4.2
Dado que el bloque 2 está en curso
Cuando un usuario de un departamento distinto al responsable abre una etapa del bloque 2
Entonces la ve en solo lectura.

**CP-4.1.6 — Congelación del bloque (alternativo)**
Verifica: CA-4.1.5 · RN-4.1
Dado un ticket con "Alta de VPN" en el bloque 2
Cuando la plantilla la mueve al bloque 3
Entonces el ticket la conserva en el bloque 2.

**CP-4.1.7 — Subticket sin pestaña de flujo (visualización)**
Verifica: CA-4.1.6 · RN-4.5
Dado un subticket del bloque 2
Cuando se abre
Entonces no aparece la pestaña de flujo y sí aparecen el bloque 2 y el ticket principal.

**CP-4.1.8 — Bloque principal aparte (visualización)**
Verifica: CA-4.1.7 · RN-4.3
Dado un ticket recién generado
Cuando se consulta la pestaña
Entonces el principal aparece primero, abierto, con la leyenda de cierre al final, y no cuenta en el indicador.

| CA | Caso(s) de prueba | Escenarios cubiertos |
| --- | --- | --- |
| CA-4.1.1 | CP-4.1.1 | Camino feliz |
| CA-4.1.2 | CP-4.1.2 | Camino feliz |
| CA-4.1.3 | CP-4.1.3 | Alternativo |
| CA-4.1.4 | CP-4.1.4, CP-4.1.5 | Permisos (bloque y departamento) |
| CA-4.1.5 | CP-4.1.6 | Alternativo |
| CA-4.1.6 | CP-4.1.7 | Visualización |
| CA-4.1.7 | CP-4.1.8 | Visualización |

## HU-4.2 — Registro del bloque en el subticket

Como coordinador de Cómputo, quiero que cada subticket del flujo traiga registrado su bloque, para saber de qué tanda proviene y poder filtrar el trabajo por bloque sin abrir el ticket principal.

### Reglas de negocio

**RN-4.6** Todo subticket generado por una etapa de un ticket por bloques se registrará con el bloque de esa etapa.

**RN-4.7** El bloque es obligatorio en esos subtickets. Si no puede determinarse, el subticket no se registra y la apertura del bloque se revierte (regla transversal de RF-05).

**RN-4.8** El bloque registrado en el subticket no cambia durante su vida.

**RN-4.9** El bloque del subticket se mostrará en su consulta y como columna y filtro en los listados de tickets.

**RN-4.10** Los subtickets que no provienen de un flujo por bloques no llevan bloque, y su ausencia no se trata como error.

### Criterios de Aceptación

**CA-4.2.1 — El subticket nace con el bloque de su etapa**
Dado un bloque 2 con "Alta de correo" marcada para registrar ticket
Cuando el bloque 2 se abre
Entonces el subticket queda registrado con el bloque 2.

**CA-4.2.2 — Todos los subtickets de una apertura traen su bloque**
Dado un bloque 3 con tres etapas que registran ticket
Cuando el bloque 3 se abre
Entonces los tres subtickets quedan con el bloque 3, cada uno dirigido a su responsable.

**CA-4.2.3 — El bloque del subticket no cambia**
Dado un subticket del bloque 2 ya atendido
Cuando el ticket principal abre el bloque 3
Entonces el subticket conserva el bloque 2.

**CA-4.2.4 — Filtrado por bloque**
Dado tickets abiertos con subtickets de distintos bloques
Cuando el coordinador filtra el listado por bloque 2
Entonces el sistema muestra solo los subtickets del bloque 2 con el bloque como columna.

**CA-4.2.5 — Subticket ajeno al flujo por bloques**
Dado un subticket registrado por otra vía
Cuando el usuario lo consulta
Entonces aparece sin bloque, sin señalarse incompleto y sin impedir su atención.

### Casos de prueba

**CP-4.2.1 — Subticket con bloque (camino feliz)**
Verifica: CA-4.2.1 · RN-4.6
Dado el bloque 2 con "Alta de correo"
Cuando se abre
Entonces el subticket generado muestra bloque 2.

**CP-4.2.2 — Apertura con tres subtickets (camino feliz)**
Verifica: CA-4.2.2 · RN-4.6 · RN-4.7
Dado un bloque 3 con tres etapas que registran ticket
Cuando se abre
Entonces los tres subtickets tienen bloque 3 y ninguno queda sin bloque.

**CP-4.2.3 — Bloque inmutable (alternativo)**
Verifica: CA-4.2.3 · RN-4.8
Dado un subticket del bloque 2
Cuando el ticket avanza al bloque 3
Entonces el subticket sigue en bloque 2.

**CP-4.2.4 — Filtrado por bloque (visualización)**
Verifica: CA-4.2.4 · RN-4.9
Dado subtickets en los bloques 1, 2 y 3
Cuando se filtra por bloque 2
Entonces solo aparecen los del bloque 2.

**CP-4.2.5 — Subticket de ticket escalonado sin bloque (alternativo)**
Verifica: CA-4.2.5 · RN-4.10
Dado un subticket generado por un ticket escalonado
Cuando se consulta y se atiende
Entonces aparece sin bloque y se atiende y cierra con normalidad.

| CA | Caso(s) de prueba | Escenarios cubiertos |
| --- | --- | --- |
| CA-4.2.1 | CP-4.2.1 | Camino feliz |
| CA-4.2.2 | CP-4.2.2 | Camino feliz |
| CA-4.2.3 | CP-4.2.3 | Alternativo |
| CA-4.2.4 | CP-4.2.4 | Visualización |
| CA-4.2.5 | CP-4.2.5 | Alternativo |

---

**Regla transversal:**
Una etapa es editable únicamente cuando está activa y el usuario pertenece a su departamento responsable; en un ticket por bloques, eso equivale a pertenecer al bloque en curso o al bloque principal. La captura ocurre siempre en la pestaña del ticket principal.

---
---

<a id="rf-05"></a>
# RF-05 — Apertura del Bloque Principal y Activación por Barrera del Siguiente Bloque

| Campo        | Valor                |
|--------------|----------------------|
| Prioridad    | Must                 |
| Estado       | Definición           |
| Dependencias | RF-01, RF-02, RF-04  |

> **Aplica cuando:** el ticket está sellado en modo **Por bloques**.

## Objetivo

Garantizar que el siguiente bloque se abra únicamente cuando todas las actividades del bloque en curso concluyeron, y que el bloque principal arranque desde el inicio y no pueda cerrarse antes de que todo el trabajo termine.

## Descripción

La ejecución arranca con una **apertura conjunta**: al generar el ticket, el sistema abre en la misma operación el **bloque principal** y el **bloque 1**. Cada etapa de ambos que registre ticket genera su subticket, y las etapas de los bloques 2 en adelante quedan en Espera. Esto sustituye al comportamiento vigente, donde al generar el ticket se activa la principal y se abren las etapas cuyo antecesor es la principal.

Los bloques de actividades avanzan en fila: el bloque 2 no se abre hasta que el bloque 1 cierra, y así sucesivamente. Un bloque se considera cerrado cuando ninguna de sus etapas permanece en Espera ni en Activo: todas quedaron en Atendido —el responsable registró la atención realizada, SI o NA— o en Cancelado —se canceló su subticket (RF-07)—.

El sistema evalúa el cierre del bloque **cada vez que una de sus etapas concluye**. No existe una acción de "finalizar bloque". Mientras el bloque no cierre, el sistema no modifica ninguna etapa de bloques posteriores. Cuando cierra, abre el siguiente bloque con etapas pendientes en una sola operación, generando sus subtickets con su bloque y sin duplicar los que ya existan no cancelados para la misma etapa. El parámetro de activación no se evalúa.

El bloque principal tiene la regla inversa: **no puede cerrarse mientras quede algún bloque de actividades sin concluir**. El sistema impide registrar la atención realizada de la etapa principal en ese caso e informa qué bloques siguen pendientes. Cuando el último bloque cierra, la principal queda disponible y su atención concluye el flujo.

---

## HU-5.1 — Arranque del ticket y cierre completo del bloque antes de abrir el siguiente

Como coordinador de Cómputo, quiero que el ticket arranque abriendo a la vez el bloque principal y el primer bloque, y que cada bloque siguiente se abra solo cuando el bloque en curso terminó, para que el trabajo empiece de inmediato y ninguna actividad se ejecute sobre información incompleta.

### Reglas de negocio

**RN-5.1** La regla de barrera aplica únicamente a tickets sellados Por bloques.

**RN-5.2** Una etapa se considera concluida en estatus Atendido o Cancelado. La atención realizada SI y la atención NA dejan la etapa en Atendido.

**RN-5.3** Un bloque se considera cerrado cuando ninguna de sus etapas está en Espera ni en Activo.

**RN-5.4** Mientras el bloque en curso no cierre, ninguna etapa de un bloque posterior cambia de estatus ni genera subticket.

**RN-5.5** Al cerrarse el bloque en curso, todas las etapas del siguiente bloque con etapas pendientes se abren en una sola operación.

**RN-5.6** Cada etapa que se abra y registre ticket generará un subticket dirigido a su responsable, registrado con su bloque. No se generará un segundo subticket si ya existe uno no cancelado para esa etapa. Si la etapa tiene la clave del check list, se genera su check list al abrirse.

**RN-5.7** No podrán coexistir etapas activas de más de un bloque de actividades; las etapas del bloque principal quedan fuera de esta restricción.

**RN-5.8** Cuando no exista bloque posterior con etapas pendientes, no se abren bloques adicionales y la etapa principal queda disponible para atenderse.

**RN-5.9** La apertura de cada bloque y la activación de cada etapa quedarán en la bitácora del ticket con fecha, hora y evento que las originó.

**RN-5.10** Al generar un ticket por bloques se abren en una sola operación el bloque principal y el bloque 1. Si el bloque 1 no generó etapas, se aplica el avance en cadena de RF-06 desde el arranque. Si ningún bloque tiene etapas, el bloque principal queda disponible para atenderse de inmediato.

**RN-5.11** Las etapas de los bloques posteriores al primer bloque abierto quedan en Espera al generar el ticket.

**RN-5.12** El parámetro de activación no se evalúa en tickets por bloques: ninguna etapa se cancela por el resultado de otra.

### Criterios de Aceptación

**CA-5.1.1 — El bloque no cierra con actividades pendientes**
Dado un bloque 2 con tres etapas activas
Cuando el responsable atiende una y guarda
Entonces la etapa queda en Atendido, el bloque 2 sigue en curso y no se activa ninguna etapa del bloque 3.

**CA-5.1.2 — Apertura del siguiente bloque al concluir la última etapa**
Dado un bloque 2 con dos etapas Atendidas y una activa
Cuando el responsable atiende la última y guarda
Entonces el sistema cierra el bloque 2 y activa todas las etapas del bloque 3 en una sola operación.

**CA-5.1.3 — Generación simultánea de subtickets**
Dado un bloque 3 con cuatro etapas, tres marcadas para registrar ticket
Cuando el bloque 3 se abre
Entonces se generan tres subtickets y la cuarta etapa queda activa sin subticket.

**CA-5.1.4 — No se duplican subtickets**
Dado que una etapa del bloque 3 ya tiene un subticket no cancelado
Cuando el sistema vuelve a evaluar la apertura del bloque
Entonces no genera un segundo subticket.

**CA-5.1.5 — Una etapa cancelada también cierra el bloque**
Dado un bloque 2 con una etapa Atendida y otra Cancelada
Cuando se evalúa el bloque
Entonces se considera cerrado y se abre el bloque 3.

**CA-5.1.6 — Atención NA concluye la etapa**
Dado un bloque 2 con una sola etapa activa
Cuando el responsable registra la atención NA con sus observaciones
Entonces la etapa queda en Atendido y el bloque 2 cierra.

**CA-5.1.7 — Cierre del último bloque**
Dado que el último bloque de actividades tiene una sola etapa activa
Cuando el responsable la atiende
Entonces no se abre ningún bloque y la etapa principal queda disponible para atenderse.

**CA-5.1.8 — No coexisten dos bloques abiertos**
Dado un ticket cuyo bloque 3 acaba de abrirse
Cuando el coordinador consulta el flujo
Entonces solo hay etapas activas del bloque 3 y del bloque principal.

**CA-5.1.9 — Apertura conjunta al generar el ticket**
Dado un flujo con principal, tres etapas en el bloque 1 y dos en el bloque 2
Cuando se genera el ticket
Entonces se activan la principal y las tres etapas del bloque 1 con sus subtickets, y las del bloque 2 quedan en Espera.

**CA-5.1.10 — Bloque 1 sin etapas en el ticket**
Dado un bloque 1 solo condicional y un ticket sin esas cuentas solicitadas
Cuando se genera el ticket
Entonces se abre el bloque principal y el bloque 2 queda como bloque en curso.

**CA-5.1.11 — Ticket sin bloques de actividades**
Dado un ticket donde ningún bloque generó etapas
Cuando se genera
Entonces solo se abre el bloque principal y queda disponible para atenderse.

**CA-5.1.12 — Parámetro de activación ignorado**
Dado una etapa del bloque 2 con parámetro de activación SI y una etapa del bloque 1 atendida con NA
Cuando el bloque 1 cierra
Entonces la etapa del bloque 2 se activa normalmente.

### Casos de prueba

**CP-5.1.1 — Barrera activa (camino feliz)**
Verifica: CA-5.1.1 · RN-5.4
Dado un bloque 2 con tres etapas activas
Cuando se atiende una
Entonces el bloque 3 sigue en Espera.

**CP-5.1.2 — Apertura del siguiente bloque (camino feliz)**
Verifica: CA-5.1.2 · RN-5.5
Dado un bloque 2 con una etapa pendiente
Cuando se atiende
Entonces todas las etapas del bloque 3 pasan a Activo.

**CP-5.1.3 — Bitácora de la apertura (auditoría)**
Verifica: CA-5.1.2 · RN-5.9
Dado que el bloque 3 se abrió
Cuando se consulta la bitácora del ticket
Entonces aparece la apertura del bloque 3 y la activación de cada etapa con fecha y hora.

**CP-5.1.4 — Subtickets simultáneos (camino feliz)**
Verifica: CA-5.1.3 · RN-5.6
Dado un bloque 3 con tres etapas que registran ticket
Cuando se abre
Entonces se generan tres subtickets con su responsable.

**CP-5.1.5 — Etapa sin subticket (alternativo)**
Verifica: CA-5.1.3 · RN-5.6
Dado una etapa del bloque 3 que no registra ticket
Cuando se abre el bloque
Entonces la etapa queda activa sin subticket y se captura en el ticket principal.

**CP-5.1.6 — Check list al abrir su bloque (alternativo)**
Verifica: CA-5.1.3 · RN-5.6
Dado la etapa de check list de entrega en el bloque 3
Cuando el bloque 3 se abre
Entonces se generan sus conceptos de check list y su subticket.

**CP-5.1.7 — Falla al generar un subticket revierte la apertura (error)**
Verifica: CA-5.1.3 · RNF-002
Dado un bloque 3 donde una etapa no tiene responsable activo resoluble
Cuando el sistema intenta abrirlo
Entonces ninguna etapa del bloque 3 queda activa, no se genera ningún subticket y se informa el motivo.

**CP-5.1.8 — Sin duplicados (validación)**
Verifica: CA-5.1.4 · RN-5.6
Dado una etapa con subticket no cancelado
Cuando se reevalúa la apertura
Entonces no se genera otro.

**CP-5.1.9 — Cancelado cierra bloque (alternativo)**
Verifica: CA-5.1.5 · RN-5.2
Dado un bloque 2 con una etapa Atendida y otra Cancelada
Cuando se evalúa
Entonces el bloque 3 se abre.

**CP-5.1.10 — NA concluye etapa (alternativo)**
Verifica: CA-5.1.6 · RN-5.2
Dado la única etapa activa del bloque 2
Cuando se registra NA con observaciones
Entonces queda Atendido y se abre el bloque 3.

**CP-5.1.11 — Último bloque (camino feliz)**
Verifica: CA-5.1.7 · RN-5.8
Dado el último bloque con una etapa pendiente
Cuando se atiende
Entonces no se abren bloques y la principal queda disponible.

**CP-5.1.12 — Un solo bloque abierto (validación)**
Verifica: CA-5.1.8 · RN-5.7
Dado que el bloque 3 acaba de abrirse
Cuando se consulta el flujo
Entonces el bloque 2 está concluido, el bloque 4 en Espera y solo el 3 y el principal tienen etapas activas.

**CP-5.1.13 — Apertura conjunta (camino feliz)**
Verifica: CA-5.1.9 · RN-5.10 · RN-5.11
Dado el flujo de CA-5.1.9
Cuando se genera el ticket
Entonces la principal y el bloque 1 quedan activos y el bloque 2 en Espera.

**CP-5.1.14 — Bloque 1 disponible sin esperar a la principal (alternativo)**
Verifica: CA-5.1.9 · RN-5.10
Dado un ticket recién generado
Cuando el responsable de una etapa del bloque 1 la consulta
Entonces puede capturarla sin que la principal esté atendida.

**CP-5.1.15 — Bloque 1 vacío al arranque (alternativo)**
Verifica: CA-5.1.10 · RN-5.10
Dado un bloque 1 solo condicional sin cuentas solicitadas
Cuando se genera el ticket
Entonces el bloque 2 queda en curso.

**CP-5.1.16 — Ticket sin bloques (escenario límite)**
Verifica: CA-5.1.11 · RN-5.10
Dado un ticket sin etapas de actividades
Cuando el responsable de la principal la consulta
Entonces puede registrar su atención de inmediato.

**CP-5.1.17 — Parámetro de activación ignorado (validación)**
Verifica: CA-5.1.12 · RN-5.12
Dado el escenario de CA-5.1.12
Cuando el bloque 1 cierra
Entonces la etapa del bloque 2 queda Activa y no Cancelada.

| CA | Caso(s) de prueba | Escenarios cubiertos |
| --- | --- | --- |
| CA-5.1.1 | CP-5.1.1 | Camino feliz |
| CA-5.1.2 | CP-5.1.2, CP-5.1.3 | Camino feliz, Auditoría |
| CA-5.1.3 | CP-5.1.4, CP-5.1.5, CP-5.1.6, CP-5.1.7 | Camino feliz, Alternativos, Error |
| CA-5.1.4 | CP-5.1.8 | Validación |
| CA-5.1.5 | CP-5.1.9 | Alternativo |
| CA-5.1.6 | CP-5.1.10 | Alternativo |
| CA-5.1.7 | CP-5.1.11 | Camino feliz |
| CA-5.1.8 | CP-5.1.12 | Validación |
| CA-5.1.9 | CP-5.1.13, CP-5.1.14 | Camino feliz, Alternativo |
| CA-5.1.10 | CP-5.1.15 | Alternativo |
| CA-5.1.11 | CP-5.1.16 | Escenario límite |
| CA-5.1.12 | CP-5.1.17 | Validación |

## HU-5.2 — Cierre del bloque principal al final del flujo

Como coordinador de Cómputo, quiero que el bloque principal no pueda cerrarse hasta que todos los bloques de actividades terminen, para que el ticket principal no se dé por atendido con trabajo pendiente.

### Reglas de negocio

**RN-5.13** El sistema impedirá registrar la atención realizada de la etapa principal mientras exista una etapa de un bloque de actividades en Espera o Activo, e informará qué bloques siguen pendientes. Sí admitirá capturar información en la etapa principal.

**RN-5.14** Al concluir todos los bloques, la etapa principal queda disponible; su atención concluye el flujo.

**RN-5.15** El cierre del bloque principal y todo intento rechazado de cerrarlo antes de tiempo quedarán en bitácora con su motivo.

### Criterios de Aceptación

**CA-5.2.1 — Rechazo del cierre del bloque principal con bloques pendientes**
Dado un ticket con el bloque 2 en curso y el bloque 3 en Espera
Cuando el responsable de la principal intenta registrar su atención realizada
Entonces el sistema lo impide y señala los bloques 2 y 3 como pendientes.

**CA-5.2.2 — Captura en la principal sin cerrarla**
Dado el mismo ticket
Cuando el responsable captura información en la principal sin registrar la atención
Entonces el sistema conserva la captura y la principal sigue Activa.

**CA-5.2.3 — Principal disponible al concluir el último bloque**
Dado que el último bloque acaba de cerrar
Cuando el responsable consulta la principal
Entonces el sistema indica que no hay bloques pendientes y permite registrar la atención.

**CA-5.2.4 — El cierre de la principal concluye el flujo**
Dado que todos los bloques concluyeron
Cuando el responsable registra la atención de la principal
Entonces el flujo concluye y queda en bitácora.

### Casos de prueba

**CP-5.2.1 — Rechazo con bloques pendientes (error)**
Verifica: CA-5.2.1 · RN-5.13
Dado el ticket de CA-5.2.1
Cuando se registra SI en la principal y se guarda
Entonces se rechaza con el mensaje de bloques pendientes.

**CP-5.2.2 — Bitácora del intento rechazado (auditoría)**
Verifica: CA-5.2.1 · RN-5.15
Dado el rechazo anterior
Cuando se consulta la bitácora
Entonces aparece el intento con su motivo.

**CP-5.2.3 — Captura sin cierre (alternativo)**
Verifica: CA-5.2.2 · RN-5.13
Dado bloques pendientes
Cuando se guarda la principal sin atención realizada
Entonces se conserva la información y la etapa sigue Activa.

**CP-5.2.4 — Principal disponible (camino feliz)**
Verifica: CA-5.2.3 · RN-5.14
Dado que el último bloque cerró
Cuando se consulta la principal
Entonces permite registrar la atención.

**CP-5.2.5 — Fin del flujo (camino feliz)**
Verifica: CA-5.2.4 · RN-5.14 · RN-5.15
Dado todos los bloques concluidos
Cuando se atiende la principal
Entonces ninguna etapa queda en Espera ni Activo y la bitácora registra el cierre.

| CA | Caso(s) de prueba | Escenarios cubiertos |
| --- | --- | --- |
| CA-5.2.1 | CP-5.2.1, CP-5.2.2 | Error, Auditoría |
| CA-5.2.2 | CP-5.2.3 | Alternativo |
| CA-5.2.3 | CP-5.2.4 | Camino feliz |
| CA-5.2.4 | CP-5.2.5 | Camino feliz |

---

**Regla transversal:**
La apertura de un bloque es indivisible: o se abren todas sus etapas con sus subtickets, o no se abre ninguna. Si falla la generación de un subticket, la operación completa se revierte y se informa, incluida la apertura conjunta del arranque.

---
---

<a id="rf-06"></a>
# RF-06 — Continuidad del Flujo ante Bloques Vacíos

| Campo        | Valor          |
|--------------|----------------|
| Prioridad    | Must           |
| Estado       | Definición     |
| Dependencias | RF-01, RF-05   |

> **Aplica cuando:** el ticket está sellado en modo **Por bloques**.

## Objetivo

Evitar que un bloque que no aplica al caso detenga el ticket, y poder detectar cualquier ticket que aun así quede detenido.

## Descripción

Si todas las etapas de un bloque eran condicionales y ninguna se solicitó, ese bloque no existe en el ticket. El sistema deberá omitirlo y abrir el siguiente bloque con etapas pendientes. La omisión es **en cadena**: se repite hasta abrir un bloque con etapas o agotar los bloques. Aplica al cerrarse un bloque y al generarse el ticket.

Para hacerlo verificable se establece un **invariante de no bloqueo**: mientras un ticket por bloques tenga etapas en Espera, deberá existir al menos una etapa activa **de un bloque de actividades**; la etapa principal no cuenta. El sistema deberá listar los tickets que incumplan esa condición. El listado es un instrumento de **detección**, no de corrección.

### Diagrama del avance en cadena

```mermaid
flowchart TD
    A[Se cierra el bloque en curso o se genera el ticket] --> B{¿Existe un bloque posterior?}
    B -- No --> C[Se agotaron los bloques: la etapa principal queda disponible]
    B -- Sí --> D{¿Ese bloque tiene etapas en este ticket?}
    D -- No --> E[Se omite y se registra en bitácora]
    E --> B
    D -- Sí --> F[Se abren todas sus etapas con sus subtickets]
```

---

## HU-6.1 — Avance automático sobre bloques que no aplican

Como coordinador de Cómputo, quiero que el flujo continúe solo cuando un bloque completo no aplica, para que el ticket no quede detenido esperando actividades que nunca se ejecutarán.

### Reglas de negocio

**RN-6.1** Los bloques sin etapas en el ticket se omiten y se abre el siguiente con etapas pendientes.

**RN-6.2** La omisión se aplica en cadena y en la misma operación, al cerrarse un bloque y al generarse el ticket.

**RN-6.3** Mientras un ticket por bloques tenga etapas en Espera, deberá existir al menos una etapa de un bloque de actividades en Activo; su incumplimiento identifica un ticket detenido.

**RN-6.4** Cuando el avance en cadena agote los bloques, la etapa principal queda disponible para atenderse.

**RN-6.5** La omisión de cada bloque quedará en la bitácora del ticket, sin generar notificación.

### Criterios de Aceptación

**CA-6.1.1 — Bloque sin etapas**
Dado un ticket sin etapas del bloque 3
Cuando se cierra el bloque 2
Entonces se omite el bloque 3 y se abre el bloque 4.

**CA-6.1.2 — Varios bloques consecutivos sin etapas**
Dado un ticket sin etapas de los bloques 3 y 4
Cuando se cierra el bloque 2
Entonces se omiten ambos y se abre el bloque 5.

**CA-6.1.3 — Todos los bloques restantes vacíos**
Dado un ticket sin etapas en los bloques 3 y 4, que son los últimos
Cuando se cierra el bloque 2
Entonces no se abre ningún bloque y la principal queda disponible.

**CA-6.1.4 — Detección de tickets detenidos**
Dado un ticket con etapas en Espera cuya única etapa activa es la principal
Cuando se ejecuta la verificación del invariante
Entonces el ticket aparece en el listado de tickets detenidos.

**CA-6.1.5 — Ticket sano no se lista**
Dado un ticket con etapas en Espera y al menos una etapa activa del bloque en curso
Cuando se ejecuta la verificación
Entonces el ticket no aparece en el listado.

### Casos de prueba

**CP-6.1.1 — Un bloque omitido (alternativo)**
Verifica: CA-6.1.1 · RN-6.1
Dado el ticket de CA-6.1.1
Cuando cierra el bloque 2
Entonces el bloque 4 queda en curso.

**CP-6.1.2 — Bitácora de la omisión (auditoría)**
Verifica: CA-6.1.1 · RN-6.5
Dado que se omitió el bloque 3
Cuando se consulta la bitácora
Entonces aparece la omisión, sin notificación enviada.

**CP-6.1.3 — Omisión encadenada (alternativo)**
Verifica: CA-6.1.2 · RN-6.2
Dado el ticket de CA-6.1.2
Cuando cierra el bloque 2
Entonces el bloque 5 queda en curso en la misma operación.

**CP-6.1.4 — Bloques agotados (escenario límite)**
Verifica: CA-6.1.3 · RN-6.4
Dado el ticket de CA-6.1.3
Cuando cierra el bloque 2
Entonces la principal queda disponible.

**CP-6.1.5 — Principal no enmascara un ticket detenido (error)**
Verifica: CA-6.1.4 · RN-6.3
Dado el ticket de CA-6.1.4
Cuando se ejecuta la verificación
Entonces aparece en el listado.

**CP-6.1.6 — Ticket sano (camino feliz)**
Verifica: CA-6.1.5 · RN-6.3
Dado el ticket de CA-6.1.5
Cuando se ejecuta la verificación
Entonces no aparece en el listado.

| CA | Caso(s) de prueba | Escenarios cubiertos |
| --- | --- | --- |
| CA-6.1.1 | CP-6.1.1, CP-6.1.2 | Alternativo, Auditoría |
| CA-6.1.2 | CP-6.1.3 | Alternativo (encadenado) |
| CA-6.1.3 | CP-6.1.4 | Escenario límite |
| CA-6.1.4 | CP-6.1.5 | Error |
| CA-6.1.5 | CP-6.1.6 | Camino feliz |

---

**Regla transversal:**
La barrera (RF-05) decide cuándo continuar y este requerimiento decide hasta dónde continuar. Ninguno puede implementarse sin el otro.

---
---

<a id="rf-07"></a>
# RF-07 — Cancelación de Subtickets y Cierre del Ticket Principal

| Campo        | Valor               |
|--------------|---------------------|
| Prioridad    | Must                |
| Estado       | Definición          |
| Dependencias | RF-01, RF-05, RF-06 |

> **Aplica cuando:** el ticket está sellado en modo **Por bloques**.

## Objetivo

Cerrar las dos salidas por las que hoy un ticket por bloques podría quedar detenido o cerrarse incompleto: la cancelación de un subticket cuya etapa sigue abierta, y el cierre del ticket principal antes de que concluya su flujo.

## Descripción

**Cancelación de un subticket.** Hoy, cuando se cancela un subticket generado por una etapa, la etapa no cambia: se queda Activa. Con la barrera, eso dejaría el bloque abierto para siempre, porque nadie registrará la atención de una actividad cuyo subticket ya no existe. El sistema deberá, al cancelarse un subticket de un ticket por bloques cuya etapa esté Activa, dejar esa **etapa en Cancelado** en la misma operación, con el usuario, la fecha y el motivo "Subticket cancelado", y evaluar enseguida el cierre del bloque conforme a RF-05. Si la etapa ya estaba Atendida, no cambia.

Este es el único camino por el que una etapa de un ticket por bloques llega a Cancelado.

**Cierre del ticket principal.** Hoy, para marcar Atendido el ticket principal se exige que todos sus subtickets existentes estén cerrados y que la etapa asignada al ticket tenga atención realizada. La primera condición no basta con bloques —las etapas en Espera aún no tienen subticket— y la segunda no está surtiendo efecto en el sistema actual. Para tickets por bloques, el sistema deberá impedir marcar Atendido el ticket principal mientras la etapa principal no esté Atendida o quede alguna etapa del flujo en Espera o Activo.

```mermaid
flowchart TD
    A[Se cancela un subticket del flujo por bloques] --> B{¿Su etapa está Activa?}
    B -- No --> C[La etapa no cambia]
    B -- Sí --> D[La etapa pasa a Cancelado y se registra en bitácora]
    D --> E[Se evalúa el cierre del bloque - RF-05]
```

---

## HU-7.1 — Cancelación de un subticket del flujo

Como coordinador de Cómputo, quiero que al cancelarse un subticket su etapa quede cancelada, para que el bloque pueda cerrar y el ticket no quede detenido por una actividad que ya no se ejecutará.

### Reglas de negocio

**RN-7.1** Al cancelarse un subticket generado por una etapa Activa de un ticket por bloques, la etapa pasará a Cancelado en la misma operación, registrando usuario, fecha y hora.

**RN-7.2** Tras cancelar la etapa, el sistema evaluará el cierre del bloque y, si corresponde, abrirá el siguiente o dejará disponible la etapa principal (RF-05, RF-06).

**RN-7.3** Si la etapa del subticket cancelado ya estaba Atendida, no cambia de estatus.

**RN-7.4** La cancelación de la etapa quedará en la bitácora del ticket principal con el folio del subticket cancelado.

**RN-7.5** En tickets escalonados o sin modo registrado se conserva el comportamiento vigente: la cancelación de un subticket no modifica su etapa.

**RN-7.6** La cancelación del subticket sigue sujeta a las reglas y permisos vigentes de cancelación de tickets.

### Criterios de Aceptación

**CA-7.1.1 — La etapa del subticket cancelado queda cancelada**
Dado un bloque 2 con tres etapas activas y el subticket de "Alta de VPN"
Cuando un usuario autorizado cancela ese subticket
Entonces la etapa "Alta de VPN" pasa a Cancelado y el bloque 2 sigue en curso con las otras dos.

**CA-7.1.2 — La cancelación cierra el bloque**
Dado un bloque 2 con dos etapas Atendidas y una activa cuyo subticket está abierto
Cuando se cancela ese subticket
Entonces la etapa queda Cancelada, el bloque 2 cierra y se abre el bloque 3.

**CA-7.1.3 — Cancelación en el último bloque**
Dado que el último bloque tiene una sola etapa activa
Cuando se cancela su subticket
Entonces la etapa queda Cancelada y la etapa principal queda disponible.

**CA-7.1.4 — Etapa ya atendida**
Dado una etapa Atendida cuyo subticket sigue abierto
Cuando se cancela el subticket
Entonces la etapa permanece Atendida.

**CA-7.1.5 — Ticket escalonado conserva el comportamiento**
Dado un subticket de un ticket escalonado
Cuando se cancela
Entonces su etapa no cambia de estatus.

### Casos de prueba

**CP-7.1.1 — Etapa cancelada (camino feliz)**
Verifica: CA-7.1.1 · RN-7.1
Dado el escenario de CA-7.1.1
Cuando se cancela el subticket
Entonces la etapa queda Cancelada con usuario y fecha.

**CP-7.1.2 — Bitácora de la cancelación (auditoría)**
Verifica: CA-7.1.1 · RN-7.4
Dado que se canceló el subticket de "Alta de VPN"
Cuando se consulta la bitácora del ticket principal
Entonces aparece la cancelación de la etapa con el folio del subticket.

**CP-7.1.3 — Usuario sin permiso no cancela (permisos)**
Verifica: CA-7.1.1 · RN-7.6
Dado un usuario sin permiso de cancelación de tickets
Cuando intenta cancelar el subticket
Entonces el sistema lo impide y la etapa sigue Activa.

**CP-7.1.4 — Cierre del bloque por cancelación (camino feliz)**
Verifica: CA-7.1.2 · RN-7.2
Dado el escenario de CA-7.1.2
Cuando se cancela el subticket
Entonces el bloque 3 se abre con sus subtickets.

**CP-7.1.5 — Cancelación en último bloque (escenario límite)**
Verifica: CA-7.1.3 · RN-7.2
Dado el escenario de CA-7.1.3
Cuando se cancela el subticket
Entonces la principal queda disponible.

**CP-7.1.6 — Etapa atendida no cambia (alternativo)**
Verifica: CA-7.1.4 · RN-7.3
Dado el escenario de CA-7.1.4
Cuando se cancela el subticket
Entonces la etapa sigue Atendida.

**CP-7.1.7 — Ticket escalonado (compatibilidad)**
Verifica: CA-7.1.5 · RN-7.5
Dado un subticket de un ticket escalonado
Cuando se cancela
Entonces la etapa sigue en su estatus previo.

| CA | Caso(s) de prueba | Escenarios cubiertos |
| --- | --- | --- |
| CA-7.1.1 | CP-7.1.1, CP-7.1.2, CP-7.1.3 | Camino feliz, Auditoría, Permisos |
| CA-7.1.2 | CP-7.1.4 | Camino feliz |
| CA-7.1.3 | CP-7.1.5 | Escenario límite |
| CA-7.1.4 | CP-7.1.6 | Alternativo |
| CA-7.1.5 | CP-7.1.7 | Compatibilidad |

## HU-7.2 — Candado de cierre del ticket principal

Como coordinador de Cómputo, quiero que el ticket principal no pueda marcarse Atendido mientras su flujo no haya concluido, para que nadie dé por terminado un alta con actividades pendientes.

### Reglas de negocio

**RN-7.7** En un ticket por bloques, el ticket principal solo podrá marcarse Atendido cuando la etapa principal esté Atendida y ninguna etapa del flujo permanezca en Espera ni en Activo.

**RN-7.8** El sistema informará, al rechazar el cierre, qué bloques o etapas siguen pendientes.

**RN-7.9** Las demás reglas vigentes de cierre del ticket principal —subtickets cerrados, actividad registrada por quien cierra, autorizaciones— se conservan.

### Criterios de Aceptación

**CA-7.2.1 — Rechazo con la etapa principal sin atender**
Dado un ticket por bloques con todos los bloques concluidos y la principal Activa
Cuando un usuario de Cómputo intenta marcar Atendido el ticket principal
Entonces el sistema lo impide e informa que falta registrar la atención de la etapa principal.

**CA-7.2.2 — Rechazo con bloques en Espera aunque los subtickets estén cerrados**
Dado un ticket por bloques cuyos subtickets existentes están cerrados y cuyo bloque 3 tiene etapas en Espera
Cuando un usuario intenta marcar Atendido el ticket principal
Entonces el sistema lo impide y señala el bloque 3 como pendiente.

**CA-7.2.3 — Cierre permitido con el flujo concluido**
Dado un ticket por bloques con todas las etapas en Atendido o Cancelado, incluida la principal Atendida, y sus subtickets cerrados
Cuando un usuario que registró actividad lo marca Atendido
Entonces el sistema permite el cierre conforme a las reglas vigentes.

### Casos de prueba

**CP-7.2.1 — Principal sin atender (error)**
Verifica: CA-7.2.1 · RN-7.7
Dado el escenario de CA-7.2.1
Cuando se intenta atender el ticket principal
Entonces se rechaza con el mensaje de etapa principal pendiente.

**CP-7.2.2 — Bloques en Espera (error)**
Verifica: CA-7.2.2 · RN-7.7 · RN-7.8
Dado el escenario de CA-7.2.2
Cuando se intenta atender el ticket principal
Entonces se rechaza y se indica el bloque 3.

**CP-7.2.3 — Cierre exitoso (camino feliz)**
Verifica: CA-7.2.3 · RN-7.9
Dado el escenario de CA-7.2.3
Cuando se marca Atendido
Entonces el ticket principal queda Atendido.

**CP-7.2.4 — Cierre con etapas canceladas (alternativo)**
Verifica: CA-7.2.3 · RN-7.7
Dado un ticket con una etapa Cancelada por subticket cancelado y las demás Atendidas, incluida la principal
Cuando se marca Atendido el ticket principal
Entonces el cierre se permite.

**CP-7.2.5 — Reglas vigentes se conservan (validación)**
Verifica: CA-7.2.3 · RN-7.9
Dado un ticket con el flujo concluido pero un subticket aún abierto
Cuando se intenta atender el ticket principal
Entonces el sistema lo impide conforme a la regla vigente de subtickets cerrados.

| CA | Caso(s) de prueba | Escenarios cubiertos |
| --- | --- | --- |
| CA-7.2.1 | CP-7.2.1 | Error |
| CA-7.2.2 | CP-7.2.2 | Error |
| CA-7.2.3 | CP-7.2.3, CP-7.2.4, CP-7.2.5 | Camino feliz, Alternativo, Validación |

---

**Regla transversal:**
RF-07 completa el modelo de estatus de RF-05: Cancelado deja de ser un estatus inalcanzable y pasa a tener un único origen, la cancelación del subticket. La cancelación del propio ticket principal de un flujo por bloques no se redefine en este documento (ver Preguntas abiertas).

---
---

# Requerimientos no funcionales (RNF)

### RNF-001 — Rendimiento: apertura de un bloque
- **Descripción:** La apertura de un bloque de hasta 20 etapas, con sus subtickets, deberá completarse en menos de 5 segundos desde que se guarda la etapa que cierra el bloque anterior.
- **Métrica / criterio de verificación:** 20 ejecuciones en ambiente de pruebas con volumen equivalente al productivo; percentil 95 menor a 5 segundos.
- **Prioridad:** Should

### RNF-002 — Integridad: operación indivisible de apertura
- **Descripción:** La apertura de un bloque, la cancelación de una etapa por subticket cancelado y el avance en cadena se aplican completos o no se aplican. Nunca queda un bloque parcialmente abierto ni etapas activas sin su subticket.
- **Métrica / criterio de verificación:** Prueba de interrupción forzada sobre un bloque de cinco etapas; cero estados intermedios en 10 ejecuciones.
- **Prioridad:** Must

### RNF-003 — Integridad: ausencia de tickets detenidos
- **Descripción:** Ningún ticket por bloques con etapas en Espera podrá permanecer sin una etapa activa de un bloque de actividades.
- **Métrica / criterio de verificación:** Verificación diaria del invariante sobre todos los tickets abiertos; meta cero. Cada ocurrencia se atiende como incidente.
- **Prioridad:** Must

### RNF-004 — Compatibilidad: continuidad de la operación en curso
- **Descripción:** La liberación no requerirá intervenir manualmente ni cerrar anticipadamente ningún ticket abierto.
- **Métrica / criterio de verificación:** Tickets abiertos intervenidos manualmente en la semana posterior a la liberación; meta cero.
- **Prioridad:** Must

### RNF-005 — Auditoría: trazabilidad del avance del flujo
- **Descripción:** Toda apertura de bloque, activación de etapa, omisión de bloque, cancelación de etapa por subticket cancelado y rechazo de cierre de la etapa principal quedará en la bitácora del ticket con fecha, hora y usuario o proceso.
- **Métrica / criterio de verificación:** Revisión de 10 tickets con flujo completo; 100% de las transiciones con registro.
- **Prioridad:** Must

### RNF-006 — Seguridad: restricción de edición de etapas
- **Descripción:** Una etapa solo podrá editarse cuando esté activa y el usuario pertenezca a su departamento responsable; la etapa principal no admitirá registrar su atención mientras queden bloques pendientes.
- **Métrica / criterio de verificación:** Pruebas con tres perfiles —responsable del bloque en curso, responsable de un bloque posterior, usuario de otro departamento—; solo el primero puede capturar.
- **Prioridad:** Must

### RNF-007 — Mantenibilidad: cobertura del motor de avance
- **Descripción:** La lógica de cierre de bloque, apertura del siguiente, avance en cadena, cancelación de etapa por subticket cancelado y candado de cierre del ticket principal contará con pruebas que cubran al menos el 80% de sus rutas de decisión, en ambos modos.
- **Métrica / criterio de verificación:** Reporte de cobertura de los componentes del motor de flujo.
- **Prioridad:** Should

### RNF-008 — Usabilidad: comprensión del avance
- **Descripción:** Un responsable deberá identificar el bloque en curso y por qué su etapa no está disponible en no más de 15 segundos desde que abre la pestaña de flujo del ticket principal.
- **Métrica / criterio de verificación:** Prueba con cinco responsables de distintos departamentos; al menos cuatro lo logran.
- **Prioridad:** Could

### RNF-009 — Trazabilidad: bloque en todo subticket del flujo por bloques
- **Descripción:** Todos los subtickets generados por tickets por bloques tendrán su bloque registrado.
- **Métrica / criterio de verificación:** Consulta semanal sobre los subtickets generados desde la liberación; meta cero sin bloque.
- **Prioridad:** Must

### RNF-010 — Auditoría: trazabilidad del cambio de modo
- **Descripción:** Todo cambio de modo de un flujo quedará registrado con fecha, hora, usuario, modo anterior y modo nuevo, conservando el historial completo.
- **Métrica / criterio de verificación:** Revisión de los flujos cambiados en el primer mes; 100% con registro completo.
- **Prioridad:** Must

### RNF-011 — Compatibilidad: aislamiento entre modos
- **Descripción:** La operación de un modo no alterará el comportamiento de flujos ni tickets del otro modo.
- **Métrica / criterio de verificación:** Batería de regresión del modo escalonado con flujos por bloques activos en el mismo ambiente; cero regresiones.
- **Prioridad:** Must

---

# Impacto en la configuración vigente

Revisado: `FlujoTrabajoDet.cs`, `TicketComputoFlujoTrabajo.cs`, `TicketComputo.cs` (generación del ticket por asignación, `GestionFlujoTrabajo`, `CrearSubticketFlujo`, `IsFlujoAsignadoCompleto`, `CanCerrar`, `CanCancelar`), `TicketComputoViewController.cs` (validación de atención) y los controladores `TicketFlujoCorreoViewController.cs` y `TicketFlujoDirectorioViewController.cs`. Esta sección fija el alcance del cambio sobre lo que existe; no sustituye al diseño técnico.

### Flujo de trabajo — encabezado (`ga_tr_flujos_trabajos`)

| Acción | Campo | Detalle |
|---|---|---|
| Agregar | Modo de ejecución | Escalonado o Por bloques; los registros existentes se inicializan en Escalonado (RN-1.2). |

### Etapa del flujo — detalle (`ga_tr_flujos_trabajos_det`)

| Acción | Campo / regla | Detalle |
|---|---|---|
| Agregar | Bloque | Entero ≥ 1; vacío en la principal. |
| Condicionar al modo | Antecesor obligatorio | Hoy es obligatorio si la etapa no es principal; pasa a aplicar solo en modo escalonado. |
| Condicionar al modo | Orden único en el flujo | En modo por bloques pasa a único dentro del bloque. |
| Condicionar al modo | Orden = 1 al desmarcar principal | Deja de aplicar en modo por bloques. |
| Conservar | Una sola principal | Se agrega que no lleva bloque y que debe existir (RN-3.4). |
| Solo lectura en bloques | Antecesor, Parámetro de activación | Se conservan; no intervienen en modo por bloques. |
| Agregar | Validaciones de armado | Las de RF-03, a nivel de flujo completo. |

### Etapa del flujo dentro del ticket (`ga_tr_tickets_flujos_trabajos`)

| Acción | Campo | Detalle |
|---|---|---|
| Agregar | Bloque | Copia de la plantilla al generar el ticket. |
| Conservar | Antecesor y parámetro de activación | Se siguen copiando para tickets escalonados y trazabilidad. |
| Agregar regla | Candado de la etapa principal | No admite atención realizada con bloques pendientes (RN-5.13). Hoy la atención de la principal no dispara ninguna lógica. |

### Ticket (`ga_tr_tickets`)

| Acción | Campo | Detalle |
|---|---|---|
| Agregar | Modo de ejecución | Solo en el ticket principal; vacío en tickets previos (operan como escalonados). |
| Agregar | Bloque (grupo escalonado) | En subtickets del flujo por bloques, para consulta y filtro en listados. |

### Lógica vigente que cambia

| Lógica vigente | Qué pasa con ella |
|---|---|
| Al generar el ticket se activa la principal y se llama a la activación por antecesor | En modo por bloques: apertura conjunta del bloque principal y del primer bloque con etapas (RF-05, RF-06). |
| `GestionFlujoTrabajo` activa las etapas cuyo antecesor acaba de cerrar y cancela las que no cumplen el parámetro de activación | Se conserva para tickets escalonados; en tickets por bloques se sustituye por la evaluación de cierre de bloque y apertura del siguiente. |
| La atención de la etapa principal no dispara ninguna lógica | En bloques se agrega el candado RN-5.13. |
| La cancelación de un subticket no modifica su etapa | En bloques, la etapa activa pasa a Cancelado y se evalúa el bloque (RF-07). |
| `IsFlujoAsignadoCompleto` pretende exigir la atención realizada de la etapa asignada, pero compara el valor contra nulo y no la exige | En tickets por bloques se sustituye por el candado RN-7.7. Su corrección para tickets escalonados queda como pregunta abierta. |
| `CanCerrar` exige subtickets cerrados | Se conserva; en bloques se complementa con RN-7.7 porque las etapas en Espera aún no tienen subticket. |
| La pestaña de flujo solo se muestra cuando el ticket tiene etapas propias (ticket principal) | Se conserva sin cambio; ya cumple RN-4.5. |

### Puntos de atención detectados en el código

1. **Emparejamiento por Orden sin efecto.** Los controladores de correo y directorio activo calculan un subticket comparando el orden de la etapa, pero ese resultado no se usa. Puede retirarse; no bloquea el cambio de unicidad del orden.
2. **Resolución del responsable por unidad de negocio.** El filtro del responsable del ticket principal evalúa el estatus del ticket en lugar del estatus del responsable configurado. Es previo a este requerimiento, pero con bloques se abren más etapas a la vez y conviene decidir si se corrige en esta entrega.
3. **Cancelación del ticket principal.** Hoy se permite cuando todos los subtickets existentes están cancelados. Con bloques, esto podría ocurrir con bloques aún en Espera. Ver Preguntas abiertas.

---

# Matriz de trazabilidad

| Objetivo de negocio | RF | Historia | Criterio de aceptación | Prioridad | Estado |
|---------------------|-----|----------|------------------------|-----------|--------|
| OBJ-1 Evitar que una actividad arranque sin los insumos de su tanda | RF-02 | HU-2.1 | CA-2.1.1, CA-2.1.4 | Must | Propuesto |
| OBJ-1 | RF-05 | HU-5.1 | CA-5.1.1, CA-5.1.2, CA-5.1.8, CA-5.1.9 | Must | Propuesto |
| OBJ-1 | RF-05 | HU-5.2 | CA-5.2.1, CA-5.2.4 | Must | Propuesto |
| OBJ-2 Que ningún ticket quede detenido sin salida | RF-06 | HU-6.1 | CA-6.1.1 a CA-6.1.5 | Must | Propuesto |
| OBJ-2 | RF-07 | HU-7.1 | CA-7.1.1 a CA-7.1.3 | Must | Propuesto |
| OBJ-2 | RF-03 | HU-3.1 | CA-3.1.1, CA-3.1.6 | Must | Propuesto |
| OBJ-3 Configuración entendible y a prueba de errores | RF-02 | HU-2.1 | CA-2.1.5 a CA-2.1.7 | Must | Propuesto |
| OBJ-3 | RF-03 | HU-3.1 | CA-3.1.2 a CA-3.1.5, CA-3.1.7 | Must | Propuesto |
| OBJ-3 | RF-04 | HU-4.1 | CA-4.1.1 a CA-4.1.7 | Must | Propuesto |
| OBJ-3 | RF-04 | HU-4.2 | CA-4.2.1 a CA-4.2.5 | Must / Should (CA-4.2.4) | Propuesto |
| OBJ-4 Liberar sin afectar la operación en curso | RF-01 | HU-1.2 | CA-1.2.2, CA-1.2.6 | Must | Propuesto |
| OBJ-4 | RF-04 | HU-4.1 | CA-4.1.5 | Must | Propuesto |
| OBJ-4 | RF-07 | HU-7.1 | CA-7.1.5 | Must | Propuesto |
| OBJ-5 Adoptar los bloques flujo por flujo | RF-01 | HU-1.1 | CA-1.1.1 a CA-1.1.11 | Must | Propuesto |
| OBJ-5 | RF-01 | HU-1.2 | CA-1.2.1, CA-1.2.3 a CA-1.2.5 | Must | Propuesto |
| OBJ-6 Que el ticket principal no se cierre con trabajo pendiente | RF-07 | HU-7.2 | CA-7.2.1 a CA-7.2.3 | Must | Propuesto |
| OBJ-6 | RF-05 | HU-5.2 | CA-5.2.1 a CA-5.2.3 | Must | Propuesto |

Estados sugeridos: Propuesto → Aprobado → En desarrollo → Verificado.

---

# Reglas de negocio transversales

| ID | Regla | Aplica a |
|----|-------|----------|
| RN-T.1 | Una etapa se considera concluida en Atendido o Cancelado; SI y NA dejan la etapa en Atendido. | RF-05, RF-06, RF-07 |
| RN-T.2 | Solo un bloque de actividades en curso a la vez; el bloque principal convive con él. | RF-04, RF-05 |
| RN-T.3 | Las etapas del ticket son copia congelada de la configuración al momento del alta. | RF-01, RF-04 |
| RN-T.4 | Mientras un ticket por bloques tenga etapas en Espera, debe existir una etapa activa de un bloque de actividades. | RF-06 |
| RN-T.5 | Una etapa es editable solo si está activa y el usuario pertenece a su departamento responsable. | RF-04, RNF-006 |
| RN-T.6 | Todo subticket de un ticket por bloques se registra con el bloque de su etapa, sin cambio posterior. | RF-04, RF-05 |
| RN-T.7 | El modo del flujo decide qué reglas aplican; el modo se registra en el ticket principal y no cambia. | RF-01 a RF-07 |
| RN-T.8 | El bloque principal se abre con el bloque 1 y es el último en cerrarse. | RF-02, RF-04, RF-05 |
| RN-T.9 | En tickets por bloques, la única vía a Cancelado de una etapa es la cancelación de su subticket. | RF-05, RF-07 |
| RN-T.10 | En tickets por bloques, el ticket principal no se marca Atendido con etapas en Espera o Activo. | RF-05, RF-07 |

---

# Supuestos (SUP)

| ID | Supuesto | Impacto si es falso |
|----|----------|---------------------|
| SUP-01 | Los flujos configurados en producción son pocos y su bloque puede capturarse etapa por etapa. | La captura manual se vuelve un trabajo propio que debe planearse. |
| SUP-02 | **Confirmado:** dentro de un bloque no hay secuencia; si una actividad debe esperar a otra, van en bloques distintos. | — |
| SUP-03 | Los tickets abiertos al liberar pueden terminar con la regla escalonada sin importar cuánto tarden. | — |
| SUP-04 | Los responsables siguen cerrando sus etapas registrando la atención realizada desde el ticket principal, como hoy. | Si se pide una acción explícita de cierre de bloque, se agrega alcance de interfaz. |
| SUP-05 | **Confirmado:** ambos modos conviven indefinidamente. | — |
| SUP-06 | Un flujo cambia de modo con poca frecuencia. | Convivirían muchas generaciones de tickets con modos distintos del mismo flujo. |
| SUP-07 | Mientras no se resuelva la pregunta abierta, la cancelación del ticket principal de un flujo por bloques conserva su regla vigente. | Podrían cancelarse tickets con bloques en Espera sin que sus etapas cambien. |

---

# Dependencias (DEP)

| ID | Dependencia | De quién / de qué |
|----|-------------|-------------------|
| DEP-01 | Inventario de flujos en producción, incluyendo cuántas etapas tienen parámetro de activación distinto de vacío. | Administrador del flujo / Innovación & Negocios |
| DEP-02 | Definición de cómo se agrupan en bloques las etapas de cada flujo que se lleve a ese modo. | Coordinación de Cómputo |
| DEP-03 | Ambiente de pruebas con volumen equivalente al productivo (RNF-001, RNF-002). | Infraestructura |
| DEP-04 | Ventana de liberación acordada. | Desarrollo / Coordinación de Cómputo |
| DEP-05 | Decisión de qué flujos se cambian a bloques y en qué orden. | Coordinación de Cómputo / Administrador del flujo |
| DEP-06 | Resolución de la pregunta abierta sobre la cancelación del ticket principal. | Coordinación de Cómputo |

---

# Riesgos (RGO)

| ID | Riesgo | Prob. | Impacto | Mitigación |
|----|--------|-------|---------|------------|
| RGO-01 | Que la omisión de bloques vacíos no propague el avance y deje tickets detenidos. | Alta | Alto | Implementar RF-06 junto con RF-05; verificar el invariante diariamente. |
| RGO-02 | Que la captura manual de bloques reproduzca mal la secuencia del flujo escalonado. | Media | Alto | Presentación agrupada en la configuración (CA-2.1.6) y advertencias del cambio de modo (RN-1.6). |
| RGO-03 | Que la apertura de un bloque numeroso sature al área responsable. | Media | Medio | Sin umbral por decisión del negocio; queda a criterio del administrador. |
| RGO-04 | Que una etapa sin responsable resoluble impida abrir un bloque completo. | Media | Alto | Revertir la apertura e informar (RNF-002); validar responsables activos al cambiar a bloques. |
| RGO-05 | Que la convivencia de dos reglas de avance confunda el diagnóstico. | Media | Medio | Mostrar el modo en el ticket principal (RN-1.16). |
| RGO-06 | Que el retiro del parámetro de activación cambie un proceso que hoy depende de él. | Media | Alto | Advertir esas etapas al cambiar de modo (RN-1.6) y contarlas antes de desarrollar (DEP-01). |
| RGO-07 | Que mantener dos motores de avance duplique el costo de cambios futuros. | Alta | Medio | Aislar la decisión de avance en un único punto que consulte el modo del ticket; regresión en ambos modos (RNF-011). |
| RGO-08 | Que se cancele un subticket por error y su etapa quede Cancelada, avanzando el flujo sin esa actividad. | Media | Medio | Registro en bitácora con el folio (RN-7.4); permisos vigentes de cancelación (RN-7.6). |
| RGO-09 | Que la cancelación del ticket principal con bloques en Espera deje etapas sin estatus terminal. | Media | Medio | Resolver la pregunta abierta antes de liberar (DEP-06). |
| RGO-10 | Que la etapa principal, siempre activa, enmascare tickets detenidos. | Alta | Alto | Excluirla del invariante (RN-6.3). |

---

# Decisiones tomadas

| # | Pregunta | Decisión | Dónde aplica |
|---|---|---|---|
| 1 | ¿Se conserva el condicionamiento de una etapa al resultado de otra? | **No** en modo por bloques; sigue vigente en escalonado. | RN-2.7, RN-5.12 |
| 2 | ¿Hay secuencia dentro de un bloque? | **No.** | SUP-02, RN-2.5 |
| 3 | ¿Se notifica cuando un bloque completo no aplica? | **No**, solo bitácora. | RN-6.5 |
| 4 | ¿Umbral de etapas por bloque? | **Sin umbral.** | RGO-03 |
| 5 | ¿Quién asigna los bloques al llevar un flujo a bloques? | El administrador, sin conversión automática. | RN-1.6 |
| 6 | ¿Se permite cambiar el modo con tickets abiertos? | **Sí, con advertencia.** | RN-1.10 |
| 7 | ¿Quién autoriza el cambio de modo? | Solo el administrador con permiso de configuración. | RN-1.8 |
| 8 | ¿El modo escalonado es permanente? | **Sí.** | SUP-05 |
| 9 | ¿El bloque aparece en el correo del subticket? | **No.** | Alcance |
| 10 | ¿Qué pasa con la etapa cuando se cancela su subticket? | **Pasa a Cancelado** y se evalúa el cierre del bloque (solo tickets por bloques). | RF-07, HU-7.1 |
| 11 | ¿Se simplifica el cambio de modo a un solo sentido? | **No.** Se conserva en ambos sentidos, con validaciones, advertencia de tickets abiertos y bitácora. | RF-01 |

---

# Preguntas abiertas

| # | Pregunta | Responsable sugerido |
|---|----------|----------------------|
| 1 | ¿Se permite cancelar el ticket principal de un flujo por bloques cuando ya se cancelaron los subtickets existentes pero hay bloques en Espera? Si se permite, ¿las etapas en Espera y Activo pasan a Cancelado? | Coordinación de Cómputo |
| 2 | ¿Se corrige también para tickets escalonados la verificación de atención de la etapa asignada (`IsFlujoAsignadoCompleto`)? Hacerla efectiva podría impedir cierres que hoy se permiten. | Coordinación de Cómputo / Desarrollo |
| 3 | ¿Se corrige en esta entrega la resolución del responsable por unidad de negocio? | Coordinación de Cómputo |
| 4 | ¿Se extiende a tickets escalonados la regla de RF-07 (etapa cancelada al cancelarse su subticket)? | Coordinación de Cómputo |
| 5 | ¿Cuántas etapas tienen hoy parámetro de activación configurado? Si son varias, el negocio debe confirmar flujo por flujo el efecto de pasarlas a bloques. | Administrador del flujo |
| 6 | ¿Qué permiso de seguridad corresponde a "administrador del flujo con permiso de configuración"? ¿Es el permiso actual del catálogo de flujos o uno nuevo para el cambio de modo? | Seguridad / Desarrollo |
| 7 | ¿Se requiere persistir el bloque en el subticket (`ga_tr_tickets`) o basta obtenerlo desde la etapa vinculada para el filtrado en listados? | Desarrollo |

---

# Control de cambios respecto de la versión 2.1

| Cambio | Motivo |
|---|---|
| Se agrega **RF-07** (cancelación de subtickets y candado de cierre del ticket principal). | Con la barrera, una etapa cuyo subticket se cancela quedaba Activa para siempre; y el cierre del ticket principal no estaba protegido. |
| El estatus **Cancelado** tiene un único origen: la cancelación del subticket. | La v2.1 decía que "el sistema descartaba" etapas, pero en modo por bloques ninguna regla lo hacía. |
| La atención **NA deja la etapa en Atendido**; se corrige la maqueta que mostraba NA → Cancelado. | Contradicción con el diagrama de estados. |
| El **modo sellado** se registra en el ticket principal, no en cada etapa. | El modo es una propiedad del ticket; evita inconsistencias entre etapas. |
| Se elimina el "estado de validación" del flujo y la mención al "descarte por condición" en RNF-007. | Contradicciones con la sección de alcance y con la decisión 1. |
| Se elimina la sección de glosario. | Solicitud de simplificación del documento; los términos se explican en el propio texto. |
| La restricción de la **pestaña de flujo** al ticket principal se documenta como comportamiento vigente que se conserva, en ambos modos. | El sistema ya solo la presenta en el ticket principal. Se elimina el CA que decía que en tickets escalonados el subticket la presenta. |
| El **emparejamiento por Orden** se reclasifica como código sin efecto. | El resultado no se usa; no bloquea el cambio. |
| Se documenta que la verificación de atención de la etapa asignada no surte efecto hoy, y el candado de cierre la sustituye en bloques. | Hallazgo en el código. |
| Se agregan CA faltantes: cambio a bloques con etapas sin bloque, filtro del catálogo, dos principales, flujo bien armado, atención NA, parámetro de activación ignorado, bloques agotados, ticket sano. | Había casos de prueba sin criterio de aceptación de origen. |
| Los **casos de prueba** pasan a vivir dentro de cada RF, con numeración CP-x.y.z y tabla de cobertura. | Formato del estándar de análisis. |
| La cancelación del ticket principal se declara fuera de alcance y como pregunta abierta. | Decisión pendiente del negocio. |
