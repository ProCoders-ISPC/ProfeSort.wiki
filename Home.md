<h1>Wiki - Proyecto Procoders</h1>

<p>
  Bienvenido a la documentación oficial del proyecto ProfeSort del equipo <strong>Procoders</strong>.<br>
</p>


<hr>

<h2>📂 Índice de contenidos</h2>
<ul>
  <li><a href="https://github.com/ProCoders-ISPC/ProfeSort/wiki/Novedades-del-equipo-y-reuniones">Sistema de ramas</a></li>
  <li><a href="https://github.com/ProCoders-ISPC/ProfeSort/wiki/Requerimientos-(IEEE-830)---Backlog">Requerimientos (IEEE 830) + Backlog</a></li>
  <li><a href="https://github.com/ProCoders-ISPC/ProfeSort/wiki/Novedades-del-equipo-y-reuniones">Novedades del equipo y reuniones</a></li>
  <li><a href="#convenciones">Convenciones de nomenclatura y escritura del proyecto</a></li>
</ul>
<p><strong>Aclaración:</strong> Las secciones listadas en esta wiki estarán accesibles desde el <u>panel derecho</u>, permitiendo una navegación rápida entre los diferentes apartados del proyecto.</p>

<hr>

<div align="center">

  <h2>Equipo de Desarrollo</h2>

  <table>
    <tr>
      <td>
        <a href="https://github.com/Malvadapapa" target="_blank">Cristian Vargas</a><br>
        <strong>Scrum Master</strong><br>
        <a href="mailto:cristian.v62@gmail.com">cristian.v62@gmail.com</a>
      </td>
      <td>
        <a href="https://github.com/danicba03" target="_blank">Daniel Paez</a><br>
        Desarrollador<br>
        <a href="mailto:dani.mercadolibre03@gmail.com">dani.mercadolibre03@gmail.com</a>
      </td>
      <td>
        <a href="https://github.com/juangioda" target="_blank">Juan Ignacio Gioda</a><br>
        Desarrollador<br>
        <a href="mailto:juangioda@gmail.com">juangioda@gmail.com</a>
      </td>
    </tr>
    <tr>
      <td>
        <a href="https://github.com/JPsanchezbrandan" target="_blank">Juan Pablo Sánchez</a><br>
        Desarrollador<br>
        <a href="mailto:jpsanchezbrandan@gmail.com">jpsanchezbrandan@gmail.com</a>
      </td>
      <td>
        <a href="https://github.com/KaryQuinteros" target="_blank">Karina Quinteros</a><br>
        Desarrolladora<br>
        <a href="mailto:karinaq38@gmail.com">karinaq38@gmail.com</a>
      </td>
      <td>
        <a href="https://github.com/lauzarg" target="_blank">Laura Zarate</a><br>
        Desarrolladora<br>
        <a href="mailto:lauzarg@gmail.com">lauzarg@gmail.com</a>
      </td>
    </tr>
  </table>

</div>

<hr>

<h2 id="sistema-de-ramas">Sistema de ramas</h2>
<p>
  Esta sección presentará una guía breve sobre cómo se organizarán las ramas del repositorio. Esta convención buscará mantener un flujo de trabajo ordenado y facilitar la integración del código.
</p>

<hr>

<h2 id="requerimientos">Requerimientos (IEEE 830) + Backlog</h2>
<p>
  En esta sección se incluirá la documentación de requerimientos del sistema basada en el estándar IEEE 830, junto con el backlog de funcionalidades que guiará el desarrollo del proyecto.
</p>

<hr>

<h2 id="reuniones">Novedades del equipo y reuniones</h2>
<p>
  Aquí se documentarán los encuentros del equipo, los acuerdos alcanzados, decisiones importantes y novedades generales que impacten en el desarrollo.
</p>

<hr>

<h2 id="convenciones">Convenciones de nomenclatura y escritura del proyecto</h2>

