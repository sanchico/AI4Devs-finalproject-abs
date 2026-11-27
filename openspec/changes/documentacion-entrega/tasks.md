# Tasks

Estimación total: **4,5 h** (P2 tenía 3 h previstas; ver design.md, Risks). Dos sesiones: la 1 cubre los grupos 1 a 4 (unas 2,5 h)
y la 2 cubre los grupos 5 a 8 (unas 2 h).

## 1. Correcciones previas y comprobación del estado (0,25 h)

- [x] 1.1 Corregir en `CLAUDE.md` y `docs/PRD-MVP.md` la frase sobre `set_member_role`: no existe ni en el backend ni en la interfaz. Verificar con `grep -rn "set_member_role" CLAUDE.md docs/PRD-MVP.md` que ninguna línea lo da por implementado.
- [x] 1.2 Ejecutar `node --test "frontend/**/*.test.js"` y, con el Supabase local arrancado, `npm run test:backend`, y anotar el número de tests de cada conjunto para citarlo en 2.6. Verificar que los dos salen en verde.

## 2. Cabecera, ficha y producto: secciones 0 y 1 (0,75 h)

- [x] 2.1 Cabecera y 0.4: quitar el aviso «el MVP no está implementado» y el del cambio de plan, y poner la URL de Pages, cómo crear cuenta (confirmación por correo) y cómo probar con dos usuarios. Verificar que la URL responde 200 con `curl -sI`.
- [x] 2.2 Sección 1.2: estado real de cada funcionalidad, recortes declarados (enlaces solo de editor, sin interfaz para roles ni restaurar, la lista sin rol) y «sin conexión» limitado al modo de un usuario. Verificar cada fila contra `lista.js`, `gestion-supabase.js` y `avisos.js`.
- [x] 2.3 Sección 1.4: quitar «MVP (previsto)» (Java, Maven, `docker compose`, `mvn`) y «mientras no haya botón Nuevo», y añadir el apartado de probar con dos usuarios (`npm run preparar:diagrama` o «Compartir»). Verificar que cada comando citado existe en `package.json` o en `CLAUDE.md`.

## 3. Arquitectura: secciones 2.1 a 2.4 (1 h)

- [x] 3.1 Sección 2.1: diagrama Mermaid nuevo (navegador → supabase-js → `apply_ops` en PostgreSQL → Realtime → otros clientes; Auth; Pages) y patrón, beneficios y sacrificios para Supabase, con la mejora Java enlazada una sola vez. Verificar que el bloque `mermaid` se renderiza (vista previa de GitHub o `mermaid.live`).
- [x] 3.2 Sección 2.2: tabla de componentes con los módulos reales del frontend y las piezas de Supabase; se mantiene la nota de actualizar mermaid.js y se añade el SRI de supabase-js 2.119.0. Verificar los nombres con `ls frontend` y las versiones con `grep "<script" frontend/index.html`.
- [x] 3.3 Sección 2.3: árbol real (`frontend/` con todos sus módulos, `supabase/` con migrations, tests y scripts, `.github/workflows/`, `openspec/`, `docs/`), sin el árbol previsto, y la cadena de dependencias de los módulos actualizada. Verificar contra `git ls-files` que no falta ni sobra ninguna carpeta.
- [x] 3.4 Sección 2.4: diagrama de infraestructura (GitHub → `pages.yml` → Pages; `ci.yml` informativo; Supabase remoto con `db push` manual) y los pasos manuales de Pages y Auth. Verificar contra `.github/workflows/*.yml`.

## 4. Seguridad y tests: secciones 2.5 y 2.6 (0,5 h)

