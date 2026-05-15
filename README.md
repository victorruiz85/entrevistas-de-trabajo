# Entrevistas de Trabajo · Navarra Capital

Directorio dinámico de las entrevistas publicadas en la sección "Entrevistas de Trabajo" de NavarraCapital.es.

## Cómo funciona

Es una página HTML única (`index.html`) que al abrirse consulta en vivo el REST API de NavarraCapital.es y muestra todas las entrevistas con buscador, filtros (periodista, año, sector, localización, fotógrafo), vista de galería, vista de mapa de Navarra, cronología, colecciones temáticas curadas, modo lectura completa, recomendaciones relacionadas, favoritos y compartir.

Cada vez que se publica una nueva entrevista en NavarraCapital.es, aparece automáticamente en el directorio sin necesidad de actualizar nada.

## Tecnologías

- HTML / CSS / JavaScript vanilla (sin frameworks)
- [Leaflet](https://leafletjs.com/) para el mapa de Navarra
- Google Fonts (STIX Two Text + Montserrat)
- Datos vía [WP REST API](https://navarracapital.es/wp-json/wp/v2/posts?categories=16074)
