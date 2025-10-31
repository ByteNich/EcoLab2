# EcoOs_Lab2

## ОТЧЕТ
### Лабораторная работа: Реализация компонента EcoLab1 с использованием механизмов включения и агрегирования

---

### 1. ЦЕЛЬ РАБОТЫ
Разработать компонент EcoLab1, демонстрирующий механизмы включения (containment) и агрегирования (aggregation) компонентов калькулятора (A, B, C, D, E), выполняющих арифметические операции (сложение, вычитание, умножение, деление), а также реализовать алгоритм линейного поиска (linear search) для различных типов данных внутри `IEcoLab1`.

---

### 2. ОПИСАНИЕ АРХИТЕКТУРЫ СИСТЕМЫ

#### 2.1 Структура компонентов
Система состоит из следующих компонентов:

**Основной компонент:**
- **EcoLab1** - главный компонент, предоставляющий функциональность линейного поиска и включающий/агрегирующий компоненты калькулятора

**Компоненты калькулятора:**
- **EcoCalculatorB** - реализует интерфейс IEcoCalculatorX (сложение, вычитание) - механизм включения
- **EcoCalculatorC** - реализует интерфейс IEcoCalculatorX (сложение, вычитание) - механизм включения  
- **EcoCalculatorD** - реализует интерфейс IEcoCalculatorY (умножение, деление) - механизм агрегирования
- **EcoCalculatorE** - реализует интерфейс IEcoCalculatorY (умножение, деление) - механизм агрегирования

#### 2.2 Реализованные интерфейсы
- **IEcoLab1**: Основной интерфейс компонента с методами линейного поиска
- **IEcoCalculatorX**: Addition(), Subtraction()
- **IEcoCalculatorY**: Multiplication(), Division()

---

### 3. МЕХАНИЗМЫ ВКЛЮЧЕНИЯ И АГРЕГИРОВАНИЯ

#### 3.1 Механизм включения (Containment)
**Определение:** Внешний компонент создает и полностью контролирует внутренний компонент.

**Применение в проекте:**
- Компоненты B и C включены в EcoLab1 через интерфейс IEcoCalculatorX
- EcoLab1 управляет временем жизни этих компонентов

**Преимущества:**
- Полный контроль над внутренним компонентом
- Инкапсуляция реализации

#### 3.2 Механизм агрегирования (Aggregation)  
**Определение:** Внешний компонент делегирует часть функциональности внутреннему компоненту.

**Применение в проекте:**
- Компоненты D и E агрегированы в EcoLab1 через интерфейс IEcoCalculatorY
- Поддерживается обратная навигация к EcoLab1

**Преимущества:**
- Переиспользование существующего кода
- Расширение функциональности без наследования

---

### 4. РЕАЛИЗАЦИЯ

#### 4.1 Регистрация компонентов
```c
#ifdef ECO_LIB
    pIBus->pVTbl->RegisterComponent(pIBus, &CID_EcoLab1, ...);
    pIBus->pVTbl->RegisterComponent(pIBus, &CID_EcoCalculatorB, ...);
    pIBus->pVTbl->RegisterComponent(pIBus, &CID_EcoCalculatorC, ...);
    pIBus->pVTbl->RegisterComponent(pIBus, &CID_EcoCalculatorD, ...);
    pIBus->pVTbl->RegisterComponent(pIBus, &CID_EcoCalculatorE, ...);
#endif
```

#### 4.2 Получение интерфейсов

```c
// Получение основного интерфейса EcoLab1
IEcoLab1* pIEcoLab1 = 0;
result = pIBus->pVTbl->QueryComponent(pIBus, &CID_EcoLab1, 0, 
                                      &IID_IEcoLab1, (void**)&pIEcoLab1);

// Получение интерфейсов калькулятора через механизмы включения и агрегирования
IEcoCalculatorX* pIX = 0;
IEcoCalculatorY* pIY = 0;

if (pIEcoLab1 != 0) {
    // Механизм включения - получение IEcoCalculatorX
    result = pIEcoLab1->pVTbl->QueryInterface(pIEcoLab1, 
                                             &IID_IEcoCalculatorX, 
                                             (void**)&pIX);
    
    // Механизм агрегирования - получение IEcoCalculatorY  
    result = pIEcoLab1->pVTbl->QueryInterface(pIEcoLab1, 
                                             &IID_IEcoCalculatorY, 
                                             (void**)&pIY);
}

// Использование полученных интерфейсов
if (pIX != 0) {
    int32_t sum = pIX->pVTbl->Addition(pIX, 10, 5);
    int32_t diff = pIX->pVTbl->Subtraction(pIX, 10, 5);
}

if (pIY != 0) {
    int32_t product = pIY->pVTbl->Multiplication(pIY, 10, 5);
    int32_t quotient = pIY->pVTbl->Division(pIY, 10, 5);
}
```

