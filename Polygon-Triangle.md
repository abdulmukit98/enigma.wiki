```

#include<windows.h>
#include<GL/glut.h>
using namespace std;

void init2D(float r, float g, float b)
{
    glClearColor(r, g, b, 1.0);
    glMatrixMode(GL_PROJECTION);
    gluOrtho2D(0.0, 200.0, 0.0, 150.0);
}

void display()
{
    /// Clear pixel
    glClear(GL_COLOR_BUFFER_BIT);

    glColor3f(1.0, 1.0, 1.0);;

    glBegin(GL_POLYGON);
        glVertex3f(0.25, 0.25, 0.0);
        glVertex3f(0.75, 0.25, 0.0);
        glVertex3f(0.75, 0.75, 0.0);
    glEnd();

    /// don't wait
    glFlush();
}


int main(int argc, char** argv)
{
    glutInit(&argc, argv);
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB);

    glutInitWindowSize(700, 700);
    glutInitWindowPosition(0,0);

    glutCreateWindow("Rectangle");
    glutDisplayFunc(display);
    glutMainLoop();

    return 0;
}



```
