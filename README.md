# Telar - Frontend MVP

Telar es una aplicación web de control financiero personal. Permite registrar ingresos y gastos, organizar el dinero por cuentas, definir presupuestos y administrar los catálogos utilizados por los movimientos.

Este repositorio contiene el frontend del MVP. Se comunica con una API REST y delega la persistencia, autenticación y reglas de negocio al backend.

## Funcionalidades

- Registro e inicio de sesión de usuarios.
- Resumen de ingresos y gastos del presupuesto vigente.
- Gestión de cuentas: crear, consultar, editar y eliminar.
- Registro de movimientos asociados a una cuenta, categoría y tipo.
- Consulta de movimientos por cuenta, ordenados por fecha.
- Creación de presupuestos con fecha de finalización.
- Administración de tipos de movimiento, tipos de cuenta y categorías.
- Manejo de errores de red, respuestas de la API, errores de validación y sesión expirada.
- Diseño adaptable para escritorio y dispositivos móviles.

## Arquitectura

La aplicación está organizada por funcionalidades dentro de `src/features`. Cada módulo concentra su servicio de API, tipos, validaciones, componentes y página, mientras que los elementos compartidos viven en `components`, `hooks`, `api` y `utils`.

```text
src/
├── api/                 # Cliente HTTP y representación de errores
├── components/          # Componentes visuales compartidos
├── config/              # Configuración de variables de entorno
├── features/
│   ├── accounts/        # Cuentas financieras
│   ├── auth/            # Registro e inicio de sesión
│   ├── budgets/         # Presupuestos
│   ├── catalogs/        # Tipos y categorías
│   └── finance/         # Resumen y movimientos
├── hooks/               # Estado asíncrono y sesión
├── styles/              # Tokens y variables visuales
└── utils/               # Formateo y utilidades comunes
```

### Decisiones de diseño

- **React 19 + TypeScript:** interfaces declarativas y tipado estático para reducir errores entre los formularios y las respuestas de la API.
- **Vite:** servidor de desarrollo rápido y compilación optimizada.
- **CSS por componente:** estilos locales con tokens compartidos; no se utiliza un framework CSS ni una librería de componentes externa.
- **Arquitectura por características:** los módulos contienen lógica relacionada para facilitar su mantenimiento y evolución.
- **Sin router externo:** el MVP controla la navegación principal mediante estado en `App.tsx` (`login`, `register`, `home` y `account`).
- **Sin store global:** el estado de servidor se obtiene con hooks y se vuelve a cargar después de las operaciones relevantes. El proyecto evita Redux u otras dependencias de estado mientras la aplicación siga siendo pequeña.
- **Validación duplicada:** el frontend valida los formularios para mejorar la experiencia y el backend mantiene la validación definitiva alineada con los DTO del dominio.
- **Actualización selectiva:** después de crear o modificar datos se recargan únicamente las vistas afectadas, como totales, cuentas o presupuesto.

## Tecnologías

| Tecnología | Uso |
|---|---|
| React 19 | Construcción de interfaces |
| TypeScript 6 | Tipado y prevención de errores |
| Vite 8 | Desarrollo y empaquetado |
| CSS | Diseño visual y estilos responsive |
| Fetch API | Comunicación con el backend |
| ESLint + typescript-eslint | Análisis estático del código |

## Consumo de la API

La URL base se configura con `VITE_API_URL`. La aplicación usa `http://localhost:8080/api` como valor predeterminado si la variable no está definida.

Toda la comunicación pasa por `src/api/httpClient.ts`, que:

- Construye las peticiones REST con `fetch`.
- Envía y recibe JSON.
- Incluye credenciales con `credentials: 'include'`.
- Convierte respuestas no exitosas en `HttpError`.
- Conserva los errores de campos devueltos por el backend.
- Diferencia errores de conexión y errores HTTP.

La sesión viaja en una cookie HttpOnly creada por el backend. El frontend no lee ni almacena el token de sesión.

