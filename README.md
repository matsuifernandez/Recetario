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

- Selector de tema claro/oscuro con preferencia guardada en el navegador y detección inicial del tema del sistema.
- Fotografías gastronómicas CC0 1.0 verificadas, sin texto ni rótulos superpuestos sobre la imagen; recorte adaptable, color realzado con moderación y carga diferida.
- Filtros combinables por texto, categoría, tiempo máximo y dificultad.
- Cuatro fichas completas: focaccia sin gluten, pollo al limón con papas, ensalada tibia de quinoa/palta/garbanzos y bizcochuelo de cacao/almendra.
- Ingredientes, pasos, notas técnicas y estimaciones nutricionales.
- Datos de tiempo, dificultad y rendimiento en cada ficha presentados en tres recuadros verde oliva alineados en una sola fila, con icono, valor y etiqueta diferenciados; diseño aplicado a las cuatro recetas.
- Copiar recetas e imprimir fichas.
- Cinco apartados técnicos: harinas y almidones, hidratación, ligantes, fermentación/horno y seguridad alimentaria.

## Licencias y procedencia de imágenes

Todas las fotografías incorporadas al sitio están publicadas bajo **CC0 1.0 Universal Public Domain Dedication**, que las dedica al dominio público. Se verificó la licencia en la ficha individual de cada archivo de Wikimedia Commons:

