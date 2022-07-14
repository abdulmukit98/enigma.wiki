```


#include<windows.h>
#include<GL/glut.h>
#include<bits/stdc++.h>

using namespace std;
#define PI 3.1415926535898

void init2D(float r, float g, float b)
{
    glClearColor(r, g, b, 1.0);
    glMatrixMode(GL_PROJECTION);
    gluOrtho2D(0.0, 200.0, 0.0, 150.0);
}


void drawPolygon()
{
    double radius = 0.2;

    glBegin(GL_LINE_LOOP);
    for(double i = 0; i < 2*PI; i = i+PI/10.0 )
    {
        glVertex2f(cos(i) * radius,  sin(i) * radius);
        printf("%.2f %.2f \n", cos(i)*radius, sin(i)*radius);
    }

    glEnd();
    glFlush();
}

/// /////////////////////////////////////
void myMouse(int button, int state, int x, int y)
{
    if(button == GLUT_LEFT_BUTTON && state == GLUT_DOWN)
        drawPolygon();

    if(button == GLUT_RIGHT_BUTTON && state == GLUT_DOWN)
        exit(0);
}


void display(void)
{
    /// clear pixel
    glClear(GL_COLOR_BUFFER_BIT);
}



/// /////////////////////////
int main(int argc, char **argv)
{
    glutInit(&argc, argv);
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB);
    glutInitWindowSize(700, 700);
    glutInitWindowPosition(0,0);

    glutCreateWindow("Circle PY");
    glutMouseFunc(myMouse);
    glutDisplayFunc(display);
    glutMainLoop();

    return 0;
}


```
