> Detalla en esta sección los prompts principales utilizados durante la creación del proyecto, que justifiquen el uso de asistentes de código en todas las fases del ciclo de vida del desarrollo. Esperamos un máximo de 3 por sección, principalmente los de creación inicial o  los de corrección o adición de funcionalidades que consideres más relevantes.
Puedes añadir adicionalmente la conversación completa como link o archivo adjunto si así lo consideras

**Conversaciones completas:**
- Idea y prototipo, en Claude Desktop: [docs/conversacion-previa.md](docs/conversacion-previa.md).
- Definición de producto y PRD, en Claude Code: resumen con prompts literales en
  [docs/bitacora.md](docs/bitacora.md) (sesión 0).
- Desarrollo, sesión a sesión: [docs/bitacora.md](docs/bitacora.md) recoge cada prompt literal con lo que hizo el agente
  y su impacto, y [docs/sesiones/](docs/sesiones/) guarda la conversación completa de cada sesión.

Los prompts de la definición del producto citan la respuesta de Claude literalmente. Los del desarrollo resumen lo que hizo
Claude Code a partir de la bitácora, porque en una sesión de agente la respuesta es trabajo (archivos, tests, commits) y no
un texto. Muchos prompts del desarrollo son cortos (`/opsx:propose …`, `/opsx:apply`) porque el contexto lo dan el PRD,
`CLAUDE.md` y los artefactos de OpenSpec que el agente lee antes de actuar.

## Índice

1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

---

## 1. Descripción general del producto

**Prompt 1: El problema de partida**
*Contexto: primera conversación, en Claude Desktop. Buscaba una herramienta existente antes de plantear
un producto propio.*
```
Busco una app o webapp para dibujar diagramas de manera ágil, creo que con un lápiz en una tablet se
agilizaría bastante. Me gusta la app Samsung Notes porque convierte formas: si dibujo algo parecido a
una flecha la convierte en una flecha, pero le veo 2 problemas:
1. No sé qué formas acepta, me gustaría seleccionar un tipo de diagrama con unas formas predefinidas y
que sólo convierta a estas formas.
2. A veces no conectan bien unas con otras, no siguen las reglas de un diagrama UML, por ejemplo. En
cambio la webapp draw.io sí puedo elegir el tipo de diagrama pero está hecha para arrastrar las formas,
no para dibujarlas con un lápiz.

¿Hay alguna app que combine ambos enfoques? ¿Crees que esto agilizaría la creación de diagramas y
esquemas o se te ocurre alguna otra manera?
```

**Respuesta clave de Claude:**
> "Sí existe ese punto intermedio, aunque con matices."

Comparó Lekh, DrawExpress, Grapholite y Miro, y propuso los diagramas como texto (Mermaid) como
alternativa. En el siguiente prompt se analizaron las apps que convierten fotos de bocetos a Mermaid:
ninguna convierte mientras se dibuja.

**Impacto en el proyecto:**
Los dos problemas del prompt se convirtieron en los dos principios de diseño del producto: el tipo de
diagrama restringe las formas que se reconocen, y los conectores enlazan nodos de verdad.

**Prompt 2: PRD de visión**
*Contexto: ya con el prototipo en el repositorio, en Claude Code. Primer paso para pasar del prototipo
a un producto.*
```
Como product manager crea un PRD basado en este prototipo.
El objetivo es extender la funcionalidad a todos los tipos de diagramas soportados por mermaid
```

**Respuesta clave de Claude Code:**
> "No todos los tipos de Mermaid son grafos de nodos y aristas como los que ya reconoce el prototipo.
> Por eso el PRD reparte los 22 tipos en tres formas de dibujar."

Leyó el código del prototipo y clasificó los 22 tipos en grafo libre, lienzo con plantilla y datos
dibujados, con el encaje de cada tipo, los gestos por tipo, los requisitos y un plan en seis fases.

**Impacto en el proyecto:**
Fijó la visión a largo plazo y el vocabulario del proyecto (familias de tipos, contrato común por tipo)
del que sale el MVP.

**Prompt 3: PRD del MVP con preguntas del Product Owner**
*Contexto: acotar la visión a un MVP que cupiera en el presupuesto del curso.*
```
Crea otro PRD para un MVP que se pueda crear en 30 horas. Como product owner, pregúntame qué más
necesitas saber para definir el proyecto.
```

**Respuesta clave de Claude Code:**
> "Si sumo todo lo que has marcado, salen unas 42 horas, así que no cabe en 30."

Hizo dos rondas de preguntas (propósito, tipos, equipo, funciones imprescindibles, evaluación,
calendario) y, con las respuestas, detectó que el alcance no cabía y propuso recortes antes de escribir
el PRD.

**Impacto en el proyecto:**
Convirtió la visión en un alcance con horas por bloque, plan de sesiones, criterios de terminado y un
punto de control con recortes decididos de antemano. Ese PRD es la base de la planificación actual
([docs/PRD-MVP.md](docs/PRD-MVP.md)).

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**

