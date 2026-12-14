# OperacionRB Constitution

**Proyecto:** OperacionRB — Gestión de Operación y Mantenimiento de Activos  
**Organización:** Rosa Betania SRL  
**Estado:** Ratificada

## Propósito

**OperacionRB** es una aplicación web responsive para gestionar la operación y el mantenimiento
de los **activos de producción** de **Rosa Betania SRL**, imprenta offset y digital. Cubre:

- el registro jerárquico de ubicaciones, activos, subactivos y repuestos;
- el estado operativo de cada activo (en funcionamiento, requiere servicio, fuera de servicio);
- las **órdenes de trabajo de mantenimiento** (OTM) sobre los activos: preventivas, correctivas y
  otros tipos que se definan;
- el inventario de repuestos y sus movimientos;
- los reportes de operación y mantenimiento.

El sistema toma como **referencia funcional** al CMMS SuperCMMS, que Rosa Betania usa hoy, y como
**referencia de stack, arquitectura y forma de trabajo** al proyecto RosaBetaniaOts
(`github.com/VictorHugo1985/OT`).

Tomar a SuperCMMS como referencia NO obliga a copiarlo: cada funcionalidad se incorpora solo si
responde a una necesidad real de Rosa Betania y queda descrita en una Spec.

Para no confundirla con la Orden de Trabajo de producción de RosaBetaniaOts, en este proyecto la
orden de trabajo de mantenimiento se denomina **OTM** en documentos y código cuando haya riesgo de
ambigüedad. En la interfaz puede mostrarse como "OT".

## Principios fundamentales

### I. Arquitectura basada en datos — NO NEGOCIABLE

El modelo de datos relacional es el contrato estructural del sistema.

- Antes de implementar funcionalidad DEBE existir un modelo de datos base documentado en un
  **Diccionario de Datos** (Spec 002), con entidades, atributos, tipos, claves, nulabilidad,
  restricciones, relaciones, cardinalidades, catálogos, estados y reglas de integridad.
- La implementación NO DEBE introducir tablas, columnas ni relaciones que no estén justificadas por
  una Spec.
- Todo cambio estructural posterior DEBE incluir justificación, Spec de origen, análisis de impacto,
  actualización del Diccionario, migración versionada que preserve los datos y revisión en un pull
  request (principio XVI).

### II. El activo y su orden de trabajo como núcleo del dominio

El **Activo** y la **OTM** son las entidades centrales.

- Los activos se organizan en una jerarquía: **Ubicación → Activo → Subactivo → Repuesto**. La
  profundidad y las reglas exactas se fijan en la Spec correspondiente.
- Cada activo tiene un **estado operativo** controlado por catálogo. El estado y las OTM abiertas de
  un activo DEBEN poder consultarse de un vistazo desde el listado.
- Toda OTM DEBE estar asociada a un activo (o subactivo) y tener un **tipo** (preventiva, correctiva u
  otros definidos en Spec), un estado controlado y un responsable.
- Los mantenimientos preventivos DEBEN poder programarse de forma recurrente y generar sus OTM sin
  intervención manual.
- Los repuestos consumidos en una OTM DEBEN descontarse del inventario en la misma operación.
- Las reglas del dominio (ciclo de vida de la OTM, transiciones de estado del activo, frecuencias,
  stock mínimo) DEBEN estar documentadas en Specs antes de implementarse.

### III. Mobile-first en planta, escritorio para gestión

- Las operaciones de planta (consultar un activo, reportar una falla, ejecutar y cerrar una OTM,
  registrar el consumo de repuestos) DEBEN diseñarse **mobile-first**: controles táctiles, pocos
  pasos, formularios claros y prevención de errores.
- Los activos DEBEN poder identificarse con un **código QR** que abra su ficha o permita reportar una
  falla desde el celular.
- La administración, la planificación del mantenimiento, el inventario y los reportes PUEDEN
  aprovechar pantallas de escritorio, pero toda funcionalidad crítica DEBE seguir siendo utilizable
  en ambas.

### IV. Responsive y consistencia de interfaz

- La aplicación DEBE ser responsive y mantener consistencia en navegación, formularios, tablas,
  filtros, mensajes, estados y diálogos.
- Los estados operativos y de OTM DEBEN representarse con colores e íconos consistentes en todo el
  sistema y no depender solo del color (accesibilidad).
- La interfaz prioriza claridad y productividad sobre la decoración y se adapta al proceso real de
  mantenimiento de Rosa Betania.

### V. Alcance controlado del MVP

El MVP (Fase 1) se limita a:

