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
