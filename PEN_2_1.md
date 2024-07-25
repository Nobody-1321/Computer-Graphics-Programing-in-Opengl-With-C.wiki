### Required Libraries

```c++
#include <glad/glad.h> 
#include <GLFW/glfw3.h> 
```
`#include <glad/glad.h>:` This library is used for managing OpenGL function loading. It is useful because OpenGL does not provide a standard mechanism for loading OpenGL extensions.

`#include <GLFW/glfw3.h>:` This library is used for handling windows and user input. GLFW simplifies window creation and event handling (such as keyboard and mouse input).

### Initialization Function (currently empty):
`void init(GLFWwindow* window) {}:` This function is designed to perform any initialization necessary for your program. Currently, it is empty, meaning no specific initialization actions are being performed.

### Function to Update the Screen:
`void display(GLFWwindow* window) {}:` This function is responsible for updating the contents of the window.

- `glClear(GL_COLOR_BUFFER_BIT);:` Clears the color buffer to prepare the window for new drawing.

- `glClearColor(1.0f, 2.0f, 0.0f, 1.0f);:` Sets the background color of the window. In this case, the color is set to a yellow-green tint (RGBA values).

### Initialize GLFW, exit the program if it fails:
`if (!glfwInit()) { exit(EXIT_FAILURE); }:` Initializes the GLFW library. If initialization fails, the program exits with an error code.

### Set Window Properties:
- `glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 4);:` Specifies that OpenGL version 4.x is desired.
- `glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);:` Specifies that OpenGL version 4.3 is desired.
- `glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);:` Indicates that the core profile of OpenGL should be used, removing deprecated functions.
- `glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GL_TRUE);:` Indicates that a forward-compatible context should be used, removing deprecated functions in future OpenGL versions.

### Create the Window:
`GLFWwindow* window = glfwCreateWindow(1080, 720, "program_2_1", NULL, NULL);:` Creates a window with dimensions 1080x720 pixels and the title "program_2_1".

### Monitor Properties (commented):
This block of code, although commented, shows how to obtain and use the primary monitor's properties to create a fullscreen window.

``` c++
const GLFWvidmode* mode = glfwGetVideoMode(glfwGetPrimaryMonitor());
GLFWwindow* window = glfwCreateWindow(mode->width, mode->height, "program_2_1", nullptr, nullptr);
std::cout << "width " << mode->width << std::endl;
std::cout << "height " << mode->height << std::endl;
std::cout << "refresh " << mode->refreshRate << std::endl;
std::cout << "blueBits " << mode->blueBits << std::endl;
std::cout << "redBits " << mode->redBits << std::endl;
std::cout << "greenBits " << mode->greenBits << std::endl;
```
### Set the OpenGL Context for the Window:
`glfwMakeContextCurrent(window);:` Sets the current OpenGL context for the created window, meaning all OpenGL function calls will affect this window.

### Initialize GLAD to Load OpenGL Functions:
`if (!gladLoadGLLoader((GLADloadproc)glfwGetProcAddress)) { std::cout << "failed to initialize GLAD" << std::endl; return -1; }:` Initializes GLAD to load OpenGL functions. If initialization fails, it prints an error message and terminates the program.

### Main Loop:
`while (!glfwWindowShouldClose(window)) {}:` Loop that runs until the window is closed.

- `display(window);:` Calls the display function to update the window.
- `glfwPollEvents();:` Processes all pending window events (such as keyboard and mouse input).
- `glfwSwapBuffers(window);:` Swaps the window buffers, displaying the newly drawn content.

### Terminate GLFW When the Program Ends:
`glfwTerminate();:` Releases resources used by GLFW when the program finishes.


### programa_2_1

 <img src="https://github.com/Nobody-1321/Computer-Graphics-Programing-in-Opengl-With-C/blob/master/gallery/program_2_1.png" alt="program_2_6" style="width: 500px;"/>
