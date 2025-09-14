# Diagrama de clases #
Este diagrama fue elaborado utilizando la herramienta StarUML, un software especializado para modelado de sistemas orientados a objetos. El diagrama muestra una visión estructural del sistema de la plataforma estudiantil. En particular, se modelan las clases principales, sus atributos, métodos y las relaciones entre ellas.

[Diagrama de Clases: ProfeSort](https://docs.google.com/document/d/1Z6hSCBfDanv7zv0e9_8Izv4KmgCSadEgbOgfKPjUhrU/edit?usp=sharing)

<img width="1690" height="897" alt="DiagramaDeClases" src="https://github.com/user-attachments/assets/67bb8f14-d0d9-4535-ab09-589e9eaba581" />

# Diagrama de módulos/paquetes #
<img width="1033" height="626" alt="diagramaDePaquetes" src="https://github.com/user-attachments/assets/3ff5828f-0472-4653-a2d9-9208438925d1" />

# Clases necesarias en cada módulo #

Voy a dividir el sistema según la modularización que ya usamos:

📌 Módulo GestiónUsuarios

-Administrador

-Docente

-Estudiante

📌 Módulo Académico

-Materia

-Asignación

📌 Módulo Evaluaciones

-Calificación

📌 Módulo Asistencia

-Asistencia

📌 Módulo Gestores

-GestorMateria

-GestorEstudiante

-GestorDocente

-GestorCalificación

-GestorAsistencia

# Atributos y métodos principales #

## Gestión Usuarios ##

🔹 Administrador

-Atributos: dni, nombre, apellido, email, teléfono, contraseña

-Métodos: iniciarSesión(), crearDocente(), editarDocente(), eliminarDocente()

-Responsabilidad: Maneja la administración de usuarios docentes.

🔹 Docente

-Atributos: dni, nombre, apellido, email, dirección, teléfono, contraseña

-Métodos: iniciarSesión(), setDatosContacto(), getDatosDocente()

-Responsabilidad: Gestiona su información personal y dicta materias.

🔹 Estudiante

-Atributos: dni, legajo, nombre, apellido, email, dirección, teléfono, contraseña

-Métodos: iniciarSesión(), getDatosEstudiante(), inscribirseMateria(), obtenerPromedio(), cancelarInscripción()

-Responsabilidad: Gestiona su inscripción en materias y consulta calificaciones.

## Académico ##

🔹 Materia

-Atributos: nombre, nota, horasSemanales, añoCursado, código, estado

-Métodos: get/setNota(), getHorasSemanales(), activar(), desactivar()

-Responsabilidad: Representa la asignatura con su información académica.

🔹 Asignación

-Atributos: idInscripción, fechaInscripción, estado

-Métodos: generarRegistro(), cancelar()

-Responsabilidad: Registra la relación entre estudiante y materia.

## Evaluaciones ##

🔹 Calificación

-Atributos: nota, descripción, fecha, estudiante, materia, docente

-Métodos: actualizarNota(), obtenerPromedio()

-Responsabilidad: Registra y gestiona las notas de un estudiante en una materia.

## Asistencia ##

🔹 Asistencia

-Atributos: fecha, presente, estudiante, materia

-Métodos: esPresente(), getFecha(), getEstudiante(), getMateria()

-Responsabilidad: Controla la asistencia de los estudiantes en clases.

## Gestores ##

🔹 GestorMateria

-Métodos: crearMateria(), editarMateria(), eliminarMateria(), listarMaterias()

-Responsabilidad: Gestiona el ciclo de vida de las materias.

🔹 GestorEstudiante

Métodos: inscribirEstudiante(), editarEstudiante(), eliminarEstudiante(), listarEstudiantes()

Responsabilidad: Maneja las operaciones sobre estudiantes.

🔹 GestorDocente

-Métodos: registrarDocente(), editarDocente(), eliminarDocente(), buscarDocentePorDni()

-Responsabilidad: Maneja el registro y control de docentes.

🔹 GestorCalificación

-Métodos: registrarNota(), actualizarNota(), obtenerPromedio()

-Responsabilidad: Gestiona las calificaciones de los estudiantes.

🔹 GestorAsistencia

-Métodos: registrarAsistencia(), obtenerAsistencias(), obtenerPorcentaje()

-Responsabilidad: Administra las asistencias registradas.

# Diagrama de Entidad-Relación #
El diagrama fue realizado en Lucidchart, una aplicación online que permite crear diagramas de bases de datos (DER, UML, etc.) de manera visual e intuitiva.
Se utilizaron las figuras de tipo Entidad-Relación (pata de gallo) para modelar las tablas, sus atributos, claves primarias (PK), claves foráneas (FK) y las relaciones entre ellas.

[Diagrama de Entidad-Relación: ProfeSort](https://docs.google.com/document/d/1n2cP7Ad0Un7l4KXyhg2cI5alKRQ5pa6wEuKgUXFAaLI/edit?usp=sharing)

<img width="1354" height="685" alt="DER" src="https://github.com/user-attachments/assets/00c869e3-eb85-4247-9ff1-fc1f4bd0f342" />