- **Focaccia:** Kurtkaiser, [Focaccia Bread.jpg](https://commons.wikimedia.org/wiki/File:Focaccia_Bread.jpg) — CC0 1.0.
- **Pollo asado con papas:** Vauia Rex, [Chicken leg quarter 20260412 145303.jpg](https://commons.wikimedia.org/wiki/File:Chicken_leg_quarter_20260412_145303.jpg) — CC0 1.0.
- **Ensalada:** Alabama Extension (Janet Guynn), [Cucumber, Tomato and Avocado Salad - 50408999363.jpg](https://commons.wikimedia.org/wiki/File:Cucumber,_Tomato_and_Avocado_Salad_-_50408999363.jpg) — CC0 1.0.
- **Bizcocho de chocolate:** Raysonho, [ChocolateCake.jpg](https://commons.wikimedia.org/wiki/File:ChocolateCake.jpg) — CC0 1.0.

**Criterio para futuras incorporaciones:** utilizar únicamente material de dominio público o CC0 cuya ficha de licencia pueda verificarse. No asumir que una imagen es libre por estar publicada en internet ni confundir CC BY, CC BY-SA o licencias comerciales gratuitas con dominio público. Registrar siempre autor, fuente y licencia en este apartado. Los estilos, estructura, textos y componentes visuales propios del sitio son de elaboración original del proyecto.

## Archivos

- `index.html`: aplicación completa responsive con estilos y lógica en el mismo archivo; incluye fotografías CC0 alojadas en Wikimedia Commons, con autoría y procedencia documentadas.
- `render.yaml`: configuración de despliegue como sitio estático en Render.

## Estado

[COMPLETADO: Checkpoint 8 fijado con aprobación del usuario; al recargar la página la vista vuelve al inicio y no restaura la posición anterior. Deploy de aplicación `9742536bb394b6ef47336fe25e369bd1a686232f` y documentación `5a06c30111611e6837023fb73faad8428cf84bb2` validados como `live` en Render].

## Checkpoints

- **Checkpoint 8 — Reinicio al inicio al actualizar la página:** Se fija el comportamiento que evita restaurar la posición de desplazamiento anterior al recargar. La página comienza desde arriba en cada actualización. Implementación en `index.html`; deploy de aplicación `9742536bb394b6ef47336fe25e369bd1a686232f` y documentación `5a06c30111611e6837023fb73faad8428cf84bb2` validados como `live` en Render. Aprobado por el usuario. Fecha: 2026-12-15.
- **Checkpoint 7 — Diseño definitivo de metadatos I2:** Se fija la opción 1: tres recuadros verde oliva independientes, alineados en una sola fila en cada una de las cuatro recetas. Cada recuadro presenta icono, valor y etiqueta para tiempo, dificultad y rendimiento. Se conserva la corrección CSS que limita los estilos a la tarjeta exterior para evitar que el icono herede fondo, altura o espaciado. Deploy de aplicación `a72b750130ee89ef3d6d15d0974c2e9d6583c85e` validado como `live` en Render. Aprobado por el usuario. Fecha: 2026-12-15.
- **Checkpoint 6 — Gorritos terracota en todas las recetas:** Se fija la versión que muestra un pequeño gorrito de cocinero terracota como viñeta de cada ingrediente en las cuatro fichas: focaccia sin gluten, pollo al limón con papas, ensalada tibia de quinoa/palta/garbanzos y bizcochuelo de cacao/almendra. Se conserva el texto verde oliva y no se modifican los pasos de preparación. Deploy de aplicación `bd0b2d740c9601646ee18c73aa402acaa8e18c06` y actualización documental `8535ff424af14cc98b4dbafe35c473490da8a6b0` validados como `live` en Render. Aprobado por el usuario. Fecha: 2026-12-15.
- **Checkpoint 5 — Notas técnicas e información nutricional en cursiva:** En las fichas completas de las cuatro recetas, todo el contenido de las notas técnicas y de la información nutricional orientativa se muestra en cursiva; los encabezados y el resto de la ficha conservan su estilo. Deploy de aplicación `6e37078797dd322f7d257db8049b2203c4346b31` validado como `live` en Render. Fecha: 2026-12-14.
- **Checkpoint 1 — Primera publicación operativa:** Blueprint conectado a GitHub, sincronización automática activa y servicio publicado en Render. Deploy validado como `live` para el commit `395289590a5f606ecde0be2cc624dec918469bc7`. Fecha: 2026-12-14.
- **Checkpoint 2 — Modo claro y oscuro:** Selector de tema integrado en la barra superior, preferencia manual persistida en el navegador y detección inicial del tema del sistema. Implementación en `index.html` y documentación en `README.md`. Deploy validado como `live` para el commit `60fc3518db41957d24b99a089ff2ab3419a42a56`. Fecha: 2026-12-14.
- **Checkpoint 3 — Fotografía editorial gastronómica:** Imágenes CC0 1.0 verificadas, sin texto visible en el fondo ni etiquetas superpuestas; encuadres más amplios y tratamiento visual más atractivo de estilo publicitario. Deploy validado como `live` para el commit `a0893f5f58dca832ddb745d75f0a873663df017c`. Fecha: 2026-12-14.
- **Checkpoint 4 — Nota técnica de focaccia en cursiva:** En la ficha completa de «Focaccia sin gluten», solo el texto de la nota técnica usa letra cursiva; el título de la nota, la información nutricional y los controles mantienen letra normal. El resto de las recetas no cambia. Deploy validado como `live` para el commit de aplicación `bf72edd3281ffdaac5449a327310cac8ea83ffaa` y documentación `5ec8cd17446ae7bf1c388f8062c261e986d77fc5`. Fecha: 2026-12-14.

## Bitácora

- 2026-12-15: Con aprobación del usuario, se fijó **Checkpoint 8 — Reinicio al inicio al actualizar la página** tras validar como `live` en Render el deploy de aplicación `9742536bb394b6ef47336fe25e369bd1a686232f` y el deploy documental `5a06c30111611e6837023fb73faad8428cf84bb2`. Se registró que cada recarga comienza desde arriba y no restaura la posición anterior. Archivos modificados: `README.md`. Estado: [COMPLETADO].

- 2026-12-15: Se corrigió la posición de desplazamiento al actualizar la página: el navegador deja de restaurar la posición anterior y, cuando la navegación es una recarga, la vista vuelve al inicio. Archivos modificados: `index.html`, `README.md`. Estado: [PENDIENTE: validar deploy de aplicación `9742536bb394b6ef47336fe25e369bd1a686232f` en Render].

- 2026-12-15: Con aprobación del usuario, se fijó **Checkpoint 7 — Diseño definitivo de metadatos I2** tras validar como `live` en Render el deploy de aplicación `a72b750130ee89ef3d6d15d0974c2e9d6583c85e`. Se documentó el diseño de tres recuadros verde oliva en una fila, con icono, valor y etiqueta para tiempo, dificultad y rendimiento en las cuatro recetas. Archivos modificados: `README.md`. Estado: [COMPLETADO].

- 2026-12-15: Se corrigió el selector CSS de los recuadros I2 para que el formato se aplique solo a cada tarjeta exterior y no al icono interior. Así se evita que los iconos hereden el fondo, el alto y el espaciado de una tarjeta, manteniendo tres recuadros compactos en línea en las cuatro fichas. Archivos modificados: `index.html`, `README.md`. Estado: [COMPLETADO: deploy `a72b750130ee89ef3d6d15d0974c2e9d6583c85e` validado como `live` en Render].

- 2026-12-15: Se aplicó la opción 1 a las fichas de las cuatro recetas: tres recuadros verde oliva en una sola fila, cada uno con icono, valor y etiqueta para tiempo, dificultad y rendimiento. En móvil se conserva la fila de tres recuadros con tipografía compacta. Archivos modificados: `index.html`, `README.md`. Estado: [COMPLETADO: código registrado en el commit de aplicación `b22bc8b363e55b63d6ea938cf389366b95556cde`; pendiente validar el deploy en Render].

- 2026-12-15: Se retiró la cursiva del subtítulo situado debajo del título de cada ficha completa y se aplicó el verde oscuro de texto usado en la nota técnica, mediante el color adaptativo del tema (`--ink`). Se conservan las descripciones de las tarjetas y el resto de la ficha. Archivos modificados: `index.html`, `README.md`. Estado: [COMPLETADO: cambio de aplicación registrado en el commit `580f857c8919d4b4e3585bc0b28d0e2297c5e0d1`; pendiente validar el deploy en Render].

- 2026-12-15: Se aplicó letra cursiva al texto descriptivo que aparece justo debajo del título en cada ficha completa, igual que el contenido de la nota técnica. El cambio afecta únicamente a ese subtítulo; no modifica las descripciones de las tarjetas ni los pasos de preparación. Archivos modificados: `index.html`, `README.md`. Estado: [COMPLETADO: cambio de aplicación registrado en el commit `9a35ef3f81193824709f51611cd7a88441572658`; pendiente validar el deploy en Render].

- 2026-12-15: Con aprobación del usuario, se fijó **Checkpoint 6 — Gorritos terracota en todas las recetas**. Se registró la apariencia y alcance del checkpoint en este README; no se modificó el código de la aplicación. Deploy documental `8535ff424af14cc98b4dbafe35c473490da8a6b0` validado como `live` en Render. Archivos modificados: `README.md`. Estado: [COMPLETADO].

- 2026-12-14: Se retiraron las cuatro imágenes de origen/licencia no documentados y se sustituyeron por fotografías de Wikimedia Commons con licencia CC0 1.0 verificada en sus fichas. Se documentaron autoría, fuente y criterio de licencias para futuras incorporaciones. Archivos modificados: `index.html`, `README.md`. Estado: [COMPLETADO].

- 2026-12-14: Se incorporaron fotografías reales en las tarjetas de focaccia, pollo al limón, ensalada de quinoa y bizcochuelo. Las imágenes usan `object-fit: cover`, texto alternativo y carga diferida para adaptarse a móvil y escritorio. Archivos modificados: `index.html`, `README.md`. Estado: [COMPLETADO].

- 2026-12-14: Se confirmó Blueprint `Recetario` (rama `main`, archivo `render.yaml`, autoSync habilitado), sincronización `in_sync` y servicio `recetario-sin-gluten` con último despliegue `live`. URL pública: https://recetario-sin-gluten.onrender.com. No se modificó código de la aplicación; solo se actualizó este README para registrar el despliegue validado. Estado: [COMPLETADO].
- 2026-12-14: Se fijó **Checkpoint 1 — Primera publicación operativa** tras verificar que el deploy del commit `395289590a5f606ecde0be2cc624dec918469bc7` terminó en estado `live`. Archivos modificados: `README.md`. Estado: [COMPLETADO].
- 2026-12-14: Se agregó un selector claro/oscuro en la barra superior. El tema inicial sigue la preferencia del sistema salvo que exista una elección guardada; el cambio manual se conserva en el navegador y actualiza el color de la barra del navegador. Archivos modificados: `index.html`, `README.md`. Estado: [COMPLETADO].
- 2026-12-14: Se fijó **Checkpoint 2 — Modo claro y oscuro** tras verificar que el despliegue correspondiente terminó en estado `live`. Archivos modificados: `README.md`. Estado: [COMPLETADO].

- 2026-12-14: Se renovaron las fotografías para dar a las tarjetas una presentación gastronómica más atractiva. Las fichas de Wikimedia Commons se verificaron bajo CC0 1.0; se registraron autores y procedencia. Se amplió el espacio visual de las tarjetas y se ajustó saturación, contraste, iluminación y zoom de hover sin modificar los archivos originales. Archivos modificados: `index.html`, `README.md`. Estado: [COMPLETADO].

- 2026-12-14: Se retiraron fotografías con elementos de texto visibles en el fondo y se eliminaron las etiquetas superpuestas sobre las propias imágenes. Se eligieron fotografías CC0 1.0 revisadas visualmente: focaccia, pollo con papas, ensalada de pepino/tomate/palta y torta de chocolate. Se actualizó la procedencia y autoría de las imágenes. Archivos modificados: `index.html`, `README.md`. Estado: [COMPLETADO].

- 2026-12-14: Se dio a las tarjetas un acabado editorial gastronómico más cercano a publicidad mediante mayor protagonismo de la fotografía, encuadres más amplios, ajuste moderado de saturación/contraste, transición sutil y mejor jerarquía tipográfica. Se corrigieron además los datos de autor y procedencia en los metadatos de focaccia, pollo y bizcocho para que correspondan con los archivos CC0 realmente usados. No se incorporaron imágenes con licencias distintas de CC0 ni se añadieron textos sobre las fotos. Archivos modificados: `index.html`, `README.md`. Estado: [COMPLETADO].
- 2026-12-14: Se validó que el deploy de la mejora editorial finalizó correctamente en Render con estado `live` para el commit `a0893f5f58dca832ddb745d75f0a873663df017c`; el servicio sigue activo, en la rama `main`, con despliegue automático habilitado. Se resolvió el pendiente anterior y se fijó **Checkpoint 3 — Fotografía editorial gastronómica**. Archivos modificados en esta edición: `README.md`. Estado: [COMPLETADO].

- 2026-12-14: Se rediseñó la identidad visual como un antiguo recetario italiano de trattoria: paleta pergamino, oliva y terracota, tipografía serif, filetes dobles, detalles editoriales y textos evocativos. Se conservaron las recetas, filtros, modo claro/oscuro, fichas y fotografías CC0 1.0. Archivos modificados: `index.html`, `README.md`. Estado: [PENDIENTE: deploy `cb65c0e938ede1c1bd9ec684231bf75590046e14` en proceso de validación].

- 2026-12-14: Se ajustaron los textos de la identidad vintage para que toda la interfaz editorial quede en español, conservando la inspiración visual italiana. Se tradujeron marca, subtítulos y encabezados que aún estaban en italiano. Archivos modificados: `index.html`, `README.md`. Estado: [PENDIENTE: validar deploy en Render].
- 2026-12-14: Se tradujeron los textos italianos residuales detectados en la sección de criterios y el pie de página; también se sustituyó el rótulo «DAL 1954» por «COCINA DE CASA» y se pasó al español el comentario editorial del código. Una búsqueda en `index.html` confirmó que ya no quedan las expresiones italianas detectadas. Archivos modificados: `index.html`, `README.md`. Estado: [PENDIENTE: validar deploy `adb4c13900c7c7af6bb77f79cf9aec9bc22636b0` en Render].

- 2026-12-14: Se aplicó tipografía cursiva al contenido de las tarjetas de recetas y a los ingredientes, preparación, introducción y nota técnica de las fichas completas, conservando la legibilidad y la tipografía de los controles. Archivos modificados: `index.html`, `README.md`. Estado: [PENDIENTE: validar deploy `31ee6a4282dc7e15b703139d47105cec9ac9d696` en Render].

- 2026-12-14: Se extendió la cursiva a todo el contenido de cada ficha completa de preparación, incluidos título, descripción, metadatos, ingredientes, pasos y notas; los botones de acción se mantienen en letra normal para facilitar su lectura. Archivos modificados: `index.html`, `README.md`. Estado: [PENDIENTE: validar deploy `9d4a4a8410d535198184afe211baf95d5f4cb63d` en Render].

- 2026-12-14: Se restauró `index.html` al contenido exacto de la versión de aplicación del **Checkpoint 3 — Fotografía editorial gastronómica** (commit de referencia `a0893f5f58dca832ddb745d75f0a873663df017c`). Se conservan el modo claro/oscuro y las fotografías CC0; se revierten los cambios posteriores de identidad visual y tipografía. Archivos modificados: `index.html`, `README.md`. Estado: [PENDIENTE: validar deploy de restauración en Render].

- 2026-12-14: Se validó en Render la restauración al Checkpoint 3 y el ajuste tipográfico de la ficha completa «Focaccia sin gluten». Se fijó **Checkpoint 4 — Nota técnica en cursiva** tras confirmar el deploy `bf72edd3281ffdaac5449a327310cac8ea83ffaa` como `live`; la actualización documental también quedó publicada en el deploy `5ec8cd17446ae7bf1c388f8062c261e986d77fc5`. Archivos modificados: `index.html`, `README.md`. Estado: [COMPLETADO].

- 2026-12-14: Se aplicó letra cursiva únicamente al contenido de la información nutricional orientativa en las fichas completas de las cuatro recetas; el encabezado «Información nutricional orientativa» y el resto de la ficha conservan su estilo. Archivos modificados: `index.html`, `README.md`. Estado: [COMPLETADO: deploy de aplicación `c02c28e3d8fc2bf134e969fb1f9f2e500c3c7c14` y actualización documental `4d1be0426a8e81018774302e962fd6ef25f5b8dd` validados como `live` en Render].


- 2026-12-14: Se extendió la cursiva a todas las notas técnicas de las cuatro recetas y se mantuvo en toda la información nutricional orientativa. Solo el contenido de ambas notas queda en cursiva; sus encabezados, el resto de la ficha y los controles conservan su estilo. Archivos modificados: `index.html`, `README.md`. Estado: [PENDIENTE: validar deploy `6e37078797dd322f7d257db8049b2203c4346b31` en Render].

- 2026-12-14: Se fijó **Checkpoint 5 — Notas técnicas e información nutricional en cursiva** con aprobación del usuario, tras validar el deploy de aplicación como `live`. Archivos modificados: `README.md`. Estado: [COMPLETADO].

- 2026-12-15: Se colocó la muestra cuadrada de color debajo de los ingredientes sobre un recuadro de fondo contrastante, usando el color suave del tema (`--lime`) como respaldo visual —el mismo tratamiento cromático de las notas técnicas— y conservando el color propio de cada receta. El deploy de aplicación `c425375abe5938655740f4e6c883c84ebef2dbab` quedó validado como `live` en Render. Archivos modificados: `index.html`, `README.md`. Estado: [COMPLETADO].

- 2026-12-15: Se aplicó verde oliva al texto de todos los ingredientes en las fichas completas; el tono se adapta al tema claro/oscuro y no altera los pasos de preparación ni la muestra cuadrada de color. Deploy de aplicación `448458ee27d90273973cf6779587cddbba058b5e` validado como `live` en Render. Archivos modificados: `index.html`, `README.md`. Estado: [COMPLETADO].

- 2026-12-15: Se eliminó de las fichas completas de las cuatro recetas la muestra cuadrada de color y su recuadro de contraste situado debajo de los ingredientes. Se conservó el texto de ingredientes en verde oliva. Archivos modificados: `index.html`, `README.md`. Estado: [PENDIENTE: validar deploy de aplicación `1be0c34d590d4ccbad3eec25c65475d59e9b7191` en Render].

- 2026-12-15: Se reemplazaron las viñetas convencionales de ingredientes por pequeños iconos de gorrito de cocinero en color terracota en las fichas completas de las cuatro recetas. Se mantuvo el texto de ingredientes en verde oliva y no se modificaron los pasos de preparación. Archivos modificados: `index.html`, `README.md`. Estado: [COMPLETADO: deploy de aplicación `bd0b2d740c9601646ee18c73aa402acaa8e18c06` validado como `live` en Render].
