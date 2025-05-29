### Pygame con sonido
---
**Objetivo:** Jugar una animación de 800x600 píxeles en la Raspberry Pi donde el objeto a animar se desplace en toda la pantalla del juego y donde al tocar la imagen se implementen efectos sonoros.

---
#### Diseño de la solución:
1. Se importaron dos imágenes de 54x79 píxeles. 
2. Se importaron dos nuevos sonidos en formato wav.
3. Se adaptó el código para cargar la nueva imagen y sonidos.
4. Modificar la ventana del juego a 800x600 píxeles.
5. Ajustar el código para que la imagen principal se mueva por toda la ventana del juego en lugar de solo de izquierda a derecha.
6. Probar primeramente localmente y después ejecutar en Raspberry Pi
---
* Entradas: Archivos de imágenes y sonidos. 
* Salidas: Ventana del juego que muestra las imágenes y los sonidos correspondientes. 
* Condiciones de operación:
   * Resolución de ventana: 800x600 píxeles.
   * Imagen del objeto de 54x79 píxeles.
   * Ejecución de juego en Raspberry Pi 

---
### Código
