# Nuevo Backlog Maestro Vigente - BUMAND (Actualizado al 10 de Noviembre de 2026)

Este documento constituye el **Backlog Maestro Único Vigente** del ecosistema **BUMAND** (`bumand-backend`, `bumand-frontend`, `bumand-movil`). El historial de lotes anteriores ya concluidos fue depurado para concentrar la ejecución en los 8 requerimientos prioritarios de corrección, estabilización e integración en tiempo real.

---

## 📋 Resumen de Estado General

| ID | Título | Ámbito | Estado |
| :--- | :--- | :--- | :--- |
| **[BKL-01]** | Historial de Permisos — Eliminación de botón redundante | Móvil (`bumand-movil`) | `[x] Completado` |
| **[BKL-02]** | Evaluación Ministerial F-03 — Corrección de guardado y convalidación | Web y Backend | `[x] Completado` |
| **[BKL-03]** | Seguridad de Cuenta y Autenticación — Cambio de contraseña y Logout | Web, Móvil y Backend | `[x] Completado` |
| **[BKL-04]** | Tarifario Institucional de Pasajes — Persistencia y montos repetidos sin deduplicación | Web, Backend y APK | `[x] Completado` |
| **[BKL-05]** | Evaluación Socioeconómica (Módulo 5) — Acciones de revisión, calificación y aprobación | Web y Backend | `[x] Completado` |
| **[BKL-06]** | Ponderaciones y Criterios de los 5 Módulos — Edición y persistencia de puntajes | Web y Backend | `[x] Completado` |
| **[BKL-07]** | Escuela de Líderes estilo Classroom — Gestión de tareas y entregas Web ↔ APK | Web, Backend y APK | `[x] Completado` |
| **[BKL-08]** | Sincronización Integral APK → Backend → Web en Tiempo Real | Móvil, Backend y Web | `[x] Completado` |
| **[BKL-09]** | Compatibilidad TypeORM v1 — Migración de `relations` a sintaxis de objeto en Justificaciones | Backend (`bumand-backend`) | `[x] Completado` |
| **[BKL-10]** | Paridad Integral Web y Móvil de Auditoría de Asistencias — Registro institucional y acciones | Web, Backend y Móvil | `[x] Completado` |
| **[BKL-11]** | Estado condicional de botones en Evaluación Ministerial F-03 | Web (`bumand-frontend`) | `[x] Completado` |
| **[BKL-12]** | Compensar el `%` de asistencia del becario en Dashboard y Extractos al aprobar permiso | Web, Backend y Móvil | `[x] Completado` |
| **[BKL-13]** | Renombrado transversal de "Supervisor" a "Mentor" en interfaces y reportes | Web, Móvil y Backend | `[x] Completado` |
| **[BKL-14]** | Notificaciones persistentes y en tiempo real de aprobación/rechazo en Tareas y Permisos | Web, Backend y Móvil | `[x] Completado` |
| **[BKL-15]** | Adjuntar lecturas (PDF y enlaces/links) en tareas de Escuela de Líderes y vista APK | Web, Backend y Móvil | `[x] Completado` |
| **[BKL-16]** | Exportación opcional a Excel junto a reportes PDF | Web (`bumand-frontend`) | `[x] Completado` |
| **[BKL-17]** | Formulario para Contabilidad y RSD con cálculo de pago líquido de pasajes | Web, Backend y Móvil | `[x] Completado` |
| **[BKL-18]** | Indicador de horas faltantes en color ROJO y tamaño grande en Historial de Asistencia | Móvil (`bumand-movil`) | `[x] Completado` |
| **[BKL-19]** | Corrección de geocerca interior y habilitación de botones "Marcar ingreso" y "Marcar salida" | Móvil (`bumand-movil`) | `[x] Completado` |
| **[BKL-20]** | Restauración del diseño y comportamiento previo de botones en pantalla móvil "Evaluación de Desempeño" | Móvil (`bumand-movil`) | `[x] Completado` |
| **[BKL-21]** | Filtrado estricto por Mentor (`supervisor` / `mentor`) para ver exclusivamente sus becarios designados | Web, Móvil y Backend | `[x] Completado` |
| **[BKL-22]** | Renombrado de formularios y reportes financieros de "Auditoría" a "Contabilidad" / "Formulario para Contabilidad y RSD" | Web y Backend | `[x] Completado` |
| **[BKL-23]** | Planillas Oficiales de Donación (Refrigerio y Transporte BUMAN-D) con Alternancia Con/Sin Firma y Firmantes Institucionales | Web y Backend | `[x] Completado` |
| **[BKL-24]** | Estabilización Crítica End-to-End: Renderizado Móvil `410x820`, Exclusión de Escuela de Líderes en Pasajes, Lecturas PDF/Enlaces y Reporte PDF Consolidado (`2820 tramos`) | Web, Backend y Móvil | `[x] Completado` |
| **[BKL-27]** | Preparación Vercel (Puppeteer Dual, Almacenamiento Dual R2/Local, Supabase SSL, Perfiles `.env`), Pago de Pasajes con/sin Multas, Excel OOXML `.xlsx` (`exceljs`) y Corrección Visual Web | Web y Backend | `[x] Completado` |
| **[BKL-28]** | Prototipo Temporal GPS C++ — Captura de Recorridos Offline/Online Pre-Login y Mapa Segmentado en Administración | Móvil, Backend y Web | `[x] Retirado (Eliminado en BKL-29)` |
| **[BKL-29]** | Eventos `"Otro"`, Combobox Buscable en Reportes, Horarios 2do Semestre + Sábado, Filtros de Seguimiento, Google Maps en Diálogos, Retiro `Semestre I - 2026` + Shadcn Select, GPS Automático en Asistencia, Pasajes 2 Puntos y Retiro `GPS C++` | Backend, Web y Móvil | `[x] Completado` |
| **[BKL-30]** | Formulario Directo QR del Mentor (`/evaluar-mentor`) y Registro Único Simplificado de Pasajes (`Ida y vuelta` por defecto, Salida libre, Tramo intermedio y Llegada con GPS) | Backend, Web y Móvil | `[x] Completado` |

---

## 🎯 Requerimientos Ejecutados

### [BKL-01] [x] Completado - Historial de Permisos (Móvil)
- **Estado**: `[x] Completado`
- **Ámbito**: Móvil (`bumand-movil`)
- **Archivos modificados**:
  - `bumand-movil/lib/modulos/asistencia/pantallas/historial-asistencia-pantalla.dart`
- **Resultado técnico**:
  - Se eliminó el botón `OutlinedButton.icon` con el texto `"Radicar Nuevo Permiso / Justificación"` y su `SizedBox` espaciador dentro de `_construirPestanaPermisos()`, además de limpiar el import innecesario de `permisos-pantalla.dart`.

---

### [BKL-02] [x] Completado - Evaluación Ministerial F-03 (Web y Backend)
- **Estado**: `[x] Completado`
- **Ámbito**: Web y Backend (`bumand-frontend`, `bumand-backend`)
- **Archivos modificados**:
  - `bumand-frontend/src/components/evaluaciones/evaluaciones-vista.tsx`
  - `bumand-frontend/src/components/evaluaciones/formulario-f03.tsx`
  - `bumand-backend/src/modulos/evaluaciones/dtos/guardar-formulario-f03.dto.ts`
  - `bumand-backend/src/modulos/evaluaciones/evaluaciones.servicio.ts`
- **Resultado técnico**:
  - **Web**: Se eliminó la sobreescritura estática `const indicesRevision = [1, 4, 7, 10]` en `cargarNominaF03`, se envió `becario_ci` hacia `<FormularioF03 />` y en el cuerpo de `POST /evaluaciones/f03/becario/${becario_id}`, se alinearon los estados `"completado"` / `"completada"`, se truncaron los textos a los límites de columnas en PostgreSQL (`pastor_nombre <= 150`, `pastor_correo <= 150`, `pastor_celular <= 30`, `iglesia_nombre <= 150`, `iglesia_direccion <= 255`) y se mostró el mensaje real de error.
  - **Backend**: Se añadieron como `@IsOptional()` en `GuardarFormularioF03Dto` los campos adicionales enviados por APK y Web (`periodo`, `periodo_id`, `frecuencia`, `compromiso`, `cargo_iglesia`, `cumplimiento`, `opinion_general`, `declaracion_ci`, `fecha_recepcion`, `estado`, `respuestas`, etc.). En `registrarFormularioF03` se corrigió la búsqueda por nombre vacío (`if (!n_bd) return false;`), se resolvió el becario por `id`, `usuario_id`, `ci` (`becario_ci`) o `nombre`, se garantizó la existencia de `PeriodoEvaluacion` y `ModuloEvaluacion` antes de insertar en `evaluaciones`, se aplicó truncado seguro de cadenas y se emitió el evento WebSocket `evaluacion_actualizada`.
  - **Verificación E2E Playwright**: Erradicación al 100% del error `Not Found` (HTTP 404); el guardado y convalidación ministerial responde HTTP 201/200 con éxito en `http://localhost:3000`.

---

