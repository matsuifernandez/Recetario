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

En Render puedes crear el servicio desde **New > Blueprint** y conectar este repositorio, o crear un Static Site manualmente usando la rama `main`, build command vacío y publish directory `.`.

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

[COMPLETADO] Se creó y verificó la aplicación y su configuración de Render.

[PENDIENTE: confirmar primera sincronización del Blueprint en Render] El usuario conectó Render con GitHub mediante Blueprint. La revisión de la cuenta no muestra servicios ni Blueprints con primera sincronización aprobada; Render excluye de la lista los Blueprints que aún esperan su primera aprobación. Falta identificar el Blueprint creado (ID o enlace de su página) y revisar su plan antes de autorizar la primera sincronización.

## Bitácora

- 2026-12-14: Se retomó el despliegue después de conectar Render con GitHub vía Blueprint. Se verificaron `README.md` y `render.yaml`; no se modificó código de la aplicación. Se consultó el workspace de Render y no aparecen servicios ni Blueprints ya aprobados. Estado: [PENDIENTE: revisar el Blueprint creado y su plan de primera sincronización].
