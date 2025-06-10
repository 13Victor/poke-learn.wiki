# PokéLearn - Proyecto Final de Ciclo DAW

## Introducción

### Breve descripción del proyecto
**PokéLearn** es una aplicación web interactiva diseñada para ayudar a los entrenadores Pokémon a crear, gestionar y optimizar sus equipos competitivos. La plataforma combina funcionalidades de creación de equipos como de combates Pokémon.

### Público objetivo
- **Jugadores casuales** que quieren mejorar sus equipos
- **Jugadores inexpertos** que quieren probar la magia de los combates Pokémon
- **Comunidad Pokémon** en general

### Motivación para elegir el proyecto
- **Pasión:** Recordar las horas de diversión que viví durante mi infancia con este juego
- **Compartir:** Poder facilitar que mis familiares y personas cercanas puedan entender y disfrutar el juego conmigo
- **Habilidad:** Impulsar la creatividad y estrategia de la parte competitiva del juego

## Objetivos

### Objetivos Principales
- Crear un sistema completo de gestión y creación de equipos Pokémon
- Implementar autenticación segura de usuarios
- Desarrollar interfaz intuitiva
- Desarrollar Pokédex interactiva
- Realizar combates con reglas y valores oficiales de Pokémon

### Objetivos Técnicos
- Implementación de Firebase Authentication
- Deploy de la aplicación web en Vercel, Railway y Render
- Implementación de un frontend en React con un backend en Node JS
- Creación de API propia para la comunicación con el frontend
- Uso de diferentes hooks de React
- Uso de librerías y APIs externas

## Tecnologías utilizadas

### Front-end
**Tecnologías:** React, CSS

**Razón de selección:** React permite crear una interfaz de usuario dinámica y eficiente mediante componentes reutilizables y una gestión óptima del estado. Su ecosistema robusto y la facilidad para manejar interacciones complejas lo convierte en la elección perfecta para una aplicación educativa interactiva como Poke Learn.

### Back-end
**Tecnologías:** Node.js, Express.js

**Razón de selección:** Node.js ofrece un entorno de ejecución JavaScript del lado del servidor que permite usar el mismo lenguaje en frontend y backend, simplificando el desarrollo. Su arquitectura orientada a eventos y su gran ecosistema de paquetes npm lo hacen ideal para crear APIs REST eficientes y escalables.

### Base de datos
**Tecnologías:** MySQL

**Razón de selección:** Se ha elegido MySQL como sistema de persistencia de datos debido a que la gestión de usuarios y equipos en Poke Learn requiere un modelo altamente relacional. MySQL ofrece consistencia, fiabilidad y una sintaxis sencilla, lo que lo convierte en la opción más adecuada para las necesidades de la aplicación.

### Otras tecnologías
- **Deploy:** Vercel, Railway, Render
- **APIs:** PokéAPI (datos oficiales de Pokémon)
- **Autenticación:** JWT & Firebase
- **Control de versiones:** GitHub
- **Editor:** VS Code
- **Gestión de dependencias:** npm

## Arquitectura de la aplicación

### Estructura general
```
backend/
├── config
├── data
├── database
├── middlewares
├── routes
└── utils

frontend/
├── public
└── src/
    ├── components/
    │   ├── Battle
    │   ├── Common
    │   ├── Pokedex
    │   ├── TeamMaker
    │   └── Teams
    ├── contexts
    ├── hooks
    ├── services
    ├── styles
    └── utils
```

### Flujo de datos
- **Cliente** → Interacción del usuario
- **Frontend** → Procesa UI y envía requests
- **Backend** → Lógica de negocio y autenticación
- **BD** → Persistencia de equipos y usuarios
- **PokéAPI** → Datos de Pokémon

## Diseño de la base de datos o sistema de persistencia

