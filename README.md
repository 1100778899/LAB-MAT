# Laboratorio Matemático (LAB-MAT)

Repositorio base de juegos y simuladores interactivos de Matemática para uso en clases.

**Página de juegos:** https://1100778899.github.io/LAB-MAT/

## Estructura del proyecto

- `index.html`: portada y menú principal de los seis juegos, con filtro por curso (`?curso=7`, `8`, `1M`, `2M`) y una dirección por juego (por ejemplo `#despeja`).
- `juegos/operatoria.html`: Operatoria combinada.
- `juegos/prismas.html`: Prismas y redes, modo Práctica.
- `juegos/prismas-evaluacion.html`: Prismas y redes, modo Evaluación.
- `juegos/despeja.html`: Despeja la X.
- `juegos/sistemas.html`: Sistemas de ecuaciones.
- `juegos/evolucion-circular.html`: Evolución Circular (círculo y circunferencia).
- `juegos/pitagorazo.html`: Pitagorazo (teorema de Pitágoras).
- `pruebas/`: zona abierta de juegos en construcción (Homotecia en movimiento y Pirámide de operatorias). Pueden fallar o cambiar.
- `laboratorio-matematico.html`: copia de la portada para conservar enlaces compartidos anteriormente.
- `portada-nueva.html`: copia de la portada actual, para que funcione el enlace de prueba compartido el 11-12-2026.
- `portada-anterior.html`: respaldo de la portada usada hasta el 11-12-2026, sin filtro por curso.

Cada juego funciona en un archivo HTML independiente. La portada los abre dentro de la misma página mediante `iframe`, sin modificar su interfaz. Para utilizarlos sin conexión, es necesario conservar los archivos correspondientes en el dispositivo.

## Privacidad

Los juegos no solicitan nombres ni envían respuestas a un servidor propio. Los resultados o contadores se guardan solo en el mismo dispositivo. GitHub Pages, como proveedor de alojamiento, puede registrar datos técnicos de las visitas.

## Actualizaciones

Para modificar un juego, se edita únicamente su archivo dentro de `juegos/`. Para añadir otro, se incorpora el HTML y una tarjeta enlazada en la portada (y en `laboratorio-matematico.html`). Los prototipos van primero en `pruebas/` y, cuando están listos, se mueven a `juegos/`. GitHub conserva el historial de versiones para poder revertir cambios.
