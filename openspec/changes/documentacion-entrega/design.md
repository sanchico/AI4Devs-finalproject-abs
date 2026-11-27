# Design

## Context

Ver proposal.md (Why). El contenido correcto ya existe redactado, pero repartido en varias fuentes: `CLAUDE.md`
(módulos, cómo ejecutar, despliegue), `docs/PRD-MVP.md` v0.7 (arquitectura, sección 5), las 16 specs de
`openspec/specs/`, las migraciones de `supabase/migrations/` (esquema real) y `docs/bitacora.md` (una tabla de
«prompts candidatos» por sesión). La plantilla del curso fija las secciones del readme y de `prompts.md`, con
máximos de 3 endpoints, 3 historias, 3 tickets y 3 PR, y como mucho 3 prompts por sección.

## Goals / Non-Goals

**Goals:**
- El readme describe solo lo que existe y está verificado contra el código, y declara lo recortado.
- Cada cifra o nombre del readme (columnas, topes, códigos de error, archivos, versiones) se puede comprobar en el
  repositorio.

**Non-Goals:**
- Reorganizar `CLAUDE.md` o la bitácora más allá de la corrección de `set_member_role`.
- Eliminar el contenido duplicado entre el readme y `CLAUDE.md`: tienen lectores distintos (evaluador frente a agente).

## Decisions

1. **El readme describe el estado actual. Spring Boot aparece una sola vez, como mejora futura.** Se quitan los
   bloques «previsto» y el aviso de la cabecera, y en 2.1 una línea enlaza `docs/PRD-backend-java.md`.
   *Descartado:* conservar el diseño Spring en un anexo del readme, porque mezcla dos arquitecturas en el documento
   que se evalúa y el PRD Java ya lo guarda.

2. **La fuente de cada dato es el código, no los documentos.** El modelo de datos sale de
   `supabase/migrations/20261117120000_tablas.sql`, los errores de las funciones `raise_api_error`, y los topes de
   `ops.js` y `write_ops`. `CLAUDE.md` y el PRD sirven de borrador.
   *Descartado:* copiar de `CLAUDE.md` sin contrastar: la auditoría encontró que dice que `set_member_role` existe,
   y no existe.

3. **Sección 4 con las RPC de PostgREST en OpenAPI: `apply_ops`, `create_invite` y `accept_invite`.** Son
   `POST /rest/v1/rpc/<función>` con `apikey` y el token de la sesión, y se documentan sus estados 403/404/409/410/422.
   Una tabla aparte describe el canal Realtime (Postgres Changes, `INSERT` sobre `diagram_ops` filtrado por
   `diagram_id`, esperar al `system ok`).
   *Descartadas:* `apply_op` en lugar de `apply_ops`, porque el cliente usa `apply_ops` y `apply_op` es un grupo de
   uno; y `create_diagram`, que es trivial y no muestra autorización. Documentar todas las funciones tampoco, porque
   la plantilla pide un máximo de 3.

4. **Tickets de la sección 6 a partir de changes archivados, reescritos como ticket.** Base de datos:
   `esquema-y-rls` (S1). Backend: `funciones-servidor` (S2) junto con `apply-ops`. Frontend: `cola-colaborativa`
   (F4). Cada uno con historia, estimación, dependencias, tareas, criterios de aceptación y definición de terminado,
   sacados de su `proposal`/`tasks`.
   *Descartado:* conservar TM-B1, TM-B4 y TM-F4 con notas «cambiado a Supabase», porque describen trabajo que no
   se hizo.

5. **Las PR de la sección 7: #11 (S1, esquema y RLS), #13 (F4, cliente colaborativo con `apply_ops`) y #15 (D1,
   despliegue y CI).** Cubren base de datos, cliente y entrega. Cada una con título, enlace, qué resuelve y cómo se
   probó.
   *Descartadas:* #12 (S2), muy cercana a #11; #14 (F5), menos representativa de la arquitectura; #18 (S3), solo tests.

6. **Historias (sección 5): se mantienen las tres y se ajustan los criterios a la app real.** Un criterio no cumplido
   (elegir el rol al invitar, renombrar desde la barra superior, volver a la lista al borrarse) se reescribe con el
   comportamiento real o se marca *recortado* con su motivo, y las estimaciones citan los bloques v0.7 (F4, S2, F5).
   *Descartado:* reescribir las historias, porque son las que guiaron el desarrollo y la plantilla pide justo esas.

7. **Capturas de la sección 1.3 con la skill `run-trazo-mermaid` (Playwright), guardadas en `docs/img/`.** Hay que
   captar unas 4 o 5 pantallas: lienzo con el ejemplo, formas reconocidas, la lista «Mis diagramas», dos usuarios en
   el mismo diagrama y el modo solo lectura o sin conexión. Se reutiliza `app-desplegada.png`.
   *Descartados:* un vídeo, por coste y porque es opcional en la plantilla; y las capturas a mano en la tablet,
   porque no son reproducibles.

8. **`prompts.md`: se conservan los prompts históricos (Spring Boot incluido) y se añade el giro a Supabase.** Los
   prompts de 2.1 son reales y explican el proceso, que también se evalúa. Las secciones vacías se rellenan con las
   tablas de candidatos de la bitácora, con el mismo formato (prompt literal, respuesta clave, impacto), como mucho 3
   por sección.
   *Descartado:* quitar los prompts de Spring, porque se perdería la historia de la decisión de la v0.7.

No afecta a operaciones: `ops.js` y `apply_op` no cambian.

## Risks / Trade-offs

- [El presupuesto de P2 es de 3 h, y la auditoría sitúa la reescritura en torno al 70 % del readme] → Las tareas
  estiman 4,5 h. Si hay que recortar, se deja fuera primero lo que menos pesa en la evaluación: las capturas más
  allá de 3 y los prompts de 2.2 a 2.6. Las secciones 2, 3, 4 y 6 no se recortan.
- [El readme vuelve a desfasarse si algún cambio posterior toca el código] → La regla de `archive` ya pide revisarlo.
  Tras P2 no quedan bloques de código en el plan.
- [Las capturas muestran datos de las cuentas de prueba] → Se usan los usuarios A y B de la medida y se comprueba que
  no salen correos reales ni claves.
