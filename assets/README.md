# Recursos del perfil

Los recursos son SVG editables: se pueden abrir como texto o importar en un editor vectorial. Los dos banners comparten una composición de 1600 × 500 px; el README selecciona la versión según el tema del sistema.

- `banner-light.svg` y `banner-dark.svg`: cabeceras para tema claro y oscuro.
- `separador.svg`: separador decorativo reutilizable.
- `ui/`: barras de ventana, carpeta, marcadores de aprendizaje, eje decorativo de la trayectoria e ilustración de correo para el README. Los títulos y el contenido se mantienen como texto en el README.
- Las barras `bar-*.svg` tienen una variante `bar-*-dark.svg` con la misma geometría; se seleccionan mediante `<picture>`. Los marcadores `timeline-done.svg` y `timeline-active.svg` se colocan junto a cada etapa para que sus nodos sigan el texto.
- Los marcadores `log-01.svg` a `log-04.svg` tienen variantes `-dark.svg` para el diario de aprendizaje.
- `badges/`: etiquetas independientes de categorías y estados. Por ejemplo: `![En formación](assets/badges/en-formacion.svg)`.

Para crear un badge de tecnología, duplica uno de los SVG, actualiza el texto y sustituye el símbolo por el logotipo correspondiente. Ajusta el ancho y conserva el contraste. Las etiquetas de categoría son recursos gráficos: no pretenden enumerar tecnologías concretas ni niveles de dominio.

Los SVG mantienen texto y formas editables, pero no son componentes de Figma ni incluyen Auto Layout. Pueden servir como punto de partida para crear esos componentes en un archivo de Figma.
