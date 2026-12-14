# Docx Lite Fast

Editor de texto web, liviano, que abre y guarda archivos **.docx** compatibles con Microsoft Word. Es un solo archivo HTML y no necesita servidor.

## Cómo usarlo

1. Abrí `index.html` en Chrome, Edge o Firefox (con doble clic alcanza).
2. Tocá **Nuevo** para empezar un documento, o **Abrir** para cargar un .docx. También podés arrastrar el archivo a la página.
3. Tocá **Guardar .docx** (o Ctrl+S) y el archivo se descarga.

La primera vez necesita internet para cargar JSZip desde cdnjs.

## Qué hace

- **Documento nuevo:** A4, Arial 12, interlineado 1,5, márgenes de 2,5 cm, en modo Word actual (no en modo compatibilidad).
- **Interfaz clásica (estilo Word 2003):** barra de menús (Archivo, Edición, Formato, Ver, Ayuda), barra estándar, barra de formato, regla en cm con los márgenes marcados y barra de estado con el conteo de palabras. Todo queda dentro de una ventana cerrada, con regla horizontal y vertical, centrada y apenas más ancha que la hoja. Tema oscuro con la paleta, la tipografía (Inter) y las medidas de 3D Camera Pin, con acento amarillo.
- **Vistas como en Word:** Diseño de impresión, Diseño web y Borrador; zoom Ajustar, Ancho de página, Ancho de texto, Página completa y de 50 a 200% (también con Ctrl + rueda), y control de zoom en la barra de estado.
- **Se adapta al monitor:** escala automática de la interfaz en pantallas grandes (4K), o fija en 100/125/150% desde Ver › Interfaz.
- **Páginas como en Word:** hojas separadas con sombra y el texto pasa de hoja cortando por renglón; vista lado a lado (dos páginas) si entran en la pantalla.
- **Encabezado y pie de página:** con presets y números de página ({pág}, {total}) que Word actualiza solo.
- **Mayúscula automática** al empezar cada oración (se puede apagar).
- **Fiel al documento original:** fuentes incrustadas, estilos de carácter, resaltado, bordes y fondos, listas numeradas, tablas con su estilo, imágenes, letra capital, saltos de página e índice con líneas de puntos.
- **Ventana y panel arrastrables** para ajustar el ancho.
- **Panel lateral plegable:** estilos con vista previa, presets de documento (incluye *Escrito judicial (Argentina)*: A4, Times New Roman 12, interlineado 1,5, justificado, márgenes simétricos 5 / 2,5 / 5 / 1,5 cm), presets propios, párrafo, hoja y estado de compatibilidad.
- **Márgenes simétricos (doble faz):** se guardan con la misma opción que usa Word, con márgenes interior y exterior.
- **Formato:** estilos de párrafo (Normal, Título, Título 1–3), fuente, tamaño, negrita, cursiva, subrayado, alineación, interlineado y espacio después del párrafo.
- **Menú contextual propio:** el clic derecho abre un menú tipo Word, con una mini barra de formato, cortar/copiar/pegar, fuente, estilo, interlineado, espacio después, borrar formato y página.
- **Página…:** tamaño A4, Carta, Oficio o personalizado, orientación, márgenes (con opción de márgenes simétricos) y fuente base del estilo Normal.
- **Atajos:** Ctrl+B, Ctrl+I, Ctrl+U, Ctrl+Z, Ctrl+Y, Ctrl+S, Ctrl+O.

## Cómo conserva la compatibilidad

El editor no convierte el .docx a HTML para después volver a armarlo. Trabaja directamente sobre el XML interno de Word:

- Los párrafos que no tocaste se guardan **exactamente igual**: se copia su XML original.
- Los párrafos que editaste se reescriben con las propiedades originales, y se aplican solo los cambios de formato que hiciste.
- Estilos, numeraciones, encabezados, pies de página, imágenes y demás partes del archivo se copian sin cambios.
- Las tablas, imágenes, links, campos y cambios con control de cambios se muestran **protegidos**: no se editan y se guardan tal cual.

Al guardar, la barra de estado muestra cuántos bloques quedaron intactos y cuántos se reescribieron.

## Limitaciones

- La vista previa corta las páginas de forma aproximada: las líneas punteadas marcan los saltos de página estimados. El archivo guardado se ve bien en Word.
- Las listas existentes se conservan, pero en la vista previa aparecen con viñeta. Todavía no se pueden crear listas nuevas.
- No admite el formato `.doc` viejo ni el `.docx` "Strict Open XML".
