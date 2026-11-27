## Índice

0. [Ficha del proyecto](#0-ficha-del-proyecto)
1. [Descripción general del producto](#1-descripción-general-del-producto)
2. [Arquitectura del sistema](#2-arquitectura-del-sistema)
3. [Modelo de datos](#3-modelo-de-datos)
4. [Especificación de la API](#4-especificación-de-la-api)
5. [Historias de usuario](#5-historias-de-usuario)
6. [Tickets de trabajo](#6-tickets-de-trabajo)
7. [Pull requests](#7-pull-requests)

**Estado del proyecto (27 nov 2026):** el MVP de [docs/PRD-MVP.md](docs/PRD-MVP.md) (v0.7) está implementado y
publicado en **https://sanchico.github.io/AI4Devs-finalproject-abs/**. El frontend es una app estática en módulos ES
sin build, y el backend es Supabase (PostgreSQL con RLS, funciones de servidor y Realtime), sin servidor propio. Los
recortes decididos durante el desarrollo se indican en cada sección. La historia completa, sesión a sesión y con los
prompts literales, está en [docs/bitacora.md](docs/bitacora.md).

![La app desplegada: lienzo con un diagrama de flujo a la izquierda y vista previa Mermaid a la derecha](docs/img/app-desplegada.png)

---

## 0. Ficha del proyecto

### **0.1. Tu nombre completo:**

Alvaro Bernal Sancho

### **0.2. Nombre del proyecto:**

**pen2mermaid**: dibuja a mano, colabora y obtén Mermaid.

El proyecto empezó como "Trazo a Mermaid". El nombre nuevo describe lo que hace la app ("de lápiz a
Mermaid") y deja claro que produce código Mermaid sin presentarse como un producto oficial de Mermaid ni
de Mermaid Chart.

### **0.3. Descripción breve del proyecto:**

Pizarra colaborativa para dibujar diagramas con lápiz en una tablet que los convierte en tiempo real
en código [Mermaid](https://mermaid.js.org/). Cada trazo se reconoce en el propio dispositivo como una
forma del tipo de diagrama elegido (flujo o estados UML) o como un conector entre formas. Varios
usuarios pueden dibujar a la vez en el mismo diagrama y todos ven el mismo resultado y el mismo código.

### **0.4. URL del proyecto:**

> Puede ser pública o privada, en cuyo caso deberás compartir los accesos de manera segura. Puedes enviarlos a [alvaro@lidr.co](mailto:alvaro@lidr.co) usando algún servicio como [onetimesecret](https://onetimesecret.com/).

**https://sanchico.github.io/AI4Devs-finalproject-abs/** (GitHub Pages, pública).

- **Sin cuenta:** al abrirla aparece un diagrama de ejemplo para un solo usuario, sin red. Se puede dibujar, editar y
  copiar el Mermaid.
- **Con cuenta:** «Mis diagramas» pide correo y contraseña. «Crear cuenta» envía un correo de confirmación; tras
  confirmarlo se entra con la contraseña elegida. Desde la lista se crean diagramas («Nuevo») y se comparten
  («Compartir» copia un enlace de invitación como editor).
- **Probar la colaboración:** con dos cuentas, el dueño pulsa «Compartir» y la segunda abre el enlace en otro navegador
  o dispositivo (por ejemplo, una tablet con lápiz). Los dos ven los trazos del otro en menos de un segundo.

### 0.5. URL o archivo comprimido del repositorio

> Puedes tenerlo alojado en público o en privado, en cuyo caso deberás compartir los accesos de manera segura. Puedes enviarlos a [alvaro@lidr.co](mailto:alvaro@lidr.co) usando algún servicio como [onetimesecret](https://onetimesecret.com/). También puedes compartir por correo un archivo zip con el contenido

https://github.com/sanchico/AI4Devs-finalproject-abs

---

## 1. Descripción general del producto

> Describe en detalle los siguientes aspectos del producto:

### **1.1. Objetivo:**

> Propósito del producto. Qué valor aporta, qué soluciona, y para quién.

**Problema.** Dibujar diagramas con lápiz es la forma más rápida de pensar un sistema o un proceso, pero
las herramientas actuales obligan a elegir:

- Las apps de notas que convierten formas, como Samsung Notes, no dejan elegir qué formas reconocen ni
  entienden las reglas de un diagrama: una flecha no queda realmente unida a las cajas que conecta.
- Los editores de diagramas, como draw.io, sí conocen la notación, pero están pensados para arrastrar
  formas con el ratón, no para dibujar.
- Las herramientas que convierten fotos de bocetos a Mermaid (SketchFlow, ImageToEditable, Image to
  Mermaid) trabajan sobre un dibujo terminado y con IA: el resultado llega después, puede interpretar
  mal el boceto y no se corrige mientras se dibuja.

**Solución.** pen2mermaid reconoce cada trazo en el momento en que se levanta el lápiz y lo
incorpora a un grafo de nodos y conexiones. El tipo de diagrama elegido limita las formas posibles, de
modo que el reconocimiento es predecible. El código Mermaid se genera recorriendo el grafo, sin IA, y se
actualiza con cada trazo.

**Valor:**
- Un diagrama dibujado a mano queda convertido en texto versionable, que se puede pegar en GitHub,
  GitLab, Notion, Obsidian o en la documentación de un proyecto.
- El reconocimiento es local: instantáneo y gratuito. El diagrama de ejemplo, de un solo usuario, funciona sin
  conexión; los diagramas compartidos necesitan red.
- Varias personas pueden construir el diagrama juntas, cada una desde su tablet, en una reunión, una
  clase o una sesión de diseño.

**Para quién:** desarrolladores y arquitectos que diseñan en equipo, docentes que explican con diagramas,
y analistas o product managers que capturan procesos en talleres.

### **1.2. Características y funcionalidades principales:**

> Enumera y describe las características y funcionalidades específicas que tiene el producto para satisfacer las necesidades identificadas.

| Funcionalidad | Descripción | Estado |
|---|---|---|
| Dibujo con lápiz | El lápiz dibuja y el dedo mueve nodos; con ratón, un botón elige si dibuja o mueve | Hecho |
| Tipo de diagrama | Flujo (proceso, decisión, inicio/fin) o estados UML (estado, elección, inicio/fin `[*]`). El tipo limita las formas que se reconocen y se fija al crear el diagrama | Hecho |
| Reconocimiento de formas | Un trazo cerrado se clasifica como rectángulo, rombo o elipse con dos métricas geométricas, en el dispositivo. Con trazos reales del S Pen acierta al menos el 90 % por forma | Hecho |
| Conectores | Un trazo abierto que empieza en una forma y acaba en otra crea una arista dirigida | Hecho |
| Etiquetas | Un toque sobre un nodo o un conector permite editar su texto (hasta 200 caracteres) o borrarlo | Hecho |
| Código Mermaid en vivo | Panel con la vista previa renderizada, el código y un botón para copiarlo | Hecho |
| Cuentas de usuario | Registro con confirmación por correo e inicio de sesión con correo y contraseña (Supabase Auth). Sin cuenta se usa el diagrama de ejemplo, sin guardar | Hecho |
| Mis diagramas | Lista de los diagramas propios y compartidos, del más reciente al más antiguo; crear (eligiendo el tipo), abrir, renombrar y borrar (solo el dueño). Cada diagrama tiene su ruta (`#/d/<id>`), así que recargar vuelve a él | Hecho. La lista no muestra el rol ni hay botón para restaurar un borrado |
| Colaboración en tiempo real | Varios usuarios dibujan a la vez en el mismo diagrama y ven los cambios de los demás en menos de un segundo (p95 medido contra el proyecto remoto: 538–579 ms) | Hecho |
| Invitaciones | El dueño copia un enlace (válido 7 días, reutilizable) que añade a quien lo abre como editor | Hecho solo como editor. El servidor admite invitar como lector, pero la interfaz no lo ofrece |
| Roles | Dueño, editor y lector. El lector ve el diagrama en solo lectura y el servidor rechaza sus cambios | Hecho. Cambiar el rol de un miembro (`set_member_role`) se recortó |
| Deshacer por usuario | Cada persona deshace solo sus propios cambios | Hecho |
| Persistencia | Lo confirmado se guarda en el servidor: al volver otro día el diagrama está intacto. Si se corta la conexión, la app pasa a solo lectura con el aviso «Sin conexión: recarga la página» | Hecho |
| Presencia | Se ve quién está conectado al diagrama | v2 |
| Recuperación tras cortes | Al volver la conexión, el cliente reconecta solo y recibe los cambios que se ha perdido | v2 |

Queda para después del MVP (ver [docs/PRD-MVP.md](docs/PRD-MVP.md)): presencia y recuperación tras
cortes (segunda versión), cambiar el rol de un miembro y restaurar diagramas desde la interfaz, nuevos tipos de diagrama
(clases UML, entidad-relación, secuencia y el resto de tipos de Mermaid), pan y zoom, escritura a mano para las etiquetas
e importación de código Mermaid.

### **1.3. Diseño y experiencia de usuario:**

> Proporciona imágenes y/o videotutorial mostrando la experiencia del usuario desde que aterriza en la aplicación, pasando por todas las funcionalidades principales.

*Pendiente:* las capturas se generarán al final del desarrollo (sesión 12) con la skill
`run-trazo-mermaid`. Recorrido previsto:

1. Pantalla inicial con un diagrama de ejemplo: lienzo a la izquierda y vista previa y código Mermaid
   a la derecha.
2. Dibujar un rectángulo, un rombo y una elipse, y ver cómo se convierten en nodos.
3. Conectar dos formas con un trazo y editar la etiqueta de un nodo y de un conector.
4. Iniciar sesión y abrir "Mis diagramas".
5. Invitar a otro usuario y ver a los dos dibujando en el mismo diagrama desde dos dispositivos.
6. Copiar el código Mermaid generado.

### **1.4. Instrucciones de instalación:**
> Documenta de manera precisa las instrucciones para instalar y poner en marcha el proyecto en local (librerías, backend, frontend, servidor, base de datos, migraciones y semillas de datos, etc.)

Requisitos: Node 22 o superior. Para el backend local, además, Docker en marcha.

**Frontend.** No tiene dependencias ni build: basta con servir la carpeta `frontend/` con cualquier servidor HTTP
estático.

```bash
npx -y http-server -p 8000 -s -c-1 frontend
```

Abrir `http://localhost:8000`. Para probar en la tablet, abrir `http://<ip-del-pc>:8000` desde la misma
red. La app usa módulos ES, que el navegador no carga desde `file://`: abrir `index.html` con doble
clic no funciona, hay que servirla por HTTP.

Tests del frontend (Node 22 o superior, sin instalar nada):

```bash
node --test "frontend/**/*.test.js"
```

**Backend local (Supabase).** Las migraciones de `supabase/migrations/` crean el esquema, las políticas RLS y las
funciones de servidor. Desde la raíz del repositorio:

```bash
npm install              # supabase-js, postgres y la CLI de Supabase (solo para los tests y los scripts)
npx supabase start       # la primera vez descarga las imágenes de Docker
npm run test:backend     # node --test sobre supabase/tests
```

`npx supabase db reset` vuelve a aplicar las migraciones desde cero y `npx supabase stop` apaga el entorno. Los tests
apuntan solo al entorno local. No hay semillas: cada test prepara sus datos con `supabase/tests/helpers/datos.js`.

**A qué backend se conecta la app.** `frontend/config.js` lleva la URL y la clave pública del proyecto remoto (la clave
pública no es un secreto: la barrera es la RLS). Para usar el Supabase local, se cambian esos dos valores por los que
muestra `npx supabase status`.

**Proyecto remoto.** Se enlaza con `npx supabase login` y `npx supabase link --project-ref <ref>`, y las migraciones se
suben con `npx supabase db push`. La contraseña de la base de datos no se guarda en el repositorio. En Authentication →
URL Configuration, la «Site URL» y las redirecciones deben incluir la URL de la app (la publicada y
`http://localhost:8000/`) para que el enlace de confirmación del correo vuelva a ella.

**Probar con dos usuarios.**

1. Servir `frontend/` y abrir `http://localhost:8000` en dos navegadores (o uno normal y otro privado).
2. En cada uno, «Mis diagramas» → «Crear cuenta» con un correo distinto, y confirmar el correo.
3. Con el primero: «Nuevo», y después «Compartir», que copia el enlace de invitación.
4. Abrir ese enlace con el segundo: queda como editor y entra en el diagrama. Lo que dibuja cada uno aparece en el otro.

Para no crear cuentas, `npm run preparar:diagrama` crea un diagrama con los usuarios A y B de la medida de latencia, lo
comparte y escribe el enlace (necesita `supabase/.env.remoto`, que se crea a partir de `supabase/.env.ejemplo`;
`-- --rol viewer` lo comparte como lector). La misma configuración sirve para `npm run medir:latencia`, que mide cuánto
tarda una operación en llegar a otro miembro.

---

## 2. Arquitectura del Sistema

### **2.1. Diagrama de arquitectura:**
> Usa el formato que consideres más adecuado para representar los componentes principales de la aplicación y las tecnologías utilizadas. Explica si sigue algún patrón predefinido, justifica por qué se ha elegido esta arquitectura, y destaca los beneficios principales que aportan al proyecto y justifican su uso, así como sacrificios o déficits que implica.

```mermaid
flowchart LR
  subgraph Cliente["Navegador (tablet o PC), servido por GitHub Pages"]
    IN["Entrada<br/>Pointer Events"] --> REC["Reconocedor<br/>local"]
    REC --> MOD["Modelo y<br/>operaciones"]
    MOD --> CANVAS["Render<br/>canvas"]
    MOD --> GEN["Generador<br/>Mermaid"]
    GEN --> PREV["Vista previa<br/>mermaid.js"]
    MOD <--> COLLAB["Cola colaborativa<br/>collab.js"]
    COLLAB <--> SB["supabase-js"]
  end
  subgraph Supabase
    AUTH["Auth"]
    REST["PostgREST<br/>/rest/v1"]
    DB[("PostgreSQL<br/>RLS y funciones")]
    RT["Realtime<br/>Postgres Changes"]
  end
  SB -- "correo y contraseña" --> AUTH
  SB -- "apply_ops: un gesto por llamada" --> REST
  SB -- "carga del registro" --> REST
  REST --> DB
  DB -- "INSERT en diagram_ops" --> RT
  RT -- "operaciones numeradas, solo a miembros" --> SB
```

**Patrón:** cliente con la lógica de dominio en local y un **registro de operaciones ordenado por el servidor**. No hay
servidor propio: el backend es Supabase, y la lógica de servidor son funciones de PostgreSQL.

- El **cliente** hace todo lo que tiene que ser instantáneo: capturar el trazo, reconocerlo, convertirlo en una operación
  sobre el grafo (`addNode`, `updateEdge`, `setMeta`…), aplicarla y generar el Mermaid. Lo que se ve es siempre el
  registro confirmado más las operaciones propias aún pendientes, así que dibujar no espera a la red.
- **PostgreSQL ordena y autoriza.** Cada gesto viaja en una llamada a la función `apply_ops`, que comprueba el rol del
  usuario y la forma de cada operación, bloquea el diagrama, les da números de secuencia consecutivos y las guarda en
  `diagram_ops`. El servidor **no interpreta el grafo**: `apply(op)` solo existe en JavaScript (`frontend/ops.js`).
- **Realtime reparte.** Cada fila nueva de `diagram_ops` llega por Postgres Changes a los miembros del diagrama (la RLS
  filtra quién la recibe). Todos los clientes aplican el mismo registro en el mismo orden y llegan al mismo grafo.
- **Conflictos:** si dos usuarios cambian el mismo campo, gana el último en el orden del servidor (*last-writer-wins*
  por campo). Una operación sobre un elemento ya borrado se descarta igual en todos los clientes.
- **Auth** gestiona el registro, la confirmación por correo y las sesiones; PostgREST expone las funciones como
  `POST /rest/v1/rpc/<función>` y las lecturas de tablas, siempre bajo RLS.

**Por qué esta arquitectura:**
- **Reconocimiento local, sin IA por trazo.** Un modelo de lenguaje por trazo sería lento (segundos por llamada), caro e
  inestable, porque podría reinterpretar el diagrama entero cada vez. Un reconocedor geométrico acotado por el tipo de
  diagrama responde en milisegundos y siempre igual.
- **Modelo de grafo, no de dibujo.** Los conectores son aristas entre nodos. Por eso el Mermaid se genera recorriendo el
  grafo, y por eso colaborar consiste en compartir operaciones pequeñas y sin ambigüedad, no trazos ni imágenes.
- **Registro ordenado con *last-writer-wins* por campo** en lugar de CRDT o transformación operacional. El modelo es un
  grafo con campos discretos, no un texto largo editado a la vez: basta con que todos apliquen las mismas operaciones en
  el mismo orden.
- **Supabase en lugar de un servidor propio** (PRD v0.7). El plan inicial era un monolito en Spring Boot con WebSocket;
  dejó de caber en el presupuesto del curso cuando el primer bloque costó un 75 % más de lo previsto. Con Supabase, la
  autenticación, la base de datos, la API y el reparto en tiempo real ya existen, y el trabajo de backend se reduce al
  esquema, las políticas RLS y unas pocas funciones. El diseño con Spring Boot queda como posible mejora en
  [docs/PRD-backend-java.md](docs/PRD-backend-java.md).

**Beneficios:** respuesta inmediata al dibujar; mensajes de red de pocos bytes; una sola implementación de las reglas del
grafo (en JavaScript) y una sola de los permisos (en PostgreSQL); sin servidor que mantener ni desplegar; el frontend se
publica como archivos estáticos.

**Sacrificios y déficits:**
- **La RLS es la única barrera.** Un error en una política expondría diagramas ajenos. Se mitiga con tests de permisos
  contra un Supabase real (usuario ajeno, clave pública sin sesión, lector que intenta escribir) y con ninguna escritura
  directa en las tablas: solo funciones.
- **Lógica de servidor en PL/pgSQL**, más incómoda de probar que Java. Se prueba con `node --test` y supabase-js contra
  el Supabase local, también en CI.
- **Latencia de Realtime:** Postgres Changes revisa los cambios a intervalos, y más de la mitad de la latencia medida
  (p95 de 538–579 ms) es ese intervalo, no la red.
- **Sin reconexión automática ni instantáneas:** si se corta el canal, la app pasa a solo lectura y pide recargar; al
  abrir se carga el registro entero, por eso cada diagrama tiene un tope de 5 000 operaciones.
- **Si dos personas editan la misma etiqueta a la vez**, una de las dos ediciones se pierde.
- **Dependencia de un proveedor** (Supabase, plan gratuito) para la autenticación, la base de datos y el tiempo real.

### **2.2. Descripción de componentes principales:**

> Describe los componentes más importantes, incluyendo la tecnología utilizada

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Entrada | Pointer Events (`input.js`) | Distingue lápiz, dedo y ratón: el lápiz dibuja, el dedo mueve y un toque edita la etiqueta |
| Reconocedor | JavaScript, geometría (`recognizer.js`, `geometry.js`) | Clasifica un trazo cerrado entre las formas del tipo activo (área relativa a su caja y distancia media a las esquinas); un trazo abierto entre dos nodos es un conector |
| Tipos de diagrama y generador Mermaid | JavaScript (`kinds/`) | Formas permitidas y sintaxis de cada tipo (`flowchart`, `stateDiagram-v2`); `mermaidCode()` recorre el grafo y nombra los nodos `n1`, `n2`… por posición |
| Operaciones | JavaScript (`ops.js`) | Único sitio que interpreta el grafo: `apply(state, op)` aplica o rechaza con un motivo, `inverse()` calcula cómo deshacer, `newId()` da UUID v4 |
| Modelo | JavaScript (`model.js`) | Estado del diagrama y gestos del usuario; deshacer por usuario con una pila de inversas; ganchos para la colaboración (solo lectura, cambios remotos) |
| Render y vista previa | Canvas 2D, mermaid.js 10.9.8 (`render.js`) | Dibuja el grafo limpio y renderiza el código con `securityLevel: 'strict'` |
| Cola colaborativa | JavaScript (`collab.js`) | Diagrama confirmado más grupos pendientes; envía cada gesto en orden y de uno en uno; trata rechazos, reintentos con el mismo `op_id`, huecos en la secuencia y el modo solo lectura |
| Transporte | supabase-js 2.119.0 (`transporte-supabase.js`) | Suscribe al canal del diagrama, carga el registro de 1 000 en 1 000 y llama a `apply_ops` |
| App compartida y gestión | JavaScript con DOM (`colaboracion.js`, `lista.js`, `gestion-supabase.js`, `ruta.js`, `avisos.js`) | Rutas `#/d/<id>`, `#/lista` e `#/i/<token>`; inicio de sesión; lista de diagramas, crear, compartir, renombrar, borrar y aceptar invitaciones; textos de los avisos |
| Autenticación | Supabase Auth | Registro con confirmación por correo, inicio de sesión con contraseña y renovación del token |
| Base de datos | PostgreSQL 17 con RLS | Cuatro tablas (sección 3); lectura solo para los miembros de cada diagrama |
| Funciones de servidor | PL/pgSQL, `security definer` | `create_diagram`, `delete_diagram`, `restore_diagram`, `create_invite`, `accept_invite`, `apply_op` y `apply_ops`: las únicas vías de escritura |
| API | PostgREST (Supabase) | Expone las funciones como RPC y las lecturas de tablas, con el token de la sesión |
| Tiempo real | Supabase Realtime (Postgres Changes) | Reparte cada `INSERT` de `diagram_ops`, filtrado por diagrama y sometido a RLS |

> **Dependencias por CDN con integridad.** Los dos `<script>` de `frontend/index.html` (supabase-js 2.119.0 en su versión
> UMD y mermaid.js 10.9.8) fijan la versión exacta y llevan el hash `integrity` (SRI) con `crossorigin="anonymous"`, así
> que el navegador no ejecuta un archivo alterado. Al cambiar de versión hay que cambiar también el hash; el comentario
> junto a cada `<script>` explica cómo obtenerlo.

### **2.3. Descripción de alto nivel del proyecto y estructura de ficheros**

> Representa la estructura del proyecto y explica brevemente el propósito de las carpetas principales, así como si obedece a algún patrón o arquitectura específica.

```
AI4Devs-finalproject-abs/
├── frontend/                   App estática: módulos ES nativos, sin build; supabase-js y mermaid.js por CDN
│   ├── index.html              Página única (lienzo, vista previa, login y lista)
│   ├── styles.css              Estilos con tema claro y oscuro
│   ├── package.json            Solo declara "type": "module" para importar los módulos desde Node
│   ├── config.js               URL y clave pública del proyecto de Supabase
│   ├── geometry.js             Utilidades geométricas                                  (puro)
│   ├── recognizer.js           Clasificación de trazos                                 (puro)
│   ├── kinds/                  Un módulo por tipo de diagrama y mermaidCode()          (puro)
│   ├── ops.js                  Operaciones: apply, inverse, validación y UUID          (puro)
│   ├── model.js                Estado, gestos, deshacer y ganchos de colaboración      (puro)
│   ├── grabacion.js            Modo ?grabar: muestras de trazos por forma              (puro)
│   ├── collab.js               Cola colaborativa: confirmado + pendientes              (puro)
│   ├── transporte-supabase.js  Canal Realtime, carga del registro y apply_ops          (sin DOM)
│   ├── gestion-supabase.js     Listar, crear, invitar y aceptar invitaciones           (sin DOM)
│   ├── ruta.js                 Rutas del hash: #/d/<id>, #/lista, #/i/<token>          (puro)
│   ├── avisos.js               Textos de rechazos, modos y errores                     (puro)
│   ├── render.js               Canvas, vista previa Mermaid y leyenda
│   ├── input.js                Pointer Events, toque y editor de etiqueta
│   ├── lista.js                «Mis diagramas»: lista, Nuevo, Compartir, Renombrar y Borrar
│   ├── colaboracion.js         Sesión, apertura de un diagrama compartido e indicador de modo
│   ├── main.js                 Arranque y barra de herramientas
│   └── test/                   Tests con node --test, helpers (red y transporte simulados, Supabase falso)
│       └── fixtures/           Trazos grabados con el S Pen (trazos/) y secuencias de operaciones (ops/)
├── supabase/                   Backend (Supabase)
│   ├── config.toml             Configuración del entorno local
│   ├── migrations/             Esquema, RLS y funciones de servidor (6 migraciones SQL)
│   ├── tests/                  node --test y supabase-js contra el Supabase local; helpers/ con el entorno y Realtime
│   ├── scripts/                Medida de latencia y preparación de un diagrama de prueba
│   └── .env.ejemplo            Plantilla del entorno de los scripts (los .env reales están fuera de git)
├── .github/workflows/          pages.yml (publicación) y ci.yml (tests en cada PR)
├── .claude/                    Skills y comandos de Claude Code (OpenSpec, cerrar-sesion, run-trazo-mermaid)
├── openspec/                   Specs vigentes (specs/) y cambios con propuesta, diseño y tareas (changes/)
├── docs/                       PRD, bitácora de sesiones, conversaciones completas y capturas
├── package.json                Dependencias solo de los tests y scripts del backend (supabase-js, postgres, CLI)
├── CLAUDE.md                   Contexto del proyecto para Claude Code
├── prompts.md                  Prompts principales (entrega del curso)
└── readme.md                   Este documento
```

**Patrón:** el frontend separa el **dominio puro** del **DOM**. Los módulos marcados como puros (y los «sin DOM», que
reciben el cliente de Supabase inyectado) no tocan la página, así que los tests los importan directamente desde Node,
sin navegador ni build. Las dependencias van en un solo sentido:

```
geometry --> recognizer, kinds --> ops --> model --> collab
                                             |          |
                                             v          v
                                  render --> input    colaboracion (+ transporte-supabase, gestion-supabase, lista)
                                             \          /
                                              --> main <--
```

El backend no tiene código de aplicación: es **declarativo** (migraciones SQL con tablas, políticas y funciones) y se
prueba desde fuera, igual que lo usa la app, con supabase-js. Cada cambio de comportamiento pasa antes por un change de
OpenSpec (`openspec/changes/`), que al archivarse actualiza las specs vigentes (`openspec/specs/`).

### **2.4. Infraestructura y despliegue**

> Detalla la infraestructura del proyecto, incluyendo un diagrama en el formato que creas conveniente, y explica el proceso de despliegue que se sigue

```mermaid
flowchart LR
  DEV["Desarrollo local<br/>Claude Code + Supabase en Docker"] -- "git push / PR" --> GH["GitHub"]
  GH -- "PR y push a develop" --> CI["ci.yml<br/>tests frontend + backend"]
  GH -- "push a develop" --> PAGES["pages.yml<br/>tests frontend y publicación"]
  PAGES --> GHP["GitHub Pages<br/>frontend estático (HTTPS)"]
  DEV -- "supabase db push (manual)" --> SB["Supabase remoto<br/>Auth, PostgreSQL, PostgREST, Realtime"]
  USERS["Tablets y PC"] -- "HTTPS" --> GHP
  USERS -- "HTTPS / WSS (supabase-js)" --> SB
```

- **Frontend:** GitHub Pages, sin dominio propio. `pages.yml` se ejecuta en cada push a `develop` (o a mano): primero
  `node --test "frontend/**/*.test.js"` y, solo si pasa, publica `frontend/` sin `frontend/test/`. La app funciona bajo el
  subdirectorio `/AI4Devs-finalproject-abs/` porque no usa rutas absolutas. Al entregar, el disparador pasa a `main`.
- **Backend:** un proyecto de Supabase (región `eu-west-1`, plan gratuito). Las migraciones se aplican a mano con
  `npx supabase db push` desde un equipo enlazado; no hay despliegue automático del backend ni claves de administración en
  el repositorio.
- **Integración continua:** `ci.yml` ejecuta en cada PR contra `develop` y en cada push a `develop` dos jobs: los tests
  del frontend y los del backend, estos con un Supabase completo arrancado en el runner (`npx supabase start`, sin los
  servicios que los tests no usan). Es informativo: no bloquea la publicación.

**Proceso de despliegue:**
1. Cada bloque del plan se desarrolla en una rama propia y entra en `develop` por pull request, con el CI en verde.
2. Si el bloque trae migraciones, se suben al proyecto remoto con `npx supabase db push` antes de integrar el frontend que
   las usa.
3. Al integrarse en `develop`, `pages.yml` vuelve a pasar los tests del frontend y publica.
4. Pasos manuales, una sola vez: en GitHub, Pages con origen «GitHub Actions» y el entorno `github-pages` abierto a la
   rama que publica; en Supabase, la «Site URL» de Auth y las URL de redirección con la dirección de la app.

### **2.5. Seguridad**

> Enumera y describe las prácticas de seguridad principales que se han implementado en el proyecto, añadiendo ejemplos si procede

- **RLS en todas las tablas y lectura solo para miembros.** Las cuatro tablas tienen la seguridad de fila activada. El rol
  `anon` (la clave pública sin sesión) no tiene ningún permiso, y `authenticated` solo tiene `SELECT`, filtrado por
  políticas que usan `member_role(diagram_id)`: quien no es miembro recibe cero filas. Las invitaciones solo las lee el
  dueño, y un diagrama borrado solo lo ve su dueño.
  ```sql
  create policy diagram_ops_lectura on public.diagram_ops
    for select to authenticated using (public.member_role(diagram_id) is not null);
  ```
- **Ninguna escritura directa en las tablas.** Solo se escribe a través de funciones `security definer` con
  `search_path` vacío (todo va cualificado, así que nadie puede colar un objeto con el mismo nombre). Se pueden ejecutar
  solo como `authenticated`; las auxiliares (`raise_api_error`, `validate_op`, `write_ops`…) no tienen permiso de
  ejecución para nadie. Además, las tablas y funciones que se creen en el futuro nacen cerradas
  (`alter default privileges … revoke all`).
- **Permisos en cada operación, no solo al abrir.** `apply_op` y `apply_ops` comprueban el rol del usuario en cada
  llamada: un lector recibe 403, y si un dueño cambiara el rol de alguien, valdría desde su siguiente operación.
- **Errores que no revelan lo ajeno.** Un diagrama que no existe y uno del que no se es miembro responden igual (404
  `not_found`); una invitación desconocida y una caducada, también (404 `invite_invalid`). Cada rechazo es un `RAISE`
  con SQLSTATE `PT<estado>` y una clave estable (403 `forbidden`, 410 `diagram_deleted`, 422 `invalid_op`, 409
  `op_limit`), que PostgREST convierte en ese estado HTTP.
- **Realtime sometido a la misma RLS.** Solo se publica `diagram_ops` y solo sus `INSERT` (Realtime no aplicaría la RLS a
  los `DELETE`). El usuario ajeno con sesión se suscribe al canal y no recibe nada, y la clave pública sin sesión no puede
  ni suscribirse: Realtime rechaza el filtro porque `anon` no tiene `SELECT`. Lo comprueba `supabase/tests/realtime.test.js`.
- **Validación de entrada en el servidor**, con las mismas reglas que el cliente (`ops.js`): forma y tipo de cada
  operación, etiquetas y títulos de 200 caracteres como máximo (contados en UTF-16, como JavaScript), 2 KB por operación,
  de 1 a 500 operaciones por llamada y un tope de 5 000 operaciones por diagrama. Reenviar un `op_id` devuelve la
  secuencia ya guardada en lugar de duplicar la operación.
- **Prevención de XSS.** Con diagramas compartidos, una etiqueta como `<img src=x onerror=alert(1)>` llegaría al navegador
  de todos los miembros. La vista previa usa Mermaid con `securityLevel: 'strict'`, `<`, `>`, `&` y `|` se escriben como
  entidades de Mermaid (`escape.test.js`), y todo texto del usuario o del servidor se pinta con `textContent`, nunca con
  `innerHTML`.
- **Dependencias por CDN con integridad (SRI).** supabase-js y mermaid.js llevan versión fija y hash `integrity`: si el
  CDN sirviera otro archivo, el navegador no lo ejecutaría.
- **Invitaciones:** token aleatorio de 32 bytes (`gen_random_bytes`, 64 caracteres hexadecimales) con caducidad de 7 días.
  Solo el dueño de un diagrama no borrado puede crearlas, y aceptar no cambia el rol de quien ya es miembro.
- **Autenticación:** Supabase Auth con correo confirmado y contraseña. La app usa la clave pública (*publishable*), que
  está pensada para ir en el frontend; la clave de servicio y la contraseña de la base de datos nunca entran en el
  repositorio, y los `.env` de los scripts están en `.gitignore`. Ni los tests ni el script de medida usan la clave de
  servicio contra el remoto.

### **2.6. Tests**

> Describe brevemente algunos de los tests realizados

Dos conjuntos con el runner nativo de Node (`node --test`), sin frameworks: **323 tests del frontend**, que no instalan
nada, y **148 del backend** contra un Supabase local en Docker. Los dos se ejecutan en CI en cada pull request.

- **Reconocedor con trazos reales.** `reconocedor.test.js` carga los trazos grabados con el S Pen en la tablet (modo
  `?grabar`, fixtures JSON en `frontend/test/fixtures/trazos/`) y exige al menos un 90 % de acierto por forma y por tipo
  de diagrama, en cada archivo y en el conjunto. `abiertos.test.js` fija que una línea, una «L», una «U» y un arco siguen
  siendo conectores.
- **Generación de Mermaid.** `mermaid-tipos.test.js` y `baseline.test.js` fijan el código completo de un diagrama de Flujo
  y uno de Estados; `escape.test.js` y `direccion.test.js`, el escape de las etiquetas y la cabecera de dirección.
- **Operaciones compartidas por cliente y servidor.** Las secuencias de `frontend/test/fixtures/ops/*.json` (cada operación
  con su resultado y el diagrama final) las ejecuta `fixtures.test.js` en el cliente y `supabase/tests/fixtures-ops.test.js`
  contra el servidor: el servidor debe aceptar lo que el cliente acepta o descarta por el grafo, y rechazar lo que el
  cliente rechaza por su forma.
- **Convergencia.** `convergencia.test.js` simula un servidor que numera y varios clientes con operaciones pendientes, y
  `collab.test.js` prueba la cola real de `collab.js` con un transporte simulado: tres clientes con gestos aleatorios
  (semillas 1 a 50) acaban con el mismo grafo y el mismo Mermaid. También cubre los rechazos, los reintentos y los huecos.
- **Permisos (backend).** `lectura.test.js`, `escritura.test.js` e `invitaciones.test.js` comprueban que un usuario
  ajeno y la clave pública sin sesión no leen nada, que nadie escribe directamente en las tablas, que un lector no
  escribe y que una invitación caducada no se acepta. `realtime.test.js` suscribe a cuatro clientes al mismo canal y
  comprueba que solo el miembro recibe las operaciones; con la política de lectura abierta a propósito, el test falla.
- **Funciones de servidor.** `apply-op.test.js` y `apply-ops.test.js` cubren la numeración consecutiva con llamadas
  simultáneas, la idempotencia por `op_id`, el tope de 5 000 y el rechazo entero de un grupo con una operación no válida;
  `ciclo-de-vida.test.js` y `papelera.test.js`, la creación, el borrado lógico y la restauración.
- **En el navegador real.** La skill `run-trazo-mermaid` lleva tres drivers de Playwright: dibujar y comprobar el Mermaid
  (`driver.cjs`), la lista y las invitaciones (`driver-gestion.cjs`) y dos usuarios dibujando a la vez en el mismo
  diagrama (`driver-colaborativo.cjs`), también contra la URL pública. La aceptación final se hizo además a mano, con un
  ordenador y una tablet con S Pen.

---

## 3. Modelo de Datos

### **3.1. Diagrama del modelo de datos:**

> Recomendamos usar mermaid para el modelo de datos, y utilizar todos los parámetros que permite la sintaxis para dar el máximo detalle, por ejemplo las claves primarias y foráneas.

El esquema está en [supabase/migrations/20261117120000_tablas.sql](supabase/migrations/20261117120000_tablas.sql). El
grafo (nodos y aristas) **no tiene tablas propias**: es el resultado de aplicar en orden el registro `diagram_ops`, y solo
lo calcula el cliente.

```mermaid
erDiagram
  AUTH_USERS ||--o{ DIAGRAMS : "es dueño de"
  AUTH_USERS ||--o{ DIAGRAM_MEMBERS : "participa en"
  DIAGRAMS ||--|{ DIAGRAM_MEMBERS : "tiene"
  DIAGRAMS ||--o{ DIAGRAM_INVITES : "tiene"
  AUTH_USERS ||--o{ DIAGRAM_INVITES : "crea"
  DIAGRAMS ||--o{ DIAGRAM_OPS : "registra"
  AUTH_USERS |o--o{ DIAGRAM_OPS : "es autor de"

  AUTH_USERS {
    uuid id PK "gestionada por Supabase Auth"
    text email UK
  }
  DIAGRAMS {
    uuid id PK "gen_random_uuid()"
    uuid owner_id FK "NOT NULL"
    text title "NOT NULL, 1 a 200 caracteres, no solo blancos"
    text kind "NOT NULL, flow o state, fijo al crear"
    text direction "NOT NULL, TD o LR"
    bigint last_seq "NOT NULL, última secuencia del registro"
    timestamptz deleted_at "NULL si no está borrado"
    timestamptz created_at "NOT NULL"
    timestamptz updated_at "NOT NULL"
  }
  DIAGRAM_MEMBERS {
    uuid diagram_id PK, FK
    uuid user_id PK, FK
    text role "NOT NULL, owner, editor o viewer"
    text display_name "correo del usuario"
    timestamptz added_at "NOT NULL"
  }
  DIAGRAM_INVITES {
    text token PK "64 caracteres hexadecimales"
    uuid diagram_id FK "NOT NULL"
    text role "NOT NULL, editor o viewer"
    uuid created_by FK "NOT NULL"
    timestamptz expires_at "NOT NULL, 7 días"
  }
  DIAGRAM_OPS {
    uuid diagram_id PK, FK
    bigint seq PK "desde 1, consecutiva por diagrama"
    uuid user_id FK "NULL si el autor se dio de baja"
    uuid op_id UK "único por diagrama"
    jsonb op "NOT NULL, objeto de 2 KB como máximo"
    timestamptz created_at "NOT NULL"
  }
```

### **3.2. Descripción de entidades principales:**

> Recuerda incluir el máximo detalle de cada entidad, como el nombre y tipo de cada atributo, descripción breve si procede, claves primarias y foráneas, relaciones y tipo de relación, restricciones (unique, not null…), etc.

**`auth.users`** (gestionada por Supabase Auth; el proyecto solo la referencia).

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `uuid` | PK | Identificador del usuario; es el `sub` del token (`auth.uid()`) |
| `email` | `text` | UNIQUE | Correo de registro |

**`diagrams`**: la ficha de cada diagrama. No guarda el contenido: el grafo sale del registro `diagram_ops`.

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `id` | `uuid` | PK, `default gen_random_uuid()` | Identificador del diagrama; va en la ruta `#/d/<id>` |
| `owner_id` | `uuid` | FK → `auth.users(id)` ON DELETE CASCADE, NOT NULL | Dueño |
| `title` | `text` | NOT NULL, `default 'Diagrama sin título'`, CHECK 1–200 caracteres y no solo blancos | Título de la lista; lo copia el servidor del último `setMeta` con `title` |
| `kind` | `text` | NOT NULL, CHECK en (`flow`, `state`) | Tipo de diagrama; se fija en `create_diagram` y no cambia |
| `direction` | `text` | NOT NULL, `default 'TD'`, CHECK en (`TD`, `LR`) | Dirección del Mermaid; la copia el servidor del último `setMeta` con `dir` |
| `last_seq` | `bigint` | NOT NULL, `default 0`, ≥ 0 | Última secuencia asignada; la siguiente operación recibe `last_seq + 1` |
| `deleted_at` | `timestamptz` | NULL | Borrado lógico: si tiene fecha, solo el dueño lo ve y nadie escribe |
| `created_at`, `updated_at` | `timestamptz` | NOT NULL, `default now()` | Creación y último cambio (cada operación lo actualiza: ordena la lista) |

**`diagram_members`**: quién puede acceder a cada diagrama y con qué rol. Relación N:M entre usuarios y diagramas.

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `diagram_id` | `uuid` | PK, FK → `diagrams(id)` ON DELETE CASCADE | Diagrama |
| `user_id` | `uuid` | PK, FK → `auth.users(id)` ON DELETE CASCADE | Usuario |
| `role` | `text` | NOT NULL, CHECK en (`owner`, `editor`, `viewer`) | Permisos |
| `display_name` | `text` | NULL | Correo del usuario, copiado del token al entrar |
| `added_at` | `timestamptz` | NOT NULL, `default now()` | Fecha de alta |

Índice único parcial `(diagram_id) WHERE role = 'owner'`: un solo dueño por diagrama. Índice en `user_id` para listar los
diagramas de un usuario.

**`diagram_invites`**: enlaces de invitación.

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `token` | `text` | PK | 32 bytes aleatorios en hexadecimal (64 caracteres); va en la ruta `#/i/<token>` |
| `diagram_id` | `uuid` | FK → `diagrams(id)` ON DELETE CASCADE, NOT NULL | Diagrama al que da acceso (con índice) |
| `role` | `text` | NOT NULL, CHECK en (`editor`, `viewer`) | Rol que concede |
| `created_by` | `uuid` | FK → `auth.users(id)` ON DELETE CASCADE, NOT NULL | Quién la creó |
| `expires_at` | `timestamptz` | NOT NULL | Caducidad, 7 días tras su creación. Se puede usar varias veces hasta entonces |

**`diagram_ops`**: el registro ordenado de las operaciones de cada diagrama. Solo crece.

| Atributo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| `diagram_id` | `uuid` | PK, FK → `diagrams(id)` ON DELETE CASCADE | Diagrama |
| `seq` | `bigint` | PK, ≥ 1 | Número de secuencia asignado por el servidor, consecutivo |
| `user_id` | `uuid` | FK → `auth.users(id)` ON DELETE SET NULL | Autor; si se da de baja, su operación sigue en el registro |
| `op_id` | `uuid` | NOT NULL, UNIQUE con `diagram_id` | Identificador que genera el cliente; reenviarlo devuelve la secuencia ya guardada |
| `op` | `jsonb` | NOT NULL, CHECK objeto de 2 048 bytes como máximo | Operación: `addNode`, `updateNode`, `removeNode`, `addEdge`, `updateEdge`, `removeEdge` o `setMeta` |
| `created_at` | `timestamptz` | NOT NULL, `default now()` | Momento en que el servidor la aceptó |

Ejemplo de `op`: `{"type": "addNode", "node": {"id": "…", "shape": "rect", "x": 0, "y": 100, "w": 140, "h": 52, "label": "Leer"}}`.

`diagram_ops` es la única tabla publicada en Realtime, y solo sus `INSERT`. Las cuatro tablas tienen RLS (ver 2.5).

---

## 4. Especificación de la API

> Si tu backend se comunica a través de API, describe los endpoints principales (máximo 3) en formato OpenAPI. Opcionalmente puedes añadir un ejemplo de petición y de respuesta para mayor claridad

No hay API propia: el frontend usa la que Supabase genera sobre la base de datos (PostgREST). Las escrituras son funciones
de PostgreSQL expuestas como `POST /rest/v1/rpc/<función>`, y supabase-js las llama con `client.rpc(...)`. Todas exigen la
clave pública (`apikey`) y el token de la sesión (`Authorization: Bearer`), y responden los rechazos con un estado HTTP y
una clave estable en `message`. Estas son las tres principales:

```yaml
openapi: 3.0.3
info:
  title: pen2mermaid (funciones de servidor en Supabase)
  version: 1.0.0
servers:
  - url: https://<proyecto>.supabase.co/rest/v1
security:
  - apiKey: []
    bearerAuth: []
paths:
  /rpc/apply_ops:
    post:
      operationId: apply_ops
      summary: Guarda un gesto (de 1 a 500 operaciones) y devuelve sus números de secuencia
      description: >
        Comprueba que el usuario es dueño o editor y que cada operación tiene una forma válida, bloquea el diagrama y
        asigna secuencias consecutivas en una transacción. Si una operación no es válida, se rechaza el grupo entero.
        Reenviar un op_id ya guardado devuelve su secuencia sin duplicarlo. Las operaciones nuevas llegan por Realtime
        a los miembros del diagrama.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [p_diagram_id, p_ops]
              properties:
                p_diagram_id: { type: string, format: uuid }
                p_ops:
                  type: array
                  minItems: 1
                  maxItems: 500
                  items:
                    type: object
                    required: [op_id, op]
                    properties:
                      op_id: { type: string, format: uuid }
                      op: { $ref: '#/components/schemas/Op' }
      responses:
        '200':
          description: Secuencias de las operaciones, en el orden del grupo
          content:
            application/json:
              schema: { type: array, items: { type: integer, minimum: 1 } }
        '401': { $ref: '#/components/responses/Error' }
        '403': { $ref: '#/components/responses/Error' }
        '404': { $ref: '#/components/responses/Error' }
        '409': { $ref: '#/components/responses/Error' }
        '410': { $ref: '#/components/responses/Error' }
        '422': { $ref: '#/components/responses/Error' }
  /rpc/create_invite:
    post:
      operationId: create_invite
      summary: Crea un enlace de invitación (solo el dueño de un diagrama no borrado)
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [p_diagram_id, p_role]
              properties:
                p_diagram_id: { type: string, format: uuid }
                p_role: { type: string, enum: [editor, viewer] }
      responses:
        '200':
          description: Token de la invitación (64 caracteres hexadecimales), válido 7 días
          content:
            application/json:
              schema: { type: string, pattern: '^[0-9a-f]{64}$' }
        '401': { $ref: '#/components/responses/Error' }
        '403': { $ref: '#/components/responses/Error' }
        '404': { $ref: '#/components/responses/Error' }
        '410': { $ref: '#/components/responses/Error' }
        '422': { $ref: '#/components/responses/Error' }
  /rpc/accept_invite:
    post:
      operationId: accept_invite
      summary: Acepta una invitación, añade al usuario como miembro y devuelve el diagrama
      description: >
        Quien ya es miembro conserva su rol. Un token desconocido y uno caducado dan el mismo 404.
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [p_token]
              properties:
                p_token: { type: string }
      responses:
        '200':
          description: Id del diagrama
          content:
            application/json:
              schema: { type: string, format: uuid }
        '401': { $ref: '#/components/responses/Error' }
        '404': { $ref: '#/components/responses/Error' }
        '410': { $ref: '#/components/responses/Error' }
components:
  securitySchemes:
    apiKey:
      type: apiKey
      in: header
      name: apikey
      description: Clave pública del proyecto (publishable)
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
      description: Token de la sesión de Supabase Auth
  schemas:
    Op:
      type: object
      required: [type]
      description: Operación sobre el grafo; la valida validate_op con las mismas reglas que frontend/ops.js
      properties:
        type:
          type: string
          enum: [addNode, updateNode, removeNode, addEdge, updateEdge, removeEdge, setMeta]
      additionalProperties: true
    Error:
      type: object
      properties:
        code: { type: string, example: PT403 }
        message:
          type: string
          enum: [no_session, forbidden, not_found, invite_invalid, diagram_deleted, invalid_op, op_limit]
        details: { type: string }
  responses:
    Error:
      description: >
        401 no_session (sin sesión) · 403 forbidden (rol insuficiente) · 404 not_found o invite_invalid (no existe o
        no es miembro, sin distinguir) · 409 op_limit (tope de 5 000 operaciones) · 410 diagram_deleted (borrado) ·
        422 invalid_op (operación, grupo o rol no válidos)
      content:
        application/json:
          schema: { $ref: '#/components/schemas/Error' }
```

**Ejemplo: un gesto que añade un nodo y lo conecta**

```http
POST /rest/v1/rpc/apply_ops
apikey: sb_publishable_...
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{
  "p_diagram_id": "8f1c2d4e-5b6a-4c7d-9e8f-0a1b2c3d4e5f",
  "p_ops": [
    { "op_id": "0b6f5c1e-2d3a-4f5b-8c9d-1e2f3a4b5c6d",
      "op": { "type": "addNode", "node": { "id": "c3d4e5f6-a7b8-4c9d-8e0f-1a2b3c4d5e6f", "shape": "rect", "x": 0, "y": 100, "w": 140, "h": 52, "label": "Leer" } } },
    { "op_id": "6a7b8c9d-0e1f-4a2b-9c3d-4e5f6a7b8c9d",
      "op": { "type": "addEdge", "edge": { "id": "d4e5f6a7-b8c9-4d0e-9f1a-2b3c4d5e6f70", "from": "b2c3d4e5-f6a7-4b8c-9d0e-1f2a3b4c5d6e", "to": "c3d4e5f6-a7b8-4c9d-8e0f-1a2b3c4d5e6f", "label": "" } } }
  ]
}
```

```http
HTTP/1.1 200 OK
Content-Type: application/json

[41, 42]
```

Si el usuario es lector, la respuesta es `403` con `{"code": "PT403", "message": "forbidden", ...}` y el registro no cambia.

**Canal de tiempo real (Supabase Realtime, Postgres Changes).** La edición en vivo no usa un protocolo propio: cada
cliente se suscribe a las inserciones del registro de su diagrama.

| Elemento | Valor |
|---|---|
| Canal | `diagram:<id>` |
| Suscripción | `postgres_changes`, evento `INSERT`, tabla `public.diagram_ops`, filtro `diagram_id=eq.<id>` |
| Mensaje | La fila nueva: `seq`, `op_id`, `user_id`, `op` y `created_at` |
| Autorización | La RLS de `diagram_ops`: solo los miembros reciben filas; sin sesión, la suscripción se rechaza |
| Apertura | Suscribir, esperar al mensaje `system` con estado `ok`, cargar el registro (`GET /rest/v1/diagram_ops`, de 1 000 en 1 000, por `seq`) y aplicar lo recibido mientras tanto con secuencia posterior |
| Confirmación | El cliente da por confirmada su operación cuando llega por el canal con su `op_id` |
| Hueco o cierre | Si falta una secuencia o se cierra el canal, la app pasa a solo lectura y pide recargar |

---

## 5. Historias de Usuario

> Documenta 3 de las historias de usuario principales utilizadas durante el desarrollo, teniendo en cuenta las buenas prácticas de producto al respecto.

**Historia de Usuario 1**

**HU-01 · Dibujar juntos en tiempo real**

**Como** miembro de un equipo que diseña un proceso en una reunión, **quiero** dibujar con mi lápiz en
el mismo diagrama que mis compañeros, cada uno desde su tablet, **para** construirlo entre todos sin que
una sola persona tenga que pasarlo a limpio.

*Criterios de aceptación:*
- **Dado** que dos editores tienen abierto el mismo diagrama, **cuando** uno dibuja un rectángulo,
  **entonces** el otro ve el nodo nuevo en menos de 1 s y el código Mermaid de ambos es idéntico.
- **Dado** que dos editores cambian la etiqueta del mismo nodo a la vez, **cuando** el servidor recibe
  los dos cambios, **entonces** los dos acaban viendo la misma etiqueta: la del último cambio recibido.
- **Dado** que un editor borra un nodo mientras otro lo mueve, **cuando** se procesan ambos cambios,
  **entonces** el nodo desaparece para los dos y no queda ningún conector suelto.
- **Dado** que he dibujado un conector, **cuando** pulso Deshacer, **entonces** se deshace mi conector y
  no los cambios de mis compañeros.

*Prioridad:* alta (es la propuesta de valor del MVP). *Estimación:* 8 h (bloques F2, B4 y F4).

**Historia de Usuario 2**

**HU-02 · Invitar a un diagrama**

**Como** dueño de un diagrama, **quiero** compartir un enlace que dé acceso como editor o como lector,
**para** decidir quién puede modificarlo y quién solo verlo.

*Criterios de aceptación:*
- **Dado** que soy el dueño, **cuando** pulso "Invitar" y elijo un rol, **entonces** se crea un enlace
  que caduca en 7 días y se copia al portapapeles.
- **Dado** que abro un enlace de invitación válido sin haber iniciado sesión, **cuando** inicio sesión o
  me registro, **entonces** quedo añadido como miembro con ese rol y se abre el diagrama.
- **Dado** que soy lector, **cuando** intento dibujar, **entonces** el lienzo no acepta el trazo y, si
  un cliente modificado envía una operación, el servidor la rechaza.
- **Dado** un enlace caducado, **cuando** lo abro, **entonces** veo un mensaje que lo indica y cómo pedir
  uno nuevo.
- **Dado** que no soy miembro de un diagrama, **cuando** pido su contenido por la API o por el WebSocket,
  **entonces** recibo un 404.

*Prioridad:* alta. *Estimación:* 3 h (partes de B3 y F5).

**Historia de Usuario 3**

**HU-03 · Gestionar mis diagramas**

**Como** usuario con varios diagramas, **quiero** crearlos, abrirlos, renombrarlos y borrarlos desde la
app, y encontrarlos como los dejé, **para** organizar mi trabajo y retomarlo otro día.

*Criterios de aceptación:*
- **Dado** que he iniciado sesión, **cuando** pulso "Nuevo", **entonces** se crea un diagrama vacío
  titulado "Diagrama sin título", se abre y aparece en "Mis diagramas".
- **Dado** que tengo un diagrama abierto, **cuando** recargo la página o lo abro otro día desde "Mis
  diagramas", **entonces** está como lo dejamos.
- **Dado** que cambio el título en la barra superior, **cuando** otro miembro mira su lista, **entonces**
  ve el título nuevo.
- **Dado** que soy el dueño, **cuando** borro un diagrama y lo confirmo, **entonces** desaparece de la
  lista de todos los miembros, y quien lo tenía abierto ve "Este diagrama se ha borrado" y vuelve a la
  lista.
- **Dado** que el servidor se reinicia, **cuando** vuelvo a abrir el diagrama, **entonces** no se ha
  perdido ninguna operación confirmada.

*Prioridad:* alta (sin ella la app no se puede usar). *Estimación:* 3,5 h (B5 y la gestión de
diagramas de F5).

---

## 6. Tickets de Trabajo

> Documenta 3 de los tickets de trabajo principales del desarrollo, uno de backend, uno de frontend, y uno de bases de datos. Da todo el detalle requerido para desarrollar la tarea de inicio a fin teniendo en cuenta las buenas prácticas al respecto. 

**Ticket 1**

**TM-B4 · Backend: servidor de colaboración por WebSocket**

- **Historia:** HU-01. **Estimación:** 3 h. **Depende de:** autenticación (B2) y modelo de
  operaciones (F2, para las fixtures compartidas).
- **Descripción:** implementar en Spring Boot el servidor que recibe las operaciones de los clientes de
  un diagrama, las valida, las ordena, las guarda y las reenvía, con el protocolo de la sección 4.

*Tareas:*
1. Registrar un `WebSocketHandler` en `/ws/diagrams` y configurar el tamaño máximo de mensaje (64 KB).
2. Implementar el mensaje `hello`: validar el JWT con el `JwtDecoder` de Spring Security, comprobar que
   el usuario es miembro del diagrama y unir la sesión a la sala.
3. Implementar `RoomRegistry`: una sala por diagrama abierto, creada al primer `hello` y cerrada al salir
   el último cliente. Cargar el estado desde la instantánea y las operaciones posteriores.
4. Procesar las operaciones de cada sala de una en una, con un ejecutor de un solo hilo por sala.
5. Validar cada `op`: esquema, rol de editor, existencia de los elementos referenciados, etiquetas de
   200 caracteres como máximo y 500 nodos por diagrama.
6. Aplicar la operación al estado en memoria con `OpApplier`, que implementa *last-writer-wins* por campo
   y descarta las actualizaciones de elementos borrados.
7. Guardar la operación en `diagram_ops` con el siguiente número de secuencia **antes** de reenviarla a
   todos los clientes de la sala, incluido el autor como confirmación.
8. Copiar a `diagrams.title` el título de cada `setMeta`, y al borrar un diagrama enviar `error` a los
   conectados y cerrar la sala.
9. Aceptar `auth` con un JWT renovado y cerrar la conexión si el token caduca.

*Criterios de aceptación:*
- Dos clientes de prueba conectados al mismo diagrama reciben las operaciones del otro en el mismo orden.
- Un lector que envía una `op` recibe `error` y el estado no cambia.
- Un token inválido o de un usuario que no es miembro cierra la conexión con el código 4401 o 4404.
- `OpApplier` pasa todas las fixtures de `shared/fixtures/ops`.

*Definición de terminado:* tests en verde (`mvn verify`), protocolo documentado en el readme, bitácora
actualizada y PR revisada y fusionada.

**Ticket 2**

**TM-F4 · Frontend: cliente colaborativo**

- **Historia:** HU-01. **Estimación:** 2 h. **Depende de:** modelo de operaciones (F2) y
  servidor de colaboración (B4).
- **Descripción:** conectar el lienzo al servidor de colaboración para que los cambios propios se
  envíen y los remotos se apliquen sin bloquear el dibujo.

*Tareas:*
1. Crear `collab.js` con la conexión WebSocket y el envío de `hello` con el token de supabase-js y el id
   del diagrama.
2. Aplicar las operaciones propias al momento y guardarlas en una cola de pendientes hasta recibir su
   confirmación.
3. Al recibir operaciones remotas, aplicarlas salvo en los campos con una operación propia pendiente; al
   confirmarse la propia, el estado converge con el del servidor.
4. Aplicar el `snapshot` que el servidor envía al entrar.
5. Renovar el token con supabase-js y enviar `auth` antes de que caduque.
6. Modo solo lectura para lectores: desactivar el dibujo y mostrar un aviso.
7. Si se cierra la conexión, pasar el lienzo a solo lectura con el aviso "Sin conexión: recarga la
   página". La reconexión automática queda para la segunda versión.

*Criterios de aceptación:*
- Dos navegadores en el mismo diagrama ven los cambios del otro en menos de 1 s.
- Tras una ráfaga de cambios concurrentes, los dos navegadores muestran el mismo código Mermaid.
- Al cortar la red, el lienzo deja de aceptar trazos y muestra el aviso; al recargar, trae el estado
  del servidor.
- Dibujar sigue siendo inmediato: ningún trazo espera a la red.

*Definición de terminado:* `node --test` en verde, prueba con dos navegadores mediante la skill
`run-trazo-mermaid`, bitácora actualizada y PR fusionada.

**Ticket 3**

**TM-B1 · Base de datos: esquema, migraciones y seguridad de fila**

- **Historia:** HU-01, HU-02 y HU-03. **Estimación:** 3 h (incluye la configuración del proyecto
  Spring Boot). **Depende de:** nada; es el primer bloque del backend.
- **Descripción:** crear el esquema de la sección 3 con migraciones Flyway, preparado para desarrollarse
  contra un PostgreSQL local y desplegarse sobre el de Supabase.

*Tareas:*
1. `docker-compose.yml` con PostgreSQL 16 para desarrollo.
2. Migración `V1__diagrams.sql`: tablas `diagrams`, `diagram_members`, `diagram_invites` y
   `diagram_ops`, con claves primarias, claves foráneas a `auth.users` con `ON DELETE CASCADE`,
   restricciones `CHECK` e índices (`diagrams(owner_id, updated_at DESC)`, `diagram_members(user_id)`).
3. Migración `V2__rls.sql`: `ALTER TABLE … ENABLE ROW LEVEL SECURITY` en las cuatro tablas, sin
   políticas.
4. Migración solo para desarrollo y tests (`db/testdata`) que crea un esquema `auth` con una tabla
   `users` mínima, porque en local no existe la de Supabase.
5. Entidades JPA y repositorios, incluida la consulta de diagramas propios y compartidos de un usuario.
6. Configurar la conexión por variables de entorno (`DATABASE_URL`, usuario y contraseña).

*Criterios de aceptación:*
- `mvn spring-boot:run` aplica las migraciones sobre una base de datos vacía.
- Borrar un diagrama borra en cascada sus miembros, invitaciones y operaciones.
- Una consulta a `/rest/v1/diagrams` del proyecto de Supabase con su clave pública no devuelve filas.
- Test con Testcontainers que aplica las migraciones y comprueba las restricciones.

*Definición de terminado:* migraciones aplicadas en Supabase, tests en verde, diagrama ER de la
sección 3 actualizado si hay cambios, bitácora actualizada y PR fusionada.

---

## 7. Pull Requests

> Documenta 3 de las Pull Requests realizadas durante la ejecución del proyecto

*Pendiente:* se documentarán las 3 pull requests más representativas al cerrar el proyecto. Cada bloque
de trabajo entra en `main` por su propia PR.

**Pull Request 1**

**Pull Request 2**

**Pull Request 3**
