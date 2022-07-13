```
#include<windows.h>
#include<GL/glut.h>

void display()
{

}


int main(int argc, char** argv)
{

    glutInit(&argc, argv);
    glutCreateWindow("Haleon");
    glutDisplayFunc(display);
    glutMainLoop();
}

```


* Modified 

```


int main(int argc, char** argv)
{
    
    glutInit(&argc, argv);
    
    glutInitWindowSize(800, 600);
    glutInitWindowPosition(100,150);

    glutCreateWindow("Haleon");
    glutDisplayFunc(display);
    glutMainLoop();
}


```

