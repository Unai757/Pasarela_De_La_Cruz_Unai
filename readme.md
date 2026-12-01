# UT3.1 - La pasarela

## Qué pasó al principio
En los primeros intentos con los valores originales (`aceleracion = 190.0` y `frenado = 110.0`), el personaje tardaba bastante en coger velocidad en el primer tramo de la pasarela y, cuando soltaba la flecha antes del hueco del medio, seguía patinando mucho rato. Por culpa de eso o no llegaba con suficiente impulso o se pasaba del borde y caía al vacío.

## Qué cambié y qué esperaba
- **Propiedades cambiadas:** `aceleracion` y `frenado` (en el Inspector del nodo `Jugador` y en `jugador.gd`).
- **Valores iniciales:** `aceleracion = 190.0` y `frenado = 110.0`
- **Valores nuevos:** `aceleracion = 300.0` y `frenado = 550.0`
- **Qué esperaba:** Al subir la aceleración esperaba coger carrerilla más rápido antes del hueco, y al subir el frenado esperaba que dejase de resbalar al soltar la tecla para poder parar justo antes del borde.

## Comparación de pruebas
- **Con los valores originales (`190.0` / `110.0`):** Partiendo desde la salida, cuesta coger ritmo rápido y, si sueltas la flecha derecha a mitad de la plataforma, el personaje sigue deslizando solo y acaba cayendo al hueco.
- **Con los valores nuevos (`300.0` / `550.0`):** Repitiendo el recorrido desde la misma salida y soltando la tecla en el mismo sitio, alcanza antes la velocidad de carrera y se frena casi al instante antes del borde, así que es mucho más fácil calcular el salto hacia la meta.
- **Prueba con un compañero:** Le pasé esta segunda versión sin decirle qué había cambiado y notó enseguida que el muñeco respondía mucho más rápido tanto al arrancar como al frenar antes del salto.

## Valores elegidos
Me quedo con `aceleracion = 300.0` y `frenado = 550.0` porque en un plataformas con huecos estrechos hace falta que el personaje responda al momento. Con los valores de serie parecía que iba sobre hielo y era muy fácil pasarse de largo sin querer.

## Uso de IA
Le pregunté a una IA cómo afectaban `aceleracion` y `frenado` dentro de `move_toward()` en `jugador.gd` para quitarle la sensación de patinaje, y probé subir ambos valores (`300.0` y `550.0`). Lo comprobé activando las formas de colisión visibles en Godot y repitiendo el salto varias veces con la tecla R desde la salida.
