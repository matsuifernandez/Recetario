# Recetario Sin Gluten Avanzado

Aplicación web estática en español para explorar recetas sin gluten, consultar fichas técnicas, filtrar por categoría/tiempo/dificultad, copiar preparaciones e imprimir fichas.

## Ejecutar localmente

Abre `index.html` directamente en un navegador. No requiere instalación de dependencias ni servidor de desarrollo.

## Publicar en Render

El repositorio incluye `render.yaml` para configurar un Static Site:

- Runtime: `static`
- Build command: vacío (sitio HTML/CSS/JavaScript sin compilación)
- Publish path: `.` (raíz del repositorio)
- Variables de entorno: ninguna

El servicio está publicado en https://recetario-sin-gluten.onrender.com y conectado a la rama `main` mediante Blueprint con sincronización automática habilitada.

## Funcionalidades

- Filtros combinables por texto, categoría, tiempo máximo y dificultad.
- Cuatro fichas completas: focaccia sin gluten, pollo al limón con papas, ensalada tibia de quinoa/palta/garbanzos y bizcochuelo de cacao/almendra.
- Ingredientes, pasos, notas técnicas y estimaciones nutricionales.
- Copiar recetas e imprimir fichas.
- Cinco apartados técnicos: harinas y almidones, hidratación, ligantes, fermentación/horno y seguridad alimentaria.

## Archivos

- `index.html`: aplicación completa responsive con estilos y lógica en el mismo archivo.
- `render.yaml`: configuración de despliegue como sitio estático en Render.

## Estado

[COMPLETADO] Aplicación creada y publicada en Render. Blueprint sincronizado correctamente; servicio Static Site activo con último deploy en estado `live`.

## Bitácora

- 2026-12-14: Se confirmó Blueprint `Recetario` (rama `main`, archivo `render.yaml`, autoSync habilitado), sincronización `in_sync` y servicio `recetario-sin-gluten` con último despliegue `live`. URL pública: https://recetario-sin-gluten.onrender.com. No se modificó código de la aplicación; solo se actualizó este README para registrar el despliegue validado. Estado: [COMPLETADO].
