# Gael Olvera

**Desarrollo backend con Python · Android con Kotlin · Docencia universitaria en México**

Mi trabajo como docente me llevó a desarrollar herramientas para la gestión universitaria. Con Campus Core, una universidad puede organizar una evaluación docente y consultar los resultados por materia, grupo y profesor.

Concluí la Licenciatura en Informática Administrativa y busco oportunidades en desarrollo backend y consultoría tecnológica. Me interesa traducir las reglas de un proceso en código y probar qué ocurre cuando dos personas trabajan sobre el mismo registro.

[Conecta conmigo en LinkedIn](https://www.linkedin.com/in/gael-olvera-906a01280)

## Proyectos destacados

### [Campus Core](https://github.com/ASAPOMG/campus-core) · Evaluación docente

**FastAPI · PostgreSQL · SQLAlchemy · Alembic**

Una sesión de evaluación puede incluir varias materias y muchas preguntas. Para que cada sesión cuente una sola vez, separé el cálculo de la participación del cálculo de los promedios. Cada universidad puede iniciar con sus propios catálogos y cuestionarios.

[Panel académico](https://github.com/ASAPOMG/campus-core/blob/main/docs/dashboard.png) · [Cálculo de resultados](https://github.com/ASAPOMG/campus-core/blob/main/app/evaluation/results.py) · [Pruebas de acceso](https://github.com/ASAPOMG/campus-core/blob/main/tests/test_install.py)

### [Gestión de incidencias](https://github.com/ASAPOMG/gestion-incidencias) · Mesa de ayuda

**Django · PostgreSQL · Docker Compose**

Para mi tesis desarrollé un sistema que permite reportar fallas, asignar responsables y documentar la solución. Una prueba usa dos conexiones simultáneas para asignar el mismo reporte a personas distintas. Solo una asignación debe quedar registrada en el historial.

[Panel de seguimiento](https://github.com/ASAPOMG/gestion-incidencias/blob/main/docs/panel.png) · [Ciclo de atención](https://github.com/ASAPOMG/gestion-incidencias/blob/main/apps/incidents/lifecycle.py) · [Prueba de concurrencia](https://github.com/ASAPOMG/gestion-incidencias/blob/main/apps/incidents/tests/test_lifecycle_concurrency.py)

### [Inventario Django](https://github.com/ASAPOMG/inventario-django) · Compras y ventas

**Django · SQLite · PostgreSQL**

El sistema registra movimientos por producto, permite buscar por código de barras y avisa cuándo reponer existencias. Cada venta tiene una referencia única para que reenviar el formulario no descuente dos veces la mercancía.

[Panel de existencias](https://github.com/ASAPOMG/inventario-django/blob/main/docs/inicio.png) · [Registro de movimientos](https://github.com/ASAPOMG/inventario-django/blob/main/inventory/services.py) · [Pruebas de inventario](https://github.com/ASAPOMG/inventario-django/blob/main/inventory/tests.py)

### [Xynova Fit](https://github.com/ASAPOMG/Xynova-Fit) · Entrenamiento sin conexión

**Android · Kotlin · Jetpack Compose · Media3**

La app guía al usuario por 8 rutinas con un catálogo de 32 ejercicios y 11 videos integrados. Separé el estado del entrenamiento de la reproducción de video para gestionar el avance de la sesión y liberar el reproductor al salir de la pantalla.

[Estado de la sesión](https://github.com/ASAPOMG/Xynova-Fit/blob/main/app/src/main/java/com/gael/xynova/viewmodel/WorkoutSessionViewModel.kt) · [Reproductor](https://github.com/ASAPOMG/Xynova-Fit/blob/main/app/src/main/java/com/gael/xynova/ui/video/ExerciseVideoPlayer.kt) · [Pruebas del catálogo](https://github.com/ASAPOMG/Xynova-Fit/blob/main/app/src/test/java/com/gael/xynova/CatalogoTest.kt)