- [x] 4.1 Sección 2.5: prácticas implementadas (RLS con lectura solo para miembros, escritura solo por funciones `security definer` con `search_path` vacío, roles en cada operación, códigos `PT4xx`, `anon` sin `SELECT` y Realtime que rechaza la suscripción, Mermaid `strict`, SRI, token de invitación de 64 hex y 7 días, topes de 200 caracteres, 2 KB por operación y 5 000 operaciones, y claves fuera del repo). Verificar cada cifra en `supabase/migrations/` y `frontend/ops.js`.
- [x] 4.2 Sección 2.6: tests reales (reconocedor con trazos del S Pen ≥ 90 %, fixtures de operaciones ejecutadas en cliente y servidor, convergencia con red simulada, `collab.js` con transporte simulado, permisos y Realtime en `supabase/tests`, CI y drivers de Playwright), con los números de 1.2. Verificar que cada archivo citado existe.

## 5. Modelo de datos y API: secciones 3 y 4 (0,75 h)

- [x] 5.1 Secciones 3.1 y 3.2: diagrama ER y tablas de entidades según `20261117120000_tablas.sql` (`last_seq`, `deleted_at`, `display_name`, `op_id` único por diagrama, `user_id` que admite null, índice único del dueño), más la publicación Realtime solo de `INSERT` y el borrado lógico. Quitar las instantáneas. Verificar columna a columna contra la migración.
- [x] 5.2 Sección 4: OpenAPI de `POST /rest/v1/rpc/apply_ops`, `create_invite` y `accept_invite`, con cabeceras, cuerpo, respuesta y errores (403/404/409/410/422), un ejemplo de petición y respuesta, y la tabla del canal Realtime. Verificar los nombres de los parámetros y los errores en las migraciones, y que el YAML se analiza sin errores (`npx -y @redocly/cli lint` o un parser de YAML).

## 6. Historias, tickets y PR: secciones 5 a 7 (0,75 h)

- [x] 6.1 Sección 5: ajustar los criterios de HU-01, HU-02 y HU-03 al comportamiento real o marcarlos *recortado* con su motivo, y poner las estimaciones con bloques v0.7. Verificar que ningún criterio menciona WebSocket, API REST ni barra de título.
- [x] 6.2 Sección 6: tres tickets (base de datos `esquema-y-rls`, backend `funciones-servidor` y `apply-ops`, frontend `cola-colaborativa`) con historia, estimación, dependencias, tareas, criterios y definición de terminado, sacados de sus archivos en `openspec/changes/archive/`. Verificar que cada tarea citada aparece en el `tasks.md` del change.
- [x] 6.3 Sección 7: PR #11, #13 y #15 con enlace, qué resuelve, decisiones y cómo se probó; corregir «entra en `main`» a `develop`. Verificar los datos con `gh pr view <n>`.

## 7. Capturas: sección 1.3 (0,5 h)

- [ ] 7.1 Tomar 4 o 5 capturas con la skill `run-trazo-mermaid` (ejemplo, formas reconocidas, «Mis diagramas», dos usuarios en el mismo diagrama y aviso de solo lectura o sin conexión) en `docs/img/` y enlazarlas en 1.3 con el recorrido. Verificar que cada imagen enlazada existe y que no muestra correos reales ni claves.

## 8. prompts.md y revisión final (0,5 h)

- [x] 8.1 Completar en `prompts.md` las secciones 2.2 a 7 (como mucho 3 prompts por sección) con los candidatos de la bitácora y el mismo formato, añadir el giro a Supabase en 2.1 y quitar los comentarios «Pendiente». Verificar con `grep -n "Pendiente" prompts.md` que no queda ninguno.
- [x] 8.2 Revisión final del readme: el índice enlaza bien, no queda «previsto», «pendiente», Spring, WebSocket, Maven ni Flyway salvo en la línea de la mejora futura, y `node --test "frontend/**/*.test.js"` sigue en verde. Verificar con `grep -niE "previst|pendiente|spring|websocket|maven|flyway" readme.md`.

## Workflow follow-up

- Abrir la PR de `docs/p2-documentacion-entrega` contra `develop` y archivar el change (`skip_specs`: no toca `openspec/specs/`).
- Escribir la entrada de la sesión en `docs/bitacora.md` con `/cerrar-sesion`.
- Paso de entrega (fuera de este change): disparador de `pages.yml` a `main` y ramas `feature/entrega-*-ABS`.
