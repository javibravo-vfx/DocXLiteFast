# Docx Lite Fast

Editor de texto web, liviano, que abre y guarda archivos **.docx** compatibles con Microsoft Word. Es un solo archivo HTML y no necesita servidor.

## Cómo usarlo

1. Abrí `index.html` en Chrome, Edge o Firefox (con doble clic alcanza).
2. Tocá **Nuevo** para empezar un documento, o **Abrir** para cargar un .docx. También podés arrastrar el archivo a la página.
3. Tocá **Guardar .docx** (o Ctrl+S) y el archivo se descarga.

La primera vez necesita internet para cargar JSZip desde cdnjs.

## Qué hace

- **Documento nuevo:** A4, Arial 12, márgenes de 2,5 cm, en modo Word actual (no en modo compatibilidad).
- **Formato:** estilos de párrafo (Normal, Título, Título 1–3), fuente, tamaño, negrita, cursiva, subrayado, alineación, interlineado y espacio después del párrafo.
- **Página…:** tamaño A4, Carta, Oficio o personalizado, orientación, márgenes (con opción de márgenes simétricos) y fuente base del estilo Normal.
- **Atajos:** Ctrl+B, Ctrl+I, Ctrl+U, Ctrl+S, Ctrl+O.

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