<h3>HTML Semántico</h3>

  <p>
  Para este proyecto se utilizará <strong>HTML Semántico</strong> con el objetivo de organizar el contenido de manera más clara, accesible y eficiente. 
  Se dará prioridad al uso adecuado de etiquetas como <code>&lt;header&gt;</code>, <code>&lt;nav&gt;</code>, <code>&lt;main&gt;</code>, <code>&lt;section&gt;</code>, <code>&lt;article&gt;</code> y <code>&lt;footer&gt;</code>, evitando el uso excesivo de elementos genéricos como <code>&lt;div&gt;</code>, salvo en situaciones en que sea indispensable.
</p>

<h3>Convención de Nombres en CSS con BEM</h3>
  <p>
  En cuanto a la escritura de estilos CSS, el equipo ha decidido implementar la metodología <strong>BEM (Block Element Modifier)</strong>. 
  Esta convención de nomenclatura permitirá mantener el código ordenado, predecible y fácil de escalar a medida que el proyecto crezca. 
  Las clases seguirán el formato <code>bloque__elemento--modificador</code>, promoviendo una estructura clara en el HTML y facilitando la comprensión entre todos los desarrolladores del equipo.</p>

<h3>Convenciones de Nombres en JavaScript</h3>

<h4>- CamelCase para Variables</h4>
<p>Las variables deben nombrarse utilizando la convención <strong>camelCase</strong>. En esta convención, la primera palabra comienza con minúscula, y las siguientes palabras empiezan con mayúscula.</p>
<p>El uso de <strong>camelCase</strong> permite que el nombre de la variable sea legible y fácilmente comprensible, a la vez que mantiene una estructura consistente en todo el proyecto.</p>

<h4>- PascalCase para Clases</h4>
<p>Las clases deben nombrarse utilizando la convención <strong>PascalCase</strong>, en la cual todas las palabras comienzan con mayúscula, incluyendo la primera.</p>
<p>Usar <strong>PascalCase</strong> para las clases hace que se distingan claramente de las variables y funciones, mejorando la organización del código y su legibilidad.</p>

<h4>- UPPER_CASE para Constantes</h4>
<p>Las constantes deben escribirse en <strong>UPPER_CASE</strong> (mayúsculas), utilizando guiones bajos para separar las palabras. Esto hace que las constantes sean fácilmente identificables en el código.</p>
<p>La convención <strong>UPPER_CASE</strong> permite que las constantes se destaquen del resto del código, lo que es útil cuando se desea enfatizar que un valor no debe modificarse.</p>

<h1>Nomenclatura Angular</h1>

<h2>Archivos y carpetas</h2>
<ul>
  <li>Módulos: <code>nombre.module.ts</code></li>
  <li>Componentes: <code>nombre.component.ts</code>, <code>nombre.component.html</code>, <code>nombre.component.scss</code></li>
  <li>Servicios: <code>nombre.service.ts</code></li>
  <li>Interfaces: <code>nombre.interface.ts</code></li>
  <li>Pipes: <code>nombre.pipe.ts</code></li>
  <li>Directivas: <code>nombre.directive.ts</code></li>
  <li>Modelos: <code>nombre.model.ts</code></li>
</ul>
<p>Los nombres de archivos se escriben en minúscula, separados por puntos.</p>

<h2>Clases</h2>
<ul>
  <li>PascalCase: ejemplo <code>UserService</code>, <code>LoginComponent</code>, <code>AppModule</code>.</li>
</ul>

<h2>Selectores de componentes</h2>
<ul>
  <li>Prefijo seguido de nombre en kebab-case. Ejemplo: <code>app-user-profile</code>.</li>
</ul>

<h2>Variables, métodos y propiedades</h2>
<ul>
  <li>camelCase: ejemplo <code>userName</code>, <code>getUserData()</code>, <code>formGroup</code>.</li>
</ul>

<h2>Rutas</h2>
<ul>
  <li>kebab-case: ejemplo <code>/user-profile</code>, <code>/admin/dashboard</code>.</li>
</ul>

<h2>Buenas prácticas</h2>
<ul>
  <li>Un archivo <code>.ts</code> debe contener una sola clase pública.</li>
  <li>Organizar los componentes, servicios y modelos en carpetas por funcionalidad.</li>
  <li>Las propiedades privadas pueden iniciar con <code>_</code>, aunque no es obligatorio.</li>
</ul>



