# Node.js Server Template 🚀

Plantilla base para backend con Node.js + Express, usando JavaScript moderno (ES Modules).

Incluye configuración inicial lista para escalar con base de datos (Sequelize + SQLite), middlewares y estructura profesional.

---

## 📦 Requisitos

* Node.js v18 o superior
* npm

---

## ⚙️ Instalación

Clonar el repositorio:

```bash
git clone https://github.com/QuimeyAlejo/template-server-node.git
cd template-servernodejs
```

Instalar dependencias:

```bash
npm install
```

---

## 🔐 Variables de entorno (.env)

Antes de levantar el servidor, crear un archivo `.env` en la raíz del proyecto.

Ejemplo básico:

```env
PORT=3000
```

📌 Notas importantes:

* El archivo `.env` está ignorado en `.gitignore`
* Nunca subas variables sensibles a GitHub
* Podés agregar más variables según necesites:

Ejemplo extendido:

```env
PORT=3000
DB_NAME=database.sqlite
```

---

## 🚀 Scripts disponibles

### ▶️ Modo desarrollo

```bash
npm run dev
```

* Usa `node --watch`
* Reinicia automáticamente el servidor al detectar cambios

---

### 🟢 Modo producción

```bash
npm start
```

---

## 🌐 Acceso al servidor

Por defecto:

```
http://localhost:3000
```

---

## 📁 Estructura del proyecto

```
src/
│
├── controllers/   # Controladores (manejo de requests)
├── routes/        # Definición de rutas
├── services/      # Lógica de negocio
├── middlewares/   # Middlewares personalizados
├── config/        # Configuración (DB, variables, etc.)
├── app.js         # Configuración de Express
└── index.js       # Entry point del servidor
```

---

## 🧠 Tecnologías utilizadas

* Node.js
* Express 5
* Sequelize
* SQLite
* dotenv
* cors
* morgan (logger de requests)

---

## 🗄️ Base de datos

El proyecto está preparado para usar Sequelize con SQLite.

Podés configurar la conexión en:

```
src/config/
```

Y usar variables del `.env` para manejar distintos entornos.

---

## ✨ Características

* Soporte para ES Modules (`"type": "module"`)
* Auto-reload sin dependencias externas (`node --watch`)
* Estructura escalable tipo MVC
* Preparado para integrar APIs, autenticación y DB

---

## 📌 Buenas prácticas incluidas

* Separación por capas (routes, controllers, services)
* Uso de variables de entorno
* Middlewares desacoplados
* Logger con morgan

---

## 🚧 Próximas mejoras sugeridas

* Validación de datos (Joi / Zod)
* Manejo global de errores
* Autenticación (JWT)
* Dockerización
* Testing (Jest / Supertest)

---

## 👨‍💻 Autor

Lopez Quimey Alejo
