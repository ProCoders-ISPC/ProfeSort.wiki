#### 🛠 *Desarrollo*
- [🌐 HTML Semántico](#html-semantico)
- [🎨 Convención BEM para CSS](#bem-css)
- [🐍 Convención Python/Django](#python-django)
- [⚡ Nomenclatura Angular](#angular)

</td>
</tr>
</table>

---



---

### <a name="convenciones"></a> Convenciones de nomenclatura y escritura del proyecto

Aquí puedes añadir una introducción general a las convenciones si lo deseas, antes de entrar en los detalles de cada tecnología.

### <a name="html-semantico"></a> 🌐 HTML Semántico

<p>
Para este proyecto se utilizará <strong>HTML Semántico</strong> con el objetivo de organizar el contenido de manera más clara, accesible y eficiente.
Se dará prioridad al uso adecuado de etiquetas como <code>&lt;header&gt;</code>, <code>&lt;nav&gt;</code>, <code>&lt;main&gt;</code>, <code>&lt;section&gt;</code>, <code>&lt;article&gt;</code> y <code>&lt;footer&gt;</code>, evitando el uso excesivo de elementos genéricos como <code>&lt;div&gt;</code>, salvo en situaciones en que sea indispensable.
</p>

### <a name="bem-css"></a> 🎨 Convención de Nombres en CSS con BEM

<p>
En cuanto a la escritura de estilos CSS, el equipo ha decidido implementar la metodología <strong>BEM (Block Element Modifier)</strong>.
Esta convención de nomenclatura permitirá mantener el código ordenado, predecible y fácil de escalar a medida que el proyecto crezca.
Las clases seguirán el formato <code>bloque__elemento--modificador</code>, promoviendo una estructura clara en el HTML y facilitando la comprensión entre todos los desarrolladores del equipo.</p>

### <a name="python-django"></a> 🐍 Convención de Nombres en Python y Django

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

### <a name="angular"></a> ⚡ Nomenclatura Angular

#### Archivos y carpetas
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

#### Convenciones de código
<ul>
  <li><strong>Clases:</strong> PascalCase (<code>UserService</code>, <code>LoginComponent</code>)</li>
  <li><strong>Variables, métodos y propiedades:</strong> camelCase (<code>userName</code>, <code>getUserData()</code>)</li>
  <li><strong>Selectores de componentes:</strong> prefijo + nombre en kebab-case (<code>app-user-profile</code>)</li>
  <li><strong>Rutas:</strong> kebab-case (<code>/user-profile</code>)</li>
</ul>

#### Buenas prácticas
<ul>
  <li>Una clase pública por archivo <code>.ts</code>.</li>
  <li>Organizar archivos en carpetas según su funcionalidad.</li>
  <li>Propiedades privadas: se puede usar prefijo <code>_</code> (opcional).</li>
</ul>

---



