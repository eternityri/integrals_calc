
8#include <iostream>
#include <cmath>
#include <string>

using namespace std;

// ФУНКЦИИ ДЛЯ ИНТЕГРИРОВАНИЯ

// Функция 1: f(x) = x^2
double func1(double x) {
    return x * x;
}

// Функция 2: f(x) = x^3
double func2(double x) {
    return x * x * x;
}

// Функция 3: f(x) = sin(x)
double func3(double x) {
    return sin(x);
}

// Функция 4: f(x) = cos(x)
double func4(double x) {
    return cos(x);
}

// Функция 5: f(x) = e^x
double func5(double x) {
    return exp(x);
}

// Функция 6: f(x) = 1/x
double func6(double x) {
    if (x == 0) {
        cout << "Ошибка: деление на ноль!" << endl;
        return 0;
    }
    return 1.0 / x;
}

// Функция 7: f(x) = sqrt(x)
double func7(double x) {
    if (x < 0) {
        cout << "Ошибка: квадратный корень из отрицательного числа!" << endl;
        return 0;
    }
    return sqrt(x);
}

// Функция 8: f(x) = x^2 + 2x + 1
double func8(double x) {
    return x * x + 2 * x + 1;
}

// МЕТОДЫ ИНТЕГРИРОВАНИЯ

// Метод левых прямоугольников
double leftRectangles(double (*f)(double), double a, double b, int n) {
    double h      = (b - a) / n; 
    double result = 0.0;

    for (int i = 0; i < n; i++) {
        double x = a + i * h;   
        result  += f(x) * h;    
    }

    return result;
}

// Метод правых прямоугольников
double rightRectangles(double (*f)(double), double a, double b, int n) {
    double h      = (b - a) / n;
    double result = 0.0;

    for (int i = 1; i <= n; i++) {
        double x = a + i * h;   
        result  += f(x) * h;
    }

    return result;
}

// Метод средних прямоугольников (точнее двух предыдущих)
double midRectangles(double (*f)(double), double a, double b, int n) {
    double h      = (b - a) / n;
    double result = 0.0;

    for (int i = 0; i < n; i++) {
        double x = a + (i + 0.5) * h; // средняя точка прямоугольника
        result  += f(x) * h;
    }

    return result;
}

// Метод трапеций (хорошая точность)
double trapezoid(double (*f)(double), double a, double b, int n) {
    double h      = (b - a) / n;
    double result = 0.0;

    // Первая и последняя точки делятся на 2
    result = (f(a) + f(b)) / 2.0;

    // Суммируем средние точки
    for (int i = 1; i < n; i++) {
        double x = a + i * h;
        result  += f(x);
    }

    result *= h;
    return result;
}

// Метод Симпсона (очень хорошая точность)
double simpson(double (*f)(double), double a, double b, int n) {
    // n должно быть чётным
    if (n % 2 != 0) {
        n++; 
    }

    double h      = (b - a) / n;
    double result = f(a) + f(b); 

    for (int i = 1; i < n; i++) {
        double x = a + i * h;

        if (i % 2 == 0) {
            result += 2.0 * f(x); 
        } else {
            result += 4.0 * f(x); 
        }
    }

    result *= h / 3.0;
    return result;
}

// ВСПОМОГАТЕЛЬНЫЕ ФУНКЦИИ

// Показать меню выбора функции
void showFunctionMenu() {
    cout << "\n╔══════════════════════════════╗" << endl;
    cout << "║    ВЫБЕРИТЕ ФУНКЦИЮ          ║" << endl;
    cout << "╠══════════════════════════════╣" << endl;
    cout << "║ 1. f(x) = x²                 ║" << endl;
    cout << "║ 2. f(x) = x³                 ║" << endl;
    cout << "║ 3. f(x) = sin(x)             ║" << endl;
    cout << "║ 4. f(x) = cos(x)             ║" << endl;
    cout << "║ 5. f(x) = e^x                ║" << endl;
    cout << "║ 6. f(x) = 1/x                ║" << endl;
    cout << "║ 7. f(x) = √x                 ║" << endl;
    cout << "║ 8. f(x) = x² + 2x + 1        ║" << endl;
    cout << "╚══════════════════════════════╝" << endl;
    cout << "Ваш выбор: ";
}

// Показать меню выбора метода
void showMethodMenu() {
    cout << "\n╔══════════════════════════════╗" << endl;
    cout << "║    ВЫБЕРИТЕ МЕТОД            ║" << endl;
    cout << "╠══════════════════════════════╣" << endl;
    cout << "║ 1. Левые прямоугольники      ║" << endl;
    cout << "║ 2. Правые прямоугольники     ║" << endl;
    cout << "║ 3. Средние прямоугольники    ║" << endl;
    cout << "║ 4. Метод трапеций            ║" << endl;
    cout << "║ 5. Метод Симпсона            ║" << endl;
    cout << "║ 6. Все методы сразу          ║" << endl;
    cout << "╚══════════════════════════════╝" << endl;
    cout << "Ваш выбор: ";
}

