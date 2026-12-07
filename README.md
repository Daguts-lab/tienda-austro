# Austro Market — Tienda online

Proyecto académico desarrollado con **Astro**. La página presenta un catálogo de ropa, calzado y accesorios, una sección informativa y componentes reutilizables.

**Autor:** Daniel Guzmán  
**Tecnología:** Astro, HTML, CSS y JavaScript.

## Funciones incluidas
- Catálogo organizado por categorías.
- Filtros de Ropa, Calzado y Accesorios.
- Botones de demostración que actualizan el contador de la bolsa (no procesa pagos).
- Página Nosotros con navegación compartida.
- Componentes reutilizables `Header`, `ProductCard` y `Beneficio`.
- Diseño adaptable a celular y escritorio.

## Estructura principal
```text
src/
├── components/
│   ├── Beneficio.astro
│   ├── Header.astro
│   └── ProductCard.astro
├── data/
│   └── productos.js
├── layouts/
│   └── Layout.astro
├── pages/
│   ├── index.astro
│   └── nosotros.astro
└── styles/
    └── global.css
```

## Ejecutar el proyecto
Instala las dependencias y ejecuta el servidor local:

```bash
npm install
npm run dev
```

Para revisar la versión de producción:

```bash
npm run build
npm run preview
```

## Publicación
El repositorio se puede conectar a Vercel usando los valores predeterminados de Astro. La URL pública se agrega aquí después de desplegar el proyecto.

**Vercel:** Pendiente de publicación.  
**GitHub:** Pendiente de subir el repositorio.