**Prompt 1: Reconocimiento local en tiempo real**
*Contexto: conversación en Claude Desktop, después de ver que las apps existentes convierten fotos de
bocetos, no trazos en vivo.*
```
¿Y si en vez de subir una imagen quiero que vaya convirtiendo conforme dibujo con el lápiz en una tablet?
```

**Respuesta clave de Claude:**
> "Cambia bastante la arquitectura. Para tiempo real no conviene un LLM por trazo: sería lento (1–3 s
> por llamada), caro e inestable (cada llamada podría reinterpretar el diagrama entero). Lo adecuado es
> reconocimiento local y determinista."

Propuso captura con Pointer Events, reconocimiento geométrico por tipo de diagrama, un modelo de grafo
en lugar de dibujo y generación de Mermaid sin IA, recorriendo el grafo.

**Impacto en el proyecto:**
Es la decisión de arquitectura central. Pasó tal cual a los principios de diseño de `CLAUDE.md`, y la IA
quedó como función opcional.

**Prompt 2: Colaboración en tiempo real**
*Contexto: en la definición del producto ya se había pasado de guardar los diagramas en el navegador a una app con
backend y base de datos («Creo que este proyecto encajaría mejor si fuera una app completa con backend y base de datos
en vez de almacenarlos en el navegador»), pero ese backend solo servía para guardar una tabla.*
```
La verdad es que crear un backend sólo para guardar una tabla me parece desaprovecharlo, ¿Cambiaría
mucho la arquitectura para hacer la app colaborativa de manera que varios usuarios pudieran estar
trabajando en el mismo diagrama?
```

**Respuesta clave de Claude Code:**
> "No cambia tanto como parece. La razón es que el prototipo ya trabaja con un modelo de grafo y no con
> un dibujo."

Propuso compartir operaciones sobre el grafo en lugar de trazos, con un servidor como autoridad que ordena las
operaciones y resuelve los conflictos con *last-writer-wins* por campo. En ese momento lo planteó en Spring Boot con
WebSocket y detectó el riesgo de que las implementaciones de JavaScript y de Java diverjan.

**Impacto en el proyecto:**
Redefinió el producto como pizarra colaborativa y fijó el modelo que sigue vigente: operaciones pequeñas, un orden
único decidido por el servidor y *last-writer-wins* por campo.

**Prompt 3: Todo el backend en Supabase**
*Contexto: sesión 5. El primer bloque (F1) había costado 5,25 h frente a 3 h previstas y el plan con Spring Boot (32 h)
ya no cabía en el presupuesto del curso.*
```
Viendo que hay un desvío de horas, ¿se ahorraría mucho haciendo todo el backend en supabase? haz un PRD alternativo
```

**Qué hizo Claude Code** (resumen de la [bitácora](docs/bitacora.md), sesión 5):
Escribió un PRD alternativo con PostgreSQL y RLS, la lógica de servidor en una función PL/pgSQL (`apply_op`) y Realtime
para repartir las operaciones, y comparó horas: 25,25 h frente a 35,25 h, con el aviso de que se pierde un backend en
Java que enseñar. Mantuvo el modelo de operaciones y el orden del servidor, pero quitó el servidor propio: PostgreSQL ordena y autoriza,
y Realtime reparte. Recomendó confirmar con el tutor que el cambio era aceptable.

**Impacto en el proyecto:**
Es la arquitectura que se construyó (PRD v0.7, adoptado en la sesión 6). Tuvo una consecuencia de diseño importante:
`apply(op)` solo existe en JavaScript y el servidor no interpreta el grafo, con lo que desaparece el riesgo de dos
implementaciones que diverjan. El diseño con Spring Boot quedó como mejora futura en `docs/PRD-backend-java.md`.

### **2.2. Descripción de componentes principales:**

**Prompt 1: Prototipo funcional**
*Contexto: conversación en Claude Desktop, con la arquitectura de reconocimiento local ya decidida.*
```
¿Crees que podrías crear un prototipo funcional aquí o mejor iniciar un proyecto en Claude Code con commits?
```

**Respuesta clave de Claude:**
> "Las dos cosas, en ese orden: primero un prototipo aquí como página web (se abre en la tablet y se
> prueba con el S Pen) y, cuando el proyecto crezca, migrarlo a un repositorio con git en Claude Code."

Creó el prototipo con sus componentes principales: la definición de tipos de diagrama (`KINDS`), el
reconocedor (`recognize()`), la generación de Mermaid (`mermaidCode()`), el render en canvas y la entrada
con Pointer Events.

**Impacto en el proyecto:**
Validó la idea en la tablet antes de invertir en estructura. Sus componentes son los que se separan en
módulos en el primer bloque del MVP.

