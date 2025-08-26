# 🗄️ Backend | Examen Final de Carrera
# 🖥️ Backend – Sistema de Gestión de Renta de Carros

## 📖 Descripción  
Este repositorio contiene el **backend en Node.js + Express** del Sistema de Gestión de Renta de Carros.  
La API proporciona los endpoints necesarios para que el frontend gestione los datos de forma segura.  

Se implementa autenticación, validación de datos y operaciones CRUD sobre las colecciones principales.  

---

## 🚀 Tecnologías utilizadas  
- **Node.js** – Entorno de ejecución.  
- **Express.js** – Framework para APIs REST.  
- **MongoDB / PostgreSQL** – Base de datos.  
- **Mongoose / Prisma** – ORM/ODM para manejar datos.  
- **JWT** – Autenticación basada en tokens.  
- **bcryptjs** – Hashing de contraseñas.  
- **Dotenv** – Manejo de variables de entorno.  

---

## 📂 Estructura del proyecto  
```bash
backend-webapp-main/
│── src/
│   ├── controllers/       # Lógica de negocio
│   ├── models/            # Modelos de base de datos
│   ├── routes/            # Rutas de la API
│   ├── middlewares/       # Middlewares de autenticación
│   ├── config/            # Configuración (BD, variables entorno)
│   └── index.js           # Punto de entrada
│── package.json           # Dependencias y scripts
```

---

## 📦 Instalación y ejecución  

1. **Clonar el repositorio (ejemplo)**  
   ```bash
   git clone https://github.com/usuario/backend-caso2.git
   cd backend-caso2
   ```

2. **Instalar dependencias**  
   ```bash
   npm install
   ```

3. **Configurar variables de entorno**  
   Crear un archivo `.env` en la raíz del proyecto.  
   ```env
   PORT=3000
   DB_URL=mongodb://localhost:27017/caso2
   JWT_SECRET=clave_secreta
   ```

4. **Ejecutar en modo desarrollo**  
   ```bash
   npm run dev
   ```

---

## 🧩 Módulos del sistema  

### 🔹 Login  
- Permite a los usuarios autenticarse  
- Gestiona la sesión para acceder a los módulos internos  

### 🔹 Clientes  
- CRUD de clientes  
- Gestión de datos personales y de contacto  

### 🔹 Vehículos  
- CRUD de vehículos  
- Consulta disponibilidad y características  

### 🔹 Reservas  
- Registro de reservas de vehículos  
- Asociación de clientes con vehículos  
- Consulta y gestión de reservas activas  

---

## 👥 Autores  
- Jhonny Villanueva  
- Cristian Tambaco  