### [BKL-03] [x] Completado - Seguridad de Cuenta y Autenticación (Web, Móvil y Backend)
- **Estado**: `[x] Completado`
- **Ámbito**: Web, Móvil y Backend (`bumand-frontend`, `bumand-movil`, `bumand-backend`)
- **Archivos modificados**:
  - `bumand-backend/src/modulos/usuarios/dtos/cambiar-contrasena.dto.ts`
  - `bumand-backend/src/modulos/usuarios/usuarios.servicio.ts` y `usuarios.controlador.ts`
  - `bumand-backend/src/modulos/autenticacion/jwt.estrategia.ts`, `autenticacion.controlador.ts` y `autenticacion.servicio.ts`
  - `bumand-frontend/src/components/usuarios/mi-perfil-cuenta.tsx`
  - `bumand-frontend/src/components/navegacion/menu-lateral.tsx`, `autenticacion-contexto.tsx` y `app/page.tsx`
  - `bumand-movil/lib/widgets-comunes/barra-superior-bumand.dart`
- **Resultado técnico**:
  - **Backend**: Se añadieron `@IsOptional() @IsString() confirmar_contrasena?: string;` y `correo?: string;` en `CambiarContrasenaDto` para evitar rechazos HTTP 400 con `ValidationPipe({ whitelist: true, forbidNonWhitelisted: true })`. Se incorporó resolución fallback por `correo` en `cambiarMiContrasena`, `cambiarContrasenaPropia` y `jwt.estrategia.ts`, y se añadieron `@Patch('cambiar-contrasena')`, `@Post('cambiar-contrasena')`, `@Post('cerrar-sesion')` y `@Post('logout')` en `autenticacion.controlador.ts` limpiando `fcm_token`.
  - **Web**: En `mi-perfil-cuenta.tsx` se removió `confirmar_contrasena` del payload enviado a `PATCH /usuarios/mi-perfil/contrasena` (con fallback a `/autenticacion/cambiar-contrasena`) y se mostraron mensajes en español desde `error?.mensaje || error?.message`. En `menu-lateral.tsx`, `autenticacion-contexto.tsx` y `app/page.tsx` se eliminó la condición de carrera en `<AlertDialog>`, se limpiaron todas las claves `bumand_*` de `localStorage`, se invocó `POST /autenticacion/cerrar-sesion` de forma no bloqueante y se redirigió a `/inicio-sesion` evitando pantallas en blanco.
  - **Móvil**: En `barra-superior-bumand.dart` se capturó `Navigator.of(context, rootNavigator: true)` antes de cerrar el BottomSheet, se ejecutó `await notificador.cerrarSesion()` dentro de `try/finally` y se redirigió de inmediato con `pushAndRemoveUntil` hacia `InicioSesionPantalla`.

---

### [BKL-04] [x] Completado - Tarifario Institucional de Pasajes (Web, Backend y APK)
- **Estado**: `[x] Completado`
- **Ámbito**: Web, Backend y APK (`bumand-frontend`, `bumand-backend`, `bumand-movil`)
- **Archivos modificados**:
  - `bumand-backend/src/modulos/pasajes/pasajes.servicio.ts`
  - `bumand-frontend/src/components/pasajes/gestion-tarifas.tsx` y `pasajes-vista.tsx`
  - `bumand-movil/lib/modulos/pasajes/repositorios/pasajes-repositorio.dart`
  - `bumand-movil/lib/modulos/pasajes/pantallas/declarar-recorrido-pantalla.dart`
- **Resultado técnico**:
  - **Backend**: Se normalizó `costo_bs: Number(t.costo_bs)` en `obtenerTarifas()`, `obtenerTarifasOficiales()` y `listarTodasLasTarifas()`. En `crearTarifa()` solo se cierra una tarifa previa cuando coinciden tanto `medio_transporte` como `descripcion`, permitiendo múltiples tarifas activas con idéntico monto.
  - **Web**: En `gestion-tarifas.tsx` se persistieron tarifas vía `POST /pasajes/tarifas` y `PATCH /pasajes/tarifas/:id`, suscribiéndose al evento WebSocket `pasajes_actualizados` para reflejar en vivo tarifas con montos repetidos (ej. `Bs 3.00`).
  - **Móvil**: En `pasajes-repositorio.dart` (`obtenerTarifas`) se corrigió el parseo de `costo_bs` recibido como `String` (`"3.00"`) mediante `double.tryParse` y desambiguación de nombres repetidos. En `declarar-recorrido-pantalla.dart` (`_cargarTarifas`) se reemplazó la lista con todas las tarifas activas del backend sin deduplicar por monto en `TARIFA DE LA IDA` y `TARIFA DE LA VUELTA`, manteniendo `"Otro (escribir monto)..."` al final y sincronizando `nombre`/`monto` para evitar aserciones en `DropdownButton<String>`.

---

### [BKL-05] [x] Completado - Evaluación Socioeconómica — Módulo 5 (Web y Backend)
- **Estado**: `[x] Completado`
- **Ámbito**: Web y Backend (`bumand-frontend`, `bumand-backend`)
- **Archivos modificados**:
  - `bumand-backend/src/modulos/evaluaciones/evaluaciones.controlador.ts`, `evaluaciones.servicio.ts` y `dtos/receptor-socioeconomica.dto.ts`
  - `bumand-frontend/src/components/evaluaciones/evaluacion-socioeconomica-vista.tsx`
- **Resultado técnico**:
  - **Backend**: En `procesarReceptorSocioeconomica` se resolvió el becario por `id` y `usuario_id`, se soportaron claves `"1": "A"` y `"pregunta_1": "A"`, se calculó puntaje real sobre 20 y 100 pts con semáforo y evento WebSocket `evaluacion_actualizada`. Se añadieron los endpoints `GET /evaluaciones/socioeconomica/nomina`, `PATCH|POST /evaluaciones/socioeconomica/:becario_id/revisar` y `PATCH|POST /evaluaciones/socioeconomica/:becario_id/aprobar`.
  - **Web**: En `evaluacion-socioeconomica-vista.tsx` se corrigió el desfase de columnas en `<tbody>` renderizando la 7ma columna (`Semáforo` y estado de revisión) y la 8va columna (`Acciones` con los botones `Revisar` —modal con inspección de las 26 respuestas, ajuste de puntaje sobre 20 pts, semáforo y observaciones— y `Aprobar`), conectado a la API y al WebSocket `evaluacion_actualizada`.

---

### [BKL-06] [x] Completado - Ponderaciones y Criterios de los 5 Módulos (Web y Backend)
- **Estado**: `[x] Completado`
- **Ámbito**: Web y Backend (`bumand-frontend`, `bumand-backend`)
- **Archivos modificados**:
  - `bumand-backend/src/modulos/evaluaciones/evaluaciones.controlador.ts` y `evaluaciones.servicio.ts`
  - `bumand-frontend/src/components/evaluaciones/criterios-evaluacion-tabla.tsx` y `evaluaciones-vista.tsx`
- **Resultado técnico**:
  - **Backend**: Se corrigió el cruce entre `peso_practicas` y `peso_mentor` en `evaluaciones.servicio.ts`. Se implementaron `GET /evaluaciones/estructura-calificacion` y `PUT|POST /evaluaciones/estructura-calificacion` persistidos en `configuraciones_institucionales` (`ESTRUCTURA_CALIFICACION_SEMESTRAL`), validando suma = 100 pts y sincronizando los pesos del `PeriodoEvaluacion` activo.
  - **Web**: En `criterios-evaluacion-tabla.tsx` y `evaluaciones-vista.tsx` se habilitó el modo de edición administrativa (`"Editar Puntos y Escalas de Módulos"` / `"Guardar Estructura de Puntos"`) para editar los puntajes de los 5 módulos semestrales (validando suma = `100 pts`) y sus escalas internas (`20 pts`, `15 pts`, `10 pts`, `0 pts`), persistiendo vía `PUT /evaluaciones/estructura-calificacion` y `PUT /evaluaciones/periodos/2`.

---

### [BKL-07] [x] Completado - Escuela de Líderes estilo Classroom (Web, Backend y APK)
- **Estado**: `[x] Completado`
- **Ámbito**: Web, Backend y APK (`bumand-frontend`, `bumand-backend`, `bumand-movil`)
- **Archivos modificados**:
  - `bumand-backend/src/modulos/evaluaciones/evaluaciones.controlador.ts`, `evaluaciones.servicio.ts` y `dtos/escuela-lideres.dto.ts`
  - `bumand-frontend/src/components/evaluaciones/escuela-lideres-classroom.tsx`
  - `bumand-movil/lib/modulos/evaluaciones/repositorios/evaluaciones-repositorio.dart`, `modelos/evaluacion-modelo.dart` y `detalle_evaluacion_modal.dart`
