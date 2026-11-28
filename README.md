# Dave Barber Studio

Aplicación web desarrollada para la gestión integral de una barbería, permitiendo administrar reservas, servicios, productos, clientes y notificaciones.

## Descripción

Dave Barber Studio es una Progressive Web App (PWA) que facilita la gestión de citas y servicios de barbería mediante una interfaz moderna y accesible desde cualquier dispositivo.

## Características

- Gestión de reservas
- Panel de administración
- Gestión de clientes
- Gestión de productos
- Gestión de servicios
- Notificaciones push con OneSignal
- Autenticación de usuarios
- Base de datos en Supabase
- Progressive Web App (PWA)

## Tecnologías utilizadas

- React
- Vite
- Supabase
- OneSignal
- GitHub Actions
- Cloudflare Pages
- CSS3

## Instalación

Clonar repositorio:

```bash
git clone https://github.com/SergioAl-boop/DaveBarberProject.git
```

Instalar dependencias:

```bash
npm install
```

Ejecutar proyecto:

```bash
npm run dev
```

## Variables de entorno

Crear un archivo `.env` con:

```env
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
VITE_VAPID_PUBLIC_KEY=
```

## Integración Continua

El proyecto utiliza GitHub Actions para:

- Instalación automática de dependencias
- Compilación automática
- Validación de cambios mediante Pull Requests

## Despliegue

Frontend desplegado mediante Cloudflare Pages.

Backend, autenticación y base de datos gestionados mediante Supabase.

## Autor

Sergio Alberto Navarro Gaspar