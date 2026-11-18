# Creative Web Universe

Showcase frontend con **15 conceptos de sitios e interfaces** agrupados en tres ambientes visuales: tecnología, cultura/creatividad y marcas premium. Cada propuesta tiene identidad visual propia y comparte una navegación común.

## Tecnologías

- React 19 y TypeScript
- Vite 8
- React Router y Lucide React
- CSS con propiedades personalizadas, diseño adaptable y animaciones
- Imágenes de Unsplash utilizadas como material visual de estudio

## Ejecutar en local

Requiere Node.js y npm:

```bash
npm install
npm run dev
```

Para comprobar la compilación de producción:

```bash
npm run build
npm run preview
```

## Organización del código

- `src/data/projects.ts`: modelo tipado y datos de los 15 conceptos.
- `src/App.tsx`: navegación, vistas y componentes de la experiencia.
- `src/index.css`: sistema visual, estilos responsivos y animaciones.
- `src/main.tsx`: inicialización de React Router.

## Ampliar la colección

Añade un registro tipado en `src/data/projects.ts` con identificador, ruta, categoría, textos, colores, imagen y etiquetas. Las tarjetas y vistas de detalle se generan desde esos datos.

Proyecto de showcase y práctica de frontend; las propuestas son conceptos visuales, no servicios comerciales desplegados.
