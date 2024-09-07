### Variables globales:
``` c++
float lastTime = 0.0f; // Almacena el último tiempo en que el triángulo fue renderizado.
float x = 0.0f; // Posición del triángulo en el eje X.
float inc = 0.5f; // Incremento para mover el triángulo a lo largo del eje X.
```
   - `lastTime:` Esta variable almacena el tiempo en el que se realizó el último renderizado del triángulo.
   - `x:` Representa la posición actual del triángulo en el eje X.
   - `inc:` Define cuánto se mueve el triángulo en cada frame. Si es positivo, el triángulo se mueve hacia la derecha; si es negativo, hacia la izquierda.

### Función `void init (GLFWwindow* window)`
   - `createShaderProgram():` Esta función (que no se muestra en este fragmento) crea y compila los shaders, y devuelve el identificador del programa de shaders. Se almacena en renderingProgram.
   - `glGenVertexArrays:` Genera un Vertex Array Object (VAO) que se usará para almacenar los estados de los vértices.
   - `glBindVertexArray:` Enlaza el VAO generado, de modo que las siguientes operaciones de vértices lo utilicen.

Función `void display(GLFWwindow* window, double currentTime)`
``` c++
  glUseProgram(renderingProgram);
  float deltaTime = currentTime - lastTime;
  lastTime = currentTime;
```
   - `glUseProgram:` Activa el programa de shaders almacenado en renderingProgram, asegurando que todos los comandos gráficos subsecuentes utilicen ese programa.
   - `deltaTime:` Calcula el tiempo transcurrido desde la última vez que se dibujó el triángulo. Esto es útil para asegurarse de que el movimiento del triángulo sea independiente de la velocidad de actualización de la pantalla.

``` c++
    x += inc * deltaTime;
    std::cout << x << std::endl;
    if (x > 1.0f) inc = -0.5f; // Cambia la dirección hacia la izquierda
    if (x < -1.0f) inc = 0.5f; // Cambia la dirección hacia la derecha
```
- #### Movimiento del triángulo:
   - `x += inc * deltaTime;:` Calcula la nueva posición del triángulo, moviéndolo a lo largo del eje X en función del tiempo transcurrido (deltaTime).
   - **Cambio de dirección:** Si el triángulo se mueve más allá de 1.0 o -1.0 en el eje X, invierte la dirección (cambiando el signo de inc).

```c++
    GLuint offsetLoc = glGetUniformLocation(renderingProgram, "offset");
    glProgramUniform1f(renderingProgram, offsetLoc, x);    
    glDrawArrays(GL_TRIANGLES, 0, 3);
}
```
   - `glGetUniformLocation:` Obtiene la ubicación de la variable offset en el programa de shaders. offset es una variable uniforme utilizada en el shader para desplazar el triángulo en el eje X.
   - `glProgramUniform1f:` Establece el valor de offset en el shader, utilizando la posición actual x.
   - `glDrawArrays(GL_TRIANGLES, 0, 3);:` Dibuja un triángulo utilizando los vértices definidos en el shader, comenzando desde el índice 0 y dibujando 3 vértices.

#### Explicación General:
Este programa renderiza un triángulo y lo mueve de izquierda a derecha a lo largo del eje X. Utiliza un tiempo delta para asegurarse de que el movimiento sea suave e independiente de la velocidad de actualización. Cuando el triángulo alcanza los bordes (x = 1.0 o x = -1.0), invierte su dirección.

### vertex shader 

```
#version 410
uniform float offset;
void main(void) {

    if (gl_VertexID == 0) gl_Position = vec4(0.25 + offset, -0.25, 0.0, 1.0);
    else if (gl_VertexID == 1) gl_Position = vec4(-0.25 + offset, -0.25, 0.0, 1.0);
    else gl_Position = vec4(0.25 + offset, 0.25, 0.0, 1.0);

}
```
- `uniform float offset;:` Declara una variable uniforme llamada offset de tipo float. Las variables uniformes son constantes en todos los vértices durante la ejecución del shader y se pueden modificar desde el programa principal en el CPU. Aquí se usa para mover el triángulo en el eje X.
- `void main(void):` Función principal del shader, que se ejecuta para cada vértice. Es responsable de calcular la posición final del vértice (gl_Position).
- `gl_VertexID:` Es un identificador de vértice proporcionado por OpenGL que indica el índice del vértice actual. En este caso, el valor de gl_VertexID puede ser 0, 1 o 2, porque estamos dibujando un triángulo (3 vértices).
- **Condición**
   - `gl_VertexID == 0:` Si el vértice actual es el primero (gl_VertexID == 0), la posición del vértice se establece en (0.25 + offset, -0.25, 0.0, 1.0).
   - `vec4(0.25 + offset, -0.25, 0.0, 1.0):` Define la posición del vértice en el espacio clip (normalizado), con un desplazamiento (offset) a lo largo del eje X.
   - El offset se suma a la coordenada X, desplazando el triángulo horizontalmente.
- **Condición** `gl_VertexID == 1:` Si el vértice actual es el segundo `(gl_VertexID == 1),` la posición del vértice se establece en `(-0.25 + offset, -0.25, 0.0, 1.0)`.
- De nuevo, la coordenada X se desplaza por el valor de offset, moviendo el vértice horizontalmente.

- **condición else:** Si el vértice actual es el tercero `(gl_VertexID == 2)`, la posición del vértice se establece en `(0.25 + offset, 0.25, 0.0, 1.0)`.
- La coordenada X se ajusta con offset, desplazando este vértice horizontalmente también.
- La coordenada Y es positiva (0.25), lo que coloca este vértice en la parte superior del triángulo.
### Resumen:
Este **vertex shader** determina la posición de los tres vértices del triángulo basándose en su identificador (gl_VertexID). El triángulo se mueve horizontalmente a lo largo del eje X mediante el uso de la variable uniforme offset. El valor de offset se actualiza desde el programa principal de OpenGL en cada frame, permitiendo animar el triángulo (moverlo de un lado a otro).

 <img src="https://github.com/Nobody-1321/Computer-Graphics-Programing-in-Opengl-With-C/blob/master/gallery/program_2_6.png" alt="program_2_6" style="width: 500px;"/>
