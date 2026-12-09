# bs-v1-sempere

Web de una cafetería de barrio hecha con **Vue 3** (Vite) y **Bootstrap 5**. Ejercicio BS-V1 de la tarea 1 (nivel fácil) de Desarrollo de Interfaces.

Muestra un carrusel de imágenes, la carta de productos, el horario de apertura y los datos de contacto. Es responsive (móvil, tablet y escritorio).

## Requisitos previos

- Node.js en versión LTS (Vite 8 necesita Node 20.19 o superior) y npm.
- Git.

## Instalación y ejecución

El proyecto está dentro de la carpeta `app/`.

1. Clonar el repositorio y entrar en la carpeta del proyecto:

   ```bash
   git clone <url-del-repositorio>
   cd bs-v1-sempere/app
   ```

2. Instalar las dependencias:

   ```bash
   npm install
   ```

3. Poner el proyecto en marcha en modo desarrollo:

   ```bash
   npm run dev
   ```

   Después hay que abrir en el navegador la dirección que indica la terminal (normalmente http://localhost:5173).

La carpeta `node_modules` no se sube al repositorio; se genera con `npm install`.

## Tecnologías

- Vue 3 con componentes de un solo archivo (SFC) y `<script setup>`
- Vite
- Bootstrap 5.3 (CSS y JS `bundle`)
- No hay CSS propio: solo clases y utilidades de Bootstrap.

## Estructura de componentes

```
app/src/
├── main.js              Punto de entrada; importa el CSS y el JS de Bootstrap
├── App.vue              Monta la página con todos los componentes
├── assets/              Imágenes (SVG de relleno)
└── components/
    ├── NavBar.vue       Navbar fija con logo y enlaces; se colapsa en móvil
    ├── Carrusel.vue     Carrusel de 3 imágenes (carousel de Bootstrap)
    ├── Carta.vue        Array de productos; genera un Producto por elemento con v-for
    ├── Producto.vue     Tarjeta de un producto (recibe `producto` por props)
    ├── Horario.vue      Tabla de horarios con table-striped
    ├── Contacto.vue     Dirección, teléfono, email y mapa incrustado (iframe)
    └── PieDePagina.vue  Pie con datos de contacto, redes y año calculado con JavaScript
```

- **Paso de datos:** `Carta` recorre el array `productos` con `v-for` y `:key`, y pasa cada objeto a `Producto` mediante la prop `producto`.
- **Rejilla responsive:** `col-12 col-md-6 col-lg-4 col-xl-3` da 1 producto por fila en móvil, 2 en tablet y 3-4 en escritorio.
- **Badges:** `Producto` muestra "Nuevo" y "Vegano" con `v-if` según los datos de cada producto.

## Ampliaciones realizadas

- **Pestañas (`nav-tabs`)** para separar Bebidas, Dulces y Salados. La categoría activa se guarda en un `ref` y los productos se filtran con un `computed`.
- **Precios con `Intl.NumberFormat`** en euros (`es-ES`), por ejemplo `1,50 €`.

## Uso de inteligencia artificial

Parte del código se ha desarrollado con ayuda de **Claude Code** (Anthropic), revisándolo y probándolo paso a paso:

- Estructura inicial del proyecto y limpieza de la plantilla de Vite.
- `NavBar.vue`: navbar fija con enlaces generados con `v-for`.
- `Carrusel.vue` y las imágenes SVG de relleno.
- `Carta.vue` y `Producto.vue`: productos de ejemplo, props y badges.
- `Horario.vue`: tabla de horarios con datos de ejemplo.
- `Contacto.vue`: dirección de ejemplo y mapa incrustado.
- `PieDePagina.vue`: pie de página con redes y año actual.
- Ampliaciones: pestañas por categoría en `Carta.vue` y formato de precios en `Producto.vue`.
- Este README.