![database](https://github.com/user-attachments/assets/1567233f-d115-4ff6-868c-616229019dd0)

### Descripción de tablas principales

#### **user** - Gestión de usuarios
```sql
CREATE TABLE `user` (
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `user_name` VARCHAR(255) NOT NULL UNIQUE,
    `email` VARCHAR(255) NOT NULL UNIQUE,
    `password` VARCHAR(255) NOT NULL,
    `profile_picture` VARCHAR(255) DEFAULT NULL,
    `firebase_uid` VARCHAR(128) NULL,
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `last_login` DATETIME
);
```

#### **team** - Equipos de usuario
```sql
CREATE TABLE `team` (
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `name` VARCHAR(255) NOT NULL,
    `user_id` INT UNSIGNED NOT NULL,
    `created_at` TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    `is_favorite` BOOLEAN NOT NULL DEFAULT FALSE,
    FOREIGN KEY (`user_id`) REFERENCES `user`(`id`) ON DELETE CASCADE
);
```

#### **team_pokemon** - Pokémon en equipos
```sql
CREATE TABLE `team_pokemon` (
    `id` INT UNSIGNED NOT NULL AUTO_INCREMENT PRIMARY KEY,
    `team_id` INT UNSIGNED NOT NULL,
    `pokemon_name` VARCHAR(255),
    `pokemon_id` VARCHAR(255),
    `image` VARCHAR(255) DEFAULT NULL,
    `level` TINYINT UNSIGNED DEFAULT 100,
    `nature` VARCHAR(50) DEFAULT 'Hardy',
    `slot` TINYINT UNSIGNED NOT NULL,
    FOREIGN KEY (`team_id`) REFERENCES `team`(`id`) ON DELETE CASCADE
);
```

#### **pokemon_evs** - Effort Values
```sql
CREATE TABLE `pokemon_evs` (
    `team_pokemon_id` INT UNSIGNED NOT NULL PRIMARY KEY,
    `hp` TINYINT UNSIGNED NOT NULL DEFAULT 0,
    `atk` TINYINT UNSIGNED NOT NULL DEFAULT 0,
    `def` TINYINT UNSIGNED NOT NULL DEFAULT 0,
    `spatk` TINYINT UNSIGNED NOT NULL DEFAULT 0,
    `spdef` TINYINT UNSIGNED NOT NULL DEFAULT 0,
    `speed` TINYINT UNSIGNED NOT NULL DEFAULT 0,
    FOREIGN KEY (`team_pokemon_id`) REFERENCES `team_pokemon`(`id`) ON DELETE CASCADE
);
```

#### **pokemon_ivs** - Individual Values
```sql
CREATE TABLE `pokemon_ivs` (
    `team_pokemon_id` INT UNSIGNED NOT NULL PRIMARY KEY,
    `hp` TINYINT UNSIGNED NOT NULL DEFAULT 31,
    `atk` TINYINT UNSIGNED NOT NULL DEFAULT 31,
    `def` TINYINT UNSIGNED NOT NULL DEFAULT 31,
    `spatk` TINYINT UNSIGNED NOT NULL DEFAULT 31,
    `spdef` TINYINT UNSIGNED NOT NULL DEFAULT 31,
    `speed` TINYINT UNSIGNED NOT NULL DEFAULT 31,
    FOREIGN KEY (`team_pokemon_id`) REFERENCES `team_pokemon`(`id`) ON DELETE CASCADE
);
```

### Relaciones entre tablas
- **user** → **team**: Un usuario puede tener múltiples equipos (1:N)
- **team** → **team_pokemon**: Un equipo puede tener hasta 6 Pokémon (1:N)
- **team_pokemon** → **pokemon_evs/ivs/stats/moves/build**: Cada Pokémon tiene sus valores únicos (1:1)

El diseño permite una gestión completa de equipos competitivos, almacenando todos los valores necesarios para el cálculo de estadísticas y combates.

## Wireframes y Look & Feel

### Guía visual del diseño

#### Tipografía
- **Principal:** System UI, -apple-system, sans-serif
- **Decorativa:** Rubik

#### Estilo visual
- **Colores dinámicos** basados en los tipos de Pokémon para crear variedad visual
- **Diseño moderno** con interfaz limpia y funcional
- **Elementos interactivos** que responden a la temática Pokémon
- **Responsive design** adaptado a diferentes dispositivos

## Estructura del proyecto

```
poke-learn/
├── frontend/
│   ├── public/
│   │   ├── favicon.ico
│   │   └── index.html
│   ├── src/
│   │   ├── components/
│   │   │   ├── Auth/
│   │   │   ├── Teams/
│   │   │   │   ├── Teams.jsx
│   │   │   │   ├── TeamsGrid.jsx
│   │   │   │   └── TeamAdditionalInfo.jsx
│   │   │   └── UI/
│   │   ├── contexts/
│   │   │   ├── AuthContext.js
│   │   │   └── TeamContext.js
│   │   ├── services/
│   │   │   └── apiService.js
│   │   ├── styles/
│   │   └── App.jsx
│   └── package.json
├── backend/
│   └── [Estructura del backend]
└── README.md
```

### Archivos clave
- **Teams.jsx** - Componente principal de gestión de equipos
- **AuthContext.js** - Manejo global de autenticación
- **TeamContext.js** - Estado global de equipos
- **apiService.js** - Comunicación con backend

## Instrucciones de instalación y ejecución

### 1. Requisitos previos
- Node.js >= 16.0.0
- npm >= 8.0.0
- MySQL Server

### 2. Instalación
```bash
# Clonar el repositorio
git clone [URL_DEL_REPOSITORIO]
cd pokelearn

# Instalar dependencias del backend
cd backend
npm install

# Instalar dependencias del frontend
cd ../frontend
npm install
```

### 3. Configuración
```bash
# Backend - configurar variables de entorno
cd backend
cp .env.example .env
# Editar .env con tus configuraciones de BD y Firebase

# Frontend - configurar variables de entorno
cd ../frontend
cp .env.example .env
# Configurar URLs de API y Firebase
```

### 4. Ejecución
```bash
# Backend (Puerto 5000)
cd backend
npm start

# Frontend (Puerto 5173)
cd frontend
npm run dev
```

La aplicación estará disponible en:
- Frontend: http://localhost:5173
- Backend API: http://localhost:5000

## Metodología de trabajo

### Metodología utilizada
Se ha empleado la metodología **Kanban** para la gestión del proyecto, permitiendo un flujo de trabajo flexible y adaptativo ideal para desarrollo individual.

### Herramientas de gestión
- **Trello** - Organización de tareas y seguimiento del progreso
- **GitHub** - Control de versiones y documentación del código
- **Kanban Board** - Visualización del estado de las tareas (To Do, In Progress, Done)

### Organización del trabajo
El desarrollo se organizó en iteraciones cortas enfocadas en funcionalidades específicas, permitiendo validación continua y ajustes según las necesidades del proyecto.

## Funcionalidades desarrolladas

### Módulo de Autenticación
- Registro de usuarios
- Login/Logout
- Gestión de sesiones con JWT
- Rutas protegidas

### Módulo de Gestión de Equipos
- Crear nuevos equipos
- Editar equipos existentes
- Eliminar equipos
- Marcar equipos como favoritos
- Visualización detallada de equipos

### Módulo de Pokémon
- Búsqueda de Pokémon
- Visualización de estadísticas
- Información de tipos y habilidades
- Integración con PokéAPI

## Pruebas y validaciones

### Validaciones realizadas
- **Pruebas manuales** de todas las funcionalidades implementadas
- **Navegación completa** entre todas las rutas de la aplicación
- **Responsive design** verificado en diferentes dispositivos
- **Funcionalidades CRUD** de equipos y Pokémon
- **Integración con APIs externas** (PokéAPI, Firebase)
- **Manejo de errores** y casos límite

### Herramientas utilizadas
- **Navegadores web** para pruebas de compatibilidad
- **DevTools** para debugging y optimización
- **Postman** para testing de endpoints de API
- **Pruebas manuales** extensivas de la interfaz de usuario

## Problemas encontrados y soluciones aplicadas

### Problema 1: Información descentralizada
**Descripción:** La información sobre mecánicas de Pokémon estaba dispersa en múltiples fuentes
**Solución aplicada:** Investigación más profunda y dedicación de más horas a la búsqueda de recursos confiables

### Problema 2: Necesidad de parsear repetidamente la información
**Descripción:** Los datos de diferentes APIs requerían transformaciones constantes
**Solución aplicada:** Mayor esfuerzo en la estandarización de datos y creación de funciones de utilidad

### Problema 3: Ausencia de medidas de seguridad en el backend
**Descripción:** Las rutas del backend no tenían protección contra accesos no autorizados
**Solución aplicada:** Implementación de JWT (JSON Web Tokens) para autenticación y autorización de peticiones

### Problema 4: Errores al utilizar ciertos Pokémon durante las batallas
**Descripción:** Algunos Pokémon causaban errores en el sistema de combate
**Solución aplicada:** Actualización a una versión más reciente de la librería pokemon-showdown

## Conclusiones y mejoras futuras

### Mejoras futuras identificadas
- Batalla entre equipos - Sistema de combate
- Estadísticas avanzadas - Análisis de equipos
- Modo multijugador - Compartir equipos
- App móvil - React Native
- Temas personalizables - Dark/Light mode
- Filtros avanzados - Búsqueda por criterios
- Guías estratégicas - Contenido educativo

## Bibliografía y recursos

### Documentación oficial
- [React Documentation](https://react.dev/)
- [React Router](https://reactrouter.com/)
- [PokéAPI Documentation](https://pokeapi.co/docs/v2)

### APIs y librerías específicas
- [PokéAPI](https://pokeapi.co/) - API principal para datos de Pokémon
- [Pokemon Showdown](https://github.com/smogon/pokemon-showdown) - Motor de combate Pokémon
- [Tippy.js](https://atomiks.github.io/tippyjs/) - Tooltips y popovers interactivos

### Herramientas y recursos
- [React Icons](https://react-icons.github.io/react-icons/)
- [CSS-Tricks](https://css-tricks.com/)
- [MDN Web Docs](https://developer.mozilla.org/)