# 🏆 Comunidad Activa

### Plataforma web para la difusión, gestión y participación en clubes barriales y espacios deportivos comunitarios.

Comunidad Activa es una aplicación web para administrar socios, actividades deportivas, solicitudes de membresía e inscripciones dentro de un club.

El sistema cuenta con un frontend web, una API backend, autenticación de usuarios y persistencia de datos mediante SQLite.

---

## 🎯 Objetivo del proyecto

Digitalizar la gestión de un club barrial y facilitar la participación de sus socios mediante:

- Publicación de actividades deportivas.
- Solicitud de nuevas membresías.
- Gestión de socios.
- Administración de actividades y horarios.
- Control de cupos.
- Inscripción y cancelación de actividades.
- Gestión de usuarios según roles.

---

## ✨ Funcionalidades principales

### Visitantes

- Visualización de actividades disponibles.
- Solicitud de membresía.
- Validación de datos obligatorios.
- Control de solicitudes duplicadas.

### Socios

- Inicio y cierre de sesión.
- Cambio obligatorio de contraseña temporal.
- Consulta y edición del perfil.
- Consulta de actividades disponibles.
- Inscripción y cancelación de actividades.
- Consulta de sus inscripciones.
- Control de cupos y conflictos de horarios.
- Baja voluntaria de la membresía.

### Administradores

- Listado de solicitudes de membresía.
- Aprobación o rechazo de solicitudes.
- Gestión de socios.
- Alta, edición, baja y reactivación de actividades.
- Administración de horarios, cupos e instructores.
- Consulta de socios inscriptos en cada actividad.

---

## 🛠️ Tecnologías utilizadas

### Backend

- Node.js 22 o superior.
- Servidor HTTP utilizando `node:http`.
- SQLite utilizando `node:sqlite`.
- Nodemailer para envío de correos.
- API basada en solicitudes HTTP `POST`.
- Autenticación mediante tokens de sesión.

### Frontend

- HTML5.
- CSS3.
- JavaScript moderno.
- ES Modules.
- Fetch API.
- Diseño responsive.

### Base de datos

- SQLite.
- SQL.
- Archivo de esquema: `backend/database/schema.sql`.
- Datos de demostración: `backend/database/seed.sql`.

---

## 📁 Estructura del proyecto

```text
.
├── backend/
│   ├── config/          # Configuración del servidor y la base de datos
│   ├── database/        # Esquema, seed y conexión SQLite
│   ├── helpers/         # Validaciones, hash, correo y errores
│   ├── middlewares/      # Autenticación y autorización
│   ├── models/          # Consultas y acceso a datos
│   ├── router/          # Rutas de la API
│   ├── services/        # Reglas de negocio
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── assets/           # Imágenes y favicon
│   ├── css/              # Hojas de estilo
│   ├── js/               # Lógica del frontend
│   └── *.html            # Vistas de la aplicación
├── docs/
│   └── API_DOCUMENTATION.md
├── LICENSE
└── README.md
```

El backend está organizado separando rutas, servicios, modelos, middlewares y helpers, facilitando el mantenimiento y la extensión del sistema.

---

## 🚀 Instalación y ejecución

### Requisitos

- Node.js 22 o superior.
- npm.
- Visual Studio Code con la extensión Live Server, o cualquier servidor para archivos estáticos.

No es necesario instalar MySQL ni MariaDB. La aplicación utiliza SQLite.

### Instalar dependencias

Desde la raíz del repositorio:

```bash
cd backend
npm install
```

### Ejecutar el backend

Para iniciar el servidor:

```bash
npm start
```

Para desarrollo con reinicio automático:

```bash
npm run dev
```

La API estará disponible en:

```text
http://127.0.0.1:3000
```

Al iniciar el backend, se crea automáticamente la base de datos local:

```text
backend/database/club.sqlite3
```

También se ejecutan automáticamente:

- `schema.sql`, para crear las tablas.
- `seed.sql`, para cargar datos de demostración.

### Ejecutar el frontend

Abrir la carpeta `frontend` con Live Server y acceder desde:

```text
http://127.0.0.1:5500/frontend/index.html
```

El backend está configurado para aceptar peticiones desde ese origen.

---

## 🔐 Usuarios de demostración

Los siguientes usuarios se cargan mediante `backend/database/seed.sql`:

| Rol | Email | Contraseña |
|---|---|---|
| Socio | `carlitos@email.com` | `123` |
| Socio con cambio de contraseña pendiente | `verito@email.com` | `1234` |
| Administrador del club | `adminclub@email.com` | `123456` |

Estas credenciales son únicamente para desarrollo y demostración.

---

## ⚙️ Configuración de correo electrónico

La aprobación de una solicitud de membresía utiliza Nodemailer para enviar un correo de bienvenida.

Para probar esta funcionalidad, crear un archivo `backend/.env`:

```env
EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_USER=usuario
EMAIL_PASS=contraseña
```

El archivo `.env` contiene información sensible y no debe subirse al repositorio.

La aplicación puede ejecutarse sin configurar el correo, aunque el envío de mensajes no estará disponible.

---

## 🔌 API

La API utiliza solicitudes `POST` con contenido JSON.

Todas las solicitudes requieren:

```text
x-api-version: 1.0
```

Las rutas privadas requieren además:

```text
x-access-token: <token>
```

La documentación completa de endpoints, cuerpos de petición, respuestas y códigos HTTP se encuentra en:

👉 **[Ver documentación de la API](docs/API_DOCUMENTATION.md)**

---

## 🔄 Flujo principal

1. Un visitante consulta las actividades disponibles.
2. Envía una solicitud para convertirse en socio.
3. Un administrador revisa y aprueba la solicitud.
4. El nuevo socio inicia sesión con su contraseña temporal.
5. El sistema solicita el cambio de contraseña.
6. El socio consulta e informa sus actividades.
7. El administrador gestiona socios, actividades e inscripciones.

---

## 📋 Documentación del proyecto

👉 **[Ver Planilla de Requerimientos Funcionales](https://docs.google.com/spreadsheets/d/1Evy5QW4EnVjmtOTlNzKkcH3QBgJFIdWF/edit?usp=sharing&ouid=108252695047573164130&rtpof=true)**

---

## 🎥 Videos del proyecto

### 🎬 Video de difusión

👉 **[Ver Video de Difusión en YouTube](https://youtu.be/2RHF87gNJGw)**

### 💻 Video técnico

👉 **[Ver Video Técnico en YouTube](https://youtu.be/0eF6OkAGf2A)**

---

## 📌 Alcance del proyecto

Este proyecto fue desarrollado para demostrar conocimientos en:

- Desarrollo frontend y backend.
- Diseño y consumo de APIs.
- Persistencia de datos con SQLite.
- Autenticación y autorización por roles.
- Validación de reglas de negocio.
- Organización modular del código.
- Diseño de interfaces para distintos usuarios.
- Gestión de operaciones CRUD.
- Integración con servicios de correo electrónico.

Para un entorno productivo todavía sería necesario incorporar pruebas automatizadas, despliegue con HTTPS, gestión avanzada de secretos, tokens con expiración y monitoreo.

---

## 👥 Autores

- GUARAZ, Sebastián
- JAIN, Silvina
- PAPP, Verónica

*Proyecto para Prácticas Profesionalizantes III - Tecnicatura Superior en Análisis de Sistemas (ISFT N.º 151).*

---

## 📄 Licencia

Este proyecto incluye un archivo [LICENSE](LICENSE) con la información correspondiente.