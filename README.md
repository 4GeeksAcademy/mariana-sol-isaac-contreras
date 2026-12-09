# Guns N’ Roses — sitio tributo editorial

Landing académica en español, construida únicamente con HTML semántico y CSS para un proyecto de 4Geeks. Es un tributo no oficial: no está afiliado, patrocinado ni aprobado por Guns N’ Roses.

## Vista previa en Codespaces

Desde la raíz del repositorio, inicia el servidor estático de Python (no requiere Flask ni instalar dependencias):

```bash
python3 -m http.server 8000 --bind 0.0.0.0
```

En Codespaces, abre la pestaña **Puertos** del panel inferior, busca o añade el puerto **8000** y usa **Abrir en el navegador**. Alternativamente, visita `http://localhost:8000` si el reenvío local está disponible. Para finalizar el servidor, usa `Ctrl+C` en su terminal.

## Contenido y fuentes

- La historia, el ingreso al Rock & Roll Hall of Fame en 2012, la descripción general de su sonido y la formación clásica se contrastaron con la ficha del [Rock & Roll Hall of Fame](https://rockhall.com/inductees/guns-n-roses/).
- Los conciertos del **11 de diciembre de 2026** (Marvel Stadium, Melbourne), **14 de diciembre de 2026** (Engie Stadium, Sídney) y **17 de diciembre de 2026** (Eden Park, Auckland) aparecen en la [agenda oficial](https://www.gunsnroses.com/pages/tour), consultada y contrastada con los registros de evento el **9 de diciembre de 2026**. Las fechas y disponibilidad pueden cambiar; confirma los detalles en la fuente oficial.
- La fecha de fundación de 1985 se incluye en los datos estructurados y se basa en la cronología de la banda publicada por Rock Hall.

## Imágenes y créditos

No se utilizan fotografías, portadas de álbumes ni imágenes externas. La composición hero y las ilustraciones de discos son formas CSS originales; por tanto, no hay créditos de imágenes ni licencias de terceros que documentar. Las fuentes tipográficas se solicitan desde Google Fonts (Barlow Condensed, DM Sans y Playfair Display); se incluyen alternativas de sistema en CSS.

## Requisitos cubiertos

- Header con navegación por anclas, hero, historia e integrantes, trayectoria, conciertos y aviso de tributo en el footer.
- Composición editorial original, fondo oscuro y tonos marfil/rojo; maquetación flexible adaptable a móvil.
- HTML semántico, un `h1`, jerarquía de encabezados, `lang="es"`, metadatos SEO, enlace para saltar al contenido, foco visible y navegación por teclado.
- Datos Schema.org `MusicGroup` coherentes con los datos de la página.
- Sin JavaScript ejecutable, frameworks, Bootstrap, Tailwind, formularios ficticios ni recursos gráficos locales inexistentes.
- Respeto a `prefers-reduced-motion`.

## Sitio publicado

https://4geeksacademy.github.io/mariana-sol-isaac-contreras/

## PageSpeed Insights

Evaluación móvil del 9 de diciembre de 2026:

| Categoría | Puntuación |
|---|---:|
| Rendimiento | 99 |
| Accesibilidad | 100 |
| Buenas prácticas | 100 |
| SEO | 100 |

![Resultado de PageSpeed móvil](pagespeed-result.png)