**Prompt 2: ¿Automerge en vez de last-writer-wins?**
*Contexto: sesión 1bis, antes de escribir código de colaboración, configurando OpenSpec. El agente había puesto en
`openspec/config.yaml` «Servidor autoritativo, last-writer-wins por campo, una sola instancia» y, a petición del PO, había
explicado el punto 2: los conflictos se resuelven por campo y no por nodo. Entonces el backend previsto era Java.*
```
respecto al punto 2 he visto que la libreria automerge tiene una implementación en Java ¿sería un cambio muy profundo usar automerge en vez de last-writer-wins? no toques nada, sólo respondeme por chat
```

**Qué hizo Claude Code:**
Respondió que sí sería un cambio profundo: tocaba cinco bloques del PRD, el modelo de datos y el protocolo. Para campos
discretos como los de un nodo, Automerge también resuelve por «gana el último»; solo gana en la edición de texto letra a
letra y sin conexión, dos cosas fuera de alcance. A cambio se perdían la validación en el servidor y el deshacer, podía
quedar una arista colgando, exigía WASM en un frontend sin build y el binding de Java era poco maduro. Recomendó mantener
last-writer-wins.

**Impacto en el proyecto:**
Fijó el diseño de los dos componentes de la colaboración, sin librerías de CRDT: el servidor ordena y valida cada
operación (`apply_op` y `apply_ops`) y el cliente (`collab.js`) aplica el registro en ese orden con la misma función
`apply` de `ops.js`.

**Prompt 3: Agrupar las ráfagas en la cola del cliente**
*Contexto: sesión 9, explorando F4 (la colaboración). Al leer `apply_op` el agente había visto que `clear()` envía N
`removeNode` en serie y que, con un solo envío a la vez, lo que se dibuja detrás de una ráfaga llega tarde. El PO acababa
de decidir adelantar el proyecto remoto de Supabase para medir la latencia:*
```
vale, volvemos a /opsx:explore adelantamos el proyecto supabase remoto para medir. Explícame lo de agrupar las ráfagas en F4
```

**Qué hizo Claude Code:**
Localizó las ráfagas en el código: vaciar el lienzo (N `removeNode`) y deshacerlo (N `addNode` y E `addEdge`). Explicó el
bloqueo en cabeza y comparó cuatro opciones. Descartó enviar varias llamadas a la vez, porque el servidor puede numerarlas
en otro orden y un `addEdge` quedaría antes de su `addNode`. Descartó también una operación compuesta, que cambiaba el
formato del registro ya probado en F2, F3 y S2. Recomendó una cola por gestos desde el principio y una llamada por gesto,
condicionada a lo que diera la medida, y el PO se quedó con esa opción.

**Impacto en el proyecto:**
Definió el componente `collab.js`: cada gesto se envía como un grupo, en orden y de uno en uno. La medida confirmó después
que hacía falta `apply_ops` (sección 4).

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

**Prompt 1: Paso a Claude Code**
*Contexto: final de la conversación en Claude Desktop, con el prototipo funcionando.*
```
Vale, ¿cómo paso esto a Claude Code?
```

**Respuesta clave de Claude:**
> Se preparó el proyecto como repositorio git con un primer commit, con `CLAUDE.md` como "contexto que
> Claude Code lee al empezar: idea, principios, estructura y hoja de ruta".

**Impacto en el proyecto:**
Creó la estructura inicial del repositorio (commit `5ea5e8a`) y el `CLAUDE.md`, que es el contexto del
que parten todas las sesiones de Claude Code.

**Prompt 2: Separar el prototipo en módulos, con una línea base**
*Contexto: sesión 2, F1. El prototipo era un único `app.js`; el change `modularizar-frontend` lo separaba en módulos ES.*
```
/opsx:apply
```

**Qué hizo Claude Code:**
Antes de mover nada guardó una línea base (la salida de la skill `run-trazo-mermaid` dibujando en el navegador) y en esa
primera tarea paró dos veces: la skill fallaba por un 404 de `/favicon.ico`, y la spec decía que al abrir se ven
«5 nodos · 5 conexiones» cuando el código no generaba nada al arrancar. Tras la decisión del PO, movió los archivos con
`git mv` y extrajo `geometry`, `recognizer`, `kinds/` y `model` sin DOM, y después `render`, `input` y `main`.

**Impacto en el proyecto:**
Fijó la estructura del frontend que sigue vigente: módulos puros que los tests importan desde Node y una sola dirección
de dependencias, con una red de seguridad (salida idéntica a la línea base) para el refactor.

**Prompt 3: Sin dependencias en el frontend**
*Contexto: sesión 12, D1, preparando el workflow que ejecuta los tests y publica `frontend/` en GitHub Pages.*
```
el proyecto no tiene dependencias, ¿verdad? todo se descarga desde CDN
```

**Qué hizo Claude Code:**
Lo comprobó en `package.json` y en `index.html`. `frontend/` no tiene dependencias propias: el navegador descarga
supabase-js y mermaid desde un CDN, con `integrity`, y las fuentes de Google. Las dependencias de la raíz (`supabase`,
`postgres`, `@supabase/supabase-js` y `openspec`) son solo para los tests del backend y las herramientas de desarrollo.

