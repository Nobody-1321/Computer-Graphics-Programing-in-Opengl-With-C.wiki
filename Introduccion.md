Necesitaremos crear un ambiente de programación para poder escribir nuestras propias
rutinas de renderizado 3d. 

Lo primero es elegir la API de renderizado adecuada. OpenGL es la mejor opción para quienes
se inician en la programación gráfica, ya que su interfaz de programación es más sencilla de
usar en comparación con APIs más modernas como Vulkan.

GLFW es una biblioteca que facilita la creación de ventanas y la gestión de eventos del teclado
y del mouse. Esto nos permitirá interactuar con los programas que desarrollemos.

Para realizar las operaciones matemáticas necesarias, usaremos GLM (OpenGL Mathematics),
una biblioteca diseñada para facilitar las operaciones más comunes en gráficos.

Además, crearemos bibliotecas con funciones y clases que serán de ayuda en el desarrollo de los programas.
CMake es ampliamente utilizado debido a su capacidad para manejar dependencias y generar scripts
de compilación, por lo que lo usaremos para integrar las bibliotecas con nuestros programas.

Con estas herramientas y bibliotecas, construiremos un ambiente adecuado para el desarrollo de aplicaciones gráficas.

https://www.opengl.org/

https://www.glfw.org/

https://cmake.org/

https://github.com/g-truc/glm