# 💻 Frontend | Examen Final de Carrera
# 🎓 Frontend – Sistema de Gestión de Citas Médicas

## 📖 Descripción  
Este repositorio contiene el **frontend en React** del Sistema de Gestión de Citas Médicas.  
La aplicación ofrece una interfaz web intuitiva para que los usuarios puedan autenticarse y gestionar la información del sistema.  

El frontend se comunica con el backend mediante una API REST para ejecutar operaciones CRUD y validar credenciales de usuario.  

---

## 🚀 Tecnologías utilizadas  
- **React.js** – Biblioteca principal para la construcción de interfaces.  
- **React Router DOM** – Manejo de rutas y navegación.  
- **React Hook Form** – Gestión eficiente de formularios.  
- **Axios** – Cliente HTTP para la API backend.  
- **TailwindCSS** – Estilos responsivos.  
- **React Toastify** – Notificaciones.  
- **Vite** – Entorno de desarrollo rápido.  

---

## 📂 Estructura del proyecto  
```bash
frontend-webapp-main/
│── public/                # Archivos estáticos
│── src/
│   ├── components/        # Componentes reutilizables
│   ├── pages/             # Páginas principales del sistema
│   ├── routes/            # Configuración de rutas
│   ├── services/          # Consumo de la API backend
│   ├── context/           # Contexto global (ej. autenticación)
│   └── App.jsx            # Componente principal
│── package.json           # Dependencias y scripts
│── vite.config.js         # Configuración de Vite
```

---

## 📦 Instalación y ejecución  

1. **Clonar el repositorio (ejemplo)**  
   ```bash
   git clone https://github.com/usuario/frontend-caso3.git
   cd frontend-caso3
   ```

2. **Instalar dependencias**  
   ```bash
   npm install
   ```

3. **Configurar variables de entorno**  
   Crear un archivo `.env` en la raíz del proyecto.  
   ```env
   VITE_API_URL=http://localhost:3000/api
   ```

4. **Ejecutar en modo desarrollo**  
   ```bash
   npm run dev
   ```

5. **Construir para producción** 
   ```bash
   npm run build
   ```

---

## 🧩 Módulos del sistema  

### 🔹 Login  
- Autenticación de usuarios  
- Gestión de acceso a los módulos  

### 🔹 Pacientes  
- CRUD de pacientes  
- Visualización del historial médico  

### 🔹 Especialidades  
- Gestión de especialidades médicas  
- Consulta de disponibilidad de médicos por especialidad  

### 🔹 Citas  
- Registro de nuevas citas  
- Asociación de pacientes con especialidades  
- Gestión y consulta de citas  

---

## 👥 Autores  
- Jhonny Villanueva
- Cristian Tambaco 