- **Resultado técnico**:
  - **Backend**: Se creó el catálogo global dinámico persistido en `configuraciones_institucionales` (`CATALOGO_TAREAS_ESCUELA_LIDERES`, inicializado con las 12 tareas canónicas) y los endpoints `GET|POST /evaluaciones/escuela-lideres/catalogo-tareas` y `PUT|POST /evaluaciones/escuela-lideres/catalogo-tareas/:numero`, sincronizando filas en `entregas_tareas_lideres` para todos los becarios y emitiendo `evaluacion_actualizada` por WebSocket. Se alinearon `EntregarTareaLideresDto`, `RevisarEntregaLideresDto` y alias de rutas (`subir-evidencia`, `entregar`, `revisar`).
  - **Web**: En `escuela-lideres-classroom.tsx` se incorporó la barra docente estilo Classroom con `"+ Crear Nueva Tarea (Todos los Becarios)"` (modal de creación/edición global) y el botón `"Enviar Tarea a APK"` / `"Publicar y Enviar Tareas a APK"`, consumiendo los endpoints de catálogo y entregas.
  - **Móvil**: En `evaluaciones-repositorio.dart`, `evaluacion-modelo.dart` y `detalle_evaluacion_modal.dart` se adaptó `obtenerTareasEscuelaLideres` para leer respuestas `Map` y `List` de `GET /api/evaluaciones/escuela-lideres/tareas` con el `becario_id` real, se alinearon `POST /api/evaluaciones/escuela-lideres/tareas/subir-evidencia` y `POST /api/evaluaciones/escuela-lideres/tareas/entregar`, y se eliminaron falsos positivos ante errores HTTP 4xx/5xx.

---

### [BKL-08] [x] Completado - Sincronización Integral APK → Backend → Web (Recepción en Tiempo Real)
- **Estado**: `[x] Completado`
- **Ámbito**: Móvil, Backend y Web (`bumand-movil`, `bumand-backend`, `bumand-frontend`)
- **Archivos modificados**:
  - `bumand-backend/src/modulos/pasajes/pasajes.servicio.ts`, `dtos/agregar-recorrido.dto.ts` y `entidades/recorrido.entidad.ts`
  - `bumand-backend/src/modulos/justificaciones/justificaciones.servicio.ts` y `src/modulos/asistencia/asistencia.servicio.ts`
  - `bumand-frontend/src/components/pasajes/pasajes-vista.tsx` y `aprobacion-pasajes.tsx`
  - `bumand-frontend/src/components/justificaciones/bandeja-justificaciones.tsx` y `auditoria-asistencia.tsx`
  - `bumand-frontend/src/components/evaluaciones/bandeja-convalidacion-administracion.tsx`, `sabana-consolidado-semestral.tsx` y `evaluaciones-vista.tsx`
  - `bumand-movil/lib/modulos/justificaciones/servicios/justificaciones-servicio.dart`
  - `bumand-movil/lib/modulos/asistencia/proveedores/asistencia-proveedor.dart`, `repositorios/asistencia-repositorio.dart` y `pantallas/asistencia-pantalla.dart`
  - `bumand-movil/lib/modulos/pasajes/repositorios/pasajes-repositorio.dart` y `pantallas/declarar-recorrido-pantalla.dart`
  - `bumand-movil/lib/modulos/evaluaciones/` (`formulario_f03_dialogo.dart`, `evaluacion-socioeconomica-pantalla.dart`, `detalle_evaluacion_modal.dart`, `evaluaciones-repositorio.dart`)
- **Resultado técnico**:
  - **Backend**: En `pasajes.servicio.ts`, `justificaciones.servicio.ts` y `asistencia.servicio.ts` se priorizó la búsqueda del becario por `{ usuario_id }` antes que `{ id }`, se habilitó la auto-creación de perfil `Becario` si no existe, se incluyeron las relaciones `['becario', 'becario.usuario', 'becario.lugar_practica']` en las consultas administrativas y se amplió a `text` / `@MaxLength(2000)` los campos `apoyo_realizado` y `calles_declaradas` en recorridos.
  - **Web**: Se conectaron `pasajes-vista.tsx`, `aprobacion-pasajes.tsx` (mostrando formularios `borrador` recibidos desde la APK con el badge `"En Curso (APK)"`), `bandeja-justificaciones.tsx`, `auditoria-asistencia.tsx`, `bandeja-convalidacion-administracion.tsx` y `sabana-consolidado-semestral.tsx` a la API y eventos WebSocket en vivo (`pasajes_actualizados`, `justificacion_actualizada`, `asistencia_actualizada`, `evaluacion_actualizada`).
  - **Móvil**: En permisos/justificaciones, `cola_offline` solo se activa por fallo real de red (no ante HTTP 4xx/5xx); en asistencia se envía `lugar_practica_id` evitando `409 Conflict`; en pasajes se envían recorridos de ida y vuelta a `POST /api/pasajes/recorridos` truncando `apoyo_realizado` a 250 caracteres sin ocultar errores HTTP; en evaluaciones F-03 y socioeconómica se empaquetaron campos en `campos_formulario`, se usó el ID real del usuario autenticado y se propagaron errores HTTP reales.

---

### [BKL-09] [x] Completado - Compatibilidad TypeORM v1 en Justificaciones (Backend)
- **Estado**: `[x] Completado`
- **Ámbito**: Backend (`bumand-backend`)
- **Archivos modificados**:
  - `bumand-backend/src/modulos/justificaciones/justificaciones.servicio.ts`
- **Resultado técnico**:
  - Se erradicó el error `TypeORMError: String-array "relations" syntax was removed. Use object syntax instead, e.g. relations: { profile: true, posts: true }` en `GET /api/justificaciones/mis-justificaciones`.
  - Se migraron todas las llamadas `relations: [...]` de arrays de strings a la sintaxis canónica de objetos de TypeORM v1 (`relations: { becario: { usuario: true, lugar_practica: true } }`).
  - Verificado en vivo mediante suite Playwright respondiendo HTTP 200 OK con 0 excepciones en consola.

---

### [BKL-10] [x] Completado - Paridad Integral Web y Móvil de Auditoría de Asistencias
- **Estado**: `[x] Completado`
- **Ámbito**: Web, Backend y Móvil (`bumand-frontend`, `bumand-backend`, `bumand-movil`)
- **Archivos modificados**:
  - `bumand-backend/src/modulos/asistencia/asistencia.controlador.ts`, `asistencia.servicio.ts`, `dtos/revisar-asistencia.dto.ts`
  - `bumand-frontend/src/components/asistencia/auditoria-asistencia.tsx`, `dialogo-justificar-falta.tsx`, `next.config.ts`, `cliente-api.ts`
  - `bumand-movil/lib/modulos/asistencia/` (`modelos/registro-auditoria-asistencia-modelo.dart`, `widgets/auditoria-asistencia-vista.dart`, `widgets/detalle_asistencia_modal.dart`, `pantallas/historial-asistencia-pantalla.dart`, `proveedores/asistencia-proveedor.dart`, `repositorios/asistencia-repositorio.dart`)
  - `bumand-movil/lib/modulos/justificaciones/` (`pantallas/solicitar-justificacion-dialogo.dart`, `servicios/justificaciones-servicio.dart`)
- **Resultado técnico**:
  - **Backend**: Endpoint `PATCH /api/asistencia/:id/aprobar-administracion` implementado con convalidación, exención de multa y registro de observaciones del administrador. Manejo resiliente de registros semilla institucionales.
  - **Web**: Vista de Auditoría con tarjeta de `Jhoselin Pamela Mamani Choque` visible y verificada (`Escuela de Líderes`, `14:50 -> 17:30`, `2.67 hrs computadas`, `Distancia: 18m`, badge `Tardanza`, badge `Multa Escuela de Líderes: Bs 20.00 (20m)`, `✓ Verificado presencial`). Acciones operativas `👁 Ver detalle` georreferenciado, `Aprobar por Administración` (HTTP 200 y exención de multa) y `Justificar` contextual integradas y comprobadas al 100% con Playwright.
  - **Móvil**: Vista `AuditoriaAsistenciaVista` y modelo `RegistroAuditoriaAsistencia` con paridad total de datos institucionales, badges de anomalías y multas, modal de detalle satelital `DetalleAsistenciaModal`, diálogo de justificación con prellenado de becario e incidencia, y botón `Aprobar por Administración`. `flutter analyze` validado con 0 errores.

---

### [BKL-11] [x] Completado - Estado condicional de botones en Evaluación Ministerial F-03 (Web)
- **Estado**: `[x] Completado`
- **Ámbito**: Web (`bumand-frontend`)
- **Archivos modificados**:
  - `bumand-frontend/src/components/evaluaciones/evaluaciones-vista.tsx`
