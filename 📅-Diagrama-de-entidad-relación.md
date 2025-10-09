# Diagrama de entidad relación #
A continuación el diagrama representa el modelo de datos para un sistema de gestión académica en el que los usuarios pueden tener diferentes roles (como Administrador o Docente).
La relación Tiene_Rol indica que un usuario puede tener varios roles, y un rol puede pertenecer a varios usuarios.

El Administrador puede crear materias mediante la relación Crea, mientras que el Docente puede asignarse materias a través de la relación Asigna_Materia.
Cada materia puede ser creada o asignada a múltiples usuarios, lo que refleja la flexibilidad del sistema para gestionar diferentes responsabilidades según el rol.


<img width="825" height="502" alt="Opera Captura de pantalla_2025-10-09_001011_lucid app" src="https://github.com/user-attachments/assets/f467ddb9-2e01-4ef9-9d09-ca57668d1aae" />
