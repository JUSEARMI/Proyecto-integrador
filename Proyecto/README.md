# Textiles del Mundo - Documento de Integración (Nivel 1)

Este repositorio contiene el prototipo unificado de interfaz gráfica para la distribuidora **Textiles del Mundo**, consolidando todos los módulos en una única arquitectura fluida de navegación interna.

## Módulos Integrados
* **Landing Page / Inicio:** Presentación corporativa, lista de materiales prioritarios y cartelera multimedia.
* **Catálogo de Productos:** Galería flexible acoplada a matrices técnicas de origen de fibra mediante tablas con `rowspan`.
* **Portal de Acceso (Login) y Registro:** Captura estructurada de datos comerciales.
* **Cotizaciones (Contact Us):** Formulario para órdenes y pedidos.

## Justificación Arquitectónica
> "El formulario de registro creado en registro.html captura el nombre y correo. Estos datos, en un entorno real, serían enviados al Backend (Java/Spring Boot) que los validaría y luego los almacenaría en la tabla Usuarios de la Base de Datos diseñada por el equipo 1".

## Tecnologías Aplicadas
* **HTML5 Unificado:** Maquetación semántica controlada por identificadores de anclaje.
* **CSS3 Centralizado:** Aplicación del modelo de caja global, posicionamientos avanzados (`fixed` para el menú superior y `absolute` en etiquetas promocionales), grillas dinámicas construidas con **Flexbox**, micro-interacciones interactivas fluidas (`:hover`) y adaptabilidad total mediante **Media Queries** para entornos móviles.