- **Resultado técnico**:
  - **UX Condicional Paritaria**: Se homologó la celda de acciones de la tabla de Evaluación Pastoral F-03 con el diseño canónico de `evaluacion-socioeconomica-vista.tsx`. Encabezado alineado a la derecha (`text-right`) y celda con flexbox (`flex items-center justify-end gap-1.5 flex-wrap`).
  - **Botón 'Revisar'**: Botón independiente `variant="outline"` (`border-[#00ABBD] text-[#035683] hover:bg-[#00ABBD]/10 rounded-xl text-xs font-bold`) con icono `<Eye className="w-3.5 h-3.5 text-[#00ABBD]" />` que abre directamente el modal `FormularioF03` para inspección y edición detallada.
  - **Estado Condicional 'Aprobado' vs 'Aprobar'**:
    - Si `esEvaluado`: Renderiza un `<Badge variant="outline">` interactivo (`border-emerald-400 bg-emerald-50 text-emerald-800 font-bold text-[11px] rounded-full inline-flex items-center gap-1 cursor-pointer hover:bg-emerald-100`) con `<ShieldCheck className="w-3.5 h-3.5 text-emerald-600" />` y etiqueta `Aprobado` que permite re-evaluar al hacer clic.
    - Si `!esEvaluado`: Renderiza un `<Button size="sm">` directo (`bg-emerald-600 hover:bg-emerald-700 text-white rounded-xl text-xs font-bold inline-flex items-center gap-1.5 shadow-2xs cursor-pointer`) con `<ShieldCheck className="w-3.5 h-3.5 text-white" />` (o `<Loader2 className="w-3.5 h-3.5 animate-spin text-white" />` durante la petición) y etiqueta `Aprobar`.
  - **Función `aprobarDirectamenteF03`**: Realiza la aprobación inmediata despachando `POST /evaluaciones/f03/becario/${becario_id}` con rúbrica por defecto calculada mediante `generarCamposFormularioF03Individual` y puntaje (19.0 pts por defecto si no posee previo), actualiza el estado local de `nomina_f03` a `completada` y emite notificación de éxito con Sonner Toast.
  - **Compilación Certificada**: `npm run build` en `bumand-frontend` superado con `0` errores de TypeScript y Next.js 16 (Turbopack).

---

## ✅ Verificaciones Reportadas por los Equipos de Implementación
- **Backend (`bumand-backend`)**: `npm run build` ejecutado con `0` errores (`webpack 5.106.2 compiled successfully`).
- **Frontend Web (`bumand-frontend`)**: `npm run build` ejecutado con `0` errores (código de salida `0`, Next.js Turbopack).
- **App Móvil (`bumand-movil`)**: `flutter analyze` ejecutado con resultado `No issues found!` (código de salida `0`).

---

## 🚀 Requerimientos Ejecutados (Lote BKL-12 a BKL-19)

### [BKL-12] [x] Completado - Compensación de `%` de asistencia al aprobar permiso (Web, Backend y Móvil)
- **Estado**: `[x] Completado`
- **Ámbito**: Web, Backend y Móvil (`bumand-frontend`, `bumand-backend`, `bumand-movil`)
- **Archivos modificados**:
  - `bumand-backend/src/modulos/justificaciones/justificaciones.servicio.ts`, `src/modulos/dashboard/dashboard.modulo.ts`, `dashboard.servicio.ts`, `src/modulos/asistencia/asistencia.servicio.ts`
  - `bumand-frontend/src/servicios/asistencia.servicio.ts`, `src/components/panel-control/panel-control-vista.tsx`, `src/components/asistencia/historial-asistencia-becario.tsx`, `src/components/justificaciones/bandeja-justificaciones.tsx`
  - `bumand-movil/lib/modulos/asistencia/repositorios/asistencia-repositorio.dart`, `lib/modulos/inicio/pantallas/inicio-pantalla.dart`
- **Resultado técnico**:
  - **Backend**: `compensarAsistenciaPorPermiso` invocado en `crear`, `resolver` y `aprobarAdministracion` convalidando `RegistroAsistencia` (`dentro_de_horario = true`, `minutos_retraso = 0`, `validado = true`, `horas_computadas = 4.0`). `DashboardServicio` y `AsistenciaServicio` cruzan permisos aprobados para mantener `tasa_puntualidad` al 100% y exponer `dias_permiso_aprobado` y `horas_compensadas_permiso`.
  - **Web y Móvil**: `obtenerExtractoMensualAsistencia` y `ExtractoMensualAsistencia.desdeMapa` compensan al 100% los días con permiso aprobado, mostrando el indicador en Dashboard, Historial y tarjeta `"Mi Asistencia y Puntualidad"`.

### [BKL-13] [x] Completado - Renombrado transversal de "Supervisor" a "Mentor" (Web, Móvil y Backend)
- **Estado**: `[x] Completado`
- **Ámbito**: Web, Móvil y Backend (`bumand-frontend`, `bumand-movil`, `bumand-backend`)
- **Archivos modificados**:
  - `bumand-backend/src/modulos/pdf/pdf.servicio.ts`, `evaluaciones/evaluaciones.servicio.ts`, `evaluaciones/dtos/escuela-lideres.dto.ts`, `justificaciones/justificaciones.servicio.ts`
  - `bumand-frontend/src/` (componentes de `evaluaciones/`, `asistencia/`, `pasajes/`, `justificaciones/`, `panel-control/`, `usuarios/`, `navegacion/`, `lib/generador-pdf-cliente.ts`, `lib/errores.ts`, `inicio-sesion/page.tsx`)
  - `bumand-movil/lib/` (16 archivos UI de `inicio`, `asistencia`, `evaluaciones`, `pasajes`, `permisos`, `refrigerios`, `devocionales`, `eventos`, `seguimiento`, `codigos-error.dart`)
- **Resultado técnico**:
  - Reemplazados todos los textos visibles `"Supervisor"` / `"Supervisores"` por `"Mentor"` / `"Mentores"` en interfaces y reportes, manteniendo intactos los enums y claves internas (`'supervisor'`, `revisado_supervisor`, `observacion_supervisor`).

### [BKL-14] [x] Completado - Notificaciones persistentes y en tiempo real (Web, Backend y Móvil)
- **Estado**: `[x] Completado`
- **Ámbito**: Web, Backend y Móvil (`bumand-frontend`, `bumand-backend`, `bumand-movil`)
- **Archivos modificados**:
  - `bumand-backend/src/modulos/notificaciones/dtos/crear-notificacion.dto.ts`, `notificaciones.servicio.ts`, `justificaciones/justificaciones.modulo.ts`, `justificaciones.servicio.ts`, `evaluaciones/evaluaciones.servicio.ts`
  - `bumand-frontend/src/components/evaluaciones/escuela-lideres-classroom.tsx`
  - `bumand-movil/lib/widgets-comunes/barra-superior-bumand.dart`, `lib/modulos/notificaciones/modelos/notificacion-modelo.dart`, `notificaciones-pantalla.dart`, `lib/modulos/evaluaciones/widgets/detalle_evaluacion_modal.dart`
- **Resultado técnico**:
  - Persistencia en BD y emisión WebSocket (`justificacion_actualizada` y `evaluacion_actualizada`) al aprobar o rechazar/observar permisos y tareas de Escuela de Líderes. En Web se añadió `"Rechazar / Observar Tarea"` y en Móvil badge rojo en barra superior, chips `"Aprobado"` / `"Rechazado / Observado"` y banner de reentrega.

### [BKL-15] [x] Completado - Adjuntar lecturas (PDF y enlaces) en Escuela de Líderes (Web, Backend y Móvil)
- **Estado**: `[x] Completado`
- **Ámbito**: Web, Backend y Móvil (`bumand-frontend`, `bumand-backend`, `bumand-movil`)
- **Archivos modificados**:
  - `bumand-backend/src/modulos/evaluaciones/dtos/escuela-lideres.dto.ts`, `evaluaciones.servicio.ts`, `evaluaciones.controlador.ts`
  - `bumand-frontend/src/components/evaluaciones/escuela-lideres-classroom.tsx`
  - `bumand-movil/lib/modulos/evaluaciones/modelos/evaluacion-modelo.dart`, `lib/modulos/evaluaciones/widgets/detalle_evaluacion_modal.dart`
- **Resultado técnico**:
  - Endpoint `POST /evaluaciones/escuela-lideres/catalogo-tareas/subir-lectura` y persistencia de `lecturas_pdf` y `enlaces_lectura`. En Web se integró la sección `"Material de Lectura y Enlaces para la APK"` y en Móvil `"📚 Material de Lectura y Enlaces"` con visor/verificador HTTP y copia al portapapeles.

### [BKL-16] [x] Completado - Exportación opcional a Excel junto a reportes PDF (Web)
- **Estado**: `[x] Completado`
- **Ámbito**: Web (`bumand-frontend`)
- **Archivos modificados**:
  - `bumand-frontend/src/lib/generador-excel-cliente.ts` (nuevo)
  - `bumand-frontend/src/components/pasajes/aprobacion-pasajes.tsx`, `pasajes-vista.tsx`, `evaluaciones/sabana-consolidado-semestral.tsx`, `asistencia/auditoria-asistencia.tsx`, `historial-asistencia-becario.tsx`, `reportes/visor-reportes-pdf.tsx`
- **Resultado técnico**:
  - Generador `.xls` UTF-8 con BOM (`descargarExcelInstitucional`, `exportarFormularioContabilidadRsdExcel`, `exportarSabanaEvaluacionesExcel`, `exportarAuditoriaAsistenciaExcel`) y botones `"Exportar Excel"` junto a los botones PDF.

### [BKL-17] [x] Completado - Formulario para Contabilidad y RSD con pago líquido de pasajes (Web, Backend y Móvil)
- **Estado**: `[x] Completado`
- **Ámbito**: Web, Backend y Móvil (`bumand-frontend`, `bumand-backend`, `bumand-movil`)
- **Archivos modificados**:
  - `bumand-backend/src/modulos/pasajes/pasajes.modulo.ts`, `pasajes.servicio.ts`, `src/modulos/pdf/pdf.modulo.ts`, `pdf.servicio.ts`
  - `bumand-frontend/src/servicios/pasajes.servicio.ts`, `src/components/pasajes/aprobacion-pasajes.tsx`, `pasajes-vista.tsx`, `src/lib/generador-pdf-cliente.ts`, `src/components/reportes/visor-reportes-pdf.tsx`
  - `bumand-movil/lib/modulos/pasajes/modelos/solicitud-pasaje-modelo.dart`, `pantallas/pasajes-pantalla.dart`, `detalle-historial-pasaje-pantalla.dart`, `lib/modulos/asistencia/pantallas/historial-asistencia-pantalla.dart`
