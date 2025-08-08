# Объектно-ориентированное программирование в TypeScript

## 1. Отличие процедурного подхода от объектно-ориентированного

**Процедурный подход** - это парадигма программирования, где код организован в виде последовательности функций, которые обрабатывают данные.

**Объектно-ориентированный подход** - парадигма, где данные и методы их обработки объединяются в объекты.

```
// Процедурный подход
function calculateArea(width: number, height: number): number {
    return width * height;
}

function calculatePerimeter(width: number, height: number): number {
    return 2 * (width + height);
}

const width = 5;
const height = 3;
const area = calculateArea(width, height);
const perimeter = calculatePerimeter(width, height);

// Объектно-ориентированный подход
class Rectangle {
    constructor(private width: number, private height: number) {}
    
    calculateArea(): number {
        return this.width * this.height;
    }
    
    calculatePerimeter(): number {
        return 2 * (this.width + this.height);
    }
}

const rectangle = new Rectangle(5, 3);
const area2 = rectangle.calculateArea();
const perimeter2 = rectangle.calculatePerimeter();
```