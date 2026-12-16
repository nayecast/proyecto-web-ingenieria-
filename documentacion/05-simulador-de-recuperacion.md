# Función adicional · Simulador de recuperación

En **Mis retos → [nombre del reto] → Mi plan**, el estudiante elige cuántos días puede dedicar al reto antes del cierre semanal. La app distribuye en esos días los puntos porcentuales que le faltan para alcanzar el 100 %. Así puede comparar el esfuerzo diario antes de comprometerse con un plan.

La vista usa la semana en curso y su porcentaje registrado, que obtiene del servicio reactivo de seguimiento. El control permite contar desde hoy hasta el día del cierre, ambos incluidos. Si sobran puntos al dividirlos en partes enteras, asigna un punto adicional a cada uno de los primeros días hasta repartirlos todos. Si el reto ya llegó al 100 % o carece de una semana en curso, la vista lo indica. La simulación se calcula en el dispositivo y no escribe en la API.

## Prueba en web y Android

1. Abrir **Leer 10 libros** y seleccionar **Mi plan**. La semana 8 tenía 0 % registrado y cerraba el 29/11/2026.
2. Mover el control a **3 días**. En ambos dispositivos la app mostró **34 puntos el primer día y 33 puntos cada uno de los dos días siguientes**. La suma es 100 puntos.
3. Comparar la respuesta de `GET /api/tareas/2/` antes y después. El porcentaje y la fecha de actualización de la semana siguieron iguales.

- [Captura de la prueba en Chrome](evidencias-frontend/web-mi-plan.png)
- [Captura de la prueba en el emulador Android](evidencias-frontend/android-mi-plan.png)
