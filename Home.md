# 🎮 PokéLearn - Wiki del Proyecto

> **Proyecto Final de Ciclo - Desarrollo de Aplicaciones Web (DAW)**

---

## 📋 Introducción

### 🎯 ¿Qué es PokéLearn?
**PokéLearn** es una aplicación web interactiva diseñada para ayudar a los entrenadores Pokémon a crear, gestionar y optimizar sus equipos competitivos. La plataforma combina funcionalidades de creación de equipos como de combates Pokémon.

### 👥 Público Objetivo
- **Jugadores casuales** que quieren mejorar sus equipos
- **Jugadores inexpertos** que quieren probar la magia de los combates Pokémon
- **Comunidad Pokémon** en general

### 💡 Motivación
- **Pasión:** Recordar las horas de diversión que viví durante mi infancia con este juego.
- **Compartir:** Poder facilitar que mis familiares y personas cercanas puedan entender y disfrutar el juego conmigo.
- **Habilidad:** Impulsar la creatividad y estrategia de la parte competitiva del juego.

---

## 🎯 Objetivos

### 🏆 Objetivos Principales
- ✅ **Crear un sistema completo de gestión y creación de equipos Pokémon**
- ✅ **Implementar autenticación segura de usuarios**
- ✅ **Desarrollar interfaz intuitiva**
- ✅ **Desarrollar Pokédex interactiva**
- ✅ **Realizar combates con reglas y valores oficiales de Pokémon**

### 🔧 Objetivos Técnicos
- ✅ **Implementación de Firebase Authentication**
- ✅ **Deploy de la aplicación web en Vercel, Railway y Render**
- ✅ **Implementación de un frontend en React con un backend en Node JS**
- ✅ **Creación de API propia para la comunicación con el frontend**
- ✅ **Uso de diferentes hooks de React**
- ✅ **Uso de librerías y APIs externas**

---

## 🛠️ Tecnologías Utilizadas

### 🎨 **Frontend**
| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **React** | `^18.x` | Framework principal de UI |
| **React Router** | `^6.x` | Navegación y routing |
| **CSS3** | - | Estilos y animaciones |
| **React Icons** | `^4.x` | Iconografía |

**¿Por qué React?** 
- Componentes reutilizables
- Gestión eficiente del estado
- Ecosistema robusto
- Excelente para SPAs

### ⚙️ **Backend**
```
🔧 [COMPLETAR SEGÚN TU IMPLEMENTACIÓN]
- Node.js + Express
- Python + Django/FastAPI
- PHP + Laravel
- Otro...
```

