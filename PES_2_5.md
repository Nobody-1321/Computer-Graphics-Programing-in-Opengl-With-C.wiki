### Función para mostrar los gráficos en pantalla
`void display(GLFWwindow* window, double currentTime);`
Esta función limpia el búfer de profundidad y la pantalla, y luego dibuja un triángulo utilizando el programa de shaders activo.
- #### Parámetros:
  - window: Un puntero a la ventana de GLFW donde se está renderizando.
  - currentTime: El tiempo actual del sistema, que puede ser usado para animaciones o cálculos dependientes del tiempo.
- #### Descripción detallada:
   - Se limpia el búfer de profundidad utilizando `glClear(GL_DEPTH_BUFFER_BIT)` para asegurar que la nueva escena se dibuje sin interferencias de objetos previamente renderizados.
   - Se establece el color de limpieza (negro en este caso) con `glClearColor(0.0, 0.0, 0.0, 1.0)` para limpiar el fondo de la pantalla con el color especificado antes de dibujar.
   - Se activa el programa de shaders configurado previamente mediante `glUseProgram(renderingProgram)`, que contiene los shaders de vértices y fragmentos.
   - Finalmente, se dibuja un triángulo utilizando `glDrawArrays(GL_TRIANGLES, 0, 3)`, donde `GL_TRIANGLES` indica que los vértices forman un triángulo y el segundo y tercer argumento indica el primer vértice y el número de vértices a dibujar.

### Fragment Shader:
Este es un fragment shader simple que se encarga de establecer el color de cada fragmento generado por la etapa de rasterización. El shader está escrito en GLSL y utiliza la versión 4.10.

` #version 410
out vec4 color;
void main(void)
{
    color = vec4(0.0, 0.0, 1.0, 1.0);
}`

