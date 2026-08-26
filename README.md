# Java desde cero — capítulos 1 al 38

Soluciones y apuntes propios para los primeros 38 capítulos del curso **Java y POO desde cero** de MoureDev.

> Cada capítulo tiene su propia carpeta. Los capítulos conceptuales incluyen una ficha de estudio y un reto; los prácticos incluyen código Java independiente que se puede compilar sin dependencias externas.

## Qué contiene la entrega

- **38 carpetas**, una por capítulo, en `capitulos/`.
- Ejemplos ejecutables para los capítulos 12–38.
- Soluciones completas a los **50 ejercicios** propuestos en los capítulos 14, 17, 23, 34 y 38.
- Script de validación que compila todos los archivos Java.
- Código escrito de forma independiente a partir de los enunciados del curso; no se copia la implementación del repositorio de referencia.

## Requisitos

- JDK 21 o superior (también funciona con versiones recientes de Java que incluyan `javac`).
- PowerShell en Windows para ejecutar la validación automatizada.

## Ejecutar un capítulo

Desde la raíz del repositorio:

```powershell
javac -d out .\capitulos\12-hola-mundo\src\HolaMundo.java
java -cp out HolaMundo
```

Cada carpeta práctica indica el nombre de la clase que se debe ejecutar. Para comprobar la colección completa:

```powershell
.\scripts\verificar.ps1
```

## Mapa de aprendizaje

| Bloque | Capítulos | Resultado |
| --- | --- | --- |
| Fundamentos | 1–17 | Entorno, primer programa, comentarios, variables y tipos |
| Operadores | 18–23 | Cálculos, asignaciones, comparaciones y lógica |
| Cadenas | 24–34 | Operaciones habituales con `String` |
| Condicionales | 35–38 | Decisiones con `if` y `switch` |

## Fuentes académicas

- [Curso en vídeo](https://youtu.be/JOAqpdM36wI)
- [Repositorio de referencia de MoureDev](https://github.com/mouredev/hello-java)

El temario, la numeración y los enunciados se siguen conforme a esas fuentes. Este repositorio documenta una entrega personal, organizada para facilitar su revisión y ejecución.