**Impacto en el proyecto:**
Dejó clara la división del repositorio: `frontend/` se sirve tal cual, sin build ni `npm install`, y la raíz con
`package.json` solo hace falta para el backend. El job de tests del frontend y la publicación no instalan nada. También
quedó dicho que sin acceso a los CDN la app no arranca.

### **2.4. Infraestructura y despliegue**

**Prompt 1: Dónde alojarlo**
*Contexto: sesión 12, D1. El frontend es estático y el backend ya estaba en el proyecto remoto de Supabase.*
```
vamos con D1, explora dónde alojarlo
```

**Qué hizo Claude Code:**
Leyó el PRD, el repositorio y `frontend/` (438 KB, sin build, rutas por hash). Comparó GitHub Pages con Actions,
Cloudflare Pages y Netlify, y recomendó GitHub Pages por tenerlo todo en el repositorio y los tests en el mismo workflow.
Comprobó en `colaboracion.js` que el enlace de invitación no se rompe bajo un subdirectorio.

**Impacto en el proyecto:**
La elección de alojamiento quedó razonada con alternativas, y llevó al workflow `pages.yml`: tests y publicación en cada
push a `develop`.

**Prompt 2: Un job de backend en el CI**
*Contexto: el change de despliegue solo ejecutaba los tests del frontend antes de publicar.*
```
¿tendria sentido añadir un job de backend ?
```

**Qué hizo Claude Code:**
Comprobó que era viable sin secretos (Docker en `ubuntu-latest`, `npm ci` con el lockfile y las claves leídas de
`supabase status`) y recomendó un workflow aparte, `ci.yml`, que corre en cada PR y no bloquea la publicación, con
`pull_request` y nunca `pull_request_target`. Después provocó un fallo a propósito en un test del backend para comprobar
que el CI lo detectaba.

**Impacto en el proyecto:**
Los 146 tests de RLS y funciones pasaron a ejecutarse solos en cada PR, con un Supabase completo en el runner.

### **2.5. Seguridad**

**Prompt 1: Una versión antigua de Mermaid**
*Contexto: sesión 2, F1. La vista previa segura (etiquetas escapadas y Mermaid con `securityLevel: 'strict'`) ya estaba
hecha, y el agente trabajaba con mermaid.js 10.9.1, la versión que cargaba el prototipo por CDN.*
```
¿en qué documento dice que se use la 10.9.1? ¿no es un poco antigua ya? ¿hay riesgos por usar una version antigua?
```

**Qué hizo Claude Code:**
Comprobó que ningún documento justificaba la 10.9.1: venía del prototipo. `npm audit` daba 10 avisos para esa versión, y
el más grave estaba en el DOMPurify que lleva dentro, del que depende el modo `strict`. La 10.9.8, la 11.17.2 y la 12.3.0
no tenían ningún aviso. Recomendó la 10.9.8 con SRI y dejar el salto de versión mayor para más adelante. Con el sí del
PO propuso el change `actualizar-mermaid`, calculó el hash SRI, lo contrastó y comprobó que el ejemplo se veía igual.

**Impacto en el proyecto:**
El PO detectó un riesgo de seguridad que el agente había dado por bueno. La app carga Mermaid 10.9.8 con `integrity`
(después también supabase-js 2.119.0), y el readme pide revisar la versión de mermaid.js.

**Prompt 2: Realtime, RLS y los `DELETE`**
*Contexto: sesión 7, S1. El agente había decidido por su cuenta publicar en Realtime solo las inserciones.*
```
exlpicame tu decision 2
```

**Qué hizo Claude Code:**
Antes de responder consultó la documentación de Supabase: los `DELETE` no pasan por la RLS ni se filtran por diagrama, así
que publicarlos filtraría metadatos de diagramas ajenos. Con el sí del PO lo dejó escrito como riesgo en el diseño.

**Impacto en el proyecto:**
Es la razón de que el modelo sea un registro que solo crece (`diagram_ops`, solo `INSERT` publicados) y no tablas de
nodos y aristas que se borran.

**Prompt 3: El token en la URL**
*Contexto: sesión 11, F5, durante la prueba de un invitado nuevo.*
```
He visto que el token aparece en la URL ¿esto es seguro?
```

**Qué hizo Claude Code:**
Distinguió dos tokens. La sesión que vuelve del correo de confirmación viaja en el fragmento (no llega a servidores ni al
`Referer`) pero queda en la barra, el historial y las capturas, y lo delicado es el `refresh_token`: propuso borrarla al
arrancar. El token de invitación es un secreto portador por diseño (siete días, reutilizable), acotado por el fragmento y
por `location.replace`.

**Impacto en el proyecto:**
Convirtió una duda del PO en un requisito: `main.js` borra la sesión de la dirección con `history.replaceState` al arrancar.

### **2.6. Tests**