> Para desarrollo local, el backend debe permitir el origen del frontend mediante CORS y aceptar el envío de credenciales/cookies.

### Endpoints utilizados

| Método | Ruta | Responsabilidad |
|---|---|---|
| `POST` | `/auth/login` | Iniciar sesión |
| `POST` | `/auth/logout` | Cerrar sesión |
| `POST` | `/usuarios` | Registrar usuario |
| `GET` | `/cuentas/usuario` | Listar las cuentas del usuario |
| `GET` | `/cuentas/{id}` | Obtener una cuenta |
| `POST` | `/cuentas` | Crear una cuenta |
| `PUT` | `/cuentas/{id}` | Actualizar una cuenta |
| `DELETE` | `/cuentas/{id}` | Eliminar una cuenta |
| `GET` | `/tipos-cuenta` | Listar tipos de cuenta |
| `GET` | `/tipos-movimiento` | Listar tipos de movimiento |
| `GET` | `/categorias` | Listar categorías |
| `GET` | `/presupuestos/actual` | Obtener el presupuesto vigente |
| `POST` | `/presupuestos` | Crear un presupuesto |
| `POST` | `/movimientos` | Registrar un movimiento |
| `GET` | `/movimientos/cuenta/{cuentaId}` | Listar movimientos de una cuenta |
| `GET` | `/movimientos/usuario/total/{tipoMovimientoId}` | Consultar totales por tipo |
| CRUD | `/tipos-movimiento`, `/tipos-cuenta`, `/categorias` | Administrar catálogos |

El usuario autenticado se resuelve en el backend a partir de la sesión; el frontend no envía su identificador al crear cuentas, presupuestos o movimientos.

## Configuración local

### Requisitos

- Node.js compatible con Vite 8.
- npm.
- API REST de Telar ejecutándose.

### Instalación

```bash
npm install
```

### Variables de entorno

Copia `.env.example` como `.env`:

```bash
copy .env.example .env
```

Contenido:

```dotenv
VITE_API_URL=http://localhost:8080/api
```

Si `VITE_API_URL` no existe, el cliente utiliza el mismo valor predeterminado definido en `src/config/env.ts`.

### Ejecución

```bash
npm run dev
```

Vite mostrará la URL local de desarrollo, normalmente `http://localhost:5173`.

Inicia primero el backend y verifica que esté disponible en `VITE_API_URL`. Sin este requisito, las operaciones de autenticación, cuentas y movimientos no podrán completarse.

## Comandos

| Comando | Acción |
|---|---|
| `npm run dev` | Inicia el servidor de desarrollo |
| `npm run build` | Ejecuta TypeScript y genera el build de producción en `dist/` |
| `npm run lint` | Ejecuta ESLint |
| `npm run preview` | Sirve localmente el build generado |

## Manejo de sesiones y errores

- Las cargas asíncronas se representan con estado de carga, datos y error mediante `useAsync`.
- Una respuesta `401` activa el redireccionamiento a inicio de sesión.
- Los errores de red muestran un mensaje uniforme al usuario.
- Los errores HTTP usan el mensaje `mensaje` definido por la API.
- Cuando existen, los errores por campo se muestran en los formularios.
- Algunas respuestas esperadas se convierten en estados normales: por ejemplo, `404` significa que el usuario no tiene presupuesto vigente.
- El intento de eliminar una cuenta utilizada por movimientos se informa como conflicto (`409`) con una explicación específica.

## Convenciones implementadas

- Los nombres y límites de validación se mantienen alineados con los DTO del backend.
- Los identificadores numéricos se convierten desde los valores de los formularios antes de enviarlos.
- Las fechas de presupuesto terminan a las `23:59:59` para cubrir el último día completo.
- Los movimientos se ordenan del más reciente al más antiguo en el cliente.
- Solo los nombres `Ingreso` y `Egreso` están protegidos en el catálogo de tipos de movimiento porque la aplicación los utiliza para calcular totales.
- Los componentes compartidos están diseñados para reutilizarse en distintos módulos.
