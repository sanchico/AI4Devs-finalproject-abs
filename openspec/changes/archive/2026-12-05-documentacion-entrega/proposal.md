# Proposal

## Why

El bloque **P2 (Documentación de entrega)** del PRD es lo único que queda del plan, y el `readme.md` no se puede
entregar como está. La auditoría de la sesión 14 encontró que las secciones 2, 3, 4 y 6 describen el backend en
Spring Boot con WebSocket, que se sustituyó por Supabase en la v0.7. Las secciones 0, 1, 5 y 7 tienen huecos
(URL, capturas, PR) o afirmaciones que la app no cumple. `prompts.md` tiene vacías las secciones 2.4 a 7.
Además, `CLAUDE.md` y `docs/PRD-MVP.md` dicen que `set_member_role` «está en el backend y probado», pero no existe
en ninguna migración ni en ningún test.

Bloque del PRD: **P2**. Historias: documenta **HU-01, HU-02 y HU-03** (no las cambia).

## What Changes

- **`readme.md`: reescribir para que describa lo que hay**, sección por sección y siguiendo la plantilla del curso:
  - Cabecera y **0.4**: quitar el aviso «el MVP no está implementado» y poner la URL pública de GitHub Pages
    con cómo entrar.
  - **1.2**: estado real de cada funcionalidad; declarar los recortes (solo enlaces de editor, sin interfaz para
    roles ni restaurar, la lista no muestra el rol).
  - **1.3**: capturas del recorrido en `docs/img/`.
  - **1.4**: quitar el bloque «MVP (previsto)» con Java y Maven; añadir cómo probar con dos usuarios.
  - **2.1–2.6**: arquitectura con Supabase (PostgreSQL con RLS, `apply_op`/`apply_ops`, Realtime), componentes
    reales, árbol de ficheros real, despliegue en Pages con CI, seguridad implementada y tests que existen.
  - **3.1–3.2**: modelo de datos según las migraciones (`last_seq`, `deleted_at`, `display_name`, `op_id`,
    sin instantáneas).
  - **4**: las tres llamadas RPC principales en OpenAPI más el canal Realtime, en lugar del REST y el protocolo
    WebSocket previstos.
  - **5**: ajustar los criterios de las tres historias a lo que hace la app, o marcar lo recortado.
  - **6**: tres tickets reales (base de datos S1, backend S2, frontend F4) en lugar de TM-B1, TM-B4 y TM-F4.
  - **7**: las tres PR más representativas.
- **`prompts.md`**: completar las secciones pendientes (2.2 a 7, como máximo 3 prompts por sección) con los
  candidatos de la bitácora, y añadir el giro a Supabase en 2.1.
- **`CLAUDE.md` y `docs/PRD-MVP.md`**: corregir la frase sobre `set_member_role` (no implementado: ni backend ni
  interfaz).

## Capabilities

### New Capabilities

Ninguna.

### Modified Capabilities

Ninguna. El change solo toca documentación y no cambia el comportamiento del sistema, así que declara
`skip_specs: true`.

## Impact

- Archivos: `readme.md`, `prompts.md`, `CLAUDE.md`, `docs/PRD-MVP.md` y capturas nuevas en `docs/img/`.
- Sin cambios en `frontend/`, `supabase/` ni los workflows. Los tests no cambian, pero se ejecutan para comprobar
  las cifras que cita el readme.

**Fuera de este change:**
- Implementar `set_member_role` o cualquier recorte de F5.
- Grabar un vídeo (1.3 lleva capturas) y traducir el readme.
- Volver a medir la latencia con la app desplegada: el readme cita las medidas que ya existen.
- Pasar el disparador de `pages.yml` de `develop` a `main` y preparar las ramas `feature/entrega-*-ABS`: es el paso de
  entrega, posterior a P2.

Nada de esto choca con el «fuera de alcance» del MVP: el change documenta los recortes y no añade nada.