- **Resultado técnico**:
  - Enriquecimiento de solicitudes con `multas_asistencia_bs` y `monto_liquido_pagable`, reportes PDF/Excel titulados `"FORMULARIO PARA CONTABILIDAD Y RSD"` y desglose en Web y Móvil de `Reembolso 80%`, `(-) Descuento por Multas` y `Líquido Pagable (Neto)`.

### [BKL-18] [x] Completado - Indicador de horas faltantes en ROJO y tamaño grande (Móvil)
- **Estado**: `[x] Completado`
- **Ámbito**: Móvil (`bumand-movil`)
- **Archivos modificados**:
  - `bumand-movil/lib/modulos/asistencia/pantallas/historial-asistencia-pantalla.dart`, `detalle-extracto-asistencia-pantalla.dart`
- **Resultado técnico**:
  - Banner rojo (`#FEE2E2`, borde `#EF4444`, texto `#DC2626`, `fontSize: 16`, `w800`, `Poppins`) con `"¡Le faltan X.XX horas para cumplir las 36 hrs!"`.

### [BKL-19] [x] Completado - Corrección de geocerca interior y botones de Asistencia (Móvil)
- **Estado**: `[x] Completado`
- **Ámbito**: Móvil (`bumand-movil`)
- **Archivos modificados**:
  - `bumand-movil/lib/modulos/asistencia/pantallas/asistencia-pantalla.dart`, `repositorios/asistencia-repositorio.dart`, `proveedores/asistencia-proveedor.dart`
- **Resultado técnico**:
  - Radio mínimo `150.0` m, margen `posicion.accuracy.clamp(0.0, 120.0)`, fallback Sede Central Diaconía El Alto, re-evaluación automática al cargar perfil/lugar y habilitación de botones `"Marcar ingreso"` y `"Marcar salida"` con aviso informativo en deriva interior.

---

## 🚀 Requerimientos Ejecutados (Lote BKL-20 a BKL-22)

### [BKL-20] [x] Completado - Restauración de botones en Evaluación de Desempeño (Móvil)
- **Estado**: `[x] Completado`
- **Ámbito**: Móvil (`bumand-movil`)
- **Archivos modificados**:
  - `bumand-movil/lib/modulos/evaluaciones/pantallas/evaluaciones-pantalla.dart`
- **Resultado técnico**:
  - En `_construirTarjetaModulo`, se eliminó el doble botón `BotonesAccionEvaluacion` (`Revisar` + `Completado/Enviado/Evaluar QR`) y se restauró la fila inferior previa: texto `"Módulo receptor 0$numero"` a la izquierda y `Row` con `accion` (`Ver formulario`, `Subir documentos`, `Acceso QR`, `Ver tareas`, `Abrir cuestionario`) + `Icons.chevron_right` a la derecha, manteniendo la apertura por toque en la tarjeta (`_abrirModuloReceptor`).

### [BKL-21] [x] Completado - Filtrado estricto por Mentor para ver exclusivamente sus becarios designados (Web, Móvil y Backend)
- **Estado**: `[x] Completado`
- **Ámbito**: Web, Móvil y Backend (`bumand-frontend`, `bumand-movil`, `bumand-backend`)
- **Archivos modificados**:
  - `bumand-backend/src/utilidades/filtro-mentor.utilidad.ts` (nuevo), `src/datos/semilla-datos.constantes.ts`, `semilla.servicio.ts`, `src/modulos/autenticacion/` (`jwt.estrategia.ts`, `roles.guardia.ts`, `autenticacion.servicio.ts`), `becarios/`, `pasajes/`, `asistencia/`, `justificaciones/`, `evaluaciones/`, `practicas/`, `dashboard/`
  - `bumand-frontend/src/lib/filtro-mentor.ts` (nuevo), `src/components/ui/insignia-becarios-designados.tsx` (nuevo), `src/components/pasajes/`, `asistencia/`, `justificaciones/`, `evaluaciones/`
  - `bumand-movil/lib/nucleo/utilidades/filtro-mentor.dart` (nuevo), `lib/modulos/pasajes/`, `asistencia/`, `justificaciones/`, `evaluaciones/`, `inicio/`, `devocionales/`
- **Resultado técnico**:
  - **Backend**: Helper `filtro-mentor.utilidad.ts` y sincronización `sincronizarSupervisoresYBecariosDesignados()` en `onModuleInit()`. Soporte completo para rol `'supervisor'` y `'mentor'`, restringiendo estrictamente todas las consultas de Becarios, Pasajes, Asistencia, Permisos/Justificaciones, Evaluaciones, Prácticas y Dashboard a `becario.supervisor_id === usuario.id`.
  - **Web**: Helper `filtro-mentor.ts` (`usarBecariosDesignadosMentor`, `filtrarListaParaMentor`) e insignia `InsigniaBecariosDesignados` (`"Mostrando tus becarios designados"`) aplicados en Pasajes, Asistencia, Permisos/Justificaciones y Evaluaciones.
  - **Móvil**: Helper `FiltroMentor` (`esRolMentor`, `obtenerIdsBecariosAsignados`, `filtrarParaMentor`) aplicado en Pasajes, Asistencia/Multas, Permisos/Justificaciones, Evaluaciones (Módulo 3) y Devocionales, con badges informativos de becarios designados.

### [BKL-22] [x] Completado - Renombrado de formularios y reportes financieros a Contabilidad / Formulario para Contabilidad y RSD (Web y Backend)
- **Estado**: `[x] Completado`
- **Ámbito**: Web y Backend (`bumand-frontend`, `bumand-backend`; verificado sin ocurrencias financieras en `bumand-movil`)
- **Archivos modificados**:
  - `bumand-backend/src/modulos/pdf/pdf.controlador.ts`, `pdf.servicio.ts`
  - `bumand-frontend/src/components/asistencia/auditoria-asistencia.tsx`, `src/lib/generador-pdf-cliente.ts`, `src/lib/generador-excel-cliente.ts`, `src/servicios/pdf.servicio.ts`
- **Resultado técnico**:
  - **Backend**: Renombrados encabezados, títulos, códigos, etiquetas y nombres de archivo generados (`Formulario_Contabilidad_RSD_BUMAND_*.pdf`, `Formulario_Contabilidad_Pasajes_*.pdf`, `Formulario_Contabilidad_Recorridos_*.pdf`, `Formulario_Contabilidad_Refrigerios_*.pdf`) a **Formulario para Contabilidad y RSD**, manteniendo `/pdf/consolidado-auditoria` por compatibilidad y añadiendo los alias `/pdf/consolidado-contabilidad` y `/pdf/formulario-contabilidad`.
  - **Web**: Actualizados botones (`"Extraer Reporte PDF para Contabilidad"`), encabezados PDF (`INFORME OFICIAL DE CONTABILIDAD`), parámetros, columna `"Observaciones Contables"`, subtítulos Excel (`Contabilidad Institucional BUMAND`) y descarga `Consolidado_Contabilidad_BUMAND.pdf`.

### [BKL-23] [x] Completado - Planillas Oficiales de Donación (Refrigerio y Transporte BUMAN-D) con Alternancia Con/Sin Firma y Firmantes Institucionales (Web y Backend)
- **Estado**: `[x] Completado`
- **Ámbito**: Web y Backend (`bumand-frontend`, `bumand-backend`)
- **Archivos modificados / creados**:
  - **Backend (`bumand-backend`)**: `src/modulos/pdf/pdf.servicio.ts`, `src/modulos/pdf/pdf.controlador.ts`, `src/modulos/pdf/pdf.servicio.spec.ts`
  - **Frontend (`bumand-frontend`)**: `src/servicios/rutas-api.constantes.ts`, `src/servicios/pdf.servicio.ts`, `src/components/reportes/selector-planilla-donacion.tsx` (nuevo), `src/components/reportes/visor-reportes-pdf.tsx`, `src/components/refrigerios/control-refrigerios.tsx`, `src/components/pasajes/aprobacion-pasajes.tsx`
- **Resultado técnico**:
  - **Backend**: Implementados los endpoints `GET /pdf/donacion-refrigerio` y `GET /pdf/donacion-transporte` con separación de columnas `NOMBRES` / `APELLIDOS` ordenada alfabéticamente, cálculo del 80% sin multas sobre nómina completa, receptor único en refrigerios, parámetro `con_firma=true|false` para alternancia con/sin firma y catálogo de 3 firmantes institucionales: Ruth Alesandra Choque Huanca, Pamela Sanchez Cachi y Samuel Martín Durán Baspineiro. Verificado con `7 passed` en Jest y `npm run build` OK.
  - **Frontend**: Integradas rutas y servicio PDF para las planillas oficiales de donación, componente `selector-planilla-donacion.tsx` y controles en `visor-reportes-pdf.tsx`, `control-refrigerios.tsx` y `aprobacion-pasajes.tsx`. Verificado con `npm run build` OK.

