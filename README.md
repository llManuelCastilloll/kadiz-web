# Kadiz Web (`kadiz-web`)

Aplicación web **Back-Office / Administración** del ecosistema **Kadiz**, construida con Next.js (App Router).

> **Rol en la solución:** Panel administrativo y operativo para la gestión completa del centro odontológico: configuración de catálogos que alimentan al sistema y a la app móvil, administración de personal, agenda general, expedientes clínicos y control financiero. Toda la lógica y persistencia vive en `kadiz-api`.

---

## Stack técnico actual

- **Framework:** Next.js (App Router, Turbopack) + React + TypeScript
- **Estilos & UI:** Tailwind CSS (`@tailwindcss/forms`), `@heroicons/react`
- **Validación:** Zod
- **Autenticación:** `next-auth` v5 (a integrar con tokens/sesión de `kadiz-api`)
- **Gestor de paquetes:** `pnpm`

> **Nota de arquitectura:** El repositorio partió de la plantilla base de Next.js (que incluía ejemplos de `invoices`/`customers` y conexión directa con `postgres`). La comunicación oficial hacia datos debe realizarse exclusivamente vía HTTP contra **`kadiz-api`**, evitando consultas directas a la base de datos desde el frontend.

---

## Alcance funcional por features (Roadmap)

### Fase 1 — Base y Catálogos (En paralelo con Fase 1 de `kadiz-api`)
1. **Autenticación y Layout del Back-Office**
   - Login administrativo contra `kadiz-api` y protección de rutas por rol (`ADMIN`, `RECEPTIONIST`, `DOCTOR`).
   - Navegación lateral, manejo de sesión y refresh de tokens.
2. **Gestión de Catálogos (Alimentan a `kadiz-web` y `kadiz-app`)**
   - Especialidades odontológicas.
   - Catálogo de tratamientos / servicios (precios, duraciones, códigos, estado activo/inactivo).
   - Consultorios / sillones dentales y horarios del centro.
3. **Personal y Odontólogos**
   - Alta/edición de odontólogos y recepcionistas, asignación de especialidades y horarios de atención.
4. **Directorio de Pacientes y Expediente Web**
   - Alta, búsqueda y edición de pacientes.
   - Vista clínica completa: antecedentes, historial de citas, odontograma interactivo, planes de tratamiento y carga/visualización de radiografías y documentos.

### Fase 2 — Agenda y Operación Diaria
5. **Calendario y Recepción de Citas**
   - Vista de agenda diaria/semanal por odontólogo o consultorio.
   - Agendamiento rápido desde recepción, cambios de estado (confirmada, en sala, atendida, cancelada).
6. **Presupuestos y Planes de Tratamiento**
   - Creación de presupuestos a partir del catálogo de tratamientos y seguimiento de avances.

### Fase 3 — Finanzas y Analítica
7. **Caja, Pagos y Facturación**
   - Registro de cobros, saldos pendientes por paciente y cortes diarios.
8. **Dashboard e Indicadores**
   - Ocupación de consultorios, citas del día, tasa de cancelación e ingresos por especialidad/odontólogo.

---

## Comandos principales

```bash
# Instalar dependencias
pnpm install

# Desarrollo
pnpm dev

# Compilación y producción
pnpm build
pnpm start
```
