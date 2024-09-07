### Function to print the shader compilation log:
`void printShaderLog(GLuint shader);` This function prints the compilation log of a shader in OpenGL, which is useful for debugging issues during shader compilation.
- #### Parameters:
- `shader:` Is the identifier of the shader to be checked.

### Function to print the program compilation log:
`void printProgramLog(int prog);` This function prints the compilation log of a program in OpenGL, which is useful for debugging issues during program linking.
- #### Parameters:
- `prog:` Is the identifier of the program to be checked.

### Function to check for OpenGL errors:
`bool checkOpenGLError();` This function checks if any errors have occurred in OpenGL operations, printing all errors found. It is useful for general debugging of OpenGL code.
- #### Return:
`bool:` Returns true if at least one error was found, otherwise, returns false.

 <img src="https://github.com/Nobody-1321/Computer-Graphics-Programing-in-Opengl-With-C/blob/master/gallery/program_2_3.png" alt="program_2_6" style="width: 500px;"/>