**Prompt 1: ¿Seguro que Mermaid no admite `TD`?**
*Contexto: sesión 2, F1. Los diagramas de Estados se dibujaban mal hacia abajo. Al proponer el arreglo, el agente afirmó
que `direction TD` no es válido en `stateDiagram-v2` y propuso traducir `TD` a `TB` solo al generar el código de
Estados.*
```
¿estas seguro de que mermaid no admite direction TD? usa context7 si es necesario
```

**Qué hizo Claude Code:**
La documentación de Context7 no enumeraba los valores, así que buscó las reglas del lexer en el código de Mermaid. En la
10.9.1 solo existen `TB`, `BT`, `LR` y `RL`; en la 11.17.2 aparece `TD`, pero solo en la gramática de los diagramas de
flujo. Renderizó Estados con `TD` en las dos versiones y en ambas se dibujaban estados de más. Dejó la evidencia en el
`design.md` del change.

**Impacto en el proyecto:**
La decisión se apoya en la gramática de dos versiones y no en una sola prueba, y quedó fijada por un test:
`direccion.test.js` comprueba que Estados escribe `TB` donde el modelo guarda `TD`.

**Prompt 2: Ajustar el reconocedor con unos trazos y validarlo con otros**
*Contexto: sesión 6, F3. Con los 30 primeros trazos reales del S Pen el rectángulo acertaba 4 de 10. El agente ajustó el
reconocedor con ellos (9/10, 10/10 y 9/10) y, antes de dar el ajuste por bueno, pidió otra muestra:*

> «Los 30 trazos actuales ya no valen para comprobar el ajuste, porque los usé para elegir los parámetros. Necesito
> **otros 10 por forma, distintos de los anteriores** […] Mediré con ese archivo sin tocar el reconocedor. Si una forma baja
> del 90 %, no la reajusto: me detengo y decidimos.»

*El PO grabó los trazos en la tablet (modo `?grabar`) y respondió:*
```
ya tienes el archivo @frontend/test/fixtures/trazos/s-pen-validacion.json
```

**Qué hizo Claude Code:**
Midió los 30 trazos nuevos sin reajustar (rectángulo 10/10, rombo 10/10, elipse 8/10), se detuvo como había anunciado y el PO eligió reajustar con los 60 y grabar otros 30, que dieron
10/10, 10/10 y 9/10. El test pasó a exigir el 90 % por forma en cada archivo y en el conjunto, con un control negativo
de etiquetas intercambiadas.

**Impacto en el proyecto:**
Una medición honesta del reconocedor: ajuste y validación separados, sin bajar el umbral ni descartar muestras.

**Prompt 3: Medir la latencia donde hay red**
*Contexto: sesión 9. El PRD dejaba abierto si Postgres Changes era lo bastante rápido y si cada operación podía ir en
su propia llamada. El agente había recomendado medir antes de decidir, y el proyecto remoto de Supabase no se iba a
crear hasta el despliegue (D1), así que solo había el Supabase local.*
```
Me parece que no tiene mucho sentido medir latencia en local, va a ser siempre muy baja ¿qué opinas? ¿deberiamos adelantar el proyecto supabase remoto?
```

**Qué hizo Claude Code:**
Le dio la razón en parte (en local no hay red) y propuso adelantar solo la parte de D1 que crea el proyecto remoto
(crear, enlazar y subir las migraciones), con tres motivos: no añadía horas, destapaba antes las diferencias del Supabase
alojado y daba el dato antes de escribir `collab.js`. Ya en el change `medir-latencia`, escribió un script que mide cuánto tarda una operación en llegar de un miembro a otro, con sus cálculos probados sin
Supabase, y midió ocho veces contra el remoto. Descubrió que dando la suscripción por hecha con `SUBSCRIBED` se perdían
operaciones, y arregló el script para esperar el mensaje `system` de Postgres Changes.

**Impacto en el proyecto:**
Dos decisiones de arquitectura con datos reales: se quedó Postgres Changes (p95 de 538–579 ms) y F4 incorporó
`apply_ops`, porque 30 operaciones en serie tardaban 2,5 s. La espera al mensaje `system` pasó a ser un requisito del
cliente.

---

### 3. Modelo de Datos

**Prompt 1: Borrado lógico**
*Contexto: sesión 7, S1, explorando el esquema. El agente había presentado opciones para borrar diagramas.*
```
Si elijo la A el borrado sería definitivo ¿cierto? y si quisiera un borrado lógico, es decir, que no se elimine de la base de datos sino que se marque como borrado para poder recuperarlo de una "papelera"?
```

**Qué hizo Claude Code:**
Confirmó que el borrado era definitivo y explicó que el lógico (`deleted_at`) convierte borrar en un `UPDATE`, que una
política por fila no puede limitar por columna; eso obliga a que borrar sea una función. Propuso tres niveles
(definitivo, solo en la base de datos y papelera completa) y el PO eligió el segundo.

**Impacto en el proyecto:**
La columna `diagrams.deleted_at`, las funciones `delete_diagram` y `restore_diagram`, y la regla de que un diagrama
borrado solo lo ve su dueño. Decidirlo antes de tener datos evitó una migración.

