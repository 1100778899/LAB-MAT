# Instrucciones para trabajar en LabMat

LabMat (Laboratorio de Matemática) reúne juegos de matemática para estudiantes de 7.º básico a 3.º medio. Los estudiantes los usan en el PC y, sobre todo, en el celular.

## Reglas de LabMat

- Cada juego es un solo archivo HTML, con su CSS y JavaScript dentro, sin servidor ni inicio de sesión.
- Debe funcionar igual en Chrome, Samsung Internet y Safari, y verse bien en una pantalla angosta.
- No depender de librerías externas: la conexión del liceo puede fallar.
- No pedir ni enviar datos de estudiantes. Si se guarda progreso, solo en el mismo dispositivo.
- El estudiante decide cada paso. El historial queda visible aunque se equivoque. Los niveles suben de dificultad y las pistas van de a poco.
- Los juegos publicados van en `juegos/`; los que están en construcción, en `pruebas/`. Al agregar un juego, se suma su tarjeta en `index.html` y en `laboratorio-matematico.html`, y se actualiza el `README.md`.

## Reglas para programar

Adaptadas de las pautas de Andrej Karpathy recopiladas en [andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) (licencia MIT).

1. **Pensar antes de programar.** No suponer. Explicitar los supuestos; si algo es ambiguo, preguntar o presentar las opciones en vez de elegir en silencio. Si hay una forma más simple, decirlo.
2. **Lo simple primero.** El mínimo código que resuelve lo pedido. Nada de funciones extra, abstracciones para un solo uso ni opciones que nadie pidió. Si 200 líneas pueden ser 50, reescribir.
3. **Cambios precisos.** Tocar solo lo necesario. No «mejorar» código, comentarios ni formato vecinos; respetar el estilo existente. Si se ve código muerto ajeno al pedido, mencionarlo sin borrarlo. Cada línea cambiada debe responder a lo que se pidió.
4. **Trabajar con metas verificables.** Convertir el pedido en criterios que se puedan comprobar (por ejemplo, que el juego cargue sin errores en la consola y que cada nivel tenga solución correcta) y revisar hasta cumplirlos.
