# VOLT FIT | Gimnasio en Santo Domingo

Sitio web de un gimnasio ficticio. Permite conocer las zonas de entrenamiento, comparar tres membresías mensuales, consultar preguntas frecuentes y acceder a los medios de contacto.

- **Estudiante** — Iker Mathews Guallo Vera
- **Asignatura** — Fundamentos de Sistemas Web · NRC 32802 · período 202651
- **Práctica 4** — Diseño responsive de una página web
- **Repositorio** — [ikermwtff/practica-responsive-iker-guallo](https://github.com/ikermwtff/practica-responsive-iker-guallo)

## Ejecución

Abre la carpeta en Visual Studio Code y ejecuta `index.html` con Live Server o ábrelo directamente en el navegador. La descarga de Google Fonts y el acceso a Google Maps requieren conexión a Internet.

## Organización y tecnologías

- `index.html` contiene la portada, descripción, servicios, planes, preguntas, contacto y pie de página. El menú usa un checkbox con etiqueta y las preguntas usan details y summary de HTML5.
- `css/styles.css` aplica CSS3, Flexbox, transiciones y media queries con enfoque mobile first. Los títulos usan Barlow Condensed y los textos Montserrat.
- `imagenes/portada/` contiene la foto de mancuernas de la descripción. La portada principal reutiliza la foto de cardio de alta resolución de `imagenes/productos/`. Los tres SVG están en `imagenes/iconos/`.
- Git y GitHub gestionan las versiones del proyecto.

## Pruebas de pantalla

| Ancho | Tarjetas por fila | Navegación |
| --- | --- | --- |
| Menos de 768 px | 1 | Menú desplegable |
| 768 a 1023 px | 2 | Menú desplegable |
| Desde 1024 px | 3 | Barra horizontal |

En el modo adaptable del navegador, prueba 390, 820 y 1440 px. Abre el menú, visita Servicios, selecciona Ver planes y consulta una membresía. Abre y cierra una pregunta. Comprueba que el contenido se mantenga dentro de la pantalla.

Los precios, horarios, número telefónico y correo son ilustrativos. Los enlaces tel y mailto solicitan abrir la aplicación correspondiente. El mapa muestra la ciudad de referencia.
