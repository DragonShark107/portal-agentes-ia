---
title: "Datasette expande sus capacidades de visualización con el nuevo plugin de gráficos circulares"
description: "El ecosistema Datasette añade soporte para gráficos de tipo pie y donut mediante un nuevo plugin modular desarrollado por Simon Willison."
pubDate: 2026-11-29
category: "Herramientas"
featured: false
sourceUrl: "https://simonwillison.net/2026/Nov/28/datasette-charts-pie/"
affiliateTitle: "Despliega tus agentes de IA 24/7 en la nube"
affiliateDesc: "Ejecuta modelos open-source y flujos automatizados en servidores VPS de alto rendimiento."
affiliateUrl: "https://www.hostinger.es/vps-hosting"
affiliateCta: "Ver servidores recomendados"
---

## Nueva extensión para Datasette: gráficos circulares y de donut

El ecosistema de Datasette continúa creciendo con el lanzamiento de **datasette-charts-pie 0.1a0**, una nueva extensión diseñada para integrar gráficos circulares (pie charts) y de donut directamente en la plataforma de exploración de datos. Aunque Simon Willison, creador de Datasette, ha expresado en múltiples ocasiones su escepticismo sobre la efectividad de este tipo de visualizaciones para el análisis de datos complejo, este lanzamiento cumple un propósito técnico fundamental: demostrar la extensibilidad del framework original `datasette-charts`.

## Un ejercicio de extensibilidad técnica

El desarrollo de este plugin responde a una necesidad de arquitectura: validar la capacidad de `datasette-charts` para aceptar tipos de gráficos personalizados desarrollados por terceros. Al implementar este nuevo módulo, Willison ha logrado crear una hoja de ruta para que otros desarrolladores puedan añadir sus propias formas de visualización sin necesidad de modificar el código central del paquete base.

Este movimiento es un ejemplo excelente de cómo las herramientas de automatización de datos y visualización deben estructurarse para escalar: 

* **Modularidad:** El plugin actúa como un componente desacoplado del core, facilitando el mantenimiento y las pruebas unitarias.
* **Arquitectura extensible:** Permite a la comunidad inyectar nuevos tipos de gráficos según sus necesidades específicas sin saturar el paquete principal.
* **Simplicidad de uso:** La instalación sigue la filosofía de Datasette, permitiendo transformar consultas SQL directamente en interfaces visuales interactivas en cuestión de segundos.

## ¿Por qué importa para los usuarios de Datasette?

Aunque los gráficos de sectores suelen ser criticados por su baja densidad informativa, siguen siendo un estándar en informes ejecutivos y paneles de control rápidos. La llegada de `datasette-charts-pie` permite que los usuarios de esta plataforma no tengan que exportar sus datos a herramientas externas como Excel o Tableau para realizar visualizaciones básicas. Ahora, con una simple consulta SQL y la instalación de este plugin, es posible añadir estas representaciones directamente en el navegador del usuario.

La versión 0.1a0, aunque se encuentra en fase alfa, ya muestra capturas de pantalla funcionales donde se aprecia una integración estética limpia que mantiene la consistencia visual del diseño original de `charts.datasette.io`. Para los desarrolladores que trabajan automatizando reportes basados en bases de datos SQLite, este es un recordatorio de que la flexibilidad es la mayor virtud de un ecosistema de datos moderno.

[Fuente oficial](https://simonwillison.net/2026/Nov/28/datasette-charts-pie/)
