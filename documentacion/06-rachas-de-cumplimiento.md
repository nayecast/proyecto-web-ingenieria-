# Función adicional · Rachas de cumplimiento

En **Mis retos → Leer 10 libros → Semanas**, la tarjeta **Rachas de cumplimiento** muestra cuántas semanas consecutivas se han completado al 100 % y cuál ha sido la racha más larga del reto. Puedes encontrar la misma tarjeta en cualquier reto que tenga semanas de seguimiento.

La semana en curso se suma al alcanzar el 100 %. Hasta entonces, se conserva la racha anterior mientras la semana siga abierta. Si la semana cierra por debajo del 100 %, la racha actual vuelve a cero y la mejor se conserva. Las semanas futuras quedan fuera del cálculo. La tarjeta se actualiza con los datos del servicio de seguimiento de Ionic y Angular, compartido por web y Android mediante Capacitor.

**Tilo** es un brote ilustrado con CSS que acompaña al estudiante en la tarjeta. Al empezar, lo anima a completar su primera semana. Cuando hay una racha activa, sonríe y celebra el progreso. Si la racha se corta después de haber establecido un récord, invita a volver a empezar.

## Evidencia

Se verificó la tarjeta en Chrome y en el emulador Android con el reto **Leer 10 libros**. Con los datos reales, ambos indicadores mostraron **0 semanas**. Para las capturas se usó una respuesta de prueba con las semanas 7 y 8 al 100 %. Ambos indicadores mostraron **2 semanas** en las dos plataformas. Al volver a cargar los datos reales, los indicadores volvieron a **0**. La prueba no modificó los datos guardados en Django.

Las 11 pruebas de Angular pasaron. Los casos nuevos verifican semanas futuras, cierre incompleto y semanas intermedias ausentes.

En las dos plataformas se comprobó que Tilo cambia de expresión y mensaje al pasar de cero a dos semanas consecutivas. Las capturas muestran su estado con una racha activa.

- [Captura de la prueba en Chrome](evidencias-frontend/web-rachas.png)
- [Captura de la prueba en el emulador Android](evidencias-frontend/android-rachas.png)
