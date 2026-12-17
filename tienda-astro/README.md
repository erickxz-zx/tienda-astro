# Tienda Austro

Tienda web de artesanías del Austro ecuatoriano creada con Astro.

## Requisitos

- Node.js 22.23.4 o superior.
- npm 9.6.5 o superior.

## Ejecutar en desarrollo

1. Abre esta carpeta en Visual Studio Code.
2. Abre la terminal en la carpeta del proyecto.
3. Instala las dependencias:

   ```bash
   npm install
   ```

4. Inicia el servidor:

   ```bash
   npm run dev
   ```

5. Abre la dirección local que muestra Astro, normalmente `http://localhost:4321`.

## Funciones incluidas

- Inicio organizado en componentes independientes: Hero, destacados, categorías, beneficios y llamado a la acción.
- Sección de inicio con los tres productos más económicos, ordenados con `sort()`.
- Catálogo organizado por categorías y enlaces internos mediante `crearSlug()`.
- Barra lateral a la derecha con categorías, cantidad de productos, precio mínimo y máximo, promoción y horarios.
- Buscador de productos y filtro por categoría.
- Enlace «Volver arriba» al final de cada sección del catálogo.
- Carrito con cantidades, eliminación, persistencia en `localStorage` y copia del resumen del pedido.
- Página Nosotros.

El proyecto no está conectado a una pasarela de pago ni a un número de WhatsApp.

## Generar la versión de producción

```bash
npm run build
npm run preview
```
