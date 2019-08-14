# **Blackboard Pattern**

Permite la centralización de la información para que diferentes componentes realizan diferentes tareas basados en la información existente.
-   Se uso por primera vez para el reconocimiento de voz.
    
-   Fue diseñado para crear sistemas multiexpertos.


**![](https://lh3.googleusercontent.com/UQL2eTzIYrG2n86BHlCqXE_2kz2Zr7ob13oz2NRBwre8PV6zJ-8OUhyU2tUJLf2s0H0tcy-v3k3xH1r0MQDvK1YX2N3sKX8VNfwvhGE0R21P1tiTMLgduuSyLPGxX9le)**

Este patrón de arquitectura se caracteriza principalmente por su reusabilidad, robustez y mantenibilidad, principalmente es aplicado en el area de la inteligencia artificial.

## Ejemplo

Se desarrolla una simulación de un robot, el cual tiene dos fuentes de conocimiento principales que le permiten ver y analizar el lugar en el que esta y otro que le permite moverse de acuerdo a la información obtenida.
El controlador indica el orden de las acciones, primero usa el modulo EviromentLearning que le permite aprender del lugar en el que esta de acuerdo a lo que ve, para hacer la simulación, cuando el robot ve realmente es el usuario quien registra la ubicación de los obstaculos y de acuerdo a lo que el robot "observo" hace una actualizacion del blackboard que sería el Ambiente en el que esta (enviroment) luego de observar el controlador le indica que debe moverse, de acuerdo a los datos registrados en el blackboard el robot se mueve evitando los obstaculos