**Prompt 2: ¿Dónde está el estado del diagrama?**
*Contexto: sesión 9.*
```
¿el estado actual de un diagrama se consigue aplicando todas sus operaciones? ¿no se guarda un su estado actual en ningun momento?
```

**Qué hizo Claude Code:**
Confirmó que el grafo no se guarda en ningún sitio: se reproduce el registro `diagram_ops`, y la ficha `diagrams` solo
guarda tipo, título y dirección. Explicó por qué (una sola implementación de `apply`, y los `DELETE` de tablas de nodos no
pasarían por la RLS de Realtime) y su coste: un tope de 5 000 operaciones por diagrama, del orden de 1 MB.

**Impacto en el proyecto:**
Dejó explícita la decisión central del modelo de datos, que la sección 3 del readme describe: el registro es la fuente de
verdad y no hay instantáneas.

---

### 4. Especificación de la API

**Prompt 1: El tipo de diagrama no debe cambiar**
*Contexto: sesión 8, S2, explorando las funciones de servidor. El PO acababa de comprobar que `create_diagram` escribía
el tipo y el título en `diagrams` sin dejar rastro en `diagram_ops`, que es la fuente de verdad, y el agente había
propuesto que `create_diagram` insertara un `setMeta` como primera operación. En ese momento `setMeta` podía cambiar
también el tipo de diagrama.*
```
No se si es correcto que setMeta pueda cambiar el tipo de diagrama ya dibujado. Ahora mismo estamos usando un subconjunto muy reducido de formas pero mas adelante, si incluimos más formas o más tipos de diagramas habrá formas incompatibles
```

**Qué hizo Claude Code:**
Leyó `flow.js`, `state.js` y los specs y le dio la razón: hoy el cambio solo reinterpreta tres formas compartidas, pero
con tipos nuevos dejaría formas sin sentido y, en colaboración, un editor cambiaría las reglas del lápiz de los demás.
Comparó cuatro opciones y recomendó fijar el tipo al crear, que además cierra el hueco de `create_diagram` y simplifica
`apply_op`. Con «Opción 1, tipo fijo al crear; el modo local se mantiene» del PO, preguntó qué haría entonces el
selector de tipo del modo local y señaló la trampa de «Deshacer» tras cambiar de tipo; el PO eligió «A, cambiar de tipo
es empezar un diagrama nuevo. En el aviso añadir 'esta acción no se puede deshacer'».

**Impacto en el proyecto:**
Cambió el contrato de la API: `create_diagram(p_kind)` recibe solo el tipo y lo fija, y un `setMeta` con `kind` se
rechaza con 422 `invalid_op` en el servidor (`validate_op`) y en el cliente (`ops.js`). Llevó el PRD a la v0.7.3 y al
change `tipo-fijo-y-etiquetas`.

**Prompt 2: El mismo tope en tres capas**
*Contexto: la misma exploración de la sesión 8. Cerrado el tipo fijo, el agente pasó al tope de 200 caracteres en las
etiquetas, que el PRD pedía al servidor pero ni `ops.js` ni la interfaz aplicaban: «Si lo dejamos así, el servidor
rechazaría algo que el cliente ya ha pintado». Propuso comprobarlo en la interfaz, en `ops.js` y en `apply_op`, y
preguntó: «¿Te parece bien el tope en las tres capas y este reparto en dos changes?». El PO preguntó:*
```
¿a qué te refieres con tope en 3 capas?
```

**Qué hizo Claude Code:**
Explicó el papel de cada comprobación del mismo límite. El `maxlength` del campo evita que el usuario normal vea un
error. `ops.js` rechaza la operación como `invalid` para que nada inválido se pinte ni se envíe, aunque llegue de un
fixture, de otro cliente o de un texto pegado. `apply_op` es la única barrera de verdad, porque un cliente manipulado
llama a la API directamente. Añadió que el servidor nunca es más estricto que el cliente y calculó que, con 200
caracteres, una operación honrada no llega al límite de 2 KB. Con el sí del PO creó el change `tipo-fijo-y-etiquetas`
para el frontend, que se aplicó antes que `funciones-servidor`.

**Impacto en el proyecto:**
Fijó la regla de validación de la API: el cliente y el servidor aplican los mismos topes (200 caracteres en etiquetas y
título, contados en UTF-16 como en JavaScript, y 2 KB por operación). Lo que el cliente acepta, el servidor no lo
rechaza: `fixtures-ops.test.js` envía al servidor las mismas fixtures que ejecuta el cliente.

**Prompt 3: Un gesto en una sola llamada**
*Contexto: sesión 10. La medida había dado 2,5 s para una ráfaga de 30 operaciones enviadas una a una. Al explorar F4, el
agente propuso partirlo en tres changes (`apply-ops`, `cola-colaborativa` y `colaboracion-en-la-app`) y cambiar el orden
que había recomendado el consejo:*

