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


void drawPolygon()
{
    glBegin(GL_POLYGON);
    glColor3f(1, 0, 0);
    glVertex3f(-0.25, 0.25, 0.3);

    glColor3f(0, 1, 0);
    glVertex3f(0.75, 0.25, 0.5);

    glColor3f(0,0,1);
    glVertex3f(0.75,0.75, 0.7);

    glEnd();
    glFlush();
}


/// ////////////////////////////////////
void myMouse(int button, int state, int x, int y)
{
    if(button == GLUT_LEFT_BUTTON && state == GLUT_DOWN)
        drawPolygon();

    if(button == GLUT_RIGHT_BUTTON && state == GLUT_DOWN)
        exit(0);
}


void display()
{
    /// clear pixels
    glClear(GL_COLOR_BUFFER_BIT);

}


int main(int argc, char** argv)
{
    glutInit(&argc, argv);
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB);
    glutInitWindowSize(700, 700);
    glutInitWindowPosition(0,0);

    glutCreateWindow("My Mouse");
    glutMouseFunc(myMouse);
    glutDisplayFunc(display);
    glutMainLoop();

    return 0;
}


```
