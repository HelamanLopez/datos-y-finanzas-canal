# 7 estilos de portada 1080x1350 | Helaman López | Datos + Finanzas

Para los posts de LinkedIn y de la página de Facebook "Negocios Digitales".
Todos usan la misma fuente, los mismos colores y el mismo pie (logo, "Helaman López", "Datos + Finanzas" y el lema).

## Los 7 estilos

1. Tarjetas: título grande, subtítulo en píldora, dos tarjetas verde/roja y barra de cita. (Es la plantilla original.)
2. Barras: comparativo con dos barras horizontales, monto y etiqueta de diferencia. Para cifras que suben o bajan.
3. Pasos: título y 3 tarjetas numeradas con círculo de color. Para normas y procesos.
4. Número gigante: una cifra enorme con etiqueta y filas de apoyo. Para el dato que lo resume todo.
5. Antes / Después: dos mitades, roja y verde, con flecha central. Para cambios de ley o comparativos.
6. Pregunta A/B: fondo azul, pregunta grande, dos opciones A y B y "Comentá A o B". Para subir interacción.
7. Tablero KPI: 4 cuadros con valor y etiqueta, como un mini tablero. Para resumir 4 datos.

## Rotación por día
Se usa un estilo distinto cada día, en orden, saltando los días sin post:

- Día 1: estilo 1
- Día 2: estilo 2
- Día 3: estilo 3
- Día 4: estilo 4
- Día 5: estilo 5
- Día 6: estilo 6
- Día 7: estilo 7
- Día 8: vuelve al 1

Si no se quiere seguir el orden, se puede elegir el estilo que mejor le quede al contenido (pasos para una norma, antes/después para un cambio de ley, pregunta para interacción). Lo que importa es no repetir dos días seguidos el mismo.

## Uso
    PYTHONPATH=/mnt/archil/buffy/home/libs/pillow python3 render.py <1-7> contenido.json salida.png

Los ejemplos `ejemplo-1.json` a `ejemplo-7.json` son el mismo tema (salario mínimo 2027) en cada estilo (van en la carpeta `portadas/`).
El texto entre llaves cambia el color: {teal:texto}, {purple:texto}, {green:texto}, {red:texto}, {yellow:texto}.
