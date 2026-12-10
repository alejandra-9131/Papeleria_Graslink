# MVP - Papelería Graslink

Página estática para presentar Papelería Graslink en Medellín, Antioquia.

## Archivos
- `index.html`: página principal adaptable a celular.
- `assets/portada-papeleria-graslink.png`: banner corregido para papelería.
- `assets/listado_registros_ejemplo.csv`: encabezados y dos filas ficticias.
- `assets/afiche_papeleria_graslink.pdf`: pieza de difusión.
- `assets/ficha_proyecto_simulada.pdf`: documento de apoyo marcado como simulado.

## Publicar en GitHub Pages
1. Entra a https://github.com e inicia sesión.
2. Selecciona **New repository**.
3. Nombre sugerido: `papeleria-graslink`. Elige **Public** y crea el repositorio.
4. En el repositorio, selecciona **Add file → Upload files**.
5. Arrastra `index.html`, `README.md` y la carpeta `assets` completa. Conserva la estructura de carpetas.
6. Selecciona **Commit changes** para guardar los archivos.
7. Abre **Settings → Pages**.
8. En **Build and deployment**, selecciona **Deploy from a branch**.
9. En Branch elige `main` y carpeta `/(root)`. Guarda.
10. Espera unos minutos. En **Settings → Pages** aparecerá la dirección del sitio, normalmente `https://TU-USUARIO.github.io/papeleria-graslink/`.
11. Abre el enlace y comprueba que la imagen y los tres recursos carguen.

## Formulario y almacenamiento
GitHub Pages solo entrega archivos estáticos; no guarda registros por sí mismo. En este MVP, al enviar el formulario el navegador descarga un CSV en el dispositivo de quien lo diligencia. No le llega automáticamente a la papelería. Para centralizar registros, la opción sencilla es crear un Google Form vinculado a Google Sheets y reemplazar el formulario por un enlace o formulario incrustado. Eso requiere configurar y probar Google Forms/Sheets.

## Pendiente de confirmar
- Dirección o barrio exacto en Medellín.
- Teléfono/WhatsApp y correo de atención.
- Catálogo real, precios y disponibilidad.
- Fecha del afiche: se indica “por definir” porque no se informó una fecha de evento.

La misión, visión y frase de bienvenida son propuestas para revisar. Los registros del CSV son ficticios. La ficha PDF está marcada como DOCUMENTO SIMULADO.
