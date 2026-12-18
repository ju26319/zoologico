# Zoológico interactivo — Programación orientada a objetos en C++

Proyecto académico de consola que modela un zoológico mediante clases y relaciones de herencia en C++. Permite organizar zonas y gestionar animales desde un menú interactivo.

## Funcionalidades previstas

- Crear zonas temáticas, como mamíferos y aves.
- Agregar y eliminar animales.
- Mostrar las zonas y la información de los animales.
- Representar tipos de animales mediante clases derivadas y métodos virtuales.

## Diseño orientado a objetos

- `EspecieAnimal`: base para la información de especie.
- `Animal`: clase abstracta con edad, peso y método virtual `mostrarInfo()`.
- `Mamifero` y `Ave`: especializaciones de `Animal`.
- `Zona`: contenedor de animales.
- `Zoologico`: administración de las zonas.
- `Menu`: funciones de interacción con el usuario.

## Estructura

Los archivos `.h` contienen declaraciones de clases y los `.cpp` sus implementaciones. El punto de entrada es `main.cpp`.

## Compilación

Con un compilador compatible con C++11 o superior:

```bash
g++ -std=c++11 -Wall -Wextra -pedantic main.cpp Animal.cpp EspecieAnimal.cpp Menu.cpp Visitante.cpp Zona.cpp Zoologico.cpp -o zoologico
```

Ejecuta:

```bash
./zoologico
```

En Windows, ejecuta `zoologico.exe` desde la terminal.

## Estado y aspectos pendientes

Este repositorio conserva una versión académica inicial. Antes de considerarlo terminado, se deben revisar la validación de índices de zona y animal, la lectura robusta de entradas, los parámetros obligatorios al crear animales, y la consistencia entre las funciones del menú y las clases. Los binarios compilados no forman parte del código fuente y se deben regenerar en cada entorno.
