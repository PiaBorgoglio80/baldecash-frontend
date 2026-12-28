# Baldecash | Frontend

Interfaz web de una evaluación técnica full stack centrada en gestión de usuarios, integración con una API REST y permisos por rol.

**Backend complementario:** [baldecash-backend](https://github.com/PiaBorgoglio80/baldecash-backend)

## Stack

React 19 · TypeScript · Vite · Axios · React Router.

## Funcionalidades

- Login con email y contraseña y sesión JWT.
- Rutas protegidas y redirección a login ante respuestas 401.
- Listado de usuarios con datos básicos y rol.
- Alta, edición y eliminación mediante formularios y confirmaciones.
- Acciones visibles según los roles ADMIN y REVIEWER.
- Cierre de sesión.

## Ejecución local

Con Node.js 20.19+ o 22.12+ y npm:

```bash
git clone https://github.com/PiaBorgoglio80/baldecash-frontend.git
cd baldecash-frontend
npm install
```

Crear un archivo `.env` en la raíz:

```dotenv
VITE_API_URL=http://localhost:3000
```

Iniciar el backend siguiendo su README y habilitar CORS local para el origen del frontend. Después:

```bash
npm run dev
```

Abrir la dirección que indique Vite (normalmente http://localhost:5173). Utilizar únicamente las cuentas ficticias creadas por el seed del backend.

## Comandos

```bash
npm run build
npm run lint
npm run preview
```

## Capturas del proyecto

### Inicio de sesión

![Login](./docs/screens/login.png)

### Gestión de usuarios

![Listado](./docs/screens/usuarios.png)

### Alta, edición y eliminación

![Crear usuario](./docs/screens/crear-usuario.png)

![Editar usuario](./docs/screens/editar-usuario.png)

![Eliminar usuario](./docs/screens/eliminar-usuario.png)

## Alcance técnico

La interfaz guarda el token en localStorage como parte de esta evaluación; para un sistema de producción convendría revisar la estrategia de almacenamiento y sesión. Los controles visuales de permisos complementan, pero no reemplazan, la autorización del backend.

Proyecto de evaluación técnica.
