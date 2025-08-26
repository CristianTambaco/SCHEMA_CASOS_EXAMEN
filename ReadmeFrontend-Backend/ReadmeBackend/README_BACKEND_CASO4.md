# 🗄️ Backend | Examen Final de Carrera
# 🖥️ Backend – Sistema de Gestión de Tickets de Asistencia Técnica

## 📖 Descripción  
Este repositorio contiene el **backend en Node.js + Express** del Sistema de Gestión de Tickets de Asistencia Técnica.  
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
   git clone https://github.com/usuario/backend-caso4.git
   cd backend-caso4
   ```

2. **Instalar dependencias**  
   ```bash
   npm install
   ```

3. **Configurar variables de entorno**  
   Crear un archivo `.env` en la raíz del proyecto.  
   ```env
   PORT=3000
   DB_URL=mongodb://localhost:27017/caso4
   JWT_SECRET=clave_secreta
   ```

4. **Ejecutar en modo desarrollo**  
   ```bash
   npm run dev
   ```

---

## 🧩 Módulos del sistema  

### 🔹 Login  
- Autenticación de usuarios  
- Acceso a los diferentes módulos del sistema  

### 🔹 Técnicos  
- Gestión de técnicos registrados  
- Asignación de tickets a técnicos  

### 🔹 Tickets  
- Registro y seguimiento de tickets de asistencia  
- Cambio de estado y resolución de tickets  

### 🔹 Clientes  
- CRUD de clientes  
- Visualización de historial de tickets por cliente  

---

## 👥 Autores  
- Jhonny Villanueva  
- Cristian Tambaco  
