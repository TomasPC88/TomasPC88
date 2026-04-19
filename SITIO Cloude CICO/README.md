# Memo Construction — Sitio Web Trilingüe (ES / EN / FR)

## Estructura del Proyecto

```
MemoConstruction/
├── 01_Diseno/                  # Activos de diseño visual
│   ├── wireframes/             # Esquemas de página por idioma (es/en/fr)
│   ├── mockups/                # Maquetas de alta fidelidad (es/en/fr)
│   ├── style_guide/            # Guía de estilo y colores corporativos
│   ├── logos_branding/         # Logotipos y elementos de marca
│   └── fuentes_tipografia/     # Archivos de fuentes
│
├── 02_Desarrollo/              # Código fuente
│   ├── frontend/
│   │   ├── css/                # Hojas de estilo
│   │   ├── js/                 # Scripts JavaScript
│   │   └── components/         # Componentes reutilizables
│   ├── backend/                # Lógica de servidor
│   ├── i18n/                   # Archivos de traducción (es/en/fr)
│   ├── templates/              # Plantillas HTML
│   └── config/                 # Configuración del entorno
│
├── 03_Contenido/               # Contenido editorial por idioma
│   ├── es/
│   │   ├── paginas/            # Textos de páginas en español
│   │   ├── blog/               # Artículos de blog en español
│   │   └── seo/                # Metadatos SEO en español
│   ├── en/
│   │   ├── paginas/            # Page texts in English
│   │   ├── blog/               # Blog posts in English
│   │   └── seo/                # SEO metadata in English
│   └── fr/
│       ├── paginas/            # Textes des pages en français
│       ├── blog/               # Articles de blog en français
│       └── seo/                # Métadonnées SEO en français
│
├── 04_Media/                   # Recursos multimedia
│   ├── imagenes/
│   │   ├── proyectos/          # Fotos de proyectos de construcción
│   │   ├── equipo/             # Fotos del equipo
│   │   ├── servicios/          # Imágenes de servicios
│   │   └── galeria/            # Galería general
│   ├── videos/                 # Archivos de vídeo
│   ├── iconos/                 # Iconos SVG / PNG
│   └── optimizadas/            # Versiones optimizadas para web
│
└── 05_Documentacion/           # Documentación del proyecto
    ├── arquitectura/           # Diagramas y decisiones técnicas
    ├── guias/                  # Guías de uso y contribución
    ├── legal/                  # Textos legales (avisos, privacidad, cookies)
    └── cliente/                # Entregables y presentaciones al cliente
```

## Idiomas soportados
| Código | Idioma   |
|--------|----------|
| `es`   | Español  |
| `en`   | English  |
| `fr`   | Français |

## Convenciones
- Archivos de traducción en `02_Desarrollo/i18n/<lang>/` con formato JSON o YAML.
- Imágenes originales en `04_Media/imagenes/`, versiones web en `04_Media/optimizadas/`.
- Todo contenido editorial va en `03_Contenido/<lang>/` antes de integrarse al código.
