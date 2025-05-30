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
# Código

# Documentación de cambios - `chimp.py` → `chimp_new.py`

## 1. Limpieza de imports y carga de recursos

El original traía una ruta fija a `data_dir` y el import obsoleto `geterror`.
Ahora usamos un cargador minimalista y módulos extra para trigonometría y aleatoriedad:

```python
# chimp_new.py
import math, random                 # módulos nuevos
# from pygame.compat import geterror  # ← eliminado
…
def load_image(name, colorkey=None):
    fullname = name                 # ya no concatenamos data_dir
    image  = pygame.image.load(fullname)
    …
```



Con esto el proyecto es **portable**: basta tener las imágenes en la misma carpeta que el script (ideal para nuestra raspberry).

---

## 2. Ventana, fondo y texto

La línea que inicializa la superficie creció de 468 × 60 a 800 × 600 px y el fondo pasó de blanco a rojo:

```python
# chimp_new.py
screen   = pygame.display.set_mode((800, 600))
…
background.fill((250, 0, 0))
```

---

## 3. Sprites

### 3.1 Puño → espada

```python
# chimp_new.py
self.image, self.rect = load_image('blade.png', -1)
```

Reemplazamos `fist.bmp` por `blade.png`, manteniendo la lógica de seguimiento del mouse.

### 3.2 Mono → nuevo personaje

```python
# chimp_new.py
self.image, self.rect = load_image('hitler.png', -1)
```

El sprite se inicializa con cuatro posiciones de esquina para partir desde cualquier lugar del borde.

---

## 4. Movimiento bidimensional

El chimpancé original sólo caminaba en X; incorporamos vectores `movex` y `movey` con rebote aleatorio:

```python
def _walk(self):
    newpos = self.rect.move((self.movex, self.movey))
    collision = (
        newpos.left   < 0                      or
        newpos.right  > self.screen_width      or
        newpos.top    < 0                      or
        newpos.bottom > self.screen_height
    )

    if collision:                              # calcula nueva dirección
        angle  = random.uniform(0, 2*math.pi)
        speed  = random.randint(5, 9)
        self.movex = int(speed * math.cos(angle))
        self.movey = int(speed * math.sin(angle))
        self.image  = pygame.transform.flip(self.image, 1, 0)

    self.rect = newpos
```



Además, `update()` impone límites absolutos para que el sprite nunca salga del área visible.

---

## 5. Sonido

Se cargan dos nuevos efectos:

```python
whif_sound   = pygame.mixer.Sound('sword-sound.wav')
punch_sound  = pygame.mixer.Sound('oh-no.wav')
```



---

## 6. Otros detalles

* **Caption y mensaje** se conservan para continuidad académica.
* Se añadieron parámetros `screen_width` y `screen_height` dentro de la clase `Chimp` (830 × 630) para checar bordes sin depender del objeto `screen`.
* El valor `self.dizzy` se reinicia a 0 tras un giro completo, evitando loops infinitos o que gire infinitamente.