1. autenticación, roles y autorización por rol;
2. ubicaciones y jerarquía de activos, con su estado operativo;
3. catálogos (tipos de activo, marcas, modelos, tipos y estados de OTM, unidades);
4. órdenes de trabajo de mantenimiento: crear, asignar, ejecutar, cerrar y anular;
5. planes de mantenimiento preventivo con generación automática de OTM;
6. reporte de fallas por QR;
7. inventario de repuestos: almacén, stock, mínimos, entradas, salidas y consumo por OTM;
8. trazabilidad y auditoría (principio IX);
9. reportes operativos básicos (OTM abiertas o vencidas, historial por activo, consumo de repuestos).

Fuera de la Fase 1 quedan, salvo Spec aprobada: mantenimiento por eventos o sensores (IoT/SCADA),
integraciones con IA, app nativa y funcionamiento sin conexión. Una funcionalidad NO DEBE
incorporarse solo porque SuperCMMS la tenga o porque sea técnicamente posible.

### VI. Seguridad y control de acceso

- La autenticación y la autorización DEBEN verificarse en el backend. Ocultar un botón NO es una
  medida de seguridad.
- Roles iniciales: **Administrador**, **Responsable de mantenimiento**, **Técnico** y **Operador**
  (reporta fallas y consulta). Las capacidades de cada rol se detallan en su Spec.
- Las operaciones sensibles (anular OTM, ajustar stock, cambiar roles, modificar catálogos) DEBEN
  tener protección explícita por rol.
- Ninguna credencial o secreto DEBE llegar al código que corre en el navegador.
- El reporte de fallas por QR sin sesión, si se habilita, DEBE limitarse a crear una solicitud, sin
  exponer otros datos, y contar con protección contra abuso.

### VII. Integridad y validación de datos

- Las reglas críticas NO DEBEN depender solo del frontend: el backend y la base de datos protegen la
  integridad (claves, UNIQUE, CHECK, NOT NULL, transacciones).
- Los movimientos de inventario DEBEN ser transaccionales: el stock nunca queda inconsistente con sus
  movimientos ni negativo, salvo que una Spec lo permita expresamente.
- Las validaciones del frontend existen para la experiencia de usuario; las del backend y la base,
  para la integridad.

### VIII. Arquitectura y entregables separados

- Backend y frontend son **entregables separados** que se construyen, prueban y despliegan de forma
  independiente.
- El frontend NO DEBE acceder directamente a la base de datos: toda operación de negocio pasa por la
  API del backend.
- El contrato entre ambos (operaciones, datos, errores, autenticación) se define en un paquete de
  contratos compartido y se documenta en las Specs antes de implementarse.
- La API DEBE poder usarla un cliente distinto de la web (por ejemplo, un MCP o una CLI en una fase
  posterior), sin duplicar reglas de negocio.

### IX. Trazabilidad y auditoría

- Todo registro de negocio DEBE indicar quién lo creó y cuándo, y quién lo modificó por última vez y
  cuándo.
- Cada activo DEBE conservar su **historial de mantenimiento**: OTM realizadas, cambios de estado y
  repuestos consumidos.
- Cada movimiento de inventario DEBE registrar usuario, fecha, cantidad, motivo y, cuando
  corresponda, la OTM asociada.
- Si se requiere un historial completo de cambios campo a campo, DEBE especificarse en una Spec.

### X. Conservación de datos

- Los datos de negocio NO DEBEN eliminarse físicamente: se retiran mediante anulación o
  inactivación.
- Un activo dado de baja conserva su historial.
- Toda política de borrado o retención DEBE definirse en una Spec propia.

### XI. Código limpio y simplicidad

- El código sigue los principios de Clean Code: nombres descriptivos, responsabilidades claras, bajo
  acoplamiento y manejo de errores consistente.
- Se elige la solución más simple que cumpla los requisitos. NO DEBEN introducirse abstracciones
  especulativas, microservicios ni infraestructura sin necesidad demostrada.
- La deuda técnica deliberada DEBE documentarse.

### XII. Migración desde SuperCMMS

- Los datos existentes en SuperCMMS (ubicaciones, activos, subactivos, repuestos, stock e
  historial de OTM) DEBEN importarse a OperacionRB en la medida en que puedan extraerse (por
  exportación o por su API).
- La importación DEBE definirse en una Spec propia: origen de cada dato, correspondencia con el
  Diccionario de Datos, tratamiento de lo que no pueda importarse y validación de cantidades antes y
  después de la carga.
- La importación DEBE poder repetirse sin duplicar registros, para ensayarla antes del paso a
  producción.
- Hasta que OperacionRB entre en producción, SuperCMMS sigue siendo la fuente de verdad operativa.

### XIII. Relación con RosaBetaniaOts

- OperacionRB es un sistema independiente de RosaBetaniaOts, con su propio repositorio, base de
  datos, usuarios y despliegue.
