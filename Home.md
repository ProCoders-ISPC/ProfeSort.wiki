<h1>Wiki - Proyecto Procoders</h1>

<p>
  Bienvenido a la documentación oficial del proyecto ProfeSort del equipo <strong>Procoders</strong>.<br>
</p>


<hr>

<div align="center">
  <h2>📂 Índice de contenidos</h2>
  <ul style="list-style: none; padding-left: 0;">
    <li>
      <a href="https://github.com/ProCoders-ISPC/ProfeSort/wiki/Sistema-de-ramas">Sistema de ramas</a><br>
      <small>Aquí se puede ver como organizamos las ramas de nuestro proyecto.</small>
    </li>
    <li>
      <a href="https://github.com/ProCoders-ISPC/ProfeSort/wiki/Requerimientos-(IEEE-830)-----Backlog">Requerimientos (IEEE 830) + Backlog</a><br>
      <small>Aquí se encuentra la documentación y el listado de funcionalidades que vamos a desarrollar.</small>
    </li>
    <li>
      <a href="https://github.com/ProCoders-ISPC/ProfeSort/wiki/Novedades-del-equipo-y-reuniones">Novedades del equipo y reuniones</a><br>
      <small>Aquí se puede observar los resúmenes de nuestras reuniones y decisiones importantes.</small>
    </li>
    <li>
      <a href="#convenciones">Convenciones de nomenclatura y escritura del proyecto</a><br>
      <small>Aquí se encuentran las reglas de nomenclatura y estilo que utilizaremos para HTML, CSS, Angular y Python/Django.</small>
    </li>
  </ul>
</div>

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



<h2 id="convenciones">Convenciones de nomenclatura y escritura del proyecto</h2>

<h2>HTML Semántico</h3>

  <p>
  Para este proyecto se utilizará <strong>HTML Semántico</strong> con el objetivo de organizar el contenido de manera más clara, accesible y eficiente. 
  Se dará prioridad al uso adecuado de etiquetas como <code>&lt;header&gt;</code>, <code>&lt;nav&gt;</code>, <code>&lt;main&gt;</code>, <code>&lt;section&gt;</code>, <code>&lt;article&gt;</code> y <code>&lt;footer&gt;</code>, evitando el uso excesivo de elementos genéricos como <code>&lt;div&gt;</code>, salvo en situaciones en que sea indispensable.
</p>

<h2>Convención de Nombres en CSS con BEM</h3>
  <p>
  En cuanto a la escritura de estilos CSS, el equipo ha decidido implementar la metodología <strong>BEM (Block Element Modifier)</strong>. 
  Esta convención de nomenclatura permitirá mantener el código ordenado, predecible y fácil de escalar a medida que el proyecto crezca. 
  Las clases seguirán el formato <code>bloque__elemento--modificador</code>, promoviendo una estructura clara en el HTML y facilitando la comprensión entre todos los desarrolladores del equipo.</p>

<h2>Convención de Nombres en Python y Django</h2>
<p>
Para el desarrollo backend con <strong>Python y Django</strong>, se seguirá la convención oficial de estilo <strong>PEP8</strong>. 
Esto permitirá mantener un código limpio, uniforme y fácil de mantener dentro del equipo. 
Las principales reglas que aplicaremos serán:
</p>
<ul>
  <li><strong>Archivos y carpetas:</strong> nombres en minúscula, separados por guiones bajos (<code>user_profile.py</code>).</li>
  <li><strong>Clases:</strong> PascalCase (<code>UserProfile</code>, <code>ProductView</code>).</li>
  <li><strong>Funciones, métodos y variables:</strong> snake_case (<code>get_user_data()</code>, <code>user_email</code>).</li>
  <li><strong>Constantes:</strong> MAYÚSCULAS_SEPARADAS_POR_GUIONES_BAJOS (<code>MAX_USERS</code>).</li>
</ul>


<h1>Nomenclatura Angular</h1>

<h2>Archivos y carpetas</h2>
<p>Los archivos se nombran en minúscula y separados por puntos:</p>
<ul>
  <li>Módulo: <code>nombre.module.ts</code></li>
  <li>Componente: <code>nombre.component.ts/html/scss</code></li>
  <li>Servicio: <code>nombre.service.ts</code></li>
  <li>Interface: <code>nombre.interface.ts</code></li>
  <li>Pipe: <code>nombre.pipe.ts</code></li>
  <li>Directiva: <code>nombre.directive.ts</code></li>
  <li>Modelo: <code>nombre.model.ts</code></li>
</ul>

<h2>Convenciones de código</h2>
<ul>
  <li><strong>Clases:</strong> PascalCase (<code>UserService</code>, <code>LoginComponent</code>)</li>
  <li><strong>Variables, métodos y propiedades:</strong> camelCase (<code>userName</code>, <code>getUserData()</code>)</li>
  <li><strong>Selectores de componentes:</strong> prefijo + nombre en kebab-case (<code>app-user-profile</code>)</li>
  <li><strong>Rutas:</strong> kebab-case (<code>/user-profile</code>)</li>
</ul>

<h2>Buenas prácticas</h2>
<ul>
  <li>Una clase pública por archivo <code>.ts</code>.</li>
  <li>Organizar archivos en carpetas según su funcionalidad.</li>
  <li>Propiedades privadas: se puede usar prefijo <code>_</code> (opcional).</li>
</ul>