// Получить указатель на функцию по номеру
double (*getFunction(int choice))(double) {
    switch (choice) {
        case 1: return func1;
        case 2: return func2;
        case 3: return func3;
        case 4: return func4;
        case 5: return func5;
        case 6: return func6;
        case 7: return func7;
        case 8: return func8;
        default: return nullptr;
    }
}

// Получить название функции
string getFunctionName(int choice) {
    switch (choice) {
        case 1: return "x^2";
        case 2: return "x^3";
        case 3: return "sin(x)";
        case 4: return "cos(x)";
        case 5: return "e^x";
        case 6: return "1/x";
        case 7: return "sqrt(x)";
        case 8: return "x^2 + 2x + 1";
        default: return "неизвестно";
    }
}

// Вывести результат красиво
void printResult(string method, double result) {
    cout << "  " << method << ": " << result << endl;
}

// ГЛАВНАЯ ФУНКЦИЯ

int main() {
    // Устанавливаем точность вывода
    cout.precision(6);
    cout << fixed;

    cout << "╔════════════════════════════════╗" << endl;
    cout << "║   КАЛЬКУЛЯТОР ИНТЕГРАЛОВ       ║" << endl;
    cout << "║   Численное интегрирование     ║" << endl;
    cout << "╚════════════════════════════════╝" << endl;

    char again = 'y'; 

    while (again == 'y' || again == 'Y') {

        // ШАГ 1: Выбор функции
        int funcChoice = 0;
        showFunctionMenu();
        cin >> funcChoice;

        if (funcChoice < 1 || funcChoice > 8) {
            cout << "Неверный выбор функции!" << endl;
            continue;
        }

        // ШАГ 2: Ввод границ интегрирования
        double a, b;
        cout << "\nВведите нижний предел (a): ";
        cin >> a;
        cout << "Введите верхний предел (b): ";
        cin >> b;

        if (a >= b) {
            cout << "Ошибка: нижний предел должен быть меньше верхнего!" << endl;
            continue;
        }

        // ШАГ 3: Ввод количества разбиений
        int n;
        cout << "Введите количество разбиений (чем больше - тем точнее): ";
        cin >> n;

        if (n <= 0) {
            cout << "Ошибка: количество разбиений должно быть больше 0!" << endl;
            continue;
        }

        // ШАГ 4: Выбор метода
        int methodChoice = 0;
        showMethodMenu();
        cin >> methodChoice;

        if (methodChoice < 1 || methodChoice > 6) {
            cout << "Неверный выбор метода!" << endl;
            continue;
        }

        // ШАГ 5: Вычисление и вывод результата
        double (*f)(double) = getFunction(funcChoice);
        string funcName     = getFunctionName(funcChoice);

        cout << "\n╔════════════════════════════════╗" << endl;
        cout << "║         РЕЗУЛЬТАТ              ║" << endl;
        cout << "╠════════════════════════════════╣" << endl;
        cout << "  Функция: f(x) = " << funcName      << endl;
        cout << "  Интеграл от " << a << " до " << b  << endl;
        cout << "  Разбиений: " << n                  << endl;
        cout << "────────────────────────────────"    << endl;

        if (methodChoice == 6) {
            // Все методы сразу
            printResult("Левые прямоугольники  ", leftRectangles(f, a, b, n));
            printResult("Правые прямоугольники ", rightRectangles(f, a, b, n));
            printResult("Средние прямоугольники", midRectangles(f, a, b, n));
            printResult("Метод трапеций        ", trapezoid(f, a, b, n));
            printResult("Метод Симпсона        ", simpson(f, a, b, n));
        } else {
            double result = 0.0;
            string methodName;

            switch (methodChoice) {
                case 1:
                    result     = leftRectangles(f, a, b, n);
                    methodName = "Левые прямоугольники";
                    break;
                case 2:
                    result     = rightRectangles(f, a, b, n);
                    methodName = "Правые прямоугольники";
                    break;
                case 3:
                    result     = midRectangles(f, a, b, n);
                    methodName = "Средние прямоугольники";
                    break;
                case 4:
                    result     = trapezoid(f, a, b, n);
                    methodName = "Метод трапеций";
                    break;
                case 5:
                    result     = simpson(f, a, b, n);
                    methodName = "Метод Симпсона";
                    break;
            }

            printResult(methodName, result);
        }

        cout << "╚════════════════════════════════╝" << endl;

        // Спрашиваем продолжить или нет
        cout << "\nПосчитать ещё раз? (y/n): ";
        cin >> again;
    }

    cout << "\nДо свидания!" << endl;

    return 0;
}
