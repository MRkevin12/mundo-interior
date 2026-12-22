# Mundo Interior · Diario emocional RPG

Versión digital y con estilo de juego de rol de la ficha «Control de mis emociones» + «Diario emocional».

- **Hoy**: enciende las emociones que sentiste (alegría, tristeza, enojo, miedo, asco) con su intensidad, y escribe por qué.
- **Recuerdos**: cada día se convierte en un orbe de colores; tabla de emociones como la ficha en papel y resumen de 7/30 días.
- **Misiones**: misiones diarias y logros.
- **Mi héroe**: nivel, amistad con cada emoción, imprimir/PDF para el psicólogo/a, guardar y cargar copia.

Todas las emociones dan la misma experiencia: no hay emociones buenas ni malas.

Los datos se guardan solo en el navegador del dispositivo (localStorage). No hay servidor.

## App instalable
Funciona como app de pantalla completa (sin zoom de pellizco ni rebote), se puede instalar en el celular y funciona sin internet.

## Publicar una actualización
1. Cambia `APP_VERSION` en `index.html` y `VERSION` en `sw.js` por el mismo número nuevo.
2. Añade las novedades en `CHANGELOG` (en `index.html`).
3. Haz commit y push. Los usuarios verán el aviso «¡Hay una nueva versión!» y sus datos se conservan.
