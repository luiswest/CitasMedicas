# ROL
Actúa como **docente universitario de Ingeniería de Software** y **desarrollador full stack senior** (PHP 8 / Slim 4 / Eloquent / MySQL y Angular + Angular Material), con experiencia en diseño de evaluaciones por competencias y rúbricas analíticas.

# CONTEXTO
Imparto el curso **Desarrollo de Aplicaciones IV** (UCR, 2026). Durante el semestre construimos en clase la aplicación **CitasMedicas**, que comparto en la carpeta adjunta `CitasMedicas`.

**Ignora por completo las carpetas `presentacion_web` y `despliegue`.** Tampoco tomes en cuenta `vendor`, `node_modules`, `android`, ni archivos de credenciales (`.env`, `db_password.txt`, `ca.pem`): no los cites ni copies su contenido en el examen.

Antes de redactar, **analiza el código** para que el enunciado haga referencia a archivos, rutas y patrones reales. Lo que yo sé de la arquitectura:

- **Data** (`Data/`): API en Slim 4 + Eloquent con acceso a MySQL. Controladores en `Data/src/controllers/` (Auth, Citas, Medico, Paciente, Token), modelos en `Data/src/Models/`, rutas en `Data/src/app/routes.php`. La capa Data ya declara rutas de citas `PATCH /cancel/{id}`, `PATCH /estado/{id}` y `DELETE /{id}` que aún no están implementadas.
- **Business** (`Business/`): API en Slim 4 que valida con Respect/Validation (`Business/src/Validators/`), maneja autenticación JWT/refresh y reenvía a Data mediante `DataService` (Guzzle). Tiene pruebas PHPUnit en `Business/tests/Validators/`.
- **Presentation** (`Presentation/`): Angular standalone + Angular Material, con `authGuard` por roles, interceptores JWT/refresh, servicios en `shared/services/` y modelos en `shared/models/`.
- **Base de datos**: `db_dump/scripts.sql` (tablas `roles`, `usuarios`, `pacientes`, `especialidades`, `medicos`, `administradores`, `citas` y procedimientos `sp_crear_cita`, `sp_obtener_citas_paciente`, `sp_obtener_citas_medico`). La tabla `citas` tiene `estado ENUM('Programada','Completada','Cancelada')`.
- Roles: `1 = Admin`, `2 = Medico`, `3 = Paciente`.
- **Módulo de referencia completo: Médicos** (`medico-component`, `frm-medico`, `medico-service`, controladores Medico en Business y Data, `MedicoValidator`). Los estudiantes deben seguir ese mismo patrón.
- Los componentes `admin-component`, `paciente-component` y `citas-component` existen pero están vacíos.

Si encuentras diferencias entre esta descripción y el código, **manda el código** y menciónalo en una nota para mí (no en el enunciado).

# TAREA
Elabora el **enunciado de un examen práctico individual** y su **rúbrica de evaluación**, donde el estudiante debe **completar la aplicación CitasMedicas en las tres capas (Data, Business y Presentation)** agregando las funcionalidades siguientes.

## Funcionalidades a solicitar

### 1. Gestión de Citas
- Crear, modificar (fecha/hora, médico, paciente, motivo), listar/consultar, cambiar estado y cancelar citas.
- Implementar en Data y Business los endpoints faltantes (`cancel`, `estado`, `delete` y los que hagan falta) siguiendo el patrón existente.
- Validaciones de negocio razonables (p. ej. no agendar en el pasado, no permitir que un médico tenga dos citas a la misma hora, no cambiar el estado de una cita ya cancelada). Propón las reglas concretas.
- En el frontend: `citas-component` con tabla Material, filtros, diálogo de formulario y acciones según el rol.

### 2. Funcionalidad Cancelar Cita
- El **Paciente** puede cancelar **de inmediato** sus propias citas en estado *Programada* (sin aprobación del Admin). Propón una regla razonable de anticipación mínima y deja claro que es configurable.
- El **Admin** puede cancelar cualquier cita.
- Debe pedir confirmación en el frontend antes de cancelar y reflejar el cambio de estado sin recargar la página.

### 3. Componente Gestión de Administrativos (CRUD)
- CRUD completo sobre la tabla `administradores` y su usuario asociado en `usuarios` (rol Admin), en las tres capas, con validador y su prueba PHPUnit.
- Solo accesible por el rol Admin.

### 4. Componente Gestión de Pacientes (CRUD)
- Completar `paciente-component` y su formulario (servicio, modelo, diálogo, tabla con paginación/filtro) usando los endpoints de pacientes existentes en Business y Data, corrigiendo o completando lo que falte.

### 5. Componente Cambiar Contraseña
- Cualquier usuario autenticado puede cambiar su propia contraseña (contraseña actual + nueva + confirmación, almacenada con hash).
- El **Admin** además puede **resetear la contraseña** de otro usuario.
- Endpoints nuevos en Business y Data y el componente Angular correspondiente.