### [BKL-24] [x] Completado - Estabilización Crítica End-to-End: Renderizado Móvil, Exclusión de Escuela de Líderes en Pasajes, Lecturas PDF/Enlaces y Reporte PDF Consolidado (Web, Backend y Móvil)
- **Estado**: `[x] Completado`
- **Ámbito**: Web, Backend y Móvil (`bumand-frontend`, `bumand-backend`, `bumand-movil`)
- **Archivos modificados**:
  - **Móvil (`bumand-movil`)**: `lib/modulos/asistencia/pantallas/historial-asistencia-pantalla.dart`, `lib/modulos/pasajes/pantallas/declarar-recorrido-pantalla.dart`, `lib/modulos/evaluaciones/repositorios/evaluaciones-repositorio.dart`, `lib/modulos/evaluaciones/modelos/evaluacion-modelo.dart`, `lib/modulos/evaluaciones/detalle_evaluacion_modal.dart`, `lib/nucleo/utilidades/descargador_archivo_*.dart`
  - **Backend (`bumand-backend`)**: `src/modulos/pdf/pdf.servicio.ts`, `src/modulos/evaluaciones/dtos/escuela-lideres.dto.ts`, `src/modulos/evaluaciones/evaluaciones.servicio.ts`, `src/modulos/pasajes/pasajes.servicio.ts`, `src/modulos/pasajes/dtos/agregar-recorrido.dto.ts`, `src/modulos/pasajes/pasajes.servicio.spec.ts`
  - **Frontend (`bumand-frontend`)**: `src/components/evaluaciones/escuela-lideres-classroom.tsx`, `src/components/pasajes/registro-recorrido.tsx`, `src/components/pasajes/pasajes-vista.tsx`, `src/components/pasajes/aprobacion-pasajes.tsx`, `src/components/pasajes/historial-paradas-estudiante.tsx`, `src/servicios/cliente-api.ts`, `src/lib/generador-pdf-cliente.ts`
- **Resultado técnico**:
  - **Móvil (`bumand-movil`)**:
    - `historial-asistencia-pantalla.dart`: Corrección de crash `RenderFlex` (`Row -> Expanded(Row) -> Expanded`) y overflow en viewport `410x820` que causaba pantalla gris, freeze y bucle `mouse_tracker.dart:199:12` en `Mi historial -> Pasajes` (verificado con `0` errores).
    - `declarar-recorrido-pantalla.dart`: Eliminación de `Escuela de Líderes` del reembolso de pasajes en `Tipo de actividad`, dejando únicamente `Prácticas` y `Acciones de Servicio`.
    - `evaluaciones-repositorio.dart`, `evaluacion-modelo.dart`, `detalle_evaluacion_modal.dart` y `descargador_archivo_*.dart`: Timeout `12s`, recarga manual y renderizado/apertura de lecturas PDF y enlaces en `Aula Virtual · Escuela de Líderes`.
  - **Backend (`bumand-backend`)**:
    - `pdf.servicio.ts`: Bloque `try/finally` cerrando Chromium, `timeout: 120000` y consolidado liviano para `> 400` tramos en `GET /pdf/pasajes-general` (`2820 tramos` renderizados en `1.3 s` con HTTP `200 OK`, erradicando `TimeoutError: 30000ms`), además de exclusión de `Escuela de Líderes` en reportes PDF de transporte.
    - `escuela-lideres.dto.ts` y `evaluaciones.servicio.ts`: Alias compatibles `@IsOptional()` y persistencia completa de `lecturas_pdf` y `enlaces_lectura` en PostgreSQL (`PUT 200 OK`, cero `400`).
    - `pasajes.servicio.ts` y `agregar-recorrido.dto.ts`: Helper `esActividadReembolsablePasaje` con rechazo HTTP `400` para `Escuela de Líderes` y actualización de `pasajes.servicio.spec.ts` (`3 suites, 59/59 passed`).
  - **Frontend (`bumand-frontend`)**:
    - `escuela-lideres-classroom.tsx`: Payload alineado al DTO sin `catch {}` silenciosos y refresco inmediato desde BD.
    - `pasajes/` (`registro-recorrido.tsx`, `pasajes-vista.tsx`, `aprobacion-pasajes.tsx`, `historial-paradas-estudiante.tsx`): Exclusión de `Escuela de Líderes` del reembolso del 80%.
    - `cliente-api.ts` y `generador-pdf-cliente.ts`: `AbortController` real con `tiempo_espera_ms = 90000`.

### [BKL-25] [x] Completado - Renombrado RSD, botón Refrigerios, `/uploads/` estático, entrada 14:30 y Reporte Asistencia Escuela de Líderes (Backend, Web y Móvil)
- **Detalle**:
  - **Renombrado `SRD → RSD`**: Reemplazo íntegro en Backend (`pdf.controlador.ts`, `pdf.servicio.ts`), Frontend (`aprobacion-pasajes.tsx`, `pasajes-vista.tsx`, `visor-reportes-pdf.tsx`, `generador-excel-cliente.ts`, `generador-pdf-cliente.ts`) y backlog (`0` ocurrencias restantes de `SRD`).
  - **Móvil (`bumand-movil`)**:
    - `declarar-recorrido-pantalla.dart`: Botón fijo **"Refrigerios de Escuela de Líderes (Confirmar recojo / Rendir)"** colocado directamente debajo de `Tipo de actividad` (`Prácticas | Acciones de Servicio`), sin rehabilitar reembolso de pasajes para Escuela de Líderes.
    - `detalle_evaluacion_modal.dart`: Modal **"Material PDF de Lectura"** con `Wrap` responsivo sin recorte en pantalla angosta, descarga verificada `HTTP 200 OK`.
    - `asistencia-pantalla.dart` y `historial-asistencia-pantalla.dart`: Unificación de hora oficial de entrada a **`14:30`** para Escuela de Líderes.
  - **Backend (`bumand-backend`)**:
    - `main.ts`: `NestExpressApplication` con `useStaticAssets` en `/uploads/` y `/api/uploads/` + cabeceras CORS (`Access-Control-Allow-Origin: *`), eliminando `404 Cannot GET /uploads/escuela-lideres/...pdf`.
    - `pdf.controlador.ts`, `pdf.servicio.ts` y `pdf.servicio.spec.ts`: Nuevo endpoint **`GET /pdf/asistencia-escuela-lideres`** con nómina completa de todos los becarios, entrada oficial **`14:30`** en todo campo y enlace real con **Permisos/Justificaciones** y **Multas (Bs)** (`60/60` pruebas unitarias en verde).
  - **Frontend (`bumand-frontend`)**:
    - `visor-reportes-pdf.tsx`: Botón **"Asistencia Escuela de Líderes"** (en reemplazo de *"Acta de Evento"*) y **"Formulario Contabilidad y RSD"**.
    - `auditoria-asistencia.tsx`: Botón directo **"Asistencia Escuela de Líderes"** en cabecera y auto-configuración de `14:30–17:30` al registrar asistencia manual de Escuela de Líderes.

### [BKL-26] [x] Completado - Enlace Web Mentor ↔ App Móvil para Versículos, Devocionales y Citas de Seguimiento (Backend, Web y Móvil)
- **Detalle**:
  - **Backend (`devocionales.controlador.ts`, `devocionales.servicio.ts`)**: Habilitado `POST /devocionales` también para Mentores/Supervisores (con notificación inmediata `devocional_mentor`), inclusión del pasaje bíblico en notificaciones de citas y retroalimentación pastoral, y emisión en tiempo real.
  - **Frontend (`registro-devocionales.tsx`)**: Alineación estricta del payload de `POST /api/devocionales/citas` al DTO (erradicando `HTTP 400` oculto por `catch {}`), mapeo real de `mis-supervisados` y `citas` desde PostgreSQL y botón + modal **"Enviar Versículo / Devocional"** directo al becario.
  - **Móvil (`cita-seguimiento-modelo.dart`, `devocionales-repositorio.dart`, `devocionales-pantalla.dart`)**: Lectura de `supervisor.nombre` y `becario.usuario.nombre`, eliminación del fallback de semillas falsas (*"Pastor Marcos Quispe"*) ante `HTTP 200`, botón de actualización manual y acción **"Meditar este versículo"** en citas del mentor (verificado E2E en vivo).