#### 4.3 Линейный поиск (IEcoLab1)

Методы линейного поиска доступны для разных типов данных и возвращают индекс первого вхождения (или -1, если не найдено):

```c
int32_t idx;
/* int32_t */
pIEcoLab1->pVTbl->linear_search_int(pIEcoLab1, arr_i32, size, value_i32, &idx);

/* int64_t */
pIEcoLab1->pVTbl->linear_search_long(pIEcoLab1, arr_i64, size, value_i64, &idx);

/* float */
pIEcoLab1->pVTbl->linear_search_float(pIEcoLab1, arr_f32, size, value_f32, &idx);

/* double */
pIEcoLab1->pVTbl->linear_search_double(pIEcoLab1, arr_f64, size, value_f64, &idx);

/* long double */
pIEcoLab1->pVTbl->linear_search_longdouble(pIEcoLab1, arr_f128, size, value_f128, &idx);
```

В тестах (`UnitTestFiles/SourceFiles/EcoLab1.c`) добавлен раздел «IEcoLab1 LINEAR SEARCH TESTS», который автоматически запускается из `EcoMain`.

---

### 4.4 Сборка и запуск на macOS

Ниже — общий сценарий для macOS (Apple Clang). Понадобятся заголовки/библиотеки ECOS SDK (интерфейсная шина, менеджер памяти и т.д.).

- Установите инструменты командной строки Xcode:
  - `xcode-select --install`

- Подготовьте переменные окружения с путями до SDK (пример):
  - `export ECO_SDK_INC=/path/to/eco/sdk/include`
  - `export ECO_SDK_LIB=/path/to/eco/sdk/lib`

- Соберите компоненты калькулятора (если используете готовые сборки SDK — этот шаг можно пропустить):
  - Откройте соответствующие Xcode/CLang проекты из SDK или соберите через доступные скрипты SDK для macOS.

- Соберите хост/бинарь, который вызывает `EcoMain` из `UnitTestFiles/SourceFiles/EcoLab1.c`, с дефайном `ECO_LIB` для статической регистрации компонентов:

Пример минимальной компоновки (команды могут отличаться в вашей среде SDK):

```bash
clang -DECO_LIB \
  -I"$ECO_SDK_INC" -I"$ECO_SDK_INC/EcoSystem" -I"$ECO_SDK_INC/EcoInterfaces" \
  -I"./HeaderFiles" -I"./SharedFiles" -I"./UnitTestFiles/SourceFiles" -I"./SourceFiles" \
  ./SourceFiles/CEcoLab1.c ./UnitTestFiles/SourceFiles/EcoLab1.c \
  -L"$ECO_SDK_LIB" -leco_system -leco_memory -leco_interface_bus \
  -o EcoLab1_demo
```

- Запустите бинарь:
  - `./EcoLab1_demo`

В выводе должны быть разделы «COMPONENT INTEGRATION VALIDATION» и «IEcoLab1 LINEAR SEARCH TESTS» с результатами.


### 5. РЕЗУЛЬТАТЫ ТЕСТИРОВАНИЯ

#### 5.1 Тестирование отдельных компонентов калькулятора

![Тестирование компонентов калькулятора](https://github.com/user-attachments/assets/9a8a6811-3509-4c18-b2ea-704aafa25229)


#### 5.2 Тестирование механизмов включения и агрегирования

![Тестирование механизмов включения и агрегирования](https://github.com/user-attachments/assets/93068ae3-1ae6-45e7-ba0c-5cb79fc574f8)



#### 5.3 Тесты линейного поиска IEcoLab1

Снимок вывода тестов линейного поиска («IEcoLab1 LINEAR SEARCH TESTS»), демонстрирующий корректные индексы для `int32/int64/float/double/long double` и кейсы «not found».