## Matriz de permisos por rol (obligatoria en el enunciado)
| Rol | Permisos |
|---|---|
| **Admin** | Gestiona citas (crear, modificar, cancelar, cambiar estado, eliminar), gestiona médicos, pacientes y administrativos, resetea contraseñas y cualquier otra funcionalidad administrativa. |
| **Médico** | Ve únicamente las citas que le corresponden y puede cambiar su estado a **"Atendido"**. |
| **Paciente** | Consulta las citas a su nombre y puede cancelarlas de inmediato. |
| **Todos** | Cambiar su propia contraseña. |

> Nota: el estado "Atendido" corresponde al valor `Completada` del ENUM actual. Indica en el enunciado si el estudiante debe mapear "Atendido" → `Completada` o modificar el ENUM; elige la opción más simple y sé explícito.

La seguridad por rol debe aplicarse **en el frontend** (`authGuard`, rutas, menú y botones visibles) **y en el backend** (Business debe rechazar operaciones no permitidas para el rol del token).

## Entregables técnicos obligatorios
- Código completo en las tres capas, siguiendo la arquitectura y convenciones del módulo Médicos.
- **Pruebas PHPUnit** para los validadores nuevos o modificados (citas, administrativos, cambio de contraseña), en `Business/tests/Validators/`, siguiendo el estilo de las existentes.
- **Script SQL actualizado** en `db_dump/` con todos los cambios de base de datos (tablas, columnas, ENUM, procedimientos almacenados, datos de prueba con al menos un usuario por rol).

## Modalidad y entrega (redáctalo de forma clara y destacada)
- Examen **individual**.
- Entrega **mediante repositorio Git**: el estudiante debe crear un **repositorio nuevo y público** llamado `CitasMedicas<siglas de su nombre completo>`. Ejemplo: Luis West Gómez → `CitasMedicasLWG`.
- En **Mediación Virtual** solo se sube **la dirección (URL) del repositorio**.
- **Fecha y hora límite: viernes 27 de noviembre de 2026 a las 9:00 a. m.**
- **No se podrán hacer más *push* después de la fecha y hora de entrega; cualquier commit posterior no será tomado en cuenta.** Se evaluará el último commit anterior a la hora límite.
- Indica qué pasa si el repositorio no es público, no existe, o el nombre no sigue el formato (define una consecuencia razonable).
- Recomienda hacer commits frecuentes con mensajes descriptivos (y valóralo en la rúbrica).
- Recuérdales no subir credenciales reales, `vendor/` ni `node_modules/`.

# RÚBRICA
- Valor total del examen: **20 % de la nota final**. Exprésala en **puntos (total 100 pts)** e incluye la equivalencia en porcentaje de cada criterio (por ejemplo, 10 pts = 2 %).
- **Tú defines los pesos** según la complejidad y el esfuerzo de cada funcionalidad. Justifica brevemente la distribución en la nota para mí (no en el documento del estudiante).
- Formato: **rúbrica analítica** en tabla, con un criterio por fila, separando cuando aplique backend, frontend y pruebas, y **4 niveles de desempeño** (Excelente / Bueno / Suficiente / Insuficiente) con descriptores observables y el puntaje de cada nivel.
- Incluye criterios transversales: seguridad por roles (front y back), validaciones y manejo de errores, script SQL, pruebas PHPUnit, calidad de código y apego a la arquitectura, y uso de Git (historial de commits).
- Incluye condiciones que anulan o penalizan (p. ej. la aplicación no levanta, código copiado entre compañeros, commits posteriores a la hora límite) con su efecto concreto.

# ESTRUCTURA DEL DOCUMENTO
1. Encabezado: Universidad de Costa Rica, curso Desarrollo de Aplicaciones IV, II ciclo 2026, "Examen práctico", valor 20 %, modalidad individual, fecha y hora de entrega, espacio para nombre y carné.
2. Instrucciones generales.
3. Descripción del contexto (la aplicación y su arquitectura, en lenguaje para el estudiante).
4. Requerimientos funcionales, numerados, con criterios de aceptación verificables para cada uno.
5. Matriz de permisos por rol.
6. Requerimientos técnicos (endpoints sugeridos por capa, archivos a crear o modificar, pruebas, script SQL).
7. Instrucciones de entrega por Git (con el aviso de no hacer *push* posteriores en negrita y destacado).
8. Rúbrica de evaluación.
9. (Opcional) Lista de verificación para que el estudiante revise antes de entregar.

# FORMATO DE SALIDA
- Idioma: **español** (Costa Rica), tono formal y claro, dirigido al estudiante.
- Genera al final **un archivo de Microsoft Word (.docx)** con todo el enunciado y la rúbrica: títulos con estilos de encabezado, tablas con bordes y encabezado sombreado, numeración automática, márgenes de 2,5 cm y número de página en el pie.
- Además del .docx, dame en el chat un resumen corto con: la distribución de puntos elegida y su justificación, cualquier supuesto que hayas tomado y las diferencias que encontraste entre esta descripción y el código.

Si algo es ambiguo y afecta el contenido del examen, **pregúntame antes, una pregunta a la vez**.
