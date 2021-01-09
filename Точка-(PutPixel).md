# Элемент
**Точка (PutPixel)** - единственный элемент, который не зависит от общих настроек пера. [Цвет](https://github.com/temaps/qtSimpleGraph/wiki/%D0%A6%D0%B2%D0%B5%D1%82%D0%B0) и размер точки задаётся непосредственно в её функции.

# Описание
`void PutPixel(int x, int y, QRgb c = 0x00000000, int PenWidth = 1)`

**x, y** - координаты точки.

**с** - [цвет](https://github.com/temaps/qtSimpleGraph/wiki/%D0%A6%D0%B2%D0%B5%D1%82%D0%B0) точки.

**PenWidth** - размер точки.

# Примеры
Поставить точку с координатами (100, 100):

`PutPixel(100, 100);`

Отобразится [чёрная](https://github.com/temaps/qtSimpleGraph/wiki/%D0%A6%D0%B2%D0%B5%D1%82%D0%B0) точка размером в 1 пиксель.

`PutPixel(100, 100, clRed);` или `PutPixel(100, 100, 0xFF0000);` - отобразит [красную](https://github.com/temaps/qtSimpleGraph/wiki/%D0%A6%D0%B2%D0%B5%D1%82%D0%B0) точку размером в 1 пиксель.

`PutPixel(100, 100, clBlue, 5);` или `PutPixel(100, 100, 0x0000FF, 5);` - отобразит [синюю](https://github.com/temaps/qtSimpleGraph/wiki/%D0%A6%D0%B2%D0%B5%D1%82%D0%B0) точку, размеров в 5 пикселей.

Полный код:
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

    w.show();
    return a.exec();
}

void QTSGraph::PaintBox()
{
    // Начало рисования

    PutPixel(100, 100, clBlue, 5);

    // Конец рисования
}
```

Результат:

![](https://github.com/temaps/qtSimpleGraph/blob/main/screenshots/putpixel.png)