### 🗄️ **Base de Datos**
Se ha elegido MySQL como sistema de persistencia de datos debido a que la gestión de usuarios y equipos en Poke Learn requiere un modelo altamente relacional. MySQL ofrece consistencia, fiabilidad y una sintaxis sencilla, lo que lo convierte en la opción más adecuada para las necesidades de la aplicación.
![database](https://github.com/user-attachments/assets/1567233f-d115-4ff6-868c-616229019dd0)


### 🔗 **APIs y Servicios**
- **PokéAPI** - Datos oficiales de Pokémon
- **JWT** - Autenticación segura

### 🛠️ **Herramientas de Desarrollo**
- **Git** - Control de versiones
- **VS Code** - Editor principal
- **npm** - Gestión de dependencias

---

## 🏗️ Arquitectura de la Aplicación

### 📐 Arquitectura General
```
🏛️ [COMPLETAR CON DIAGRAMA]
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │    Backend      │    │   Base de      │
│   (React)       │◄──►│   (Node.js)     │◄──►│   Datos         │
│                 │    │                 │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │
                              ▼
                       ┌─────────────────┐
                       │    PokéAPI      │
                       │   (Externa)     │
                       └─────────────────┘
```

### 🔄 Flujo de Datos
- **Cliente** → Interacción del usuario
- **Frontend** → Procesa UI y envía requests
- **Backend** → Lógica de negocio y autenticación
- **BD** → Persistencia de equipos y usuarios
- **PokéAPI** → Datos de Pokémon

---

## 🗂️ Diseño de la Base de Datos

### 📊 Diagrama ER
```
📈 [COMPLETAR CON TU DIAGRAMA ER]
```

### 🏗️ Estructura de Tablas

#### 👤 **Users**
```sql
-- [COMPLETAR SEGÚN TU IMPLEMENTACIÓN]
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE,
    email VARCHAR(100) UNIQUE,
    password_hash VARCHAR(255),
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

#### 🦾 **Teams**
```sql
-- [COMPLETAR]
CREATE TABLE teams (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    name VARCHAR(100),
    description TEXT,
    is_favorite BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

#### 🐾 **Team_Pokemon**
```sql
-- [COMPLETAR]
```

---

## 🎨 Wireframes y Look & Feel

### 📱 Wireframes Principales
```
🖼️ [AÑADIR IMÁGENES DE WIREFRAMES]
- Pantalla de login
- Dashboard principal
- Creador de equipos
- Lista de equipos
```

### 🎭 Guía Visual
#### 🌈 Paleta de Colores
```css
:root {
  --primary-blue: #3b82f6;
  --secondary-purple: #8b5cf6;
  --accent-yellow: #fbbf24;
  --dark-bg: #1f2937;
  --light-text: #f9fafb;
}
```

#### 📝 Tipografía
- **Principal:** `System UI, -apple-system, sans-serif`
- **Decorativa:** `[Completar si usas alguna específica]`

#### 🎨 Estilo Visual
- **Diseño moderno** con esquinas redondeadas
- **Gradientes sutiles** en botones y cards
- **Iconos minimalistas** de React Icons
- **Animaciones suaves** en transiciones

---

## 📁 Estructura del Proyecto

```
poke-learn/
├── 📂 frontend/
│   ├── 📂 public/
│   │   ├── 🖼️ favicon.ico
│   │   └── 📄 index.html
│   ├── 📂 src/
│   │   ├── 📂 components/
│   │   │   ├── 🔐 Auth/
│   │   │   ├── 🦾 Teams/
│   │   │   │   ├── 📄 Teams.jsx
│   │   │   │   ├── 📄 TeamsGrid.jsx
│   │   │   │   └── 📄 TeamAdditionalInfo.jsx
│   │   │   └── 🎨 UI/
│   │   ├── 📂 contexts/
│   │   │   ├── 👤 AuthContext.js
│   │   │   └── 🦾 TeamContext.js
│   │   ├── 📂 services/
│   │   │   └── 🔗 apiService.js
│   │   ├── 📂 styles/
│   │   └── 📄 App.jsx
│   └── 📄 package.json
├── 📂 backend/
│   └── 🔧 [Estructura según tecnología elegida]
└── 📄 README.md
```

### 🔑 Archivos Clave
- **`Teams.jsx`** - Componente principal de gestión de equipos
- **`AuthContext.js`** - Manejo global de autenticación
- **`TeamContext.js`** - Estado global de equipos
- **`apiService.js`** - Comunicación con backend

---

## ⚡ Instrucciones de Instalación y Ejecución

### 📋 1. Requisitos Previos
```bash
# Verificar versiones
node --version  # >= 16.0.0
npm --version   # >= 8.0.0
```

### 📥 2. Instalación
```bash
# Clonar repositorio
git clone [TU_REPOSITORIO_URL]
cd poke-learn

# Frontend
cd frontend
npm install

# Backend
cd ../backend
# [COMPLETAR SEGÚN TU BACKEND]
```

### ⚙️ 3. Configuración
```bash
# Variables de entorno
cp .env.example .env
# [COMPLETAR CON TUS VARIABLES]
```

### 🚀 4. Ejecución
```bash
# Frontend (Puerto 3000)
cd frontend
npm start

# Backend
cd backend
# [COMPLETAR]
```

---

## 📊 Metodología de Trabajo

### 🔄 Metodología Utilizada
```
📋 [COMPLETAR]
- SCRUM/Kanban/Waterfall
- Sprints de X semanas
- Reuniones diarias/semanales
```

### 👥 Reparto de Roles
```
🎭 [COMPLETAR SI ES TRABAJO EN EQUIPO]
- Frontend Developer: [Nombre]
- Backend Developer: [Nombre]
- Database Designer: [Nombre]
- UI/UX Designer: [Nombre]
```

### 🛠️ Herramientas de Gestión
- **GitHub Projects** - Gestión de issues y tasks
- **GitHub** - Control de versiones
- **Figma/Adobe XD** - Diseño UI/UX *(si aplica)*

---

## ✨ Funcionalidades Desarrolladas

### 🔐 **Módulo de Autenticación**
- ✅ Registro de usuarios
- ✅ Login/Logout
- ✅ Gestión de sesiones con JWT
- ✅ Rutas protegidas

### 🦾 **Módulo de Gestión de Equipos**
- ✅ Crear nuevos equipos
- ✅ Editar equipos existentes
- ✅ Eliminar equipos
- ✅ Marcar equipos como favoritos
- ✅ Visualización detallada de equipos

### 🐾 **Módulo de Pokémon**
- ✅ Búsqueda de Pokémon
- ✅ Visualización de estadísticas
- ✅ Información de tipos y habilidades
- ✅ Integración con PokéAPI

### 👤 **Módulo de Usuario**
```
🔧 [COMPLETAR SEGÚN IMPLEMENTACIÓN]
- Perfil de usuario
- Configuraciones
- Estadísticas personales
```

---

## 🧪 Pruebas y Validaciones

### ✅ Tests Implementados
```
🔬 [COMPLETAR]
- Tests unitarios con Jest
- Tests de integración
- Tests E2E con Cypress
```

### 🔍 Validaciones Manuales
- ✅ Navegación entre rutas
- ✅ Responsive design
- ✅ Funcionalidades CRUD
- ✅ Manejo de errores

### 🛠️ Herramientas Utilizadas
```
🔧 [COMPLETAR]
- Jest para testing
- React Testing Library
- Postman para APIs
- Chrome DevTools
```

---

## 🚨 Problemas Encontrados y Soluciones

### 🔧 **Problema 1: Estado Asíncrono en React**
```
❌ Problema: Updates de estado no reflejados inmediatamente
✅ Solución: Uso correcto de useEffect y dependencies array
```

### 🔧 **Problema 2: Gestión de Estado Global**
```
❌ Problema: Prop drilling excesivo
✅ Solución: Implementación de Context API
```

### 🔧 **Problema 3: [Tu Problema Específico]**
```
❌ Problema: [Descripción]
✅ Solución: [Tu solución]
```

---

## 🎯 Conclusiones y Mejoras Futuras

### 📈 Objetivos Alcanzados
```
✅ [COMPLETAR]
- Sistema funcional de gestión de equipos
- Interfaz responsive y moderna
- Autenticación segura implementada
```

### 🚀 Mejoras Futuras
- 🔮 **Batalla entre equipos** - Sistema de combate
- 📊 **Estadísticas avanzadas** - Análisis de equipos
- 🌐 **Modo multijugador** - Compartir equipos
- 📱 **App móvil** - React Native
- 🎨 **Temas personalizables** - Dark/Light mode
- 🔍 **Filtros avanzados** - Búsqueda por criterios
- 📚 **Guías estratégicas** - Contenido educativo

### 🎓 Aprendizajes Clave
```
🧠 [COMPLETAR]
- Dominio de React hooks
- Arquitectura de aplicaciones web
- Gestión de estado complejo
- Integración con APIs externas
```

---

## 📚 Bibliografía y Recursos

### 📖 Documentación Oficial
- [React Documentation](https://react.dev/)
- [React Router](https://reactrouter.com/)
- [PokéAPI Documentation](https://pokeapi.co/docs/v2)

### 🎓 Tutoriales y Guías
```
📝 [COMPLETAR CON TUS RECURSOS]
- Tutorial específico que seguiste
- Curso online realizado
- Video tutoriales consultados
```

### 🛠️ Herramientas y Recursos
- [React Icons](https://react-icons.github.io/react-icons/)
- [CSS-Tricks](https://css-tricks.com/)
- [MDN Web Docs](https://developer.mozilla.org/)

### 🎨 Diseño y UI/UX
```
🎨 [COMPLETAR]
- Dribbble/Behance para inspiración
- Figma/Adobe XD para diseño
- Paletas de colores utilizadas
```

---

<div align="center">

### 🎮 **¡Gracias por explorar PokéLearn!**

*"Gotta catch 'em all... and organize them perfectly!"*

---

**Proyecto Final DAW 2024-2025**  
*Desarrollado con ❤️ y mucho ☕*

</div>