### [BKL-27] [x] Completado - Preparación Vercel, Pago de Pasajes Descontando Multas, Excel OOXML (`.xlsx`) y Corrección Visual Web (Backend y Web)
- **Estado**: `[x] Completado`
- **Ámbito**: Web y Backend (`bumand-frontend`, `bumand-backend`)
- **Detalle**:
  - **Preparación Vercel (`bumand-backend` y `bumand-frontend`)**:
    - **Backend Webpack multi-entry & Serverless**: Compilación multi-entry hacia `dist/main.js` y `dist/vercel.js`, handler `api/index.js`, `vercel.json` (sin `"memory"`, con `buildCommand`, `functions["api/index.js"]` `maxDuration: 60`, `includeFiles: "dist/**"` y `rewrites`), `src/bootstrap-app.ts`, `src/vercel.ts` (`app.init()` sin `listen()`), y endpoint liviano `GET /health` (`/api/health`) sin Puppeteer ni DB.
    - **Puppeteer Dual (`NavegadorPdfServicio`)**: Modos `cloud` (con `@sparticuz/chromium` pre-empaquetado de `66.8 MB` en `node_modules/@sparticuz/chromium/bin` sin descargas externas en runtime + `puppeteer-core` en carga diferida/lazy) y `local`, cola de concurrencia estricta `1` (`cola_ejecucion`), bloqueo de recursos externos HTTP/HTTPS en modo nube, flags `--no-sandbox`, `--disable-setuid-sandbox`, `--disable-dev-shm-usage`, `--disable-gpu`, y cierre garantizado en `try/finally`.
    - **Almacenamiento Dual Cloudflare R2 / Local (`AlmacenamientoServicio`)**: Soporte `@aws-sdk/client-s3` (modo `r2`) y disco local (modo `local`), endpoints `GET /uploads/:carpeta/:nombre` y `/api/uploads/:carpeta/:nombre` con CORS `*` (`cross-origin`) y protección anti path-traversal (`sanitizarSegmento` + `path.resolve`), y migración de subidas de `diskStorage` a `memoryStorage()` (límite 15MB).
    - **Supabase Pooler IPv4, Cold Start y Perfiles `.env`**: Configuración SSL condicional y pool `extra` en `TypeOrmModule.forRootAsync`, Swagger deshabilitado en Vercel (`SWAGGER_ENABLED=false`) y logger reducido en `src/vercel.ts`, `.env.vercel` actualizado al Pooler IPv4 verificado de Supabase (`aws-1-us-east-1.pooler.supabase.com:6543`, usuario `postgres.wbrksoasajpzqlojuele`), y perfiles separados `.env.desktop` y `.env.vercel` protegidos en `.gitignore`.
  - **Opción de Cálculo de Pago de Pasajes Descontando Multas**:
    - **Backend**: Nuevo endpoint `GET /pasajes/calculo-pago` con aritmética exacta de centavos (`descontar_multas` default `'true'`) y parámetro `?descontar_multas=true|false` en PDFs de transporte y contabilidad (`donacion-transporte` default `false`, `pasajes-general`, `consolidado-auditoria`, `consolidado-contabilidad` y `formulario-contabilidad` default `true`).
    - **Frontend**: Controles UI y conexión al API en `aprobacion-pasajes.tsx`, `selector-planilla-donacion.tsx` y `visor-reportes-pdf.tsx` (junto con `pdf.servicio.ts` y `pasajes.servicio.ts`).
  - **Exportación Excel OOXML Nativa (`.xlsx`), Logos y WebSockets**:
    - **ExcelJS (`generador-excel-cliente.ts`)**: Generación nativa OOXML `.xlsx` con `exceljs`, erradicando la alerta de archivo corrupto `.xls` HTML y eliminando mocks en `visor-reportes-pdf.tsx`.
    - **Logos y Tiempo Real**: Corrección de `viewBox` y proporción de `LOGO-BUMAND_2023.svg` (`viewBox="24 158 1140 484"`) y `LOGO-BUMAND-2_2023.svg` (`viewBox="24 162 1140 479"`) en `menu-lateral.tsx`, `app/page.tsx` e `inicio-sesion/page.tsx`; normalización de `NEXT_PUBLIC_API_URL` y `NEXT_PUBLIC_WS_ENABLED` en `useTiempoReal.ts` y `next.config.ts`.

---

## ✅ Verificaciones Reportadas (BKL-27 — 21 de Noviembre de 2026)
- **Backend (`bumand-backend`)**:
  - `npm run compilar:vercel`: Exit `0` (`webpack 5.106.2 compiled successfully in 9263 ms`), generados `dist/main.js` y `dist/vercel.js`, con `node_modules/@sparticuz/chromium/bin` (`4` archivos, `66.8 MB`).
  - Handler Serverless (`VERCEL=1 node -e "require('./api/index.js')"`): Exit `0`, salida `VERCEL_HANDLER_OK function`; benchmark real contra Supabase Pooler `:6543` con `.env.vercel`: arranque en frío total `2842 ms` (`REQUIRE: 1446 ms`, `BOOT: 1396 ms`, `puppeteer-core`/`@sparticuz`/`swagger-ui-express` no cargados en arranque) y `GET /health` en `20 ms` (`GET /api/health` warm en `3 ms`).
  - Pruebas dirigidas (`app.controlador.spec.ts`, `pasajes.servicio.spec.ts`, `pdf.servicio.spec.ts`, `pdf.controlador.spec.ts`): `4 suites, 45/45 passed` tras migración a `@sparticuz/chromium`. (En suite completa previa: `193/197` con `4` fallos preexistentes sin relación: `becarios`, `refrigerios`, `asistencia` y `obtenerConsolidadoSemestral`).
- **Frontend Web (`bumand-frontend`)**:
  - `npm run compilar` (`next build`): Exit `0`, Next.js 16.3.6 (Turbopack) + TypeScript sin errores, `7/7` rutas generadas.
  - Verificación ExcelJS en memoria: firma mágica OOXML `504B0304` (`PK\x03\x04`) y recarga correcta con `ExcelJS.Workbook().xlsx.load(buf)`.
- **Entornos `.env.*`, Git y Móvil**:
  - `.env.desktop` y `.env.vercel` confirmados ignorados por `.gitignore` en `bumand-backend` y `bumand-frontend` (`git check-ignore`).
  - `bumand-movil`: `git -C bumand-movil status -s` limpio (`0` modificaciones).

---

### [BKL-28] [x] Retirado (Eliminado en BKL-29) - Prototipo Temporal GPS C++: Captura de Recorridos Offline/Online Pre-Login y Mapa Segmentado en Administración
- **Estado**: `[x] Retirado` — Eliminado completamente en **[BKL-29]** conforme a la nueva decisión operativa.
- **Ámbito**: Móvil, Backend y Web (`bumand-movil`, `bumand-backend`, `bumand-frontend`)
- **Propósito de la Prueba**:
  - Validar en campo el registro continuo de recorridos GPS sin depender de señal continua (funcionamiento offline u online), permitiendo realizar pruebas rápidas desde el móvil antes del inicio de sesión (sin estudiante ni middleware de autenticación) y visualizar cada tramo/pedazo conectado en el panel de Administración Web.
- **Implementación Realizada**:
  - **Logo Vectorial Compartido (`logo-gps-cpp.svg`)**: Creado en `bumand-movil/assets/logos/logo-gps-cpp.svg` y `bumand-frontend/public/logos/logo-gps-cpp.svg` (pin GPS `#00ABBD` y tipografía vectorial `C++` blanca sobre `#1A1A1A`).
  - **Móvil (`bumand-movil`)**:
    - Botón **GPS C++** agregado en `lib/modulos/autenticacion/pantallas/inicio-sesion-pantalla.dart` antes del login (sin sesión ni estudiante).
    - Nueva pantalla `lib/modulos/recorridos-gps-prueba/pantallas/recorrido-gps-prueba-pantalla.dart`: botón verde **`INICIAR`** que realiza la captura GPS inicial con hora del dispositivo, hora satelital GNSS, reloj monótono, detección de ubicación simulada (`isMocked`) y sello SHA-256 (`utilidades/hash-sha256.dart`), activando **`FINALIZAR`** únicamente tras quedar iniciado correctamente.
    - Captura automática cada **5 minutos** (`300 s`, con recuperación al volver de segundo plano) persistiendo en `SharedPreferences` (`offline` u `online`). Al finalizar, muestra la lista de puntos **en modo estrictamente inmutable (solo lectura)** con opciones **`Subir`**, **`Reintentar`** y **`Eliminar`**, reiniciando el flujo tras completar cualquiera de esas acciones para volver a probar.
  - **Backend (`bumand-backend`)**:
    - Nuevo módulo `src/modulos/recorridos-gps-prueba/` (`recorrido-gps-prueba.entidad.ts`, `crear-recorrido-gps-prueba.dto.ts`, `recorridos-gps-prueba.servicio.ts`, `recorridos-gps-prueba.controlador.ts`, `recorridos-gps-prueba.modulo.ts`) registrado en `app.modulo.ts`, `bootstrap-app.ts` y `tiempo-real.gateway.ts` (`recorrido_gps_prueba_actualizado`).
    - `POST /api/recorridos-gps-prueba` público (sin guards) con idempotencia por `uuid_sesion`, recálculo de distancias Haversine por tramo/total y auditoría anti-fraude (`UBICACION_SIMULADA`, `DESFASE_RELOJ_GPS`, `MANIPULACION_RELOJ_RECORRIDO`, `SALTO_VELOCIDAD_ANOMALO`, `HORA_FUTURA_SERVIDOR`, `CADENA_HASH_INVALIDA`).
    - Endpoints `GET /api/recorridos-gps-prueba`, `GET /api/recorridos-gps-prueba/:id` y `DELETE /api/recorridos-gps-prueba/:id` protegidos con `JwtGuardia` y `RolesGuardia`.
  - **Web Administración (`bumand-frontend`)**:
    - Nuevo ítem **"GPS C++ (Prueba)"** con el mismo logo en `menu-lateral.tsx` y `src/app/page.tsx` (exclusivo `administrador`).
    - Visor `visor-recorridos-gps-prueba.tsx` y mapa `mapa-recorrido-leaflet.tsx` (Calles/Satélite) con marcadores numerados por pedazo, polilínea conectora segmentada por tramos (resaltado `#FFB600` y alertas de saltos anómalos), auditoría anti-fraude y actualización en tiempo real vía WebSocket.
