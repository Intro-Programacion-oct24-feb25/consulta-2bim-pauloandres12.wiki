
## ¿Qué es la recursividad?

Se llama recursividad a un proceso mediante el que una función se llama a sí misma de forma repetida, hasta que se satisface alguna determinada condición. El proceso se utiliza para computaciones repetidas en las que cada acción se determina mediante un resultado anterior. Es un concepto que proviene de las matemáticas, y que aplicado al mundo de la programación nos permite resolver problemas o tareas donde las mismas pueden ser divididas en subtareas cuya funcionalidad es la misma. 

## Recursividad en programación

![image](https://github.com/user-attachments/assets/cbedd12f-6b90-426c-8d25-d72c052c43ca)

Podemos utilizar recursividad para reemplazar cualquier tipo de bucle. muchas estructuras de datos se definen de manera recursiva, por lo que la recursividad es ideal para manipularlas, también muchos algoritmos eficientes utilizan recursividad y también puede servir para la resolución de problemas matemáticos. 

## Las tres leyes de la recursión 
Todos los algoritmos recursivos deben obedecer tres leyes importantes:

Un algoritmo recursivo debe llamarse a sí mismo, recursivamente.
Un algoritmo recursivo debe tener un caso base.
Un algoritmo recursivo debe cambiar su estado y moverse hacia el caso base.
Un caso base es la condición que permite que el algoritmo deje de recursar.

Un caso base suele ser un problema lo suficientemente pequeño como para resolverlo directamente.
En el "factorial" algoritmo el caso base es "n=1".
Debemos organizar un cambio de estado que mueva el algoritmo hacia el caso base.

Un cambio de estado significa que se modifican algunos datos que utiliza el algoritmo.
Generalmente los datos que representan nuestro problema se hacen más pequeños de algún modo.
En la "factorial" n disminuye.

