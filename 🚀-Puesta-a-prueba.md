# Demo de ProfeSort

La demo de **ProfeSort** permite probar y mostrar la aplicación sin necesidad de un servidor o base de datos real.  
Esto se logra gracias a una **API simulada (mock-api)**, que utiliza un archivo local (`db.json`) con datos de ejemplo.

---

### ¿Qué debo saber?
- Si se cierra la ventana/terminal donde corre la simulación, la app dejará de mostrar datos.  
- Los datos pueden cambiarse desde la app o directamente editando el archivo `db.json`.  

---

## 💻 Cómo levantar el entorno de desarrollo

### 1. Clonar el repositorio
```bash
git clone https://github.com/ProCoders-ISPC/ProfeSort.git
cd ProfeSort

2. Instalar dependencias

Instalar dependencias del frontend:

cd frontend
npm install


3. Instalar json-server (solo la primera vez)
npm install -g json-server


💡 Si prefieres evitar la instalación global, puedes usar npx directamente en el paso 4.

4. Iniciar el mock-api
npx json-server@0.17.4 --watch db.json --routes routes.json --middlewares middleware.js --port 3000


La API simulada quedará disponible en:
👉 http://localhost:3000/

5. Iniciar el frontend
ng serve


La aplicación quedará disponible en:
👉 http://localhost:4200/