- Toda integración (usuarios compartidos, catálogo de máquinas o eventos de producción) DEBE
  definirse en una Spec. Hasta entonces, NINGÚN sistema accede a la base de datos del otro.

### XIV. Especificaciones antes de implementación

- Ninguna funcionalidad relevante se implementa a partir de una instrucción informal: cada módulo
  tiene una Spec con actores, historias de usuario, requisitos, reglas de negocio, casos límite y
  criterios de aceptación verificables.
- Expresiones como "debe ser rápido" o "debe ser seguro" no son criterios válidos sin una medida
  verificable.
- Las ambigüedades que cambien la solución DEBEN aclararse (`/speckit-clarify`) antes de planificar.

### XV. Pruebas y validación

- Cada cambio se valida contra la Spec que lo origina: criterios de aceptación, reglas de negocio,
  permisos, errores e integridad de datos.
- La lógica de dominio (ciclo de vida de la OTM, generación de preventivos, movimientos de stock)
  DEBE tener pruebas automatizadas.
- Un cambio no está terminado solo porque compile o porque la pantalla abra.

### XVI. Autoridad de la Constitution

- Esta Constitution prevalece sobre decisiones técnicas informales.
- Un agente de IA o colaborador que detecte una contradicción entre una Spec, un Plan o el código y
  esta Constitution DEBE señalarla, identificar los documentos implicados y pedir la decisión antes
  de continuar. NO DEBE alterar decisiones fundamentales en silencio.

## Restricciones tecnológicas

El stack y la arquitectura se alinean con RosaBetaniaOts, para compartir conocimiento, convenciones
y herramientas. Las versiones exactas y cualquier desviación se fijan en la **Spec 000 — Definición
Tecnológica**.

| Capa | Tecnología de referencia |
|---|---|
| Repositorio | Monorepo con npm workspaces y Turborepo (`apps/backend`, `apps/frontend`, `packages/contracts`) |
| Lenguaje | TypeScript en todo el proyecto; Node.js 24 |
| Backend | NestJS, autenticación con JWT en cookie gestionada por el backend, contraseñas con argon2, helmet y logs estructurados con pino |
| Persistencia | PostgreSQL con Prisma y migraciones versionadas en Git; Supabase solo como proveedor de PostgreSQL (sin Supabase Auth ni su API automática) |
| Contratos | Paquete compartido `@operacionrb/contracts` con esquemas zod |
| Frontend | React con Vite, MUI, TanStack Query, react-hook-form y React Router |
| Pruebas | Vitest (backend y frontend), Testing Library |
| Calidad | ESLint y Prettier; CI en GitHub Actions |
| Despliegue | Vercel para ambos entregables |

Reglas:

- Toda tecnología nueva DEBE justificarse en la Spec 000 antes de usarse.
- Los secretos se gestionan con variables de entorno y NUNCA se versionan.
- Los flujos automatizados del proyecto DEBEN funcionar en cualquier sistema operativo.

## Flujo de desarrollo

El proyecto sigue el desarrollo dirigido por especificaciones con Spec Kit:

Constitution → Spec 000 (Definición tecnológica) → Spec 001 (No funcionales) → Spec 002
(Diccionario de datos) → Specs funcionales → Clarificación → Plan → Tasks → Implementación →
Validación.

- Cada Spec vive en `specs/NNN-nombre/` con su `spec.md`, `plan.md` y `tasks.md`.
- Cada funcionalidad se desarrolla en una rama propia.
- Antes de fusionar un pull request que cambie una Spec, un Plan o la estructura de datos se
  verifica su compatibilidad con esta Constitution ("Constitution Check" del plan).

## Gobernanza

- **Control de cambios:** los cambios llegan a `main` mediante pull requests que **Victor Hugo
  Parada** revisa y fusiona. Sus propios cambios, incluidos los que hace un agente de IA por su
  indicación, pueden ir directamente a `main`. Un cambio está vigente cuando está en `main`.
- **Propuestas de alto impacto** (ampliar el alcance, alterar el modelo de datos, cambiar la
  arquitectura, debilitar la seguridad o romper compatibilidad) DEBEN documentar: necesidad, Specs
  afectadas, impacto en datos, backend y frontend, estrategia de migración y pruebas requeridas.
- **Versionado de esta Constitution** (semántico): MAJOR para cambios incompatibles en principios o
  gobernanza; MINOR para un principio nuevo o una ampliación sustancial; PATCH para aclaraciones.
- La Constitution define las reglas; las Specs, qué necesita el sistema; los Planes, cómo se
  implementa; las Tasks, el trabajo ejecutable. El código es consecuencia de estas decisiones.

**Version**: 1.0.0 | **Ratified**: 2026-12-14 | **Last Amended**: 2026-12-14