> «El consejo proponía aplazar `apply_ops` porque había poco tiempo. Con tus 6 h al día ya no hace falta, y además conviene
> hacerlo antes que `collab.js`. Si la cola se escribe primero con envío en serie, luego hay que reescribir su emisor para
> mandar un grupo por llamada. […] El primer change sería `apply-ops`. ¿Lo propongo ahora con `/opsx:propose`, o prefieres
> revisar antes el reparto o la decisión del transporte?»

*El PO aceptó el reparto y el orden:*
```
sí, propón apply-ops
```

**Qué hizo Claude Code:**
Leyó `model.js` y la migración de `apply_op`, creó el change y definió la firma: `apply_ops(p_diagram_id, p_ops jsonb) returns bigint[]` con
`[{op_id, op}]`, de 1 a 500 operaciones, reintento por operación y una función interna `write_ops` que comparten
`apply_op` y `apply_ops`.

**Impacto en el proyecto:**
Es el endpoint principal de la sección 4: 30 operaciones pasaron de 1 981 ms a 188 ms en el remoto.

---

### 5. Historias de Usuario

**Prompt 1: Faltaba gestionar diagramas**
*Contexto: sesión 5, revisando el readme y el PRD.*
```
Viendo el readme y el PRD me parece que no cubre crear, abrir ni borrar diagramas, al menos en el frontend
```

**Qué hizo Claude Code:**
Comprobó que el backend sí lo cubría pero ningún bloque del frontend lo usaba, y listó cinco huecos: crear, abrir (sin
ruta no funcionaba recargar), borrar (qué ve quien lo tiene abierto), renombrar (`setMeta` no admitía `title`) y qué
hace la app sin sesión. Propuso 1 h más en F5, y el PO pidió compensarla con un recorte.

**Impacto en el proyecto:**
Un hueco de producto que habría aparecido en la demo. La tercera historia pasó a ser **HU-03 · Gestionar mis
diagramas**.

**Prompt 2: Un único editor**
*Contexto: sesión 9. Al PO le preocupaba el desorden con muchos editores y propuso turnos de edición (`notas/ideas.md`).*
```
Mira las ideas que te adjunto, creo que solventarian los problemas de latencia pero creo que cambian bastante la aplicación, incluyendo decisiones ya tomadas. Dime qué costo tendría implementarlas
```

**Qué hizo Claude Code:**
Respondió que los turnos no arreglan la latencia (con un solo editor el reparto tarda igual), que chocan con los
criterios de HU-01 y que necesitarían Presence, fuera del MVP. Estimó cada variante (de 2 a 6 h más reescribir PRD y
specs) y propuso una alternativa casi gratis: que el dueño cambie el rol de un miembro.

**Impacto en el proyecto:**
Evitó reabrir la edición simultánea ya probada y llevó a que HU-02 incluyera los roles; cambiar el rol después
(`set_member_role`) acabó recortado por presupuesto en la sesión 11.

---

### 6. Tickets de Trabajo

**Prompt 1: ¿Hace falta recortar?**
*Contexto: sesión 11, F5. Con la fecha de entrega cerca, el PO pidió al consejo de asesores (skill `llm-council`) que
cuestionara la premisa del recorte.*
```
/llm-council ¿consideras realmente necesario recortar F5?
```

**Qué hizo Claude Code:**
Repitió el análisis con la cuenta delante: sin recortar, todo cabía por 0,75 h. Los asesores coincidieron en que ese
margen era ficticio por los desvíos anteriores y porque la suma no incluía bitácora, PR ni entrega. El veredicto fue no
decidir el recorte, sino el orden y un punto de corte: primero lo imprescindible, renombrar y borrar si quedaba tiempo,
`set_member_role` el último, con un tope duro de 2,5 h.

**Impacto en el proyecto:**
El orden y el tope se convirtieron en el diseño y las tareas del change `gestion-diagramas-minima`.

**Prompt 2: Convertir el orden y el tope en un ticket**
*Contexto: el veredicto del consejo (respuesta al prompt 1) no decidía qué recortar, sino en qué orden hacerlo y dónde
parar:*

> | Orden | Pieza | Nota |
> |---|---|---|
> | 0 | Subir la PR y probar el invitado nuevo en remoto (≈30 min) | Es el riesgo real |
> | 1 | «Nuevo», lista y copiar enlace | Núcleo |
> | 2 | Renombrar y borrar | Solo botones |
> | 3 | `set_member_role` y su UI | Solo si queda tiempo |
>
> «Tope duro para F5: 2,5 h. Lo que falte a ese punto se anota como mejora futura.»

*El PO lo adoptó tal cual como base del change:*
```
/opsx:propose con este orden y este tope
```

