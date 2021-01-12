# Описание
`void OutTextXY(int x, int y, std::string caption)` рисует текст **caption**, начиная с точки (x, y). Координатами задаётся левый нижний угол условной рамки в которую вписан текст.

# Примеры
```cpp
#include "qtsgraph.h"

int main(int argc, char *argv[])
{
    QApplication a(argc, argv);

    /*
     * Задаётся размер и положение окна
     * (int w = 640, int h = 480, int x = -1, int y = -1, QWidget *parent = nullptr)
     * В случае отрицательного значения x или y, окно создаётся в центре экрана.
     */
    QTSGraph w(200, 200);

    //w.SwapYAxis = true;
    w.show();
    return a.exec();
}

void QTSGraph::PaintBox()
{
    // Начало рисования

    ShowAxes();
    OutTextXY(100, 100, "Тест 1");

    SetColor(clRed); //Цвет текста красный
    OutTextXY(150, 150, "Тест 2"); // По умолчанию используется шрифт семейства serif (0) размера 10

    SetColor(clBlue); //Цвет текста синий
    /*
     * Шрифт из семейства sans (1)
     * Поворот на 0 градусов
     * Размер шрифта 12
     */
    SetTextStyle(12, 0, 1);
    OutTextXY(50, 50, "Тест 3");

    SetColor(clMagenta); //Цвет текста малиновый
    /*
     * Шрифт из семейства mono (2)
     * Поворот на 45 градусов
     * Размер шрифта 10
     */
    SetTextStyle(10, 45, 2);
    OutTextXY(50, 150, "Тест 4");

    // Конец рисования
}
```
![](https://github.com/temaps/qtSimpleGraph/blob/main/screenshots/outtextxy.png)