- **Lineamientos para Promoción a Producción (Si se Acepta la Prueba)**:
  - Esta funcionalidad es **estrictamente temporal para pruebas**. Si los resultados en campo son aceptados para integrarse al módulo oficial de Recorridos/Pasajes, se deberá:
    1. **Regla de frecuencia diaria**: Limitar el registro oficial a **una vez al día** (con reglas de tramo ida/vuelta y horario operativo institucional).
    2. **Seguridad y Autenticación**: Eliminar el botón pre-login y el endpoint público sin middleware, exigiendo JWT válido, perfil de `becario` verificado y relación directa con su `SolicitudPasajes`.
    3. **Reglas de Negocio Vigentes**: Integrar validación con geocercas de sedes/eventos, catálogo oficial de paradas, cálculo de reembolso del `80%`, exclusión de `Escuela de Líderes` y demás reglas operativas adicionales que se definan tras la evaluación.


---

### [BKL-29] [x] Completado - Ajustes Operativos Integrales (Imágenes 1–9 y Audios 28/11/2026)
- **Estado**: `[x] Completado`
- **Ámbito**: Backend (`bumand-backend`), Web (`bumand-frontend`) y Móvil (`bumand-movil`)
- **Detalle**:
  - **Eventos con tipo `"Otro"` y especificación libre**: Opción `"Otro"` + campo obligatorio `"Especificar tipo de evento *"` en `gestion-eventos.tsx`; DTO/servicio/entidad de `eventos` abiertos para texto libre (`<= 50` chars) y renderizado seguro en `eventos-pantalla.dart`.
  - **Combobox buscable en Reportes**: `Combobox` basado en `@base-ui/react/popover` con filtrado instantáneo insensible a tildes desde 1 letra por nombre, CI o carrera en `visor-reportes-pdf.tsx`.
  - **Seguimiento Semanal por actividad**: En `panel-control-vista.tsx` (y respaldo PDF `generador-pdf-cliente.ts`), la columna `Horario de Apoyo Asignado` muestra `"Todos los viernes 14:30"` para `Escuela de Líderes (Viernes)` y queda en blanco (`""`) para `Acciones de Servicio`.
  - **Google Maps en TODOS los diálogos con coordenadas**: Integrado `SelectorUbicacionGoogleMaps` con marcador arrastrable, buscador, círculo de geocerca y sincronización bidireccional en los 4 diálogos pendientes (`gestion-eventos.tsx` x3 y `auditoria-asistencia.tsx` x1) junto a `mapa-lugares-practica.tsx`.
  - **Retiro de `Semestre I - 2026` (`1/2026`) y migración a Shadcn `<Select>`**: Excluido `Semestre I - 2026` en semillas, catálogos/servicios de evaluaciones y vistas Web (manteniendo `Semestre II - 2026` vigente sin romper FKs `ON DELETE RESTRICT`), y reemplazados todos los `<select>` HTML nativos restantes en `bumand-frontend/src/` por `<Select>` de shadcn/ui.
  - **Horarios actualizados 2do Semestre 2026 (23 becarios) + Sábado**: Actualizada la nómina completa en `semilla-datos.constantes.ts` (incluyendo Joselin Wara Huanca con Sábado `08:30 - 10:00` y Edgar Elías Alarcón sin turnos fijos), sincronización idempotente `sincronizarHorariosOficiales2doSemestre()` en `semilla.servicio.ts`, y soporte completo de `Sábado` en `panel-control-vista.tsx` y `asistencia.servicio.ts`.
  - **Retiro de `GPS C++`, Pasajes de 2 puntos y GPS Automático en Asistencia**:
    - Eliminado por completo el módulo temporal `recorridos-gps-prueba` / `GPS C++` y `logo-gps-cpp.svg` en Backend, Web y Móvil.
    - En `declarar-recorrido-pantalla.dart` y `registro-recorrido.tsx`, simplificado a **Punto Inicial** + **Punto Final** con GPS y campo de texto opcional para tramo intermedio sin GPS ni internet.
    - En `radar_geocerca_widget.dart` y `asistencia-pantalla.dart`, eliminado el botón manual `↻`, añadido stream GPS continuo, `WidgetsBindingObserver` (`resumed`), cambio de pestaña limpio y captura fresca anti-obsolescencia (`> 8 s` o fuera de rango) al marcar ingreso/salida.
- **Verificaciones finales**:
  - Backend: `npm run compilar` (exit `0`), `npm run compilar:vercel` (exit `0`), `npx jest eventos pasajes asistencia evaluaciones pdf` (`8 suites, 145/145 passed`).
  - Frontend: `npx tsc --noEmit` y `npm run compilar` (exit `0`, Next.js 16.3.6 Turbopack).
  - Móvil: `flutter analyze` (`No issues found!`, exit `0`); tests de pasajes, asistencia Req 8C y eventos (`66/66 passed`).

### [BKL-30] [x] Completado - Formulario Directo QR del Mentor y Registro Único Simplificado de Pasajes (Backend, Web y Móvil)
- **Evaluación del Mentor vía QR (`/evaluar-mentor`) sin pantalla intermedia ni pérdida de redirección**:
  - Backend (`bumand-backend/src/modulos/evaluaciones/evaluaciones.servicio.ts`): en `validarQrMentor` y `procesarReceptorMentorQr` se habilitó el rol `mentor` (`esRolMentor(usuario.rol)`) además de `ADMINISTRADOR`, y `validarQrMentor` ahora devuelve `periodo_id` efectivo para precargar el contexto del formulario.
  - Web (`bumand-frontend/src/contextos/autenticacion-contexto.tsx`, `src/app/inicio-sesion/page.tsx`, `src/lib/cliente-api.ts`): `iniciarSesion` y `cerrarSesion` aceptan `ruta_destino?: string` para respetar `?redirect=...` tras iniciar sesión en lugar de forzar `"/"`, y las redirecciones por ausencia de token o error `401` preservan ruta + query string completa (`?becario_id=...&token=...`).
  - Web (`bumand-frontend/src/components/evaluaciones/formulario-mentor-modal.tsx` y `src/app/evaluar-mentor/page.tsx`): se extrajo `FormularioMentorContenido` reutilizable con `modo_pagina?: boolean` para renderizar directamente el cuestionario completo (18 preguntas escala 1–10 + 3 abiertas) al abrir el link QR con sesión de Mentor/Admin, eliminando la tarjeta intermedia (`Abrir Formulario de Evaluación` / `Ir al Panel`) y el `<Dialog>`, alineando el payload JSON al `ReceptorMentorQrDto` (`nombre_mentor`, `pregunta_19_apoyo`/`puntaje_19`, `pregunta_20_destacado`/`puntaje_20`, `pregunta_21_sugerencias`/`puntaje_21`, `token`) y permitiendo cambiar de cuenta si está logueado como becario.
- **Registro Único Simplificado de Pasajes (Móvil y Web)**:
  - Móvil (`bumand-movil/lib/modulos/pasajes/pantallas/declarar-recorrido-pantalla.dart`) y Web (`bumand-frontend/src/components/pasajes/registro-recorrido.tsx`): reemplazado el flujo de 2 pasos/pestañas por un único formulario (`Ida y vuelta` reflejado en reversa por defecto, selector `Solo ida` y expansión opcional `"Otra ruta"`).
  - Salida / Origen libre sin GPS obligatorio (con botón GPS opcional), campo de tramo intermedio / transbordo sin GPS, y prioridad de **GPS en Llegada / Oficina** con auto-detección al abrir, botón de 1 toque (`Marcar llegada con GPS`), preservación de coordenadas al editar la etiqueta y envío conjunto de `ida` y `vuelta` en un solo clic (incluyendo `hora_llegada` en `detalle_tramos_json`).
  - Tests móviles actualizados en `declarar-recorrido-pantalla_test.dart`, `declarar-recorrido-pantalla_paradas_test.dart` y `declarar-pasajes-pestana_test.dart`.
- **Verificaciones BKL-30**:
  - Backend: `npm run compilar` (exit `0`), `npm run compilar:vercel` (exit `0`), `npx jest evaluaciones pasajes` (`3 suites, 79/79 passed`).
  - Frontend: `npx tsc --noEmit` y `npm run compilar` (exit `0`, Next.js 16.3.6 Turbopack, `6/6` rutas); `npx eslint src/app/evaluar-mentor/page.tsx src/components/pasajes/registro-recorrido.tsx` (`0 errors, 0 warnings`).
  - Móvil: `flutter analyze` (`No issues found!`); `flutter test` sobre `recorrido-multimodal_test.dart`, `declarar-pasajes-pestana_test.dart`, `declarar-recorrido-pantalla_test.dart`, `declarar-recorrido-pantalla_paradas_test.dart` e `historial-paradas-pantalla_test.dart` (`7/7 passed`).
