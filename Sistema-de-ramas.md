## Estrategia de Ramificación Git
Nuestro sistema de ramas está diseñado para mantener un flujo de trabajo organizado y eficiente. A continuación, se describen las diferentes ramas y su propósito.


### MAIN
Como rama principal que refleja el código de producción (es decir, llegará a nuestros clientes), debe contener el código más estable y libre de errores críticos. Esta rama estará protegida de merges accidentales; solo el Scrum Master o el líder podrá fusionar a través de los releases de versión.
- Despliegue: esta rama se utiliza para desplegar el código en entornos de producción.
- Historial de versiones: las versiones se marcan aquí, proporcionando un historial claro de releases.
- ¿Quién puede pushear? Solo el Scrum Master o el líder técnico.


### HOTFIX
Esta rama solo va a ser creada para parches urgentes en producción, aislando la corrección de bugs críticos sin interrumpir el flujo de desarrollo.
- ¿Quién puede pushear? El Scrum Master o el líder, o cualquier miembro del equipo con capacidad de resolver el problema según la urgencia.


### RELEASE
Una vez acumulados ciertos cambios en la rama de desarrollo que nos permitan completar una o varias historias de usuario o momentos antes de terminar el sprint vamos a crear esta rama para integrar los cambios desde la rama develop (rama con contenido mas raciente) a la rama Main (rama con el codigo mas estable) tambien nos permitiria realizar pruebas de integración y ajustes finales, asegurando que la versión esté libre de fallos antes de ser desplegada en producción. Es una fase intermedia entre el desarrollo y el despliegue.
- Aislamiento de pruebas: posibilita pruebas exhaustivas en un entorno aislado antes de que los cambios lleguen a producción.
- Corrección de errores: facilita la identificación y corrección de errores menores pasados por alto durante el desarrollo.
- Estabilidad garantizada: asegura que el código que se despliega sea la versión más estable y libre de errores.
- ¿Quién puede pushear? El responsable de la release (puede o no ser el Scrum Master).


### DEVELOP
Contiene los últimos cambios en la app que se preparan para la próxima publicación. Es la zona de integración donde se combinan y prueban todas las nuevas funcionalidades, mejoras y resolución de fallos.
- Integración continua: una vez completadas sus tareas, los desarrolladores integran su rama de trabajo aquí.
- Preparación para el lanzamiento: cuando el código en develop está listo, se crea una rama de release desde develop.
- ¿Quién puede pushear? Todos los desarrolladores del equipo.


### FEATURE
Ramas de funcionalidades para organizar y gestionar el desarrollo de nuevas características de manera aislada.
- ¿Quién puede pushear? Todos los desarrolladores del equipo.



## Convención de nombres de ramas
Todos los nombres deben ser escritos en minúscula.


- Ramas de feature: feature/<etapa del trabajo + - + seccion del sitio> (por ejemplo, feature/maqueta-home, feature/frontend-about)
- Ramas de release: release/<versión> (por ejemplo, release/1.2.0)
- Ramas de hotfix: hotfix/<versión> (por ejemplo, hotfix/1.2.1)


## Flujo de Trabajo


### Flujo Básico


1. Se desarrollan nuevas funcionalidades en ramas feature/.
2. Las ramas feature/ completadas se fusionan a develop.
3. Cuando develop acumula suficientes cambios, se crea una rama release/.
4. Tras realizar pruebas y ajustes en release/, se fusiona a main y también a develop.
5. Para correcciones urgentes, se crea una rama hotfix/ desde main.
6. Los hotfix/ se fusionan tanto a main como a develop.
## Convenciones de Nomenclatura
Los nombres de las ramas se deben escribir en minúscula y en Inglés, por ej: "Develop" o "Domuntation"

- *Ramas de feature*:
 feature/<etapa-seccion>
  - Ejemplos: feature/maqueta-home, feature/frontend-about
- *Ramas de release*: release/<versión>
  - Ejemplo: release/1.2.0
- *Ramas de hotfix*: hotfix/<versión>
  - Ejemplo: hotfix/1.2.1


## Resumen de Permisos


| Rama    | ¿Quién puede pushear?                                            |
|---------|------------------------------------------------------------------|
| main    | Solo Scrum Master o líder técnico                                |
| hotfix  | Scrum Master, líder técnico o miembro capacitado según urgencia  |
| release | Responsable de la release                                        |
| develop | Todos los desarrolladores                                        |
| feature | Todos los desarrolladores                                        |
