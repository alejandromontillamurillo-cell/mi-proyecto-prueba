<div align="center">

# Creative Web Universe

**15 conceptos de interfaces web · 3 ambientes visuales · React + TypeScript + Vite**

![React 19](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=flat-square&logo=vite&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![React Router](https://img.shields.io/badge/React%20Router-7-CA4245?style=flat-square&logo=reactrouter&logoColor=white)
![Lucide React](https://img.shields.io/badge/Lucide%20React-iconos-F56565?style=flat-square)
![Conceptos](https://img.shields.io/badge/conceptos-15-7C3AED?style=flat-square)

</div>

> Showcase frontend con **15 conceptos de sitios e interfaces** agrupados en tres ambientes visuales: tecnología, cultura/creatividad y marcas premium. Cada propuesta tiene identidad visual propia y comparte una navegación común.

## Navegación

[Explorar características](#qué-incluye) · [Tecnologías](#tecnologías) · [Ejecutar](#ejecutar-en-local) · [Código](#organización-del-código) · [Ampliar](#ampliar-la-colección)

## Qué incluye

| Tecnología | Cultura y creatividad | Marcas premium |
|---|---|---|
| Interfaces de temática tecnológica | Propuestas de cultura y creatividad | Conceptos visuales para marcas premium |

- 15 propuestas con identidad visual propia.
- Navegación compartida entre tarjetas y vistas de detalle.
- Diseño adaptable, animaciones y sistema visual basado en CSS.

## Vista previa

<!-- Para mostrar capturas, añade una imagen real al repositorio (por ejemplo, docs/preview.png)
     y activa esta línea. No dejes una ruta a una imagen que aún no exista.
![Vista previa de Creative Web Universe](docs/preview.png)
-->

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

---

**Nota:** Proyecto de showcase y práctica de frontend; las propuestas son conceptos visuales, no servicios comerciales desplegados.
