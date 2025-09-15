# Diagrama de Entidad-Relación #
El diagrama fue realizado en Lucidchart, una aplicación online que permite crear diagramas de bases de datos (DER, UML, etc.) de manera visual e intuitiva.
Se utilizaron las figuras de tipo Entidad-Relación (pata de gallo) para modelar las tablas, sus atributos, claves primarias (PK), claves foráneas (FK) y las relaciones entre ellas.

[Diagrama de Entidad-Relación: ProfeSort](https://docs.google.com/document/d/1n2cP7Ad0Un7l4KXyhg2cI5alKRQ5pa6wEuKgUXFAaLI/edit?usp=sharing)

<img width="1354" height="685" alt="DER" src="https://github.com/user-attachments/assets/e19f6cb7-2fae-482e-a88f-ea0aa74ff919" />

# Diagrama Físico (Definición de tipos de datos) #
Este diagrama corresponde al modelo físico de la base de datos, donde se definen las tablas finales junto con sus atributos, tipos de datos y relaciones.
El diseño se realizó en ChartDB, una aplicación online que permite crear diagramas físicos de bases de datos y definir tipos de datos, claves primarias (PK) y claves foráneas (FK) de manera visual.

[Diagrama Físico : ProfeSort](https://docs.google.com/document/d/1NFgM61kayOXwtaNSRhPeprZMP_J8HxH0VFVj5mh0AjU/edit?usp=sharing)

<img width="1204" height="488" alt="image" src="https://github.com/user-attachments/assets/65140d62-22a8-4bfa-bf19-e88e71d6d5e9" />

# Script de creación de la base de datos #
Este script corresponde a la implementación final del modelo físico en el motor de base de datos PostgreSQL. Define las tablas, claves primarias, claves foráneas, restricciones y tipos de datos que permitirán almacenar y organizar la información del sistema académico.
El script fue desarrollado y ejecutado en pgAdmin 4, la interfaz oficial de PostgreSQL que permite gestionar servidores, bases de datos y consultas SQL de manera visual.
```
CREATE TABLE Usuario (
    dni INT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    contrasena VARCHAR(100) NOT NULL
);

CREATE TABLE Estudiante (
    dni INT PRIMARY KEY,
    legajo INT UNIQUE NOT NULL,
    direccion VARCHAR(100),
    telefono VARCHAR(20),
    curso VARCHAR(50),
    FOREIGN KEY (dni) REFERENCES Usuario(dni)
);

CREATE TABLE Docente (
    dni INT PRIMARY KEY,
    legajo INT UNIQUE NOT NULL,
    estado BOOLEAN NOT NULL,
    FOREIGN KEY (dni) REFERENCES Usuario(dni)
);

CREATE TABLE Administrador (
    dni INT PRIMARY KEY,
    FOREIGN KEY (dni) REFERENCES Usuario(dni)
);

CREATE TABLE Materia (
    idMateria SERIAL PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    horasSemanales INT,
    anioCursado INT,
    codigo VARCHAR(20) UNIQUE NOT NULL,
    estado BOOLEAN NOT NULL,
    dniDocente INT,
    FOREIGN KEY (dniDocente) REFERENCES Docente(dni)
);

CREATE TABLE Asignacion (
    idAsignacion SERIAL PRIMARY KEY,
    fechaInscripcion DATE NOT NULL,
    estado BOOLEAN NOT NULL,
    dniEstudiante INT,
    idMateria INT,
    FOREIGN KEY (dniEstudiante) REFERENCES Estudiante(dni),
    FOREIGN KEY (idMateria) REFERENCES Materia(idMateria)
);

CREATE TABLE Calificacion (
    idCalificacion SERIAL PRIMARY KEY,
    nota NUMERIC(5,2) NOT NULL,
    descripcion TEXT,
    fecha DATE NOT NULL,
    idAsignacion INT,
    dniDocente INT,
    FOREIGN KEY (idAsignacion) REFERENCES Asignacion(idAsignacion),
    FOREIGN KEY (dniDocente) REFERENCES Docente(dni)
);

CREATE TABLE Asistencia (
    idAsistencia SERIAL PRIMARY KEY,
    fecha DATE NOT NULL,
    presente BOOLEAN NOT NULL,
    idAsignacion INT,
    dniDocente INT,
    FOREIGN KEY (idAsignacion) REFERENCES Asignacion(idAsignacion),
    FOREIGN KEY (dniDocente) REFERENCES Docente(dni)
);
```
## Consultas SQL: ##

### Materias más demandadas (las que tienen más inscripciones) ###
```
SELECT m.nombre, COUNT(a.idAsignacion) AS total_inscripciones
FROM Materia m
JOIN Asignacion a ON m.idMateria = a.idMateria
GROUP BY m.nombre
ORDER BY total_inscripciones DESC
LIMIT 5; -- las 5 más demandadas
```
### Inscripciones por materia (todas las materias con su cantidad de inscriptos) ###
```
SELECT m.nombre, COUNT(a.dniEstudiante) AS cantidad_estudiantes
FROM Materia m
LEFT JOIN Asignacion a ON m.idMateria = a.idMateria
GROUP BY m.nombre
ORDER BY m.nombre;
```
### Inscripciones por año de cursado ###
```
SELECT m.anioCursado, COUNT(a.idAsignacion) AS total_inscripciones
FROM Materia m
JOIN Asignacion a ON m.idMateria = a.idMateria
GROUP BY m.anioCursado
ORDER BY m.anioCursado;
```