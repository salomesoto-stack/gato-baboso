# ¡GATO BABOSO!

## Historia
En una casa llena de mascotas, el gato negro **Tinto** se sube a la estufa, abre el paso del gas porque se olvidó cerrarlo antes de salir y deja mareados e intoxicados a los demás animalitos. El jugador encarna al dueño preocupado que debe atravesar los distintos niveles de la casa para llegar hasta Tinto sobre la estufa antes de que se agoten las vidas o el tiempo.

## Cómo jugar
1. Abrir `Proyecto.nlogo` en NetLogo (versión 6.x o superior).
2. Presionar `setup` y luego `go`.
3. Controles: teclas de dirección / `WASD` / botones de la interfaz.
- **Intoxicación y velocidad:** mientras más tiempo pasa intentando completar un nivel, el gas afecta más al jugador y a las mascotas (tornándose morados por la intoxicación) y la velocidad de movimiento se reduce progresivamente (a los 40 segundos baja la velocidad y 20 segundos después el movimiento se vuelve casi a paso lento).
- **Cómo se gana:** completar todos los niveles llegando hasta el gato Tinto antes de quedarse sin vidas o sin tiempo.
- **Cómo se pierde:** perder las 3 vidas, quedarse sin tiempo o intoxicarse por completo; al perder, el jugador y los animalitos quedan sin vida y se muestra el mensaje de derrota ("Moriste").

## Niveles
### Nivel 1 — El inicio de la fuga de gas
Nivel introductorio de poca dificultad para orientarse por las baldosas y esquivar los primeros obstáculos.
![Nivel 1](img/nivel1.png)

### Nivel 2 — Patrones en el pasillo
Aumenta la presencia de mascotas móviles con patrones más constantes.
![Nivel 2](img/nivel2.png)

### Nivel 3 — Más movimiento y presión
Mayor velocidad o rutas más exigentes en el recorrido.
![Nivel 3](img/nivel3.png)

### Nivel 4 — Tramo estrecho
El mapa y los obstáculos complican el paso hacia la estufa.
![Nivel 4](img/nivel4.png)

### Nivel 5 — La estufa de Tinto
Desafío final con mayor exigencia de movimiento, tiempo y esquive.
![Nivel 5](img/nivel5.png)

## Creadores
| Nombre | Código | Correo UTP | Usuario GitHub |
| :--- | :--- | :--- | :--- |
| Salomé Soto Bernal | [Tu número de identificación] | salome.soto@utp.edu.co | salomesoto-stack |
| Tatiana Olaya Noreña | [Número de identificación de Tatiana] | t.olaya@utp.edu.co | tolaya21 |
```[cite: 2, 3, 8, 12]

---

### Cómo plantear esa función en NetLogo

Cuando armen el código del juego, pueden modelar esta lógica con variables sencillas por nivel y por tick/segundo:

* **Tiempo transcurrido en el nivel (`tiempo-nivel`):** se reinicia en `0` cada vez que inicia o se reintenta un nivel y avanza según el reloj o los ticks de `go`.
* **Velocidad progresiva del jugador (`velocidad-jugador`):**
  * **Inicio (< 40 s):** velocidad normal (por ejemplo `0.5` o `1.0` parches/paso).
  * **A los 40 s (`tiempo-nivel >= 40`):** primera reducción de velocidad (por ejemplo baja a la mitad).
  * **20 s después (`tiempo-nivel >= 60`):** segunda reducción, dejándolo prácticamente caminando despacio (por ejemplo un valor mínimo bajo).
* **Efecto visual morado por gas:** a medida que avanza el tiempo o sube el nivel de intoxicación, se interpola o cambia el color (`set color ...` en tonos violetas/morados) tanto del jugador como de los animalitos.
* **Estado final al perder:** cuando se acaban las vidas, el tiempo o la intoxicación llega al límite, se cambia la apariencia/forma o color de los agentes a estado derrotado, se detiene el ciclo de juego y se muestra el aviso de **"Moriste"** (en una etiqueta/monitor de la interfaz o en el Command Center / `output-print`).

¿Quieren que dejemos listo el esqueleto del código `.nlogo` con esta mecánica o prefieren ajustar primero algún detalle del `README.md`?
