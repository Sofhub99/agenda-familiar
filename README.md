# Agenda familiar

App web para la familia: calendario con eventos y viajes de cada persona, tareas repartidas y lista de la compra.
Funciona en el móvil y se puede añadir a la pantalla de inicio del iPhone como si fuera una app.

- `index.html`: la app.
- `firebase-config.js`: datos de conexión con Firebase (donde se guardan los datos compartidos).
- `firestore.rules`: reglas de seguridad para pegar en Firebase.
- Cada familia tiene un código secreto en el enlace (`?f=...`). Quien tenga el enlace puede ver y cambiar la agenda.