**Qué hizo Claude Code:**
Leyó el código de la app compartida, las migraciones de invitaciones, las políticas RLS y las specs, y descubrió que **no
existía ninguna ruta que aceptara invitaciones**: sin `#/i/<token>`, el enlace copiado no habría llevado a ningún sitio.
Creó el change `gestion-diagramas-minima` con una capability nueva, nueve decisiones de diseño y tareas con horas, con un
grupo previo fuera del tope y una tarea de decisión de corte a mitad de trabajo.

**Impacto en el proyecto:**
El ticket cerró un hueco que el PRD no veía (la ruta de aceptación) y dejó el tope escrito. Es el formato de todos los
tickets del proyecto: un change de OpenSpec que se propone, se aplica y se archiva.

**Prompt 3: La decisión de corte**
*Contexto: el change incluía una tarea de decisión (la 5.1) para el punto 2 del orden. Al terminar el núcleo, el agente
se la devolvió al PO con el dato que le faltaba para decidir:*

> «**Tarea pendiente:** la 5.1 es tuya. Decides si entran renombrar y borrar. No tengo tus horas activas de F5; el núcleo
> estimado era de 2 h y el tope total es de 2,5 h. Si entran, antes añado su requisito con `/opsx:update`.»

*Tras subir la rama y abrir la PR #14, el PO respondió:*
```
Sí, la tarea 5.1 entra
```

**Qué hizo Claude Code:**
Antes de escribir código añadió los requisitos (seis escenarios de renombrar y cuatro de borrar), una decisión de diseño
y sus tareas. Lo implementó en TDD, y para comprobar que los tests detectan algo subió a propósito el límite del cliente
a 300 caracteres: fallaron el driver y los tests unitarios.

**Impacto en el proyecto:**
F5 terminó dentro del tope de 2,5 h, con todo salvo `set_member_role`, y el recorte quedó documentado en vez de
descubrirse en la demo.

---

### 7. Pull Requests

**Prompt 1: Una PR por bloque**
*Contexto: sesión 3. El agente venía abriendo una rama y una PR por cada change de OpenSpec.*
```
¿donde pone "una change, una rama, una PR"? creo que sería mejor una PR por cada bloque del PRD
```

**Qué hizo Claude Code:**
Buscó en el repositorio y vio que no era una regla: la había generalizado él mismo en la bitácora a partir de un prompt
puntual. El readme ya decía «cada bloque de trabajo en una rama».

**Impacto en el proyecto:**
El PO corrigió una norma inventada por el agente. Desde entonces, cada bloque del PRD va en una rama y una PR contra
`develop`, con sus changes uno tras otro (está en `CLAUDE.md`).

**Prompt 2: Abrir la PR y probar el CI en ella**
*Contexto: sesión 12, D1. Esta sesión iba sobre implementar el despliegue y la CI. El agente hizo todas las tareas que no publicaban nada (6 de 20 tareas) y se paró con tres preguntas:*

> «1. **¿Subo `feat/d1-despliegue` y abro la PR contra `develop`?** […] Al abrir la PR, `ci.yml` se ejecuta solo y cubre la
> 1b.3 y la comprobación de la 1.2.
> 2. **Docker:** ¿lo arrancas para que haga la 1b.2 en local, o lo pruebo directamente en la PR? Recomiendo la PR […]
> 3. **Antes de fusionar, tus dos pasos de GitHub (3.2):** Settings → Pages → Source «GitHub Actions», y Settings →
> Environments → `github-pages`, permitir la rama `develop`.»

*El PO respondió a las tres por orden:*
```
1 Sí, sube la rama y abre la PR. 2 prueba directamente en la PR. 3 Hecho ¿puedes comprobarlo?
```

**Qué hizo Claude Code:**
Comprobó con `gh api` la configuración de Pages, subió la rama y abrió la PR #15. El job `backend` del CI aplicó las seis
migraciones y pasó los 146 tests; después provocó un fallo a propósito, vio el job en rojo y lo revirtió.

**Impacto en el proyecto:**
La PR #15 demostró en el CI real, y no solo en la spec, que un test del backend que falla se ve en la PR.

**Prompt 3: Archivar antes de la PR**
*Contexto: sesión 13, S3. El agente había dejado escrito en las tareas que el change se archivaría después de fusionar la
PR, y el PO preguntó por qué («¿por qué propones opsx archive despues de fusionar?»). El agente reconoció que lo había
copiado por inercia del caso de la PR #17 y que contradecía la convención de `CLAUDE.md` (cada change se archiva en su
rama antes de proponer el siguiente), así que recomendó archivar antes de abrir la PR. El PO explicó el porqué de aquel
caso y pidió seguir la convención:*
```
En ese caso hubo que hacer una PR antes para probar la CI implementada. Ahora /opsx:archive y luego push y PR
```

**Qué hizo Claude Code:**
Archivó el change (avisó de una tarea sin marcar y de que el delta añadía un solo requisito), sincronizó la spec principal,
subió la rama y abrió la PR #18 contra `develop`.

**Impacto en el proyecto:**
Fijó el orden habitual: change aplicado y archivado, después la PR, para que lo que llega a `develop` incluya las specs
al día.
