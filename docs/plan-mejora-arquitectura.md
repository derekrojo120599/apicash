# Plan de acción: mejoras de estructura y arquitectura en apicash

Este documento detalla el plan por fases para ordenar el monorepo, eliminar duplicación de lógica de dominio y reducir la fricción operativa (tanto para desarrollo humano como para sesiones con agentes de IA).

---

## Fase 1: Higiene del monorepo y scripts raíz

**Objetivo:** eliminar archivos duplicados heredados de la migración al monorepo y centralizar los comandos de verificación en la raíz.

- [ ] **Eliminar lockfile duplicado:** verificar que todas las dependencias de `apps/web/package-lock.json` estén resueltas en `/package-lock.json` y eliminar `apps/web/package-lock.json`.
- [ ] **Consolidar configuración de Netlify:** revisar si `netlify.toml` (raíz) y `apps/web/netlify.toml` difieren; conservar una única configuración activa y eliminar la redundante.
- [ ] **Unificar carpetas de pruebas en web:** consolidar `apps/web/src/test/` y `apps/web/src/tests/` bajo una única convención (por ejemplo, `src/tests/` o pruebas colocalizadas junto a cada módulo) y actualizar `apps/web/vitest.config.mts` si aplica.
- [ ] **Completar scripts en `package.json` raíz:** agregar `typecheck` global para los workspaces y `test:core` (`cargo test --manifest-path crates/apicash_core/Cargo.toml`) para validar todo el repositorio desde la raíz.

**Criterio de cierre:**
- `npm ci` funciona desde la raíz con un único `package-lock.json`.
- `npm run lint`, `npm run test` y `npm run typecheck` pasan desde la raíz.

---

## Fase 2: Única fuente de verdad en el dominio financiero

**Objetivo:** evitar que las reglas de negocio (`money`, `brecha`, `comisiones`, `credito`, `score`, `comprobantes`) diverjan entre `apps/web`, `packages/shared` y `crates/apicash_core`.

- [ ] **Auditar y eliminar duplicados en `apps/web/src/utils/`:** comparar `apps/web/src/utils/money.ts` y `apps/web/src/utils/comisiones.ts` contra `packages/shared/src/money.ts` y `packages/shared/src/comisiones.ts`. Reemplazar importaciones locales por `@apicash/shared` y mover o consolidar `comisiones.test.ts` en `packages/shared`.
- [ ] **Definir contrato único entre TypeScript y Rust (`crates/apicash_core`):**
  - Opción A (recomendada si `apicash_core` sigue creciendo): generar fixtures JSON compartidos (casos borde de montos, comisiones, cuotas y brecha) y ejecutar pruebas de paridad en ambos lenguajes (`vitest` y `cargo test`) sobre los mismos casos.
  - Opción B: compilar `crates/apicash_core` a WASM / binding nativo y consumirlo desde `packages/shared` para eliminar la reimplementación en TypeScript.

**Criterio de cierre:**
- Ninguna regla de cálculo financiero vive duplicada sin verificación automática en `apps/web/src/utils/`.
- `cargo test` y los tests de `packages/shared` validan los mismos casos de negocio.

---

## Fase 3: Consolidar documentación y contexto para agentes

**Objetivo:** reducir el ruido documental y evitar que los agentes consuman tokens leyendo instrucciones contradictorias u obsoletas.

- [ ] **Consolidar archivos de instrucciones:** unificar la guía operativa en un único `AGENTS.md` raíz conciso (estructura del repo, comandos de build/test, invariantes de arquitectura) y dejar en `apps/web/AGENTS.md` y `apps/mobile/AGENTS.md` solo reglas estrictamente locales de cada plataforma (sin repetir reglas globales).
- [ ] **Evaluar duplicados de configuración de agentes:** revisar `.config/opencode/AGENTS.md` y `apps/web/CLAUDE.md` para evitar instrucciones desactualizadas respecto al `AGENTS.md` raíz.
- [ ] **Archivar planes cerrados e introducir ADRs:** mover planes ya completados de `apps/web/openspec/` y `odd/tasks/` a una carpeta de archivo o cerrarlos explícitamente, y crear `docs/adr/` para registrar decisiones arquitectónicas vigentes (por ejemplo: estrategia de paridad TS/Rust, modelo de datos en Supabase, estrategia OTA).

**Criterio de cierre:**
- Existe un único punto de entrada de contexto en `AGENTS.md` raíz sin contradicciones entre carpetas.

---

## Fase 4: Capa de datos compartida y organización por *features*

**Objetivo:** desacoplar la UI de Supabase y compartir acceso a datos entre `apps/web` y `apps/mobile`.

- [ ] **Crear paquete `packages/data` (o `packages/api`):** extraer progresivamente las consultas a Supabase y tipos de respuesta que hoy están repartidos entre los 16 hooks de `apps/web/src/hooks/` y `apps/mobile/src/lib/supabase.ts`.
- [ ] **Migrar `apps/web/src/` y `apps/mobile/src/` hacia estructura por dominio:** agrupar gradualmente por *feature* (`features/transacciones/`, `features/credito/`, `features/grupos/`, `features/cuentas/`) en lugar de carpetas planas por tipo técnico, aplicando el cambio primero en cada módulo nuevo o modificado (sin reescritura masiva innecesaria).

**Criterio de cierre:**
- Las pantallas y componentes no importan clientes de infraestructura directamente para reglas de negocio; consumen hooks/repositorios por dominio.

---

## Fase 5: Migraciones de Supabase y *enforcement* automático

**Objetivo:** asegurar integridad en base de datos y evitar regresiones de arquitectura en CI.

- [ ] **Estandarizar migraciones en `supabase/migrations/`:** respetar de forma estricta el prefijo de 14 dígitos (`YYYYMMDDHHMMSS_descripcion.sql`) en toda migración nueva (no renombrar migraciones ya aplicadas en producción para no romper el historial).
- [ ] **Ampliar `supabase/tests/`:** agregar pruebas SQL para políticas RLS y RPCs críticas de partida doble, tarjetas de crédito y grupos compartidos.
- [ ] **Agregar validación de fronteras en el workspace:** incorporar `eslint-plugin-boundaries` o `dependency-cruiser` para impedir importaciones prohibidas (por ejemplo, que `packages/shared` importe de `apps/*`, o que la UI saltee la capa de datos) e integrarlo en CI (`.github/`).
- [ ] **Evaluar Turborepo:** cuando la ejecución secuencial de `npm run --workspaces` empiece a frenar el feedback en CI, agregar `turbo.json` para cachear `lint`, `typecheck`, `test` y `build`.

**Criterio de cierre:**
- El pipeline de CI bloquea automáticamente violaciones de límites entre capas, fallos de tipos y regresiones en `shared`, `core` y `supabase/